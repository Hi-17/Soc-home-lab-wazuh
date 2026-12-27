# SOC Home Lab: Detecting Failed SSH Logins with Wazuh

A small lab where I set up Wazuh (SIEM), connected a machine to monitor, and investigated failed login attempts that I generated myself.

Everything ran on my own virtual machines on a local network.

## Setup

| Role | System | Purpose |
|---|---|---|
| SIEM | Ubuntu Server 26.04 LTS, Wazuh 5.0.0 | Collects logs and shows findings |
| Monitored machine | Kali Linux 2026.2 with the Wazuh agent (`192.168.64.2`) | Receives the login attempts |
| Source of the attempts | macOS (`192.168.64.1`) | Tries to log in over SSH |

The virtual machines run in UTM on an Apple Silicon Mac (ARM64).

![The kali agent is active in Wazuh](agent.png)

## What I tested

I tried several times to log in to Kali with a user that does not exist and the wrong password:

```
ssh testbruker@192.168.64.2
```

(`testbruker` is Norwegian for "test user".)

This resembles password guessing, listed in MITRE ATT&CK as [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/).

## What Wazuh detected

| Rule | Count |
|---|---|
| Failed authentication attempt - testbruker | 8 |
| Failed authentication attempt | 2 |
| Sudo command executed - kali | 2 |
| System service started - sshd | 2 |
| SSH connection closed before authentication - 192.168.64.1 | 1 |

![Top rules in Wazuh](Top5Rules.png)

## Analysis of one event

| Field | Value |
|---|---|
| Time | 27 December 2026, 00:34:15 (Norwegian time) |
| Host | `kali` |
| Process | `sshd-session` |
| Username | `testbruker` |
| Source IP | `192.168.64.1` |
| Outcome | `failure` (Failed password) |

The original log entry:

```
Dec 26 23:34:15 kali sshd-session[91480]: Failed password for invalid user testbruker from 192.168.64.1 port 62760 ssh2
```

![Event details](Document_Details.png)

What I read from this:

- **The user does not exist.** `invalid user` points to someone guessing usernames, rather than a regular user mistyping a password.
- **The source is known.** `192.168.64.1` is my own Mac.
- **The timestamps differ.** The log says 23:34, while Wazuh shows 00:34. The one-hour difference is consistent with the log being in UTC and Wazuh displaying Norwegian time. This matters when building a timeline.

## Assessment

**Conclusion:** a correct detection, but harmless, because it was a planned test from my own machine.

If this had happened in an organisation, I would:

1. Check whether the source IP is known, and whether it has targeted other machines.
2. Look for a successful login from the same IP after the failed attempts.
3. Escalate if a login succeeded or the attempts continued.
4. Suggest measures: block the IP, use SSH keys instead of passwords, and limit who can reach SSH.


## Next steps

- Create a custom rule that alerts on many failed attempts from the same IP within a short time.
- Test a successful login after several failed ones, and see how it appears.
