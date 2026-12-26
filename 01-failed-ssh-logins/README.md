# Find Failed SSH Logins in Linux Logs

PDF version: [failed-ssh-logins.pdf](failed-ssh-logins.pdf)

Every SSH login attempt on a Linux server is written in a log file. Good logins, wrong passwords and unknown usernames, all of it.

If you can read this log, you can answer three common questions:

- Why is this user not able to log in?
- Is someone trying to guess passwords on my server?
- Who logged in, and from where?

## 1. Where is the SSH log?

| Linux family | Log file |
|---|---|
| Ubuntu, Debian | `/var/log/auth.log` |
| RHEL, CentOS, Rocky, Amazon Linux | `/var/log/secure` |

You need sudo to read it, because normal users can not open this file.

```
$ sudo tail -n 3 /var/log/auth.log
Dec 26 10:15:32 web01 sshd[2143]: Failed password for root from 203.0.113.25 port 52144 ssh2
Dec 26 10:15:35 web01 sshd[2143]: Failed password for root from 203.0.113.25 port 52144 ssh2
Dec 26 10:16:01 web01 sshd[2150]: Invalid user admin from 203.0.113.25 port 52160
```

How to read one line:

| Part | Meaning |
|---|---|
| `Dec 26 10:15:32` | Date and time |
| `web01` | Server name |
| `sshd[2143]` | SSH service and its process ID |
| `Failed password for root` | Wrong password for user root |
| `from 203.0.113.25` | IP address of the person trying |
| `port 52144` | Port on their side, not important here |

Note: The IPs in this guide are example IPs used for documentation.

## 2. See all failed logins

```
$ sudo grep "Failed password" /var/log/auth.log
Dec 26 10:15:32 web01 sshd[2143]: Failed password for root from 203.0.113.25 port 52144 ssh2
Dec 26 10:15:35 web01 sshd[2143]: Failed password for root from 203.0.113.25 port 52144 ssh2
Dec 26 10:18:40 web01 sshd[2187]: Failed password for devuser from 198.51.100.7 port 50110 ssh2
```

### Usernames that do not exist

Attackers often try common names like admin, test or oracle. Linux logs these as `Invalid user`:

```
$ sudo grep "Invalid user" /var/log/auth.log
Dec 26 10:16:01 web01 sshd[2150]: Invalid user admin from 203.0.113.25 port 52160
Dec 26 10:16:04 web01 sshd[2152]: Invalid user test from 203.0.113.25 port 52166
```

If you see many invalid usernames from one IP, it is very likely an automated script, not a real user.

## 3. Count attempts from each IP

```
$ sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn
     42 203.0.113.25
      3 198.51.100.7
```

| Part | What it does |
|---|---|
| `grep "Failed password"` | Keeps only failed login lines |
| `awk '{print $(NF-3)}'` | Prints the 4th word from the end, which is the IP |
| `sort` | Puts same IPs together |
| `uniq -c` | Counts how many times each IP appears |
| `sort -rn` | Shows the biggest count on top |

42 fails from one IP is not a user who forgot the password. 3 fails from another IP could just be a real user who made a mistake.

## 4. See successful logins

```
$ sudo grep "Accepted" /var/log/auth.log
Dec 26 10:20:11 web01 sshd[2201]: Accepted publickey for devuser from 198.51.100.7 port 50122 ssh2
Dec 26 11:02:45 web01 sshd[2310]: Accepted password for devuser from 198.51.100.7 port 50890 ssh2
```

`Accepted publickey` means the user logged in with an SSH key. `Accepted password` means the user typed a password.

### Using journalctl

On systems with systemd, you can also read SSH logs with journalctl. The service name is `ssh` on Ubuntu and `sshd` on RHEL.

```
$ sudo journalctl -u ssh --since "1 hour ago" | grep "Failed password"
Dec 26 10:15:32 web01 sshd[2143]: Failed password for root from 203.0.113.25 port 52144 ssh2
Dec 26 10:15:35 web01 sshd[2143]: Failed password for root from 203.0.113.25 port 52144 ssh2
```

## 5. Same log, three different uses

| Role | What they look for | Why |
|---|---|---|
| IT Support / System Admin | Failed password for one user | User says they can not log in. Log shows wrong password or wrong username. |
| DevOps | Failed logins for a service or deploy user | A script or pipeline is failing because its key or password changed. |
| Security | Many fails from one IP, invalid users, root attempts | Signs of a brute force attack. |

## 6. Red flags

- Many failed logins from one IP in a short time
- Many different usernames tried from the same IP
- Login attempts for root
- **Failed many times, then Accepted from the same IP.** This one needs attention first, because it may mean the password was guessed.

### Basic steps to reduce the risk

- Use SSH keys and turn off password login: `PasswordAuthentication no`
- Block direct root login: `PermitRootLogin no`
- Use a tool like fail2ban to block IPs after many failed attempts
- Allow SSH only from trusted IPs, using a firewall or cloud security group

Both settings above go in `/etc/ssh/sshd_config`. Test with a second session open before you restart SSH, so you do not lock yourself out.

## Quick cheat sheet

| Use | Command |
|---|---|
| See last lines of SSH log | `sudo tail -n 20 /var/log/auth.log` |
| See failed passwords | `sudo grep "Failed password" /var/log/auth.log` |
| See unknown usernames | `sudo grep "Invalid user" /var/log/auth.log` |
| Count fails per IP | `sudo grep "Failed password" /var/log/auth.log \| awk '{print $(NF-3)}' \| sort \| uniq -c \| sort -rn` |
| See successful logins | `sudo grep "Accepted" /var/log/auth.log` |
| Last 1 hour with journalctl | `sudo journalctl -u ssh --since "1 hour ago"` |

On RHEL or CentOS, change `/var/log/auth.log` to `/var/log/secure`.
