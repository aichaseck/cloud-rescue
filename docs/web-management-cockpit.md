# Web Management Interface (Cockpit)

## Objective

Add a web-based management interface to the Debian Server, so that it can be monitored and administered from a browser in addition to the command line.

## Environment

| Item | Value |
|---|---|
| Server | Debian 13, hostname `novatech`, internal IP 192.168.10.10/24 |
| Tool | Cockpit |
| Port | 9090 (HTTPS) |
| Access from the host | VirtualBox NAT port forwarding to `https://localhost:9090` |

## Steps

### 1. Install Cockpit on the Server

Run as root:

```bash
apt install cockpit
```

### 2. Check the service

Cockpit is started on demand through a systemd socket:

```bash
systemctl status cockpit.socket --no-pager
```

The socket is `enabled` and `active (listening)`.

### 3. Reach Cockpit from the host computer

The Server's Internet adapter uses NAT, so the host cannot reach it directly. A port forwarding rule was added in the VirtualBox settings of the Server (Network, Adapter 1, Advanced, Port Forwarding):

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
|---|---|---|---|---|---|
| Cockpit | TCP | 127.0.0.1 | 9090 | 10.0.2.15 | 9090 |

### 4. Log in

Open `https://localhost:9090` in a browser. The browser shows a security warning because Cockpit uses a self-signed certificate; this is expected in a lab environment. Log in with the normal user `aicha`, then enable administrative access from the top bar.

![Cockpit overview](../screenshots/19-cockpit-panoramica.png)

### 5. Check services

The Services page shows Apache2 running and set to start automatically, matching the result obtained from the command line in the web server mission.

![Apache2 service in Cockpit](../screenshots/20-cockpit-servizi-apache.png)

### 6. Check the network

The Network page lists both interfaces with the expected addresses.

![Network page in Cockpit](../screenshots/21-cockpit-rete.png)

## Verification

- `cockpit.socket` is enabled and listening.
- The web interface opens from the host and the login works.
- Overview, Services and Network pages show the same information that was configured and tested from the command line.

## Notes and lessons learned

- Installing Cockpit also installed NetworkManager as a related package. Cockpit lists `enp0s3` and `enp0s8` under "Unmanaged interfaces": NetworkManager does not control them, and the static configuration in `/etc/network/interfaces` stays in charge.
- The Network page took a while to load the first time.
- Cockpit is a management tool, not a replacement for the command line: the same checks (`systemctl`, `ip`) remain the reference.
- Optional extras (for example `cockpit-pcp` for performance graphs) are not installed yet.

## Next steps

- Reboot the Server and confirm that `enp0s8` is still UP.
- Install `cockpit-pcp` to add CPU, memory, network and disk history.
- Restrict access with a firewall.
