# 5. Linux Privilege Escalation Concepts

## Overview

Linux privilege escalation occurs when a user or process gains permissions beyond those intended by the system administrator. During a security assessment, testers review permissions and configuration to identify conditions that could allow this to happen.

This note is conceptual. It does not provide exploitation steps.

## 1. SUID (Set User ID)

- SUID is a special permission bit that can cause an executable to run with the effective user ID of the file's owner.
- It is commonly used for carefully designed system utilities that need limited elevated privileges.
- A risky SUID program may expose more functionality than required or handle user-controlled input unsafely.
- Administrators should keep the list of SUID programs minimal and review ownership, permissions, and package integrity.

## 2. Sudo misconfiguration

- `sudo` allows approved users to run selected commands with another user's privileges, commonly root.
- Administrators define the permitted commands and options in the sudoers policy.
- Risky configurations include overly broad command permissions, unnecessary wildcards, unsafe environment handling, or granting full administrative access when a limited command would be sufficient.
- Apply least privilege, use command-specific rules, review sudoers changes, and log administrative activity.

## 3. Cron jobs and scheduled tasks

- Cron runs scheduled commands automatically.
- A scheduled job becomes a security concern when a less-privileged user can modify the script, executable, or configuration used by a more-privileged scheduled task.
- Risk can also arise from unsafe file paths, writable directories, or poorly controlled environment variables.
- Protect job files and parent directories, use absolute paths, restrict write access, and review scheduled tasks regularly.

## Defensive review checklist

| Area | What to review | Defensive action |
|---|---|---|
| SUID | Is the special permission necessary? Is the binary trusted? | Remove unnecessary SUID bits and keep packages patched |
| Sudo | Are permissions broader than the job requires? | Apply least privilege and audit sudoers policy |
| Cron | Can an untrusted user modify a privileged job or its dependencies? | Restrict write access and use trusted absolute paths |
| Ownership | Do sensitive files have unexpected owners or groups? | Correct ownership and permissions |
| Logging | Are administrative actions recorded? | Enable and review appropriate audit logs |

## Key takeaway

Privilege escalation risk often comes from the combination of excessive permissions and unsafe configuration. Regular permission reviews, least privilege, patching, and logging reduce that risk.
