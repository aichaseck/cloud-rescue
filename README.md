# CLOUD RESCUE
### From Broken Infrastructure to Recovery

A hands-on cloud infrastructure project focused on designing, deploying, monitoring, troubleshooting and securing IT environments.

---

## 1. Project Overview

CLOUD RESCUE is a practical infrastructure project based on a fictional company called **NovaTech Solutions**.

The project simulates the development and management of a small business IT environment. Its purpose is to understand how infrastructure components interact, investigate technical issues and implement effective solutions.

Developed as part of the *Cloud Administrator Engineer* course (ITS Tech Talent Factory).

## 2. Current Infrastructure

| Host | Role | OS | Network | IP address |
|---|---|---|---|---|
| NovaTech-Debian-Server | Main server | Debian 13 | NAT + NovaTech-LAN | 10.0.2.15 / 192.168.10.10 |
| NovaTech-Linux-Client01 | Employee workstation | Debian 13 | NovaTech-LAN | 192.168.10.20 |

- Internal network: `NovaTech-LAN` — `192.168.10.0/24`
- Planned gateway: `192.168.10.1` (not yet implemented)
- Virtualization: Oracle VirtualBox

## 3. Project Roadmap

| Mission | Status |
|---|---|
| 01 — Virtualization Lab | ✅ Completed |
| 02 — Network Configuration | ✅ Completed |
| 03 — Linux Server Deployment (incl. SSH remote access) | ✅ Completed |
| 04 — Web Server Deployment | ✅ Completed
| 04b — Web Management Interface (Cockpit) | ✅ Completed |
| 05 — Incident Investigation and Troubleshooting | 🔄 In Progress |
| 06 — Infrastructure Security | 🔄 In Progress |
| 07 — Cloud Infrastructure Deployment | ⏳ Planned |
| 08 — Infrastructure Automation (Terraform) | ⏳ Planned |

## 4. Technologies and Tools

| Technology | Application |
|---|---|
| VirtualBox | Virtualization and virtual machines |
| Debian Linux | Server and client administration |
| SSH | Remote administration |
| Networking | Static addressing, connectivity tests |
| Nginx | Web server (planned) |
| Cloud Platform | Cloud infrastructure deployment (planned) |
| Terraform | Infrastructure as Code (planned) |

## 5. Incident Management

Technical incidents are documented through structured reports:

- Incident description
- Symptoms and impact
- Investigation process
- Root cause
- Resolution
- Verification

Reports are collected in the `troubleshooting/` folder.

## 6. Documentation

Each mission includes technical notes, configuration details, screenshots and lessons learned. The documentation reflects the actual implementation and the challenges encountered during development.

## 7. Learning Path

| Project area | Related course modules |
|---|---|
| Network and IP addressing | Networking Fundamentals |
| Linux servers and clients | Linux Fundamentals, Virtualization |
| SSH and web services | Networking Fundamentals, Infrastructure Lab |
| Security | Cybersecurity Fundamentals, IAM |
| Cloud and Terraform | Cloud Computing, Scripting and DevOps |
| Reports and runbooks | Tech Writing, IT Service Management |

## Documentation

- [IP addressing plan](architecture/ip-addressing-plan.md)
- [Network design](architecture/network-design.md)
- [Network topology](architecture/network-topology.md)
- [SSH remote access](docs/ssh-remote-access.md)
- [Web Server (Apache2)](docs/web-server-apache.md)
- [Web Management Interface (Cockpit)](docs/web-management-cockpit.md)
- [Incident: Client01 networking error](troubleshooting/client01-networking-error.md)
- [Incident: Server enp0s8 down](troubleshooting/server-enp0s8-down.md)
- [Changelog](CHANGELOG.md)

## 8. Project Status

**Status:** In Progress

This project is developed through hands-on practice, experimentation and continuous learning.
