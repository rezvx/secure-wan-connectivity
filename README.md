Secure WAN Connectivity Using OSPF & ACLs

Category: Networking
Environment: Cisco Packet Tracer

Overview

This project implements a secure multi-router WAN topology using OSPF for dynamic routing and standard/extended ACLs for traffic filtering. The lab demonstrates scalable routing design (multi-area OSPF) and security enforcement using least-privilege access controls.

Objectives

Configure dynamic routing using OSPF

Implement traffic restrictions using extended ACLs

Validate reachability using ping/traceroute

Collect evidence via routing tables, neighbor states, and ACL hit counters

Topology Summary

3 routers across a WAN

4 LAN segments (user networks, head office network, and management network)

Multi-area OSPF: Area 0 (backbone) and Area 1 (branch)

IP Plan (Example)

LANs

LAN A: 192.168.10.0/24

LAN B (Head Office): 192.168.20.0/24

LAN C: 192.168.30.0/24

LAN D (Management): 192.168.40.0/24

WAN Links

R1–R2: 10.0.0.0/30 (Area 0)

R2–R3: 11.0.0.0/30 (Area 1)

Routing Implementation (OSPF)

OSPF configured for dynamic route learning and scalability

ABR connects Area 0 and Area 1, enabling inter-area routing

Verification commands

show ip ospf neighbor

show ip route ospf

(See screenshots in /screenshots/.)

Security Controls (ACL Policy)
Security Policy

User LANs may access the Head Office LAN

User LANs must not communicate directly with each other (segmentation / lateral movement prevention)

ICMP is permitted only where required for troubleshooting

All other traffic not explicitly permitted is denied by policy

Why Extended ACLs?

Extended ACLs were used because they can match source, destination, and protocol, allowing precise enforcement of segmentation requirements. They were applied close to the source to stop unauthorized traffic early and reduce unnecessary WAN utilization.

Verification commands

show access-lists (hit counters)

Ping tests (success + blocked cases)

Validation Results
OSPF

Neighbor relationships reached FULL state

Routes were dynamically learned (OSPF routes visible in routing table)

ACL Enforcement

Allowed pings succeeded:

LAN A → LAN B

LAN C → LAN B

Restricted pings failed:

LAN A → LAN C

LAN C → LAN A

ACL hit counters confirmed rule enforcement

(See /screenshots/ for proof.)

Files Included

/packet-tracer/ → Packet Tracer .pkt file

/configs/ → Router configurations

/screenshots/ → Verification evidence (OSPF + ACL + pings)

Key Takeaways

Built a scalable WAN routing design using multi-area OSPF

Implemented security segmentation using extended ACLs

Practiced validation discipline using neighbor checks, route inspection, and controlled testing