# Host Firewall (UFW)

## Objective

Protect the Debian Server with a host firewall that allows only the services it needs (SSH, web, Cockpit) and blocks all other incoming traffic.

## Environment

| Item | Value |
|---|---|
| Server | Debian 13, hostname `novatech`, internal IP 192.168.10.10/24 |
| Client | Client01, 192.168.10.20/24 |
| Firewall | UFW (Uncomplicated Firewall) |
| Safety measure | VirtualBox snapshot `prima-firewall` taken before the change |

## Planned rules

| Port | Service | Reason |
|---|---|---|
| 22/tcp | SSH | Remote administration |
| 80/tcp | HTTP (Apache2) | Web server |
| 9090/tcp | Cockpit | Web management interface |

All other incoming traffic is denied. Outgoing traffic is allowed.

## Steps

### 1. Take a snapshot

A VirtualBox snapshot named `prima-firewall` was created so that the Server can be restored if the firewall locks it out.

### 2. Install UFW

Run as root:

```bash
apt install ufw
ufw status
```

UFW is installed and inactive.

### 3. Add the rules before enabling the firewall

The rules are added first, so that SSH access is never lost when the firewall starts:

```bash
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 9090/tcp
ufw show added
```

### 4. Enable the firewall

```bash
ufw enable
ufw status verbose
```

The firewall is active and enabled at startup. The default policy is `deny (incoming)` and `allow (outgoing)`.

![UFW status](../screenshots/22-server-ufw-status.png)

### 5. Add rate limiting to SSH

The SSH rule was changed from `allow` to `limit`, which allows SSH but temporarily blocks an address that opens too many connections in a short time (more than 6 in 30 seconds), a common sign of password guessing:

```bash
ufw limit 22/tcp
ufw status numbered
```

UFW replaced the existing rule: `22/tcp` is now `LIMIT IN` for both IPv4 and IPv6.

![SSH rule changed to LIMIT](../screenshots/25-server-ufw-limit-ssh.png)

SSH from Client01 still works after the change:

![SSH from the client with the limit rule](../screenshots/26-client-ssh-con-limit.png)

## Verification

Tests were run from Client01:

| Test | Command | Result |
|---|---|---|
| Allowed port 80 | `wget http://192.168.10.10` | `200 OK`, page downloaded |
| Port not allowed (8080) | `wget -T 5 -t 1 http://192.168.10.10:8080` | Connection timed out |

![Tests from the client](../screenshots/24-client-porta-bloccata.png)

A timeout (instead of an immediate "connection refused") is the typical sign of a firewall silently dropping packets.

## Notes and lessons learned

- Rules must be added before enabling the firewall, otherwise remote access can be lost.
- UFW prints "Rules updated" and "Rules updated (v6)" because each rule is created for both IPv4 and IPv6.
- A test run on the Server against its own address does not prove anything about the network: the test has to be run from another machine.
- UFW is a host firewall: it protects this machine only, not the whole network.

## Next steps

- Limit SSH to the internal network only.
- Restrict the Cockpit rule to trusted sources.
- Add a network firewall as gateway of the 192.168.10.0/24 network.
- Review the firewall logs.
