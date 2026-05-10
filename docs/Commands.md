# Commands & Operational Reference

Reference notes from the build, deploy, and analysis phases of the honeypot project. These are the actual commands used during the experiment, sanitized for public sharing (UMD-assigned public IPs redacted).

---

## Container Lifecycle (LXC)

```bash
# Enter a container's shell
lxc exec <container_name> -- /bin/bash

# Add a user inside the container
adduser <username>

# Take a snapshot for clean restoration after compromise
lxc snapshot <container_name> <snapshot_name>

# Start a container
lxc start <container_name>

# Restore from snapshot
lxc restore <container_name> <snapshot_name>

# Read the container's auth log from the host
cat /root/containers/<container_name>/rootfs/var/log/auth.log
```

### Lifecycle script flow

1. **Start container:** `lxc start <container_name>`
2. **Compromise check loop**, watch `/root/containers/<container>/rootfs/var/log/auth.log`. If a line is appended, a compromise has occurred.
3. **Extract data:** `screen -dmS tail1 ./copy_auth.sh <container_name>`
4. **Organize for analysis:** capture login/logout timestamps and graph them.
5. **Destroy and restore:**
 - `lxc exec <container_name> -- pkill '^ssh$'`
 - `lxc restore <container_name> <snapshot_name>`

### Backup snippet

```bash
dd if=/dev/urandom of=/root/backup-2024-10-01.tar.gz bs=1M count=10
```

### Background log-tail with `screen`

```bash
screen -dmS test_check /root/check_compromise.sh test test_test
```

---

## SSH MITM Module

The course-defined MITM module logs all SSH authentication attempts and post-login commands per container. Example startup:

```bash
node /root/honeypots/MITM/mitm/index.js mitm_user.js
```

Sample log output (sanitized):

```
2024-10-29 21:16:48 [Info] MITM Version: 1.4
2024-10-29 21:16:48 [Info] Auto Access Enabled: false
2024-10-29 21:16:48 [Info] SSH man-in-the-middle server for 172.20.0.4 listening on 0.0.0.0:1025
2024-10-29 21:17:48 [Debug] [Connection] Attacker connected: <attacker_ip> | Client: SSH-2.0-OpenSSH_8.2p1
2024-10-29 21:17:50 [Debug] [Auth] Attacker <attacker_ip> trying to authenticate with "none"
2024-10-29 21:17:50 [Debug] [Auth] Authentication error: No authentication method provided
2024-10-29 21:17:53 [Debug] [Auth] Attacker <attacker_ip> trying to authenticate with "password"
2024-10-29 21:17:53 [Debug] [Auth] Authentication error: Invalid credentials
2024-10-29 21:17:53 [Debug] [Auth] Attacker has so far made 1 attempt. Remaining: 5 attempts
...
2024-10-29 21:18:08 [Debug] [Connection] Attacker closed the connection
```

> **Note:** "MITM" here refers to the course-defined SSH logging/interception module, a controlled instrument used to record session data inside the honeypot environment, **not** cryptographic man-in-the-middle interception against external traffic.

### Sample log screenshots

User container MITM session:

![MITM log, user container](../images/mitm_log_user.png)

Guest container MITM session:

![MITM log, guest container](../images/mitm_log_guest.png)

---

## Container / Network Map (Redacted)

Internal-to-external NAT mapping during the experiment:

| Container | Internal IP / Port | External (UMD-assigned) |
|-----------|---------------------|-------------------------|
| Admin | `172.20.0.2:1026` | `XXX.XXX.XXX.XXX` |
| Guest | `172.20.0.3:1024` | `XXX.XXX.XXX.XXX` |
| User | `172.20.0.4:1025` | `XXX.XXX.XXX.XXX` |

> Public IPs redacted in this version. The honeypots are no longer deployed.

---

## Data Analysis Commands

### Filter records by container ID

```bash
# Admin
cat geoip_analysis.txt | awk '/Container ID: admin/{print; in_admin=1} /--/{if(in_admin)print; in_admin=0} in_admin && !/Container ID: admin/ && !/--/'

# User
cat geoip_analysis.txt | awk '/Container ID: user/{print; in_user=1} /--/{if(in_user)print; in_user=0} in_user && !/Container ID: user/ && !/--/'

# Guest
cat geoip_analysis.txt | awk '/Container ID: guest/{print; in_guest=1} /--/{if(in_guest)print; in_guest=0} in_guest && !/Container ID: guest/ && !/--/'
```

### Country-of-origin counts (user container example)

```bash
cat geoip_analysis.txt \
 | awk '/Container ID: user/{print; in_user=1} /--/{if(in_user)print; in_user=0} in_user && !/Container ID: user/ && !/--/' \
 | grep -E "Edition:" \
 | cut -d "," -f2 \
 | sort | uniq -c
```

### Command-frequency counts (user container example)

```bash
cat geoip_analysis.txt \
 | awk '/Container ID: user/{print; in_user=1} /--/{if(in_user)print; in_user=0} in_user && !/Container ID: user/ && !/--/' \
 | grep -E "command" \
 | cut -d "," -f2 \
 | sort | uniq -c
```

### Session-time extraction from `auth.log`

```bash
# Time a password was accepted
cat auth.log | grep "Accepted" | grep -o "[0-9]\{2\}:[0-9]\{2\}:[0-9]\{2\}"

# Time the session disconnected
cat auth.log | grep "Disconnected" | grep -o "[0-9]\{2\}:[0-9]\{2\}:[0-9]\{2\}"
```

### File transfer between hosts (`scp`)

```bash
scp <source_user>@<source_ip>:<source_path> <dest_user>@<dest_ip>:<dest_path>
```

---

## Operational Notes

- The guest container originally collected almost no data; we changed the username to `guestftp` and the password to `1234`, both based on the most-attempted credentials in our own logs, which significantly increased successful logins.
- The user container had **zero successful logins** with the default `pass0000` credentials. This drove the eventual research-question pivot.
- Because all observed activity came from bots, command patterns were nearly identical across privilege tiers, a useful negative finding.
