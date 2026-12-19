# Project 2: Linux User, Group & Permission Management
**Status:** Completed

**Project Type:** Hands-on Linux Security Lab
## 1. Project Overview

### Objective
The objective of this project is to understand and implement Linux user management, group management, file permissions, directory permissions, and access control.

### Security Scenario
A company has three departments:

- IT
- HR
- Finance

Each department has its own users, groups, and restricted directory.

The goal is to ensure that employees can access files belonging to their own department but cannot access files belonging to other departments.

### Security Concepts Demonstrated
- Linux user and group management
- File and directory permissions
- Ownership management
- SGID (Set Group ID)
- Group-based access control
- Principle of Least Privilege

## 2. Linux Users and Groups

### Groups Created

| Group Name | Purpose |
|---|---|
| IT | IT department access |
| HR | HR department access |
| Finance | Finance department access |

### Users Created

| Username | Department |
|---|---|
| rahul | IT |
| priya | HR |
| john | Finance |

### Commands Used

Create groups:

```bash
sudo groupadd IT
sudo groupadd HR
sudo groupadd Finance
```

Create users:
```bash
sudo useradd -m rahul
sudo useradd -m priya
sudo useradd -m john
```

Assign users to supplementary groups:
```bash
sudo usermod -aG IT rahul
sudo usermod -aG HR priya
sudo usermod -aG Finance john
```

Verify group membership:
```bash
groups rahul
groups priya
groups john
```

## 3. Department Directories and Permissions

### Create Department Directories

```bash
sudo mkdir -p /company/IT
sudo mkdir -p /company/HR
sudo mkdir -p /company/Finance
```

Assign Group Ownership:
```bash
sudo chown :IT /company/IT
sudo chown :HR /company/HR
sudo chown :Finance /company/Finance
```

Configure Directory Permissions and SGID
```bash
sudo chmod 2770 /company/IT
sudo chmod 2770 /company/HR
sudo chmod 2770 /company/Finance
```

### Permission Breakdown

- 2: Enables the SGID (Set Group ID) bit.
- 7: Owner gets read, write, and execute permissions.
- 7: Group gets read, write, and execute permissions.
- 0: Others get no permissions.

SGID on a directory ensures that newly created files and subdirectories inherit the parent directory's group ownership.

The root user remains the directory owner, while each directory belongs to its respective department group.

## 4. File Permissions

### Create Department Files

```bash
sudo -u rahul touch /company/IT/rahul_test.txt
sudo -u priya touch /company/HR/priya_test.txt
sudo -u john touch /company/Finance/john_test.txt
```

### Set File Permissions

```bash
sudo chmod 660 /company/IT/rahul_test.txt
sudo chmod 660 /company/IT/report.txt
sudo chmod 660 /company/HR/priya_test.txt
sudo chmod 660 /company/Finance/john_test.txt
```

### Permission Breakdown: 660

- Owner: Read and write (`rw-`).
- Group: Read and write (`rw-`).
- Others: No permissions (`---`).

This ensures that only the file owner and members of the assigned department group can read or modify the files, subject to directory access permissions.

### Verify Ownership and Permissions

```bash
sudo ls -lR /company
```

## 5. Access Control Testing

### Test 1: Authorized Access

Employees successfully accessed files belonging to their own departments.

```bash
sudo -u rahul cat /company/IT/rahul_test.txt
sudo -u priya cat /company/HR/priya_test.txt
sudo -u john cat /company/Finance/john_test.txt
```

**Result:** Access allowed.

### Test 2: Unauthorized Access

Employees were denied access to files belonging to other departments.

```bash
sudo -u rahul cat /company/HR/priya_test.txt
sudo -u priya cat /company/IT/rahul_test.txt
sudo -u john cat /company/HR/priya_test.txt
```

**Result:** Permission denied.

### Security Outcome

The access-control tests demonstrated that:

- Employees could access their own department's files.
- Employees could not access other departments' restricted directories.
- SGID maintained department group inheritance.
- File and directory permissions enforced access restrictions.
- The configuration followed the Principle of Least Privilege.

## 6. Key Learnings

Through this practical project, I learned:

1. How to create and manage Linux users and groups.
2. How to assign supplementary group membership using `usermod -aG`.
3. How to manage file and directory ownership using `chown`.
4. How to configure Linux permissions using `chmod`.
5. How SGID enables group inheritance on directories.
6. How Linux enforces access restrictions using directory and file permissions.
7. How to test authorized and unauthorized access using `sudo -u`.
8. How the Principle of Least Privilege helps protect sensitive resources.

## 7. Tools and Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash
- Version Control: Git and GitHub
