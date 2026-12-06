# NovaTech Solutions — Network Topology

## Network Overview

This document describes the network topology of the NovaTech Solutions virtual IT environment: the current implementation and the planned target.

## Current Topology

```mermaid
flowchart TD
    Internet((Internet)) --- NAT["VirtualBox NAT<br/>10.0.2.15"]
    NAT --- Server["Debian Server<br/>enp0s3: NAT - enp0s8: 192.168.10.10"]
    Server --- LAN{{"NovaTech-LAN<br/>192.168.10.0/24"}}
    LAN --- Client1["Linux Client 01<br/>enp0s3: 192.168.10.20"]
```

- The Server reaches the Internet through a NAT adapter and is connected to the internal network through a second adapter.
- Client 01 is connected only to `NovaTech-LAN` and has no direct Internet access.
- The Server does not route traffic between the two networks.

## Target Topology (planned)

```mermaid
flowchart TD
    Internet((Internet)) --> Gateway["Gateway / Firewall<br/>192.168.10.1"]
    Gateway --> LAN{{"NovaTech-LAN<br/>192.168.10.0/24"}}
    LAN --> Server["Debian Server<br/>192.168.10.10"]
    LAN --> Client1["Linux Client 01<br/>192.168.10.20"]
    LAN --> Client2["Linux Client 02<br/>192.168.10.21"]
```

## Network Components

| Component | Role | Status |
|---|---|---|
| Debian Server | Central server providing network services | Deployed |
| Linux Client 01 | Employee workstation | Deployed |
| Linux Client 02 | Employee workstation | Planned |
| Gateway / Firewall | Traffic control and connection to external networks | Planned |

## Network Design Principles

Each virtual machine is configured and tested before adding further services. Connectivity, IP addressing and basic security are documented during implementation.

## Implementation Status

- **Implemented:** Server and Client 01 on `NovaTech-LAN`, verified with ping and SSH.
- **Planned:** Gateway / firewall and Client 02.
