# Session 4: Users, Groups, Permissions & Text Editors

This session covers how Linux manages users and groups, how file permissions and ownership control access.
---

## Part 1: Users, Groups & Permissions

### 1. Users

Users are individual accounts in Linux. Each user has a unique UID (User ID) and a home directory.

There are three types of users:

| User Type | UID Range | Description |
|---|---|---|
| Root | 0 | Superuser with full system privileges |
| System Users | 1-999 | Accounts used by system services and processes |
| Regular Users | 1000+ | Normal accounts used by people |

- User account information is stored in `/etc/passwd`.

### 2. Groups

Groups are collections of users who share access to files and directories.

- Each user has one **primary group**.
- A user can belong to multiple **supplementary groups**.
- Group information is stored in `/etc/group`.

### 3. Permissions

Every Linux file and directory has three basic permissions:

| Permission | Symbol | Description |
|---|---|---|
| Read | `r` | Allows reading file contents |
| Write | `w` | Allows modifying file contents |
| Execute | `x` | Allows executing a file or accessing a directory |

Permissions are assigned to three categories:

- **User (u):** The file owner.
- **Group (g):** Members of the file's group.
- **Others (o):** Everyone else.

#### Changing Permissions with `chmod`

There are two ways to use `chmod`:

**1. Symbolic Mode**

Changes permissions using letters and operators.

```bash
chmod g+w file
```

Adds write permission to the group.

**2. Numeric Mode**

Uses numbers to represent permissions:

| Number | Permission |
|---|---|
| `4` | Read (r) |
| `2` | Write (w) |
| `1` | Execute (x) |
| `0` | No permission |

Example:

```bash
chmod 644 file
```

This gives:

- Owner: Read and write (`rw-`)
- Group: Read only (`r--`)
- Others: Read only (`r--`)

### 4. Ownership

Linux allows you to change the owner and group associated with a file or directory.

**`chown` - Change Owner**

Changes the file owner or both the owner and group.

```bash
chown username file
chown username:groupname file
```

**`chgrp` - Change Group**

Changes the group ownership of a file.

```bash
chgrp groupname file
```

---

## Part 2: Commands Covered

| Command | Description |
|---|---|
| `whoami` | Displays the current username |
| `id` | Displays user ID and group information |
| `useradd` | Creates a new user |
| `userdel` | Deletes a user account |
| `usermod` | Modifies an existing user account |
| `passwd` | Changes a user's password |
| `su` | Switches to another user |
| `groupadd` | Creates a new group |
| `groupdel` | Deletes a group |
| `groups` | Displays the groups a user belongs to |
| `gpasswd` | Manages group passwords and membership |
| `chmod` | Changes file and directory permissions |
| `chown` | Changes file ownership |
| `chgrp` | Changes file group ownership |
