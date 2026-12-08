# Incident Report: Server enp0s8 down after reboot

| | |
|---|---|
| **Host** | NovaTech-Debian-Server (Debian 13) |
| **Date** | 08/12/2026 |
| **Status** | Resolved |

## 1. Description
After a reboot, the Server's internal network interface `enp0s8` was down and had no IP address. The Client could not reach the Server over `NovaTech-LAN`, so SSH access was not possible.

## 2. Symptoms and impact
- `ip -br a` showed `enp0s8 DOWN` with no address, while `enp0s3` (NAT) was `UP`.
- The address `192.168.10.10/24` had been working before the reboot.
- Impact: no communication between Client and Server on the internal network.

![enp0s8 down](../screenshots/12-server-enp0s8-down.png)

## 3. Investigation
1. Checked the interfaces: `ip -br a`
2. Read the network configuration: `cat /etc/network/interfaces`
   - Only `lo` and `enp0s3` (DHCP) were defined. **There was no block for `enp0s8`.**
3. Checked the interface state: `ip link show enp0s8` → `state DOWN`, no `NO-CARRIER`, so the virtual cable was connected and the interface was simply not configured.
4. Checked the service: `systemctl status networking` → `active (exited)`, `status=0/SUCCESS`. The service worked, but had nothing to configure for `enp0s8`.

![Diagnosis](../screenshots/13-server-diagnosi-interfaces.png)

## 4. Root cause
The configuration of `enp0s8` was missing from `/etc/network/interfaces`. The address had most likely been assigned manually earlier, so it was lost at reboot.

A second problem appeared during the fix: the first version of the file contained a typo in the keyword `address` (written `adress`), so the interface was still not configured.

## 5. Resolution
Added the block to `/etc/network/interfaces`, with the keyword spelled correctly:

```
auto enp0s8
iface enp0s8 inet static
    address 192.168.10.10/24
```

Then activated the interface with `ifup enp0s8`.

![Corrected file](../screenshots/14-server-interfaces-corretto.png)

## 6. Verification
- `ifquery enp0s8` reads address `192.168.10.10`, netmask `255.255.255.0`, broadcast `192.168.10.255` from the file.
- After a reboot, `ip -br a` shows `enp0s8 UP 192.168.10.10/24` with no manual action (persistent).
- From the Client, ping to `192.168.10.10` succeeds with 0% packet loss and SSH works.

![ifquery output](../screenshots/15-server-ifquery.png)
![Server IP after reboot](../screenshots/01-server-ip.png)

## 7. Lessons learned
- A manual `ip addr add` does not survive a reboot: the configuration must be written in `/etc/network/interfaces`.
- Read the file before changing anything: here the missing block explained the symptom.
- `ifquery <interface>` checks the syntax of the configuration; if a keyword is mistyped it shows nothing for that interface.
- A reboot is the real test of persistence. A restart or a manual `ifup` is not enough.
- This is the same lesson as the Client01 incident: verify persistence on every host, not only on one.
