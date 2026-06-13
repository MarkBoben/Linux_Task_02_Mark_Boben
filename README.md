# Linux Task 02: Users, Groups & File Permissions

## Objective
The purpose of this task is to understand Linux user management, groups, ownership, and file permissions. These concepts form the foundation of Linux security and system administration.

---

## Index
- [Part A: Understanding Users](#part-a-understanding-users)
- [Part B: Create Users & Groups](#part-b-create-users--groups)
- [Part C: File Ownership](#part-c-file-ownership)
- [Part D: File Permissions](#part-d-file-permissions)
- [Part E: Permission Analysis](#part-e-permission-analysis)
- [Part F: Security Challenge](#part-f-security-challenge)
- [Part G: Linux Security Research](#part-g-linux-security-research)

---

## Part A: Understanding Users

### Commands Used
```bash
whoami
id
cat /etc/passwd
```

### Screenshot
![Understanding Users](Screenshots/Part-A_Understanding_users.png)

### Answers
| Question | Answer |
|---|---|
| Current username | mark |
| UID | 1000 |
| GID | 1000 |
| What does /etc/passwd contain? | Each line represents a user account on the system, with fields separated by colons: username, password placeholder (x), UID, GID, comment field, home directory, and login shell. |

---

## Part B: Create Users & Groups

### Commands Used
```bash
sudo groupadd interns
sudo groupadd cyberteam

sudo useradd -m student1
sudo useradd -m student2
sudo useradd -m student3

sudo passwd student1
sudo passwd student2
sudo passwd student3

sudo usermod -aG interns student1
sudo usermod -aG cyberteam student2
sudo usermod -aG interns,cyberteam student3

groups
id student1
id student2
id student3
```

### Screenshots
![Creating Users & Groups 1](Screenshots/Part-B_Creating_Users___Groups1.png)
![Creating Users & Groups 2](Screenshots/Part-B_Creating_Users___Groups2.png)

### Summary
Groups created: `interns`, `cyberteam`
Users created: `student1`, `student2`, `student3`
Group assignments: student1 → interns, student2 → cyberteam, student3 → interns & cyberteam

---

## Part C: File Ownership

### Commands Used
```bash
mkdir CyberSecurity_Project
cd CyberSecurity_Project
touch report.txt notes.txt credentials.txt

ls -l

sudo chown student2 report.txt

ls -l
```

### Screenshot
![File Ownership](Screenshots/Part-C_File_Owernership.png)

### Ownership Change Record
| File | Original Owner | New Owner | Command Used |
|---|---|---|---|
| report.txt | mark | student2 | `sudo chown student2 report.txt` |

---

## Part D: File Permissions

### Commands Used
```bash
touch security_policy.txt
ls -l security_policy.txt

chmod 444 security_policy.txt
ls -l security_policy.txt

chmod 664 security_policy.txt
ls -l security_policy.txt

chmod 777 security_policy.txt
ls -l security_policy.txt
```

### Screenshot
![File Permissions](Screenshots/Part-_D_File_Permissions.png)

### Summary
File `security_policy.txt` taken through three permission stages:
- Read Only → `chmod 444` → `-r--r--r--`
- Read & Write → `chmod 664` → `-rw-rw-r--`
- Full Access → `chmod 777` → `-rwxrwxrwx`

---

## Part E: Permission Analysis

### Screenshot
![Permission Analysis](Screenshots/Part-E_Permission__Analysis.png)

| Permission | Owner Rights | Group Rights | Other Rights | Real-World Use Case |
|---|---|---|---|---|
| 755 | Read, Write, Execute | Read, Execute | Read, Execute | Scripts/program files and web directories — everyone can use, only owner edits |
| 644 | Read, Write | Read | Read | Standard documents/configs — owner edits, others view |
| 777 | Read, Write, Execute | Read, Write, Execute | Read, Write, Execute | Full access for everyone — insecure, used only for testing |
| 600 | Read, Write | None | None | Private files like SSH keys — only owner can access |
| 700 | Read, Write, Execute | None | None | Private scripts/directories — only owner can access or execute |

---

## Part F: Security Challenge

### Screenshot
![Security Challenge](Screenshots/Part-_F_Security_Challenge.png)

| File | Recommended Permission | Reason |
|---|---|---|
| password_backup.txt | 600 | Sensitive credentials — only owner should read/write |
| public_notice.txt | 644 | Meant for everyone to read, only owner edits |
| system_log.txt | 640 | May contain sensitive info — owner and group only |
| personal_notes.txt | 600 | Private content — only owner should access |

### Reasoning
The principle of least privilege is applied: each file gets the minimum permissions needed for its purpose. Sensitive files (passwords, personal notes) are restricted to the owner only (600). Logs are shared with the admin group but hidden from regular users (640). Public information is readable by all but only editable by the owner (644).

---

## Part G: Linux Security Research

**Why are file permissions important?**
They control who can read, write, or execute a file, preventing unauthorized access and protecting data confidentiality and integrity.

**What happens if sensitive files are given 777 permissions?**
Any user could read, modify, or execute the file, exposing it to data theft, tampering, or misuse.

**What is the principle of Least Privilege?**
Giving users only the minimum access needed for their tasks, limiting damage if an account is compromised.

**Why do organizations restrict user access?**
To protect sensitive data, maintain stability, ensure accountability, and reduce the attack surface.

---

## Submission
- Folder: `Linux_Task_02_Mark`
- Uploaded to GitHub repository (same repo, separate folder per task)
