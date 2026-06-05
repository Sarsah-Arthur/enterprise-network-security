\# Enterprise Network Design using VLANs, Router-on-a-Stick and OSPF



\## Overview



This project simulates a small enterprise network consisting of a Headquarters site, Branch site, and ISP connectivity using Cisco Packet Tracer.



The design implements VLAN segmentation, Router-on-a-Stick inter-VLAN routing, OSPF dynamic routing, WAN connectivity, and centralized management networks.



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



\---



\## Features Implemented



\### Local LAN



\- VLAN segmentation

\- Router-on-a-Stick configuration

\- Inter-VLAN routing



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



\---



\## Verification Results



\### Local LAN



\- PCs can reach their default gateways.

\- Inter-VLAN communication successful.



\### WAN + Routing



\- HQ and Branch routers reachable across WAN.

\- OSPF routes learned dynamically.



\### End-to-End Connectivity



\- HQ hosts can communicate with Branch hosts.

\- Branch hosts can communicate with HQ hosts.



\### Management Plane



\- Management VLAN reachable between sites.

\- Switch management interfaces accessible remotely.



\---



\## Skills Demonstrated



\- Enterprise Network Design

\- Cisco IOS Configuration

\- OSPF Deployment

\- VLAN Segmentation

\- Trunking

\- Inter-VLAN Routing

\- Network Troubleshooting

\- WAN Connectivity

