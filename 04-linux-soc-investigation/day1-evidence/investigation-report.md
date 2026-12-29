# Project 4: Linux SOC Investigation & Incident Analysis

## Day 1 – User Account and Authentication Investigation

### 1. Investigation Objective

The objective of this investigation was to examine Linux user accounts, privileged group memberships, historical login records, active SSH connections, and authentication logs.

The investigation aimed to identify unexpected user accounts, review administrative privileges, and determine whether the observed SSH activity was consistent with authorised access.
### 2. Investigation Methodology

The following Linux commands were used during the investigation.

| Command | Investigation Purpose |
|---|---|
| `getent passwd | cut -d: -f1,3,6,7` | Enumerate Linux user accounts |
| `getent passwd | awk -F: '$3 == 0 {print $1, "UID="$3, "Shell="$7}'` | Identify accounts with UID 0 |
| `id amitksharma` | Examine user identity and group memberships |
| `getent group sudo` | Identify members of the sudo group |
| `last -n 15` | Review recent historical login records |
| `who -u` | Examine currently recorded login sessions |
| `ss -tnp` | Identify active TCP connections and associated processes |
| `journalctl -u ssh` | Examine SSH service logs |
| `grep -E` | Filter SSH authentication logs for successful logins, failed passwords, and invalid users |

### 3. Investigation Findings

#### 3.1 User Account Enumeration

- Enumerated Linux user accounts using getent.
- Identified the root account with UID 0.
- No additional UID 0 accounts were identified.
- Identified several system service accounts using `/usr/sbin/nologin` or `/bin/false`.
- Identified additional user accounts (`amit`, `alex`, `rick`, `rahul`, `priya`, and `john`) with interactive-capable login shells. Their purpose and authorisation should be verified.

#### 3.2 Privileged Group Investigation

- Examined the group memberships of `amitksharma`.
- Identified membership in the `sudo`, `adm`, and `lxd` groups.
- These memberships should be verified against the user's authorised responsibilities and access requirements.
- Verified that `amitksharma` was the only supplementary member listed in the sudo group.
- The custom group `group1` was also identified and requires purpose verification.

#### 3.3 Historical Login Investigation

- Reviewed the 15 most recent login records using `last`.
- Identified SSH access from `192.168.31.94`.
- The source IP was confirmed by the user as their Windows computer.
- Observed previous local terminal and graphical login sessions.

#### 3.4 Active Connection Investigation

- Identified an established SSH connection using `ss`.
- Ubuntu SSH server IP: `192.168.31.161`.
- Remote client IP: `192.168.31.94`.
- Remote source port: 60499.
- SSH server port: 22.
- Associated SSH session processes were identified.

#### 3.5 Authentication Log Investigation

- Reviewed SSH authentication logs using `journalctl`.
- Identified successful password authentication for `amitksharma`.
- The recorded source IP was `192.168.31.94`.
- The authentication timestamp was December 29, 00:50:47.
- The recorded source IP and port matched the active SSH connection.

### 4. Final Assessment

The SSH authentication activity examined during this investigation was consistent with authorised lab activity.

The following evidence supported this assessment:

- The SSH login used the account `amitksharma`.
- The source IP `192.168.31.94` was confirmed as the user's Windows computer.
- The SSH authentication log recorded successful authentication.
- The active SSH connection matched the source IP and source port recorded in the authentication log.
- The associated SSH session processes were identified.

No evidence of unauthorised access was identified in the specific SSH activity examined.

However, the additional user accounts, custom group `group1`, and privileged group memberships should be reviewed against the authorised access policy.

### 5. Security Recommendations

1. Regularly review Linux user accounts.
2. Monitor membership changes in privileged groups such as `sudo`.
3. Investigate unexpected UID 0 accounts.
4. Monitor failed and successful SSH authentication attempts.
5. Correlate authentication logs with active network connections.
6. Review long-running sessions and unfamiliar source IP addresses.
7. Maintain an audit trail of account and privilege changes.

### 6. Conclusion

This investigation provided practical experience in Linux user account enumeration, privilege review, login history analysis, SSH connection monitoring, and authentication log correlation.

These activities are fundamental skills for an entry-level SOC Analyst investigating suspicious Linux access.
