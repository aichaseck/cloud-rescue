# Changelog

All notable changes to the CLOUD RESCUE infrastructure and documentation are recorded here, newest first.

## 2026-12-14
- Installed Cockpit on the Server and reached it from the host through VirtualBox port forwarding (9090)
- Checked Overview, Services and Network pages in Cockpit
- Added `docs/web-management-cockpit.md` with screenshots
- Installed and enabled UFW firewall on the Server (allowed ports 22, 80 and 9090)
- Verified from Client01: web access works, a non-allowed port times out
- Added `docs/firewall-ufw.md` with screenshots
- Changed the SSH firewall rule to `limit` (rate limiting against repeated connection attempts)
- Verified that SSH from Client01 still works
- Installed Cockpit Navigator (file manager) from the 45Drives release package
- Replaced the default Apache page with a custom NovaTech intranet page
- Added a VirtualBox port forwarding rule (8080 to 80) to view the page from the host browser

## 2026-12-09
- Updated Debian Server packages (`apt update` and `apt upgrade`, including a new kernel)
- Rebooted and verified that `enp0s8` stays UP with 192.168.10.10/24
- Installed and verified Apache2 web server on the Server (Mission 04)
- Tested HTTP access from Client01 (200 OK)
- Added `docs/web-server-apache.md` with screenshots

## 2026-12-08
- Diagnosed and fixed Server `enp0s8` down after reboot (missing configuration and typo); see `troubleshooting/server-enp0s8-down.md`
- Made the Server internal address persistent in `/etc/network/interfaces`
- Added screenshots for network, SSH and both incidents
- Added SSH remote access documentation and documentation links in README

## 2026-12-07
- Updated `ip-addressing-plan.md`, `network-design.md` and `network-topology.md` with the current implementation status
- Added incident report for the Client01 networking error (`troubleshooting/client01-networking-error.md`)
- Updated README with infrastructure, mission status and learning path

## 2026-12-03
- Verified persistent static IP on Client01 (`192.168.10.20/24`) after reboot
- Resolved the `networking.service` incident on Client01
- Configured SSH remote access from Client01 to the Debian Server

## Earlier
- Created NovaTech-Debian-Server (Debian 13) with NAT and internal network adapters
- Created NovaTech-Linux-Client01 (Debian 13) on the internal network
- Configured the internal network `NovaTech-LAN` (`192.168.10.0/24`)
- Documented the initial network architecture and IP addressing plan
