# Project 3: Linux Processes and System Monitoring

## Project Overview

This project focuses on Linux process management, system monitoring, service management, log analysis, and basic network monitoring.

The objective is to understand how Linux systems operate, investigate running processes, monitor system resources, troubleshoot network connectivity, and analyse service and authentication logs.

## Learning Objectives

- Understand Linux processes, PIDs, PPIDs, and process states.
- Monitor CPU and memory usage.
- Understand process priorities and nice values.
- Manage Linux services using systemctl.
- Investigate system logs using journalctl.
- Understand IP addresses, DNS, gateways, and network interfaces.
- Identify listening network ports and associated processes.
- Investigate SSH authentication events.
- Understand basic SSH security configuration.

## 1. Process Management

### Commands Practised

```bash
ps aux
ps -p PID -o pid,ppid,user,stat,cmd
top
htop
kill PID
```

### Key Concepts

- PID: Process ID.
- PPID: Parent Process ID.
- USER: Account running the process.
- STAT: Current process state.
- R: Running or runnable.
- S: Interruptible sleep.
- SIGTERM: Requests graceful process termination.
- SIGKILL: Forces process termination.
- Nice values: Influence CPU scheduling priority.

## 2. System Resource Monitoring

### Commands Practised

```bash
top
htop
```

### Key Concepts

- CPU utilisation and load average.
- Memory usage and available memory.
- Buffers and cache.
- VIRT: Virtual memory.
- RES: Resident physical memory.
- SHR: Shared memory.
- PRI: Scheduling priority.
- NI: Nice value.

## 3. Linux Service Management

### Commands Practised

```bash
systemctl status snapd
systemctl status ssh
sudo systemctl start SERVICE
sudo systemctl stop SERVICE
sudo systemctl restart SERVICE
sudo systemctl enable SERVICE
sudo systemctl disable SERVICE
```

### Key Concepts

- systemd manages system services.
- Active (running) indicates a running service.
- Enable configures a service to start automatically at boot.
- Start launches a service immediately.

## 4. System Log Analysis

### Commands Practised

```bash
sudo journalctl -u snapd
sudo journalctl -u snapd -n 30 --no-pager
sudo journalctl -u ssh -n 30 --no-pager
```

### Key Concepts

- journalctl is used to inspect systemd journal logs.
- Service logs help troubleshoot errors and investigate system activity.
- Log timestamps help establish event timelines.

## 5. Network Configuration and Troubleshooting

### Commands Practised

```bash
ip addr
ip route
resolvectl status
resolvectl query google.com
ping -c 4 192.168.31.1
ping -c 4 1.1.1.1
ping -c 4 google.com
```

### Key Concepts

- Network interfaces and IP addresses.
- IPv4 and IPv6.
- Loopback address.
- Subnet masks and CIDR notation.
- Default gateway.
- DNS resolution.
- Network connectivity testing.

## 6. Network Socket Monitoring

### Commands Practised

```bash
ss -tuln
sudo ss -tulnp
```

### Key Concepts

- TCP and UDP protocols.
- Listening ports.
- Local and remote addresses.
- Identifying processes associated with network ports.
- Understanding common ports such as SSH (22), DNS (53), and printing (631).

## 7. SSH Security and Authentication Log Analysis

### Commands Practised

```bash
sudo journalctl -u ssh -n 30 --no-pager
sudo journalctl -u ssh --grep="Failed password" --no-pager
sudo sshd -T | grep permitrootlogin
ps -C sshd -o pid,ppid,user,stat,cmd
```

Here:
- -C searches by process name.
- sshd is the SSH server process name.
- -o specifies the output columns.
### Key Concepts

- SSH provides secure remote access.
- Successful and failed authentication events.
- Source IP addresses and login accounts.
- Investigating repeated failed login attempts.
- Identifying invalid usernames.
- Understanding SSH server configuration.
- `permitrootlogin prohibit-password` prevents root password authentication over SSH while potentially allowing public-key authentication.

## 8. SOC Analyst Relevance

These practical exercises introduce important skills used in Security Operations Centre (SOC) environments:

- Investigating suspicious processes.
- Identifying unusual CPU and memory consumption.
- Monitoring services and system activity.
- Analysing system and authentication logs.
- Identifying listening ports and associated processes.
- Investigating failed SSH login attempts.
- Correlating usernames, source IP addresses, timestamps, and authentication results.
- Understanding basic network troubleshooting.

- Investigating SSH authentication events to distinguish successful logins, failed attempts, and potentially suspicious activity.


## Tools Used

- Ubuntu Linux
- Oracle VirtualBox
- Linux command-line utilities
- systemd and journalctl
- Git and GitHub

## Project Status

**Completed — Hands-on Linux Process, System and Network Monitoring Lab**

This project is part of my learning journey towards an IT and Cybersecurity SOC Analyst role.
