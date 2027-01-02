
# Lesson 06: Linux Logs, System Monitoring and Troubleshooting

## 1. Learning Objectives

After completing this lesson, I should understand:

1. What Linux logs are and why they are important.
2. Where Linux stores log files.
3. Different types of Linux logs.
4. How to read and filter logs.
5. What systemd journal and journalctl are.
6. What CPU, RAM, disk and swap mean.
7. How to monitor Linux system resources.
8. How to identify performance problems.
9. How to troubleshoot Linux services using logs.
10. How to apply these skills to SSL certificate troubleshooting.

---

# PART 1: LINUX LOG MANAGEMENT

## 2. What Are Linux Logs?

A log is a record of events that happen inside an operating system, application or service.

Linux records information about system activities to help administrators understand what happened.

Examples:

- User login attempts.
- Failed authentication attempts.
- System startup and shutdown.
- Service startup and shutdown.
- Application errors.
- Package installation.
- Network-related events.
- Security-related events.

### Why Are Logs Important?

Logs help administrators:

1. Identify errors.
2. Investigate service failures.
3. Detect suspicious activity.
4. Understand application behaviour.
5. Troubleshoot performance issues.
6. Identify the cause of system problems.
7. Maintain security and auditing records.

### Real-World Example

Suppose a customer reports that their website is unavailable.

Instead of immediately restarting the web server, an engineer investigates the logs to determine whether the issue is caused by:

- Incorrect configuration.
- Certificate file permissions.
- Missing certificate files.
- Port conflicts.
- Application errors.
- Insufficient disk space.

Logs provide valuable evidence for troubleshooting.

---

## 3. Linux Log Directory Structure

Linux commonly stores traditional log files inside:

`/var/log`

Understanding the directory:

| Path | Meaning |
|---|---|
| `/` | Root directory |
| `/var` | Variable data |
| `/var/log` | Log directory |

### Why Is the Directory Named /var?

The `/var` directory contains data that changes frequently while the system operates.

Examples include:

- Logs.
- Cache data.
- Mail queues.
- Application state information.

Logs continuously change as applications and operating systems generate new events.

Therefore, they are conventionally stored under `/var/log`.

### Important Linux Log Files

| Log file | Purpose |
|---|---|
| `/var/log/syslog` | General system messages |
| `/var/log/auth.log` | Authentication-related messages |
| `/var/log/kern.log` | Kernel-related messages |
| `/var/log/dpkg.log` | Package management history |
| `/var/log/nginx/access.log` | Nginx HTTP access records |
| `/var/log/nginx/error.log` | Nginx error records |

Note: The availability of these files depends on the Linux distribution, installed packages and logging configuration. Some systems primarily use the systemd journal.

---

## 4. Commands for Reading Logs

### 4.1 ls

Used to list files and directories.

```bash
ls /var/log
```

Detailed listing:

```bash
ls -l /var/log
```

Human-readable file sizes:

```bash
ls -lh /var/log
```

### 4.2 cat

Displays file contents.

```bash
cat /var/log/syslog
```

For large files, this can generate too much output.

### 4.3 less

Displays a file page by page.

```bash
sudo less /var/log/syslog
```

Useful keyboard controls:

- `Space`: Next page.
- `b`: Previous page.
- `/error`: Search for error.
- `n`: Next search result.
- `q`: Exit.

### 4.4 head

Displays the beginning of a file.

```bash
head /var/log/syslog
```

Displays the first 20 lines:

```bash
head -n 20 /var/log/syslog
```

### 4.5 tail

Displays the end of a file.

```bash
tail /var/log/syslog
```

Displays the last 20 lines:

```bash
tail -n 20 /var/log/syslog
```

### 4.6 tail -f

Continuously displays new log entries as they are written.

```bash
sudo tail -f /var/log/syslog
```

This is useful when monitoring a service while reproducing a problem.

Press Ctrl+C to stop monitoring.

### 4.7 grep

Searches for matching text inside files.

```bash
grep "error" /var/log/syslog
```

Case-insensitive search:

```bash
grep -i "error" /var/log/syslog
```

Search for failed authentication:

```bash
sudo grep -i "failed" /var/log/auth.log
```

Search with line numbers:

```bash
grep -in "error" /var/log/syslog
```

Explanation:

- `-i`: Ignore uppercase/lowercase differences.
- `-n`: Show line numbers.

Note: Some log files may not exist on WSL. Check available files before using these commands.

---

# PART 2: SYSTEMD JOURNAL

## 5. What Is systemd?

systemd is a system and service manager used by many modern Linux distributions.

It manages:

- System startup.
- Background services.
- Service dependencies.
- System state.
- Logging integration.
- Other system resources.

When Linux starts, systemd can start configured services automatically.

Examples:

- SSH.
- Nginx.
- Docker.
- Cron.

## 6. What Is journald?

journald is the logging component associated with systemd.

It collects and stores log messages from:

- System services.
- Applications using the journal.
- Kernel messages.
- System startup events.

These records are accessed using the `journalctl` command.

The journal may be stored persistently or in volatile storage, depending on system configuration.

## 7. Understanding journalctl

### Display journal logs

```bash
journalctl
```

### Display the latest 20 records

```bash
journalctl -n 20
```

### Display logs from the current boot

```bash
journalctl -b
```

### Display error-priority logs

```bash
journalctl -p err
```

### Display logs for a particular service

```bash
journalctl -u nginx
```

### Display the latest 50 Nginx log entries

```bash
journalctl -u nginx -n 50
```

### Follow logs continuously

```bash
journalctl -f
```

### Follow logs for Nginx

```bash
journalctl -u nginx -f
```

### Important journalctl options

| Option | Meaning |
|---|---|
| `-n` | Number of recent records |
| `-f` | Follow new log entries |
| `-u` | Filter by service unit |
| `-b` | Filter by boot |
| `-p` | Filter by priority |
| `--since` | Start time |
| `--until` | End time |

Example:

```bash
journalctl --since "1 hour ago"
```

Example with a service:

```bash
journalctl -u nginx --since "today"
```

### Important Note for WSL

Some WSL installations do not have systemd enabled.

If `journalctl` or `systemctl` reports that the system was not booted with systemd, investigate WSL's systemd configuration first.

Do not assume that every Ubuntu installation uses the same logging setup.

---

# PART 3: SYSTEM MONITORING

## 8. What Is System Monitoring?

System monitoring means continuously or periodically checking the health and resource consumption of a computer.

Important monitoring areas:

1. CPU.
2. RAM.
3. Swap.
4. Disk.
5. Running processes.
6. Services.
7. Network activity.

Monitoring helps identify resource shortages and performance problems.

---

## 9. Understanding CPU

CPU stands for Central Processing Unit.

It executes program instructions and performs calculations.

Examples:

- Processing website requests.
- Running applications.
- Performing cryptographic operations.
- Executing scripts.
- Managing operating system tasks.

### What Is CPU Usage?

CPU usage indicates how much processing capacity is being consumed.

High CPU usage can be caused by:

- Heavy application workloads.
- Infinite loops in scripts.
- Too many running processes.
- Unexpected background activity.
- Application bugs.

### Commands

```bash
top
```

Displays running processes and system resource usage.

```bash
uptime
```

Displays system uptime and load averages.

```bash
ps aux
```

Displays process information.

---

## 10. Understanding Load Average

Load average represents the average number of tasks that are runnable or waiting in certain uninterruptible states.

Run:

```bash
uptime
```

Example:

```text
13:40:00 up 2 days, 3:20, 1 user,
load average: 0.15, 0.20, 0.18
```

The three numbers represent:

| Value | Period |
|---|---|
| First | 1 minute |
| Second | 5 minutes |
| Third | 15 minutes |

Important:

Load average is not directly equal to CPU percentage.

It must be interpreted relative to the number of CPU cores and the nature of the workload.

---

## 11. Understanding RAM

RAM stands for Random Access Memory.

It is temporary working memory used by applications and the operating system.

Examples:

- Running Nginx.
- Running Python scripts.
- Opening applications.
- Loading application data.

RAM is generally much faster than persistent storage.

### What Happens When RAM Is Insufficient?

When available memory becomes insufficient, Linux may use swap space.

This can help prevent memory exhaustion, but excessive swapping can reduce performance.

### Check RAM

```bash
free -h
```

Example:

```text
               total   used   free   shared   buff/cache   available
Mem:            7.6Gi  500Mi  5.5Gi   10Mi      1.6Gi       6.8Gi
Swap:           2.0Gi    0B   2.0Gi
```

### Important Columns

| Column | Meaning |
|---|---|
| total | Total memory |
| used | Memory in use |
| free | Completely unused memory |
| shared | Memory shared between processes |
| buff/cache | Buffer and cache memory |
| available | Estimated memory available for applications |

Important:

Low free memory does not automatically indicate a problem because Linux uses available RAM for caching.

The available memory value is often more useful when assessing memory pressure.

---

## 12. Understanding Swap Memory

Swap is disk-backed memory used by Linux when RAM is under pressure.

It may be implemented as a swap partition or swap file.

Check swap:

```bash
swapon --show
```

Or:

```bash
free -h
```

Important:

- RAM is physical working memory.
- Swap uses persistent storage.
- Swap is generally slower than RAM.

Heavy swap activity may indicate memory pressure.

---

## 13. Understanding Disk Usage

Disk storage holds:

- Operating system files.
- Applications.
- Logs.
- Certificates.
- Private keys.
- Configuration files.
- User data.

### Check filesystem capacity

```bash
df -h
```

Example:

```text
Filesystem      Size  Used  Avail  Use%
/dev/sda        100G   20G   80G    20%
```

Explanation:

| Column | Meaning |
|---|---|
| Filesystem | Storage device or filesystem |
| Size | Total capacity |
| Used | Occupied storage |
| Avail | Available storage |
| Use% | Percentage used |

### Check directory size

```bash
du -sh /var/log
```

Explanation:

- `du`: Disk usage.
- `-s`: Summary.
- `-h`: Human-readable size.

### Find large directories

```bash
sudo du -h --max-depth=1 /var
```

This helps identify directories consuming significant space.

---

## 14. Understanding Processes

A process is an instance of a running program.

Each process normally has a unique PID.

### Important commands

```bash
ps
ps aux
ps -ef
top
pgrep nginx
pidof nginx
```

### Understanding process termination

Linux uses signals to communicate with processes.

```bash
kill PID
```

Sends the default SIGTERM signal.

```bash
kill -9 PID
```

Sends SIGKILL.

Difference:

- SIGTERM requests graceful termination.
- SIGKILL forces termination immediately.

Always prefer graceful termination where possible.

Never kill unknown system processes.

---

# PART 4: LOG ROTATION

## 15. What Is Log Rotation?

Applications continuously generate logs.

If logs grow without limits, they may consume large amounts of disk space.

Log rotation manages log-file growth.

It may:

1. Rename the current log.
2. Create a new log file.
3. Compress older logs.
4. Delete logs beyond a configured retention period.

Ubuntu commonly uses logrotate.

Check:

```bash
logrotate --version
```

Configuration is commonly stored in:

```text
/etc/logrotate.conf
/etc/logrotate.d/
```

Inspect the main configuration:

```bash
cat /etc/logrotate.conf
```

Inspect application-specific configurations:

```bash
ls -l /etc/logrotate.d/
```

Do not manually delete production logs without following the retention and incident-response policies.

---

# PART 5: TROUBLESHOOTING

## 16. Troubleshooting a Service Failure

Suppose Nginx is unavailable.

Step 1: Check service status.

```bash
sudo systemctl status nginx
```

Step 2: Check logs.

```bash
sudo journalctl -u nginx -n 50
```

Step 3: Validate configuration.

```bash
sudo nginx -t
```

Step 4: Check listening ports.

```bash
sudo ss -lntp
```

Step 5: Check disk usage.

```bash
df -h
```

Step 6: Check memory.

```bash
free -h
```

Step 7: Correct the actual problem.

Step 8: Validate configuration again.

Step 9: Reload or restart the service as appropriate.

```bash
sudo systemctl reload nginx
```

Step 10: Test the website.

```bash
curl -I http://localhost
```

This is an investigation workflow, not a command sequence that should be blindly executed in every incident.

---

## 17. SSL Certificate Troubleshooting Application

Imagine a customer reports that HTTPS stopped working after a certificate replacement.

An engineer should investigate:

1. Is the web server running?
2. Is the correct certificate configured?
3. Does the certificate match the private key?
4. Is the certificate chain complete?
5. Are certificate files accessible to the service?
6. Is the certificate expired?
7. Is the server listening on the correct port?
8. Are there configuration errors?
9. What do the application logs report?

Useful commands:

```bash
sudo nginx -t
sudo systemctl status nginx
sudo journalctl -u nginx -n 50
sudo ss -lntp
df -h
```

For certificate inspection:

```bash
openssl x509 -in certificate.crt -noout -subject -issuer -dates
```

This displays:

- Subject.
- Issuer.
- Validity start date.
- Validity end date.

Never expose real customer private keys, passwords or HSM credentials during troubleshooting.

---

# PART 6: COMMON TROUBLESHOOTING SCENARIOS

## 18. Scenario 1: Disk Space Is Full

Possible causes:

- Large log files.
- Application-generated files.
- Temporary files.
- Unnecessary backups.

Investigate:

```bash
df -h
du -sh /var/log
```

Identify large directories before taking corrective action.

## 19. Scenario 2: High CPU Usage

Possible causes:

- Heavy workloads.
- Faulty scripts.
- Too many processes.
- Application bugs.

Investigate:

```bash
top
ps aux --sort=-%cpu | head
```

## 20. Scenario 3: High Memory Usage

Investigate:

```bash
free -h
ps aux --sort=-%mem | head
```

Look for processes consuming large amounts of memory.

## 21. Scenario 4: Nginx Is Not Working

Investigate:

```bash
sudo systemctl status nginx
sudo nginx -t
sudo journalctl -u nginx -n 50
```

Do not restart the service before understanding the cause.

---

# PART 7: INTERVIEW PREPARATION

## 22. Interview Questions and Answers

### Q1. What are Linux logs?

Linux logs are records of system, application and service events used for monitoring, auditing and troubleshooting.

### Q2. Where are Linux logs stored?

Traditional log files are commonly stored under `/var/log`.

### Q3. What is journalctl?

journalctl is a command used to query and display logs collected by systemd's journal.

### Q4. What is the difference between syslog and journald?

Syslog refers to a logging system and message format/ecosystem. Journald is systemd's logging component. They can coexist, and journald can forward messages to a syslog service.

### Q5. What is CPU?

CPU is the Central Processing Unit. It executes instructions and performs calculations.

### Q6. What is RAM?

RAM is temporary working memory used by the operating system and running applications.

### Q7. What is swap?

Swap is disk-backed memory used when Linux experiences memory pressure.

### Q8. What is load average?

Load average represents the average number of runnable and certain uninterruptible tasks over 1, 5 and 15 minutes.

### Q9. How do you check disk space?

```bash
df -h
```

### Q10. How do you check memory?

```bash
free -h
```

### Q11. How do you check CPU-consuming processes?

```bash
ps aux --sort=-%cpu | head
```

### Q12. What is log rotation?

Log rotation controls log growth by rotating, compressing and removing older logs according to configured policies.

### Q13. Why are logs important in SSL troubleshooting?

Logs help identify service failures, configuration problems, permission errors and other issues affecting HTTPS availability.

---

# PART 8: PRACTICAL ASSIGNMENT

## 23. Execute These Commands

```bash
ls -lh /var/log

sudo tail -n 20 /var/log/syslog

uptime

free -h

swapon --show

df -h

du -sh /var/log

ps aux | head -15

ps aux --sort=-%cpu | head

ps aux --sort=-%mem | head
```

If a particular file or command is unavailable, record the error instead of creating a replacement file.

## 24. Assignment Questions

1. What is a Linux log?
2. Why are logs important?
3. Where are traditional Linux logs stored?
4. What is journald?
5. What is the purpose of journalctl?
6. What is the difference between RAM and swap?
7. What is CPU load average?
8. What is the difference between df and du?
9. What is log rotation?
10. How would you investigate an Nginx service failure?

---

# 25. Lesson Summary

In this lesson, I learned:

- Linux log fundamentals.
- Linux log directory structure.
- Log-reading and searching commands.
- systemd and journald.
- journalctl.
- CPU monitoring.
- RAM and swap.
- Disk monitoring.
- Process monitoring.
- Log rotation.
- Linux troubleshooting.
- SSL-related service troubleshooting.

## Next Lesson

Lesson 07: Linux Networking Fundamentals.

Topics:

- IP addresses.
- IPv4 and IPv6.
- Subnet masks.
- Default gateways.
- DNS.
- TCP and UDP.
- Ports.
- Routing.
- Network troubleshooting.
- DNS and SSL connectivity investigation.
