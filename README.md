\# Enterprise Network Design using VLANs, Router-on-a-Stick, OSPF, DHCP, NAT, and Security Hardening



\## Overview



This project simulates a small enterprise network consisting of a Headquarters site, Branch site, and ISP connectivity using Cisco Packet Tracer.



The design implements VLAN segmentation, Router-on-a-Stick inter-VLAN routing, OSPF dynamic routing, WAN connectivity, centralized management networks, DHCP services, NAT overload for simulated internet access, ACLs for guest isolation, and enterprise-grade switch security.



\---



\## Technologies Used



\- Cisco Packet Tracer

\- VLANs

\- 802.1Q Trunking

\- Router-on-a-Stick

\- OSPF

\- IPv4 Addressing

\- Layer 2 Switching

\- Inter-VLAN Routing

\- DHCP

\- NAT Overload (PAT)

\- Access Control Lists (ACLs)

\- Port Security

\- SSH Remote Management



\---



\## Network Topology



\[Insert topology image here]



\---



\## VLAN Design



| VLAN | Department |

|--------|----------|

| 10 | IT |

| 20 | HR |

| 30 | Finance |

| 40 | Admin |

| 50 | Guest |

| 99 | Management |

| 60 | Branch IT |

| 70 | Branch HR |

| 80 | Branch Finance |

| 90 | Branch Admin |

| 100 | Branch Guest |



\---



\## Features Implemented



\### Local LAN



\- VLAN segmentation

\- Router-on-a-Stick configuration

\- Inter-VLAN routing

\- DHCP pools for all VLANs



\### WAN Connectivity



\- HQ ↔ ISP

\- Branch ↔ ISP



\### Dynamic Routing



\- OSPF Area 0

\- Automatic route propagation



\### Management Network



\- Dedicated VLAN 99

\- Switch management interfaces

\- Remote management reachability



\### Internet Simulation



\- NAT overload (PAT) on HQ and Branch routers

\- Guest VLANs permitted internet access via NAT



\### Security Hardening



\- ACLs applied to Guest VLANs (HQ VLAN 50, Branch VLAN 100)  

&#x20; - Deny access to internal enterprise VLANs  

&#x20; - Permit internet access only

\- Switch port-security  

&#x20; - Sticky MAC learning  

&#x20; - Maximum device limits  

&#x20; - Restrict violation mode

\- SSH-only remote management  

&#x20; - RSA key generation  

&#x20; - Local user authentication  

&#x20; - Telnet disabled

\- Disabled unused switch ports



\---



\## Verification Results



\### Local LAN



\- PCs receive IP addresses via DHCP.

\- PCs can reach their default gateways.

\- Inter-VLAN communication successful.



\### WAN + Routing



\- HQ and Branch routers reachable across WAN.

\- OSPF routes learned dynamically.



\### End-to-End Connectivity



\- HQ hosts can communicate with Branch hosts.

\- Branch hosts can communicate with HQ hosts.



\### Internet Simulation



\- NAT translations visible with `show ip nat translations`.

\- Guest VLAN hosts can reach ISP/public IPs.

\- Guest VLAN hosts cannot reach internal VLANs.



\### Security



\- ACL deny counters increment when Guest hosts attempt internal access.

\- Port-security restricts unauthorized devices.

\- SSH login successful; Telnet blocked.

\- Unused ports administratively shut down.



\---



\## Skills Demonstrated



\- Enterprise Network Design

\- Cisco IOS Configuration

\- OSPF Deployment

\- VLAN Segmentation

\- Trunking

\- Inter-VLAN Routing

\- DHCP Configuration

\- NAT Overload (PAT)

\- ACL Implementation

\- Switch Port-Security

\- SSH Configuration

\- Network Troubleshooting

\- WAN Connectivity

\- Security Hardening



