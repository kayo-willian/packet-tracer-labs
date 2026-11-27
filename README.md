# Networking Labs, Cisco Packet Tracer

<div align="center">

[![Leia em português](https://img.shields.io/badge/LEIA%20EM%20PORTUGU%C3%8AS-009C3B?style=for-the-badge)](pt-BR/README.md)
[![Technical documentation](https://img.shields.io/badge/TECHNICAL%20DOCS-1E293B?style=for-the-badge)](docs/README.md)

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square) ![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-0B3D91?style=flat-square) ![TCP/IP](https://img.shields.io/badge/TCP%2FIP-2563EB?style=flat-square) ![IPv4](https://img.shields.io/badge/IPv4-475569?style=flat-square) ![VLAN](https://img.shields.io/badge/VLAN-D97706?style=flat-square) ![DHCP](https://img.shields.io/badge/DHCP-0E7490?style=flat-square) ![DNS](https://img.shields.io/badge/DNS-0E7490?style=flat-square) ![OSPF](https://img.shields.io/badge/OSPF-2563EB?style=flat-square) ![NAT/PAT](https://img.shields.io/badge/NAT%2FPAT-475569?style=flat-square)
[![MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](LICENSE)

</div>

A growing collection of hands-on networking labs built in Cisco Packet
Tracer while learning networking fundamentals from the ground up.

Each lab documents the topology, the configuration steps, the problems I
ran into along the way, and what I actually learned from solving them,
not just the final working setup.

## About the documentation

My documentation style has evolved over time as I learned more, so newer
labs are naturally more detailed than the earliest ones. Each entry below
links straight to that lab’s notes, where you can see exactly what
level of detail it has.

[Lab files and additional simulations](docs/README.md)

> All 11 labs and the four supplementary OSPF records are available in full in English and Brazilian Portuguese. Simulations and evidence are shared.

## Labs

| # | Topic | Concepts | PT-BR |
|---|---|---|---|
| 01 | [Two Networks, One Router](docs/labs/01-two-networks-one-router/README.md) | Routing, default gateway, DHCP, subnetting | [PT-BR](pt-BR/docs/laboratorios/01-duas-redes-um-roteador/README.md) |
| 02 | [Three Networks, Two Routers](docs/labs/02-three-networks-two-routers/README.md) | Static routing, multiple routers, DHCP | [PT-BR](pt-BR/docs/laboratorios/02-tres-redes-dois-roteadores/README.md) |
| 03 | [Branch and Headquarters](docs/labs/03-interconnection-of-branch-with-central-server/README.md) | Inter-site communication, static routing, DHCP, client/server | [PT-BR](pt-BR/docs/laboratorios/03-interligacao-de-filial-e-matriz/README.md) |
| 04 | [DNS Server](docs/labs/04-dns-server/README.md) | DNS resolution, A record, static IP, HTTP service | [PT-BR](pt-BR/docs/laboratorios/04-servidor-dns/README.md) |
| 05 | [Subnetting, DNS and Web Server](docs/labs/05-subnetting-dns-and-web-server/README.md) | Fixed-length subnetting (/28), static IP, DNS, HTTP/Web service | [PT-BR](pt-BR/docs/laboratorios/05-sub-redes-dns-e-servidor-web/README.md) |
| 06 | [VLANs with Router on a Stick](docs/labs/06-vlan-router-on-a-stick/README.md) | VLAN, trunk, subinterfaces, dot1Q encapsulation | [PT-BR](pt-BR/docs/laboratorios/06-vlan-router-on-a-stick/README.md) |
| 07 | [TechNova Solutions](docs/labs/07-technova-solutions/README.md) | VLAN, subnetting, branch and HQ, inter-site communication, DHCP | [PT-BR](pt-BR/docs/laboratorios/07-technova-solutions/README.md) |
| 08 | [OSPF Across 4 Cities (Ring Topology)](docs/labs/08-ospf/README.md) | OSPF, VLAN, Router on a Stick, DHCP, ring topology, troubleshooting | [PT-BR](pt-BR/docs/laboratorios/08-ospf/README.md) |
| 09 | [OSPF Multi-Area Network Between Two Simulated Sites](docs/labs/09-ospf-multi-area-network-between-two-simulated-sites/README.md) | OSPF multi-area, Area 0, ABR, intra-area and inter-area routing, VLAN, Router on a Stick, DHCP, troubleshooting | [PT-BR](pt-BR/docs/laboratorios/09-rede-ospf-multiarea-entre-dois-locais-simulados/README.md) |
| 10 | [Network Address Translation (NAT)](docs/labs/10-nat/README.md) | Static NAT, Dynamic NAT, PAT, NAT Overload, ACL, NAT Pool | [PT-BR](pt-BR/docs/laboratorios/10-nat/README.md) |
| 11 | [Pará State OSPF Backbone (10-Site Ring Topology)](docs/labs/11-para-state-ospf-backbone/README.md) | OSPF single-area (10 routers), ring topology, VLAN, Router on a Stick, DHCP, NAT/PAT, default route redistribution, fault tolerance | [PT-BR](pt-BR/docs/laboratorios/11-backbone-ospf-do-para/README.md) |

## Additional documentation

[Learning roadmap](docs/learning-roadmap.md) · [Technical reference](docs/technical-reference.md)

## Planned projects

As I go deeper into networking, I plan to add larger challenges where I design the topology, addressing and architecture from a set of requirements.

## License

[MIT](LICENSE).
