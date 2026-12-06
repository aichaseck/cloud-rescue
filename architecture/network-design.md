# NovaTech Solutions
### Network design

---

## The environment

NovaTech Solutions is a fictional company used as the scenario for the CLOUD RESCUE project. Its internal network is built with virtual machines in VirtualBox.

## Current components

| Component | Status |
|---|---|
| Debian Server (192.168.10.10) | Deployed, SSH enabled |
| Linux Client 01 (192.168.10.20) | Deployed, static IP verified |
| Internal network NovaTech-LAN (192.168.10.0/24) | Operational |
| Linux Client 02 (192.168.10.21) | Planned |
| Gateway / firewall (192.168.10.1) | Planned |

## Network design

- The Server has two adapters: a NAT adapter (Internet access, assigned by VirtualBox) and an adapter on the internal network `NovaTech-LAN`.
- Clients are connected only to `NovaTech-LAN`.
- Addressing is documented in `ip-addressing-plan.md`; the layout is in `network-topology.md`.

## Verified so far

- Server ↔ Client 01 connectivity (ping, 0% packet loss)
- Static IP persistence on Client 01 after reboot
- Remote administration from Client 01 to the Server via SSH

## Next steps

Web server (Nginx), user and access management, firewall rules, monitoring, and later cloud deployment and automation with Terraform.

## Development approach

Every component is implemented and tested before moving to the next stage. Technical problems are not hidden: causes, investigation and solutions are documented in `troubleshooting/`.

---

*Built step by step. Tested in practice. Documented along the way.*
