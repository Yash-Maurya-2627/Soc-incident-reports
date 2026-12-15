# Incident Report: Suspicious Login at Clinic Server

> Simulated exercise. Sample logs from a training case, not real client data. I used an AI tutor for guidance and to check my wording. The investigation and findings are mine.

## 1. Summary
Suspicious login activity was detected on the clinic server at midnight. One IP tried 4 usernames and failed every time. 89 seconds after its last attempt, a different IP logged in as `billing` on the first attempt, and the `billing` account then ran a sudo command on `/etc/shadow`.

## 2. Timeline
- 02:14:03: IP 203.0.113.5 tried to log in as `admin`. This username does not exist.
- 02:14:05: the same IP tried `test`. This username does not exist.
- 02:14:09: the same IP tried the `root` account. The password was wrong, so it did not get access.
- 02:14:12: the same IP tried `guest`. This username does not exist.
- 02:15:41: IP 198.51.100.7, which is different from the previous IP, logged in to the `billing` account, 89 seconds after the last failed attempt.
- 02:15:41: it got into the account and a session was opened.
- 02:16:10: 29 seconds later, the `billing` account ran the sudo command `/usr/bin/cat /etc/shadow`.

## 3. Evidence
```
02:14:03 sshd: Failed password for invalid user admin from 203.0.113.5
02:14:05 sshd: Failed password for invalid user test  from 203.0.113.5
02:14:09 sshd: Failed password for root               from 203.0.113.5
02:14:12 sshd: Failed password for invalid user guest from 203.0.113.5
02:15:41 sshd: Accepted password for billing          from 198.51.100.7
02:15:41 sshd: session opened for user billing
02:16:10 sudo:  billing : COMMAND=/usr/bin/cat /etc/shadow
```
From the logs, two different IPs were involved. The first IP tried 4 usernames. Three of them (`admin`, `test`, `guest`) do not exist on the server, and `root` exists but had a wrong password. 89 seconds after the last failed attempt, a second IP logged in as `billing` on the first attempt. From the failed logins and the short time gap, the two IPs could belong to the same person, but this is not proved. The `billing` account used sudo to read `/etc/shadow`, the file that stores password hashes.

## 4. What we know / What we don't know
**We know**
- 203.0.113.5 tried 4 usernames in 9 seconds and never got in.
- `billing` logged in from a different, new IP (198.51.100.7) at 02:15:41, on the first attempt.
- The `billing` account ran `sudo cat /etc/shadow` 29 seconds after login.

**We don't know**
- Whether the two IPs belong to the same person. It is not proved.
- Whether the real `billing` user logged in, and how the password was obtained, since it worked on the first try.
- Why the `billing` account has sudo rights.
- Whether the output of the shadow command was copied, and what `billing` did after 02:16.
- `billing`'s normal login times and IPs, and whether a login at 02:15 is normal for this user.

## 5. Severity: High
Facts: a new IP, at 2 AM, 89 seconds after failed attempts from another IP, a first-attempt success, and a command to read the password-hash file 29 seconds after login. Risk: if the hashes were copied, they can be cracked later, which can lead to account takeover.

## 6. L1 action
- L1 will not take the server down or lock accounts on his own. He will give this report to L2 or his senior and follow their instructions.
- L1 will share with L2: the timeline, the key log lines, the severity, and the know / don't-know lists.
- L1 will check: `billing`'s earlier login IPs and times, what `billing` did after 02:16, whether either IP tried other accounts, and the reputation of both IPs (AbuseIPDB).
- Suggested for L2 / owner: reset the `billing` password, review why `billing` has sudo rights, and consider blocking both IPs.

## 7. MITRE ATT&CK mapping
| Event | Tactic |
|---|---|
| 4 usernames tried from one IP | Credential Access |
| `billing` login from a new IP | Initial Access (possible) |
| `sudo cat /etc/shadow` | Credential Access (possible) |

## Note on wording
I first called the first IP's activity password spraying. Logs do not show passwords, so I cannot prove that. I changed it to username guessing.
