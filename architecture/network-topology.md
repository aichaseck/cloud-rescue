
# NovaTech Solutions — Network Topology

## Network Overview

This document describes the planned network topology for the NovaTech Solutions virtual IT environment.

The network will connect a central Debian server, two Linux client machines and a gateway.

## Network Components

**Debian Server**

Central server responsible for providing network services to the clients.

**Linux Client 01**

First employee workstation.

**Linux Client 02**

Second employee workstation.

**Gateway / Firewall**

Controls network traffic and provides connectivity between the internal network and external networks.

## Network Layout

```mermaid
flowchart TD
    Internet --> Gateway
    Gateway --> LAN[Corporate LAN]
    LAN --> Server[Debian Server]
    LAN --> Client1[Linux Client 01]
    LAN --> Client2[Linux Client 02]
```

## Network Design Principles

The network will be developed progressively.

Each virtual machine will be configured and tested before adding further services.

Network connectivity, IP addressing and basic security will be documented during implementation.

## Implementation Status

Planned — Network topology defined. Practical configuration and testing are pending.
