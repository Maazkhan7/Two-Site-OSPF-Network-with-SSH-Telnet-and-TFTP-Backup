<div align="center">

# Two-Site OSPF Network with SSH, Telnet and TFTP Backup

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

A headquarters and a branch office joined by one OSPF area 0 WAN link. Each site uses router-on-a-stick for its department VLANs. One router is managed with SSH, the other with Telnet, and the configuration is backed up to a TFTP server.

| Item | Detail |
|---|---|
| **Lab date** | 4 February 2026 |
| **Routing** | OSPF process 1, area 0 over a serial link (1.1.1.0/24) |
| **Headquarters** | VLANs 40, 50, 60, 150, plus server VLANs 200 and 250 |
| **Branch** | VLANs 10, 20, 30, 100 |
| **Servers** | HTTP 200.100.20.2 and TFTP 200.100.25.2 |
| **Management** | SSH on R1, Telnet on R2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
! SSH on R1
ip domain-name khan.com
crypto key generate rsa
ip ssh version 2
line vty 0 1
 transport input ssh
 login local
!
! OSPF
router ospf 1
 network 1.1.1.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0
!
! Backup to the TFTP server
copy startup-config tftp:
```

## Verification

### OSPF neighbor full

The neighbor 192.168.10.1 is FULL. A serial link has no DR, so the state ends with a dash.

![OSPF neighbor full](01-ospf-neighbor-full.png)

### HQ route table

Local subinterfaces plus OSPF routes from the branch.

![HQ route table](02-hq-route-table.png)

### OSPF routes

Four branch networks learned with cost 65.

![OSPF routes](03-ospf-routes.png)

### SSH login R1

SSH login to R1 with the admin user.

![SSH login R1](04-ssh-login-r1.png)

### Telnet login R2

Telnet login to R2. The first attempt uses a wrong username and is refused.

![Telnet login R2](05-telnet-login-r2.png)

### Ping TFTP server

A tablet reaches the other site and the TFTP server.

![Ping TFTP server](06-ping-tftp-server.png)

### Ping HQ VLANs

Ping from the branch to VLAN 50 and VLAN 60 at headquarters.

![Ping HQ VLANs](07-ping-hq-vlans.png)

### Web page PC6

The web server opened from PC6.

![Web page PC6](08-web-page-pc6.png)

### Web page PC8

The same page from PC8.

![Web page PC8](09-web-page-pc8.png)

### Web page tablet

The same page from a wireless tablet.

![Web page tablet](10-web-page-tablet.png)

## Key Takeaways

- SSH encrypts the session. Telnet sends the username and password in clear text, so use it only in a lab.
- Cost 65 = serial link (64) + Ethernet LAN (1).
- `copy startup-config tftp:` is the simplest configuration backup there is.

## Files

| File | Description |
|---|---|
| `Two-Site-OSPF-Network-with-SSH-Telnet-and-TFTP-Backup.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-ospf-neighbor-full.png` to `10-web-page-tablet.png` | Verification screenshots |

*Lab completed on 4 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
