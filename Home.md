## Linux User Information Commands

| Command | Description | Example / Output |
|---|---|---|
| `whoami` | Shows the current logged-in username | `ec2-user` |
| `id` | Shows user ID (UID), group ID (GID), and groups | `uid=1000(ec2-user)` |
| `who` | Shows users currently logged in | `ec2-user pts/0` |
| `w` | Shows logged-in users and their activities | User, terminal, login time |
| `users` | Lists usernames currently logged in | `ec2-user` |
| `id username` | Shows details of a specific user | `id rahul` |
| `getent passwd` | Lists user account records | Username, UID, home directory, shell |
| `cat /etc/passwd` | Displays local user account information | `root:x:0:0:root:/root:/bin/bash` |
| `cat /etc/group` | Displays local group information | `wheel:x:10:ec2-user` |
| `groups` | Shows groups of the current user | `ec2-user wheel` |
| `groups username` | Shows groups for a specific user | `groups rahul` |
| `last` | Shows recent login history | User, login time, source |
| `lastlog` | Shows the last login for each user (if available) | Username and last login |
| `sudo passwd -S username` | Shows password status for a user | Password status and last change |
| `file ~ -name "10oct"` | Find the file in entire drive|  Find the file in entire drive |
| `uptime` | Find all restart time

## Understanding `/etc/passwd`

Example command:

`cat /etc/passwd`

Sample output:

\`\`\`text
root:x:0:0:root:/root:/bin/bash
ec2-user:x:1000:1000:EC2 User:/home/ec2-user:/bin/bash
\`\`\`

| Field | Meaning | Example |
|---|---|---|
| 1 | Username | `ec2-user` |
| 2 | Password placeholder | `x` |
| 3 | User ID (UID) | `1000` |
| 4 | Group ID (GID) | `1000` |
| 5 | User description | `EC2 User` |
| 6 | Home directory | `/home/ec2-user` |
| 7 | Default shell | `/bin/bash` |