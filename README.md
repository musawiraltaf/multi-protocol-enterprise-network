# Multi-Protocol Enterprise Network

Cisco Packet Tracer enterprise network simulation using VLSM, OSPF, EIGRP, RIP, route redistribution, DHCP, Web/DNS/Mail services, ACLs, and NAT.

## Overview

This project implements a multi-block Computer Networks topology in Cisco Packet Tracer. The network is divided into multiple routing domains and then connected using redistribution at boundary routers. It also includes centralized DHCP, DNS-based web access, mail service configuration, web-access restrictions using ACLs, and NAT overload for a private network.

## Project Metadata

| Field | Details |
| --- | --- |
| Submitted by | Musawir Altaf |
| Roll Number | 24I-2134 |
| Course | Computer Networks |
| Project | Cisco Packet Tracer Multi-Protocol Network |
| Public IP Assigned | 105.87.240.225 |
| Private/NAT IP Assigned | 94.240.210.10 |
| Submission Deadline | 1st May 2026 |

## Main Features

- VLSM-based addressing plan for Networks A-K
- OSPF Area 1 routing domain
- EIGRP AS 5 routing domain
- OSPF Area 2 routing domain
- RIP v2 routing domain
- Route redistribution at boundary routers
- Centralized DHCP server with `ip helper-address`
- Web Server and DNS record for `cnet.com`
- Mail Server using SMTP/POP3
- Extended ACLs to block selected HTTP/HTTPS access
- NAT overload on Router20 for Network J
- End-to-end verification using routing tables, pings, service tests, and NAT translations

## Topology

![Complete labelled topology](topology/topology.png)

## Repository Structure

```text
multi-protocol-enterprise-network/
├── README.md
├── packet-tracer/
│   └── final-topology.pkt
├── topology/
│   ├── topology.png
│   ├── addressing-table.md
│   └── routing-domains.md
├── configs/
│   ├── routers/
│   ├── security/
│   └── servers/
├── verification/
├── troubleshooting/
├── evidence/
│   └── screenshots/
└── docs/
    ├── final-project-report.pdf
    └── project-requirements-summary.md
```

## Routing Design

| Routing Block | Routers | Purpose |
|---|---|---|
| OSPF Area 1 | Router6, Router3, Router0, Router4, Router5 | Networks A, B, C and first block routing |
| EIGRP AS 5 | Router5, Router8, Router9, Router10, Router11, Router12, Router13 | Central routing block for Networks D, E, F |
| OSPF Area 2 | Router13, Router14, Router15, Router16, Router21 | Right-side routing block for Networks G, H, I |
| RIP v2 | Router21, Router17, Router18, Router19, Router20 | Bottom routing block for Networks J and K |

## Boundary Routers

| Boundary Router | Connected Domains | Purpose |
|---|---|---|
| Router5 | OSPF Area 1 <-> EIGRP AS 5 | Allows first block to reach EIGRP block |
| Router13 | EIGRP AS 5 <-> OSPF Area 2 | Allows EIGRP block to reach OSPF Area 2 |
| Router21 | OSPF Area 2 <-> RIP v2 | Allows right-side block to reach RIP block |

## Services

| Service | Address / Domain | Notes |
|---|---|---|
| DHCP Server | `105.8.0.10` | Central DHCP server in Network K |
| Web/DNS Server | `105.10.0.10` | Hosts BlackBird web page and DNS record |
| DNS Record | `cnet.com -> 105.10.0.10` | Used for browser-based web testing |
| Mail Server | `105.12.0.10`, domain `cnet.com` | SMTP/POP3 mail accounts for first-block hosts |

## Security Controls

- Router20 performs NAT overload for Network J.
- Network J uses private/NAT-side network `94.240.0.0/16`.
- A selected PC in Network A is blocked from accessing the Web Server.
- All hosts in Network D are blocked from accessing the Web Server.
- ACLs permit other IP traffic after denying HTTP/HTTPS traffic to the Web Server.

## How to Open

1. Open `packet-tracer/final-topology.pkt` in Cisco Packet Tracer.
2. Use files in `configs/routers/` to review router implementation.
3. Use `verification/verification-commands.md` to re-check routing, DHCP, NAT, ACL, DNS, web, and mail behavior.
4. Read `docs/final-project-report.pdf` for the full report and screenshots.

## Skills Demonstrated

Cisco Packet Tracer, VLSM, OSPF, EIGRP, RIP v2, route redistribution, DHCP relay, NAT overload, ACLs, DNS, Web Server configuration, Mail Server configuration, end-to-end testing, and network documentation.

## Note

This repository contains my Computer Networks final project implementation and public-safe documentation. The original instructor task sheet is not included; a requirements summary is provided instead.
