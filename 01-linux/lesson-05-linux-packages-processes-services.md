
# Lesson 05: Linux Package Management, Processes and Services

## 1. Learning Objectives

After completing this lesson, I should understand:

1. Linux package management.
2. APT and DPKG.
3. Installing, updating and removing software.
4. Linux processes and Process IDs (PID).
5. Process monitoring and management.
6. Linux services and systemd.
7. Starting, stopping and restarting services.
8. Checking service status and troubleshooting failures.
9. Linux service management in SSL certificate deployments.

---

## 2. Linux Package Management

### 2.1 What is a package?

A package is a collection of files and metadata required to install software on Linux.

A package may contain:

- Application binaries
- Configuration files
- Libraries and dependencies
- Installation scripts
- Package information

Ubuntu primarily uses `.deb` packages.

### 2.2 What is APT?

APT stands for Advanced Package Tool.

It is used to manage software packages on Debian-based Linux distributions such as Ubuntu.

APT helps us:

- Install software.
- Update package information.
- Upgrade installed software.
- Remove unnecessary software.
- Resolve software dependencies.

### 2.3 Important APT Commands

| Command | Description |
|---|---|
| `sudo apt update` | Updates package repository information |
| `sudo apt upgrade` | Upgrades installed packages |
| `sudo apt install nginx` | Installs Nginx |
| `sudo apt remove nginx` | Removes Nginx |
| `sudo apt purge nginx` | Removes Nginx and package configuration |
| `sudo apt autoremove` | Removes unused dependencies |
| `apt search nginx` | Searches for packages |
| `apt show nginx` | Displays package information |
| `apt list --installed` | Lists installed packages |

### 2.4 Difference Between apt update and apt upgrade

**apt update**

Downloads the latest package information from configured repositories.

It does not normally upgrade installed applications.

**apt upgrade**

Uses the updated package information to upgrade installed packages.

Remember:

- Update = Refresh package information.
- Upgrade = Upgrade installed software.

---

## 3. Understanding DPKG

DPKG stands for Debian Package Manager.

It works at a lower level than APT.

APT can automatically resolve dependencies, whereas DPKG primarily installs and manages individual Debian packages.

Important commands:

```bash
dpkg -l
dpkg -l | grep nginx
dpkg -s nginx
dpkg -L nginx
```

Explanation:

- `dpkg -l`: Lists installed packages.
- `dpkg -s`: Displays package status.
- `dpkg -L`: Lists files installed by a package.

---

## 4. What is a Linux Process?

A process is an instance of a running program.

Examples:

- Running a Python script.
- Opening a terminal.
- Running an Nginx web server.
- Executing an SSH service.

Each process has a unique Process ID called PID.

### 4.1 Important Process Terms

**PID:** Unique process identifier.

**PPID:** Parent Process ID.

**Parent process:** A process that creates another process.

**Child process:** A process created by another process.

**Foreground process:** Runs in the terminal and generally interacts with the user.

**Background process:** Runs without occupying the terminal for interactive input.

**Daemon:** A background process that provides a service.

### 4.2 Process Management Commands

```bash
ps
ps aux
ps -ef
top
pgrep nginx
pidof nginx
```

Explanation:

- `ps`: Displays processes.
- `ps aux`: Displays detailed process information.
- `ps -ef`: Displays processes in full format.
- `top`: Displays live process activity.
- `pgrep nginx`: Finds matching Nginx process IDs.
- `pidof nginx`: Displays Nginx process IDs when available.

### 4.3 Understanding ps aux

The output includes:

| Column | Meaning |
|---|---|
| USER | Process owner |
| PID | Process ID |
| %CPU | CPU usage |
| %MEM | Memory usage |
| VSZ | Virtual memory |
| RSS | Resident memory |
| TTY | Terminal |
| STAT | Process state |
| START | Process start time |
| TIME | CPU time used |
| COMMAND | Executed command |

### 4.4 Process Termination

Linux uses signals to communicate with processes.

Examples:

```bash
kill PID
kill -TERM PID
kill -KILL PID
```

- SIGTERM (15): Requests graceful termination.
- SIGKILL (9): Forces immediate termination.

Important: Always prefer graceful termination. SIGKILL should be a last resort because the process cannot clean up before exiting.

Never terminate an unknown system process.

---

## 5. Memory and CPU Monitoring

Useful commands:

```bash
free -h
uptime
top
```

`free -h` displays memory information in human-readable units.

`uptime` displays:

- Current system time.
- How long the system has been running.
- Number of logged-in users.
- System load averages.

`top` displays running processes and resource usage.

---

## 6. What is a Linux Service?

A service is a program that runs in the background to provide functionality.

Examples:

| Service | Purpose |
|---|---|
| Nginx | Web server |
| Apache | Web server |
| SSH | Remote administration |
| Cron | Scheduled jobs |
| Docker | Container management |

Services are commonly managed through systemd on modern Linux distributions.

---

## 7. Understanding systemd

systemd is a system and service manager.

It manages services, system startup and other system resources.

The main command used to interact with systemd is:

`systemctl`

### 7.1 Important systemctl Commands

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
```

Explanation:

| Command | Purpose |
|---|---|
| status | Displays service status |
| start | Starts service |
| stop | Stops service |
| restart | Restarts service |
| reload | Reloads configuration when supported |
| enable | Enables automatic startup at boot |
| disable | Disables automatic startup |

### 7.2 Important Difference

**Restart:**

Stops and starts the service.

**Reload:**

Asks the service to reload its configuration without a full restart, when supported.

For web servers, reload can be useful after configuration changes.

Always validate the configuration before reloading.

---

## 8. Nginx Practical Lab

Nginx is a popular web server and reverse proxy.

### Step 1: Update package information

```bash
sudo apt update
```

### Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

### Step 3: Check version

```bash
nginx -v
```

Expected output:

```text
nginx version: nginx/1.xx.x
```

The version depends on the repository.

### Step 4: Check installation

```bash
dpkg -l | grep nginx
```

### Step 5: Check service status

```bash
sudo systemctl status nginx
```

Expected status when running:

```text
Active: active (running)
```

### Step 6: Check Nginx process

```bash
ps aux | grep nginx
```

### Step 7: Test local HTTP response

```bash
curl -I http://localhost
```

A successful response commonly contains:

```text
HTTP/1.1 200 OK
Server: nginx
```

### Step 8: Check service again

```bash
sudo systemctl restart nginx
sudo systemctl status nginx
```

Note: WSL installations may not have systemd enabled. If systemctl reports that the system was not booted with systemd, investigate WSL's systemd configuration before continuing.

---

## 9. Understanding Linux Logs

Logs help administrators investigate system and application issues.

Linux commonly stores log files under:

`/var/log/`

Examples:

- `/var/log/syslog`
- `/var/log/auth.log`
- `/var/log/nginx/`

The exact available files depend on the installed services and logging configuration.

### 9.1 Useful Log Commands

```bash
ls -l /var/log
sudo tail -f /var/log/syslog
sudo tail -n 50 /var/log/syslog
sudo journalctl
sudo journalctl -u nginx
sudo journalctl -u nginx -n 50
```

`journalctl` queries logs collected by systemd's journal.

---

## 10. Real-World SSL Certificate Troubleshooting

Imagine a customer reports that their HTTPS website is not working after an SSL certificate installation.

A support engineer can investigate:

1. Check whether the web server is installed.
2. Check whether the web-server service is running.
3. Check the server configuration.
4. Validate certificate and private-key file paths.
5. Check file ownership and permissions.
6. Review service logs.
7. Correct the issue.
8. Validate configuration.
9. Reload or restart the service.
10. Test the HTTPS endpoint.

For Nginx, configuration validation is:

```bash
sudo nginx -t
```

If successful, Nginx reports that the syntax is OK and the configuration test is successful.

After validation:

```bash
sudo systemctl reload nginx
```

Only perform these operations on systems where you have authorisation.

Never share actual customer private keys or passwords during troubleshooting.

---

## 11. Common Troubleshooting Scenarios

### Scenario 1: Package installation fails

Possible causes:

- Internet connectivity problem.
- DNS resolution failure.
- Repository unavailable.
- Package dependency issue.

Useful commands:

```bash
sudo apt update
apt policy nginx
```

### Scenario 2: Service is not running

Check:

```bash
sudo systemctl status nginx
```

Check logs:

```bash
sudo journalctl -u nginx -n 50
```

### Scenario 3: Nginx configuration error

Validate:

```bash
sudo nginx -t
```

Do not reload until configuration errors are resolved.

### Scenario 4: Port conflict

Check port usage:

```bash
sudo ss -lntp
```

This displays listening TCP ports and associated process information where available.

---

## 12. Interview Questions and Answers

### Q1. What is APT?

APT is Ubuntu's package-management tool used to install, update, upgrade and remove software.

### Q2. What is DPKG?

DPKG is the lower-level Debian package manager used to manage `.deb` packages.

### Q3. What is a process?

A process is an instance of a running program.

### Q4. What is PID?

PID is the unique Process ID assigned to a process.

### Q5. What is a daemon?

A daemon is a background process that provides services.

### Q6. What is systemd?

systemd is a system and service manager used by many modern Linux distributions.

### Q7. What is the difference between restart and reload?

Restart stops and starts a service. Reload asks a service to apply its configuration again without a full restart, if supported.

### Q8. How do you check Nginx status?

```bash
sudo systemctl status nginx
```

### Q9. How do you check Nginx configuration?

```bash
sudo nginx -t
```

### Q10. How do you check Nginx logs?

```bash
sudo journalctl -u nginx
```

---

## 13. Practical Assignment

Complete these commands in Ubuntu:

```bash
sudo apt update
sudo apt install nginx -y
nginx -v
dpkg -l | grep nginx
ps aux | head
free -h
systemctl is-system-running
sudo systemctl status nginx
curl -I http://localhost
sudo nginx -t
```

Record the actual output and any errors.

### Assignment Questions

1. What is the difference between APT and DPKG?
2. What is a PID?
3. What is a daemon?
4. What is systemd?
5. What is the difference between restart and reload?
6. Which command checks Nginx configuration?
7. Which command checks Nginx logs?
8. Why should we validate configuration before reloading Nginx?

---

## 14. Lesson Summary

In this lesson, I learned:

- Linux package management using APT and DPKG.
- Installing and checking software packages.
- Understanding processes and PIDs.
- Monitoring CPU and memory.
- Understanding background services.
- Managing services with systemctl.
- Working with Nginx.
- Investigating logs.
- Applying Linux service-management skills to SSL troubleshooting.

**Next Lesson:** Linux Logs, System Monitoring and Troubleshooting.
