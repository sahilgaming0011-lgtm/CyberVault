- `chmod 644 file` - Owner can read/write; group and others can read.
- `chmod 755 file` - Owner can read/write/execute; group and others can read/execute.
- `chmod 444 file` - Owner, group, and others can only read.# Linux Users, Groups, and Permissions

## 1. Users

Linux supports multiple users on one system.

Useful commands:

- `whoami` - Shows the current username.
- `id` - Shows user ID, group ID, and group memberships.
- `groups` - Lists the groups a user belongs to.
- `su - username` - Switches to another user.

## 2. Groups

Groups allow multiple users to share access to files and directories.

Useful commands:

- `groups username` - Shows a user's groups.
- `getent group` - Lists system groups.

## 3. File Ownership

Every file has an owner and a group.

- `chown username file` - Changes file owner.
- `chgrp groupname file` - Changes file group.
- `ls -l` - Displays ownership and permissions.

## 4. File Permissions

Linux permissions:

- `r` = Read
- `w` = Write
- `x` = Execute

Examples:

- `chmod 644 file` - Owner can read/write; others can read.
- `chmod 755 file` - Owner has full permissions; others can read/execute.
- `chmod 444 file` - Everyone can only read.

## 5. Shared Directories

A shared directory can allow multiple users to collaborate.

Example:

`/home/sahil/developers_shared`

Directory permissions:

`drwxrws---`

- Owner: sahil
- Group: developers
- Owner and group have full access.
- Others have no access.
- Setgid ensures new files inherit the directory's group.

## 6. Access Control Lists (ACL)

ACLs allow additional permissions for specific users or groups.

Commands:

- `getfacl directory` - Displays ACL permissions.
- `setfacl -m g:developers:--x directory` - Gives the developers group execute/traverse permission.

## 7. Important Lessons

- Users can belong to multiple groups.
- A user needs permission to traverse parent directories.
- Group membership alone does not guarantee access.
- Setgid on a directory helps maintain group ownership for shared files.
