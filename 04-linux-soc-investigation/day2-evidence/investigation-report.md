# Project 4: Linux SOC Investigation & Incident Analysis

## Day 2 – Process, Service and Network Investigation

### 1. Investigation Objective

The objective of this investigation was to examine running processes, system services, resource consumption, network connections and SSH activity on an Ubuntu system.

The investigation focused on identifying unusual processes, verifying executable paths, understanding process relationships and reviewing network exposure.

### 2. Process Investigation

Commands used:

```bash
ps aux --sort=-%mem | head -10
ps -p 3159 -o pid,ppid,user,%cpu,%mem,stat,lstart,cmd
pstree -p 2776
```

Findings:
- PID 3159 was identified as a relatively high-memory process.
- The process was /usr/bin/gnome-shell --mode=ubuntu.
- Its parent process was PID 2776, associated with the user's systemd session.
- The process was consistent with the Ubuntu desktop environment.
- Other running processes were reviewed to understand resource consumption.

The process was not classified as suspicious based solely on memory usage.

### 3. Service Investigation

```bash
systemctl list-units --type=service --state=running
```
Findings:
- Running system services were reviewed.
- Services included NetworkManager, rsyslog, cron, fwupd, systemd-resolved and SSH.
- SSH was found active and running.

SSH service status was examined using:
```bash
systemctl status ssh.service --no-pager
```

Findings:
- SSH service was active and running.
- The service was triggered by ssh.socket.
- The service showed disabled for normal boot enablement.
- Socket activation explained why SSH could still be active.

### 4. SSH Network Investigation

```bash
sudo ss -tulnp | grep ssh
sudo ss -tnp state established | grep ':22'
```
Findings:
- SSH was listening on TCP port 22.
- It was listening on IPv4 and IPv6 interfaces.
- An established SSH connection was observed.
- Ubuntu VM address: 192.168.31.161
- Remote Windows host address: 192.168.31.94
- Remote source port: 55708
An established TCP connection confirms that a connection exists, but authentication must be verified separately through session and authentication records.

### 5. SSH Authentication Log Analysis

```bash
sudo grep -ai sshd /var/log/auth.log | tail -20
```

Findings:
- Successful SSH authentication records were observed for user `amitksharma`.
- The observed source address was 192.168.31.94.
- The records included accepted password authentication and PAM session-opening events.
- Session closure and process termination events were also observed.
- No failed authentication attempts appeared in the displayed last 20 matching records.
The source address matched the Windows host used for the authorised lab connection.

The limited log output does not establish that no failed attempts occurred at other times.

### 6. SSH Process Investigation

```bash
ps -p 4667,4669,4728 -o pid,ppid,user,stat,lstart,cmd

sudo readlink -f /proc/4667/exe

dpkg -S /usr/sbin/sshd
```

Findings:
- SSH listener process: PID 4667
- SSH session process: PID 4669
- SSH user-session process: PID 4728
- The observed parent-child relationships were consistent with the SSH session process hierarchy.
- The executable path was /usr/sbin/sshd.
- The executable was owned by the openssh-server package.
Package ownership confirms the expected package association but does not independently prove that the executable has not been modified.

### 7. Network Socket Investigation

```bash
sudo ss -tunap
```

Findings:
- Avahi was listening on UDP port 5353 for local network discovery.
- systemd-resolved was listening on local DNS addresses on port 53.
- NetworkManager was using UDP port 68 for DHCP client communication with the DHCP server at 192.168.31.1 on UDP port 67.
- chronyd was using UDP port 323.
- CUPS was listening on TCP port 631 on loopback interfaces.
- SSH was listening on TCP port 22.
- An established SSH connection from 192.168.31.94 was observed.
No clearly suspicious network process was identified in this snapshot.

### 8. Memory and System Load Investigation

```bash
free -h
uptime
```

Memory findings:
- Total memory: 3.3 GiB
- Used memory: 1.1 GiB
- Free memory: 381 MiB
- Available memory: 2.2 GiB
- Swap: 0 B
System activity findings:
- Uptime: 4 hours 51 minutes
- Registered login sessions: 2
- 1-minute load average: 0.09
- 5-minute load average: 0.06
- 15-minute load average: 0.01
The available memory and low load averages indicated light system workload at the time of investigation.
The resource measurements represent a snapshot of system activity and do not establish long-term resource usage patterns.
### 9. Preliminary Security Assessment

The examined process, service and network activity was broadly consistent with the expected Ubuntu lab environment.

The SSH connection and authentication records matched the Windows host used for authorised lab access.

No confirmed malicious process or network activity was established from the evidence collected.

This assessment is limited to the commands, logs and system state examined during this investigation. It does not establish that the entire system is free from compromise.

### 10. SOC Analyst Skills Practised

- Linux process investigation
- PID and PPID analysis
- Process hierarchy verification
- Linux service enumeration
- SSH service and socket investigation
- Authentication log analysis
- Network socket inspection
- Executable path and package ownership verification
- Memory and CPU load monitoring
- Evidence-based security assessment


