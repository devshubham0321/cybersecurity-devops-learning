
# Lesson 04: Linux Users, Groups and File Permissions

## 1. Learning Objectives

- Understand Linux users and groups.
- Understand UID and GID.
- Understand Linux file permissions.
- Learn numeric and symbolic permissions.
- Understand chmod, chown and sudo.
- Practise group administration.
- Understand private key file security.

## 2. Linux Users

A Linux user represents an identity used to access system resources.

Types of users:

- Root user: Full administrative privileges.
- Normal user: Regular system access.
- Service user: Used to run applications and services.

Important commands:

```bash
whoami
id
groups
```

## 3. UID and GID

UID = User ID.

GID = Group ID.

Linux internally uses numerical identifiers to identify users and groups.

Example:

```text
uid=1000(shubham) gid=1000(shubham)
```

## 4. Linux Groups

Groups allow multiple users to share permissions.

Important commands:

```bash
groups
cat /etc/group
getent group labops
```

Create a group:

```bash
sudo groupadd labops
```

Add a user to a supplementary group:

```bash
sudo usermod -aG labops shubham
```

Activate the new group in the current shell:

```bash
newgrp labops
```

## 5. Linux File Permissions

Three permission types:

| Symbol | Permission | Value |
|---|---|---:|
| r | Read | 4 |
| w | Write | 2 |
| x | Execute | 1 |

Three permission categories:

- Owner
- Group
- Others

Example:

```text
-rw-r--r--
```

Interpretation:

- Owner: Read and write.
- Group: Read only.
- Others: Read only.

## 6. Numeric Permissions

| Permission | Value |
|---|---:|
| rwx | 7 |
| rw- | 6 |
| r-x | 5 |
| r-- | 4 |
| --- | 0 |

Examples:

```bash
chmod 644 filename.txt
chmod 600 server.key
chmod 755 script.sh
chmod 770 shared-folder
```

## 7. Symbolic Permissions

| Symbol | Meaning |
|---|---|
| u | Owner |
| g | Group |
| o | Others |
| a | All |
| + | Add permission |
| - | Remove permission |
| = | Set permission |

Examples:

```bash
chmod u+x script.sh
chmod g-w filename.txt
chmod o-r filename.txt
```

## 8. File vs Directory Permissions

Regular files:

- Read: Read contents.
- Write: Modify contents.
- Execute: Execute the file.

Directories:

- Read: List entries.
- Write: Create, delete or rename entries.
- Execute: Traverse the directory.

Directory access also depends on permissions of parent directories.

## 9. Ownership Management

chown = Change Owner.

Syntax:

```bash
sudo chown username filename
sudo chown username:group filename
```

Example:

```bash
sudo chown shubham:shubham introduction.txt
```

## 10. Sudo

sudo allows authorised users to execute commands
with elevated privileges.

Examples:

```bash
sudo apt update
sudo whoami
sudo -l
```

Root is the Linux superuser.

Avoid unnecessary administrative privileges.

## 11. Practical Lab Results

Created permissions-lab directory.

Created:

- public.txt
- private.txt
- script.sh

Applied permissions:

```bash
chmod 644 public.txt
chmod 600 private.txt
chmod 755 script.sh
```

Created group:

```bash
sudo groupadd labops
```

Added current user:

```bash
sudo usermod -aG labops "$USER"
```

Created shared-folder and assigned group ownership.

## 12. Real-World SSL/TLS Application

Private keys must be protected from unauthorised access.

Example:

```bash
chmod 600 server.key
```

Certificate files may have broader read permissions
depending on their purpose and deployment configuration.

Nginx and Apache must have appropriate access
to the certificate and private key files.

Never make private keys world-readable.

## 13. Troubleshooting

### Permission denied

Possible causes:

- Incorrect file permissions.
- Incorrect file ownership.
- Missing directory traversal permission.
- Insufficient administrative privileges.

Useful diagnostic commands:

```bash
ls -l
id
namei -l /path/to/file
```

### Group membership not updated

Check:

```bash
id
```

Use a new login session or:

```bash
newgrp labops
```

## 14. Key Takeaways

- Users identify who is accessing resources.
- Groups simplify permission administration.
- chmod changes permissions.
- chown changes ownership.
- sudo provides controlled elevated privileges.
- Private key permissions are critical for SSL security.
