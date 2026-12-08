# NovaTech Solutions — IP Addressing Plan

## Network Information

The internal corporate network (`NovaTech-LAN`) uses the private IPv4 range:

- **Network:** 192.168.10.0/24
- **Subnet mask:** 255.255.255.0
- **Default gateway:** 192.168.10.1 (planned)

## IP Address Allocation

| Device | Role | Interface | IP address | Status |
|---|---|---|---|---|
| Gateway | Network gateway | — | 192.168.10.1 | Planned |
| Debian Server | Central server | enp0s8 | 192.168.10.10 | Configured and tested |
| Linux Client 01 | Employee workstation | enp0s3 | 192.168.10.20 | Configured and tested |
| Linux Client 02 | Employee workstation | — | 192.168.10.21 | Planned |

## Additional Server Interface

The Debian Server has a second network adapter (`enp0s3`, NAT) with address `10.0.2.15/24`, assigned automatically by VirtualBox. It is used only for Internet access (package installation) and is not part of NovaTech-LAN.

## Addressing Strategy

- The gateway and the server use static IP addresses.
- Client machines use static IP addresses for easier configuration and testing.

## Implementation Status

- **Server ↔ Client 01:** connectivity verified with ping (0% packet loss).
- **Static address persistence:** verified on Client 01 after a reboot.
- **Remote access:** SSH from Client 01 to the Server is working.
- **Gateway and Client 02:** not yet implemented.

## Evidence

Server (`enp0s8` on NovaTech-LAN):

![Server IP addresses](../screenshots/01-server-ip.png)

Client01 (`enp0s3` on NovaTech-LAN):

![Client01 IP address](../screenshots/04-client-ip.png)

See also:
- [Incident: Client01 networking error](../troubleshooting/client01-networking-error.md)
- [Incident: Server enp0s8 down](../troubleshooting/server-enp0s8-down.md)
