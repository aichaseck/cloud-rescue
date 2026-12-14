# Web Server Deployment (Apache2)

## Objective

Install a web server on the Debian Server and verify that it can be reached from Client01 over the internal network, as a user on the company LAN would do.

## Environment

| Item | Value |
|---|---|
| Server | Debian 13, internal IP 192.168.10.10/24 |
| Client | Client01, Debian 13, 192.168.10.20/24 (internal network only, no Internet) |
| Web server | Apache2 |
| Port | 80 (HTTP) |

## Steps

### 1. Install Apache2 on the Server

Run as root:

```bash
apt install apache2
```

### 2. Check that the service is running

```bash
systemctl status apache2 --no-pager
```

The service is `active (running)` and `enabled`, so it starts automatically at boot.

![Apache2 service active](../screenshots/16-server-apache-attivo.png)

### 3. Check that port 80 is listening

```bash
ss -tlnp | grep :80
```

![Port 80 listening](../screenshots/17-server-porta-80.png)

### 4. Test from Client01

Client01 has no Internet access, so `curl` is not installed. The page was downloaded with `wget` instead:

```bash
wget http://192.168.10.10
grep -i "<title>" index.html
```

The server answered `200 OK` and the page title is `Apache2 Debian Default Page: It works`.

![Test from the client](../screenshots/18-client-wget-apache.png)

### 5. Replace the default page with a NovaTech page

A backup of the default page was made first, then a custom page was written in the Apache document root. The commands were run from the Cockpit web terminal, where copy and paste is available:

```bash
cp /var/www/html/index.html /var/www/html/index.html.bak
cat > /var/www/html/index.html << 'EOF'
...HTML of the page...
EOF
```

The page is a single HTML file with inline CSS. It shows the NovaTech header, a table of the machines in the network (Server and Client01, with their IP addresses) and a table of the services running on the Server (SSH, Apache2, Cockpit, UFW).

Apache serves the new file immediately, without a restart. From Client01 the page title is now the NovaTech one:

![Custom page requested from the client](../screenshots/27-client-pagina-novatech.png)

To view the page in the browser of the host computer, a second VirtualBox port forwarding rule was added (host port 8080 to guest port 80), in the same way as for Cockpit:

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
|---|---|---|---|---|---|
| Web | TCP | 127.0.0.1 | 8080 | 10.0.2.15 | 80 |

The page is reachable at `http://localhost:8080`:

![NovaTech page in the browser](../screenshots/29-browser-pagina-novatech.png)

## Verification

- Apache2 is active and enabled on the Server.
- Port 80 is in LISTEN state.
- Client01 reached the web server and received an HTTP 200 response.
- The request from the client appears in the Server log (`/var/log/apache2/access.log`) with the client address 192.168.10.20.

## Notes and lessons learned

- A first attempt to test the server with a raw TCP connection from the Client (`/dev/tcp`) printed nothing. The Server log showed HTTP status `408 (Request Timeout)` from 192.168.10.20: the connection reached Apache, but the request was not sent in time. This confirmed that the network path was working and that the problem was in the test method, not in the server.
- In the final test, `wget` saved the page as `index.html.1` because `index.html` already existed from a previous download.
- The warning `Could not reliably determine the server's fully qualified domain name` appears when Apache starts. It is harmless in this lab.
- The Client has no Internet access, so installing tools on it requires a temporary NAT adapter in VirtualBox.

## Next steps

- Configure a firewall to allow only the required ports.
- Add HTTPS.
