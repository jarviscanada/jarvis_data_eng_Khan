# Linux Cluster Monitoring Agent

# Introduction
The Linux Cluster Monitoring Agent is a tool that records the hardware specifications and resource usage of Linux servers in a cluster and stores them in a central PostgreSQL database. The database runs in a Docker container, so the data from every server is kept in one place. Two Bash scripts collect the data: `host_info.sh` records a server's hardware details once, and `host_usage.sh` records its free memory, CPU activity and free disk space every minute, scheduled through cron. System administrators and infrastructure teams can use the stored data to track how each server performs over time, find servers that are running low on resources, and plan upgrades before problems occur. The project is built with Bash, Linux commands, Docker, PostgreSQL, cron, and Git/GitHub using the GitFlow branching model.


# Quick Start
Run the commands below from the `linux_sql` folder. 

1. Start a PostgreSQL instance in Docker (use `create` the first time, then `start` or `stop`):
```bash
./scripts/psql_docker.sh create <db_user> <db_password>
./scripts/psql_docker.sh start
./scripts/psql_docker.sh stop
```

2. Create the database and the tables:
```bash
psql -h localhost -U <db_user> -d postgres -c "CREATE DATABASE host_agent;"
psql -h localhost -U <db_user> -d host_agent -f sql/ddl.sql
```

3. Save the hardware information of this server (run once):
```bash
./scripts/host_info.sh localhost 5432 host_agent <db_user> <db_password>
```

4. Save the current usage of this server (run once to test it):
```bash
./scripts/host_usage.sh localhost 5432 host_agent <db_user> <db_password>
```

5. Run the usage script every minute with cron. Open the schedule with `crontab -e` and add this line, using the full path to the script:
```bash
* * * * * bash /full/path/to/linux_sql/scripts/host_usage.sh localhost 5432 host_agent <db_user> <db_password> > /tmp/host_usage.log 2>&1
```

# Implementation
## Architecture
The cluster has three Linux hosts connected through a network switch. Each host runs the monitoring agent (`host_info.sh` and `host_usage.sh`), and every agent sends its data to one PostgreSQL database running in Docker on Host 1.


![Architecture diagram](assets/architecture.drawio.png)


## Scripts
- `psql_docker.sh` creates, starts or stops the PostgreSQL container.
```bash
./scripts/psql_docker.sh create|start|stop [db_user] [db_password]
```
- `host_info.sh` collects the hardware specifications of the host and inserts them into the `host_info` table. It is run once per host.
```bash
./scripts/host_info.sh psql_host psql_port db_name psql_user psql_password
```
- `host_usage.sh` collects the current resource usage and inserts it into the `host_usage` table, linked to the host by its hostname.
```bash
./scripts/host_usage.sh psql_host psql_port db_name psql_user psql_password
```
- `crontab` runs `host_usage.sh` every minute, so one data point per minute is stored.
```bash
* * * * * bash /full/path/to/linux_sql/scripts/host_usage.sh psql_host psql_port db_name psql_user psql_password > /tmp/host_usage.log 2>&1
```

## Database Modeling
`host_info` stores the hardware of each host. One row per host.

| Column | Type | Description |
|---|---|---|
| id | serial | Unique number given to each host. Primary key. |
| hostname | varchar | Fully qualified name of the host. Must be unique. |
| cpu_number | smallint | Number of CPUs |
| cpu_architecture | varchar | CPU architecture, for example x86_64 |
| cpu_model | varchar | CPU model name |
| cpu_mhz | double | CPU speed in MHz |
| l2_cache | integer | L2 cache size in kB |
| timestamp | timestamp | When the data was collected (UTC) |
| total_mem | integer | Total memory in kB |


`host_usage` stores the usage of each host over time. One row per reading.

| Column | Type | Description |
|---|---|---|
| timestamp | timestamp | When the reading was taken (UTC) |
| host_id | integer | The host this reading belongs to. Foreign key to `host_info.id`. |
| memory_free | integer | Free memory in MB |
| cpu_idle | smallint | Percentage of time the CPU is idle |
| cpu_kernel | smallint | Percentage of time the CPU runs kernel code |
| disk_io | integer | Number of disk I/O operations in progress |
| disk_available | integer | Free disk space on the root folder in MB |


# Test
Each part was tested by hand on a Linux virtual machine, with the database running in Docker.

- `ddl.sql`: ran it with `psql -h localhost -U <db_user> -d host_agent -f sql/ddl.sql`, then ran `\dt` and `\d host_info` to check that both tables and their columns exist.

- `host_info.sh`: ran it once, then ran `SELECT * FROM host_info;` and checked that one row with the correct hostname, CPU details and memory was added. Running it with missing arguments prints an error message and stops.

- `host_usage.sh`: ran it a few times, then ran `SELECT * FROM host_usage;` and checked that each new row holds the current memory, CPU and disk values and the correct `host_id`.

- `crontab`: waited a few minutes and checked that a new row in `host_usage` appeared every minute, and that `/tmp/host_usage.log` showed no errors.



# Deployment
- The source code is stored in a GitHub repository and developed with the GitFlow branching model (one feature branch per task, merged into `develop`).
- The PostgreSQL database runs in a Docker container, created with `psql_docker.sh`.
- The monitoring agent is scheduled with `crontab`, so `host_usage.sh` runs every minute on each host.

# Improvements
- **Update hardware details automatically:** `host_info.sh` only saves a server's hardware once. If the hardware changes (for example, more memory is added), the script should update that server's record.
- **Handle errors better:** The scripts should show a clear message and stop safely if the database is not running or the details given are wrong.
- **Add a dashboard:** A simple page with charts could show each server's memory, CPU and disk use, so problems are easier to spot.