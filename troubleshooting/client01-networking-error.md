# Incident Report: Client01 networking.service error on restart

| | |
|---|---|
| **Host** | NovaTech-Linux-Client01 (Debian 13) |
| **Date** | 03/12/2026 |
| **Status** | Resolved (root cause not isolated) |

## 1. Description
After configuring a static IP address in `/etc/network/interfaces`, restarting the networking service returned an error:

```bash
systemctl restart networking
```

## 2. Symptoms and impact
- The address `192.168.10.20/24` was active and the ping to the Server (`192.168.10.10`) worked.
- `networking.service` failed on restart.
- It was not confirmed that the configuration would survive a reboot.
- Impact: risk of losing the Client's network connectivity after a restart.

*Note: the exact original error message was not saved.*

## 3. Investigation
1. Identified the interface name: `ip -br link` → `enp0s3`
2. Checked the configuration read from the file: `ifquery enp0s3`
   - address 192.168.10.20, netmask 255.255.255.0, broadcast 192.168.10.255
3. Checked the interface state: `ifup -v enp0s3` → *already configured*
4. Checked the service: `systemctl status networking --no-pager`
5. Rewrote `/etc/network/interfaces` and rebooted the VM.

## 4. Root cause
**Not isolated.** The error did not reappear after the configuration file was rewritten and the VM was rebooted. Most likely causes: an error in the file introduced during the earlier attempts, or an inconsistent interface state before the reboot.

## 5. Resolution
Rewrote the configuration file with a clean static block for `enp0s3` and rebooted the VM.

## 6. Verification
- `systemctl restart networking` → `active (exited)`, `status=0/SUCCESS`
- `ip -br a` → `enp0s3 UP 192.168.10.20/24`
- `ping -c 3 192.168.10.10` → 3 sent, 3 received, 0% packet loss (~2.4 ms)
- The address was applied automatically after the reboot (persistent).

![Servizio di rete del Client](../screenshots/05-client-networking-ok.png)
![Ping dal Client al Server](../screenshots/06-client-ping-server.png)

## 7. Lessons learned
- `ifup` and `ifquery` are in `/usr/sbin`, which is not in a normal user's PATH: use `su -` to get root's environment.
- Always read the actual error (`systemctl status`, `journalctl -xeu`) before rewriting a configuration blindly.
- Verify persistence with a reboot, not only with a restart.
- Typos are a real cause of "errors": `restartnetworking` (missing space) returns *command not found*.
