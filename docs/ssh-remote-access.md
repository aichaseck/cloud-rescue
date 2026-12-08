# SSH Remote Access: Client01 to Debian Server

| | |
|---|---|
| **Mission** | 03: Linux Server Deployment |
| **Date** | 03/12/2026 (verified again on 08/12/2026) |
| **Status** | Completed |

## 1. Objective
Administer the Debian Server remotely from Client01 over the internal network `NovaTech-LAN`, as a system administrator would do in a company.

## 2. Environment

| Host | Role | IP address |
|---|---|---|
| NovaTech-Debian-Server | SSH server | 192.168.10.10 (`enp0s8`) |
| NovaTech-Linux-Client01 | SSH client | 192.168.10.20 (`enp0s3`) |

## 3. Server check
The SSH service was checked on the Server with:

```bash
systemctl status ssh --no-pager
ss -tlnp | grep :22
```

- `ssh.service` is `active (running)` and `enabled` (starts at boot)
- `sshd` listens on `0.0.0.0:22` and `[::]:22`

![SSH active on the Server](../screenshots/02-server-ssh-attivo.png)
![Port 22 listening](../screenshots/03-server-porta-22.png)

## 4. Connection from the Client

```bash
ssh aicha@192.168.10.10
```

On the first connection the Client does not know the Server and shows its host key fingerprint (ED25519). After answering `yes`, the key is saved in `~/.ssh/known_hosts` and the question does not appear again for that user.

## 5. Verification
Inside the session:

```bash
hostname
ip -br a
```

- `hostname` returned `novatech`
- `ip -br a` showed `192.168.10.10/24` on `enp0s8` and `10.0.2.15/24` on `enp0s3`, which are the Server's adapters, not the Client's

This confirms the commands were executed on the Server, from the Client.

![SSH connection from Client to Server](../screenshots/07-ssh-connessione.png)

## 6. Notes and lessons learned
- The host key fingerprint protects against connecting to a fake server. It should be checked, not accepted blindly.
- The connection is made with a normal user (`aicha`), not with `root`. Direct SSH login as `root` is disabled by default on Debian, which is good security practice.
- SSH depends on the network: after the `enp0s8` incident on the Server, the connection was not possible until the interface was fixed (see `troubleshooting/server-enp0s8-down.md`).
- Typing errors caused small failures during the checks: `--no pager` instead of `--no-pager`, and a missing `|` before `grep`.

## 7. Next steps
- Replace password login with SSH keys (`ssh-keygen`, `ssh-copy-id`)
- Harden `sshd_config` (no password login, no root login)
- Add firewall rules
