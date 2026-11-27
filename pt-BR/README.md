# Laboratórios de redes — Cisco Packet Tracer

<div align="center">

[![Read in English](https://img.shields.io/badge/READ%20IN%20ENGLISH-0B3D91?style=for-the-badge)](../README.md)
[![Documentação técnica](https://img.shields.io/badge/DOCUMENTA%C3%87%C3%83O%20T%C3%89CNICA-1E293B?style=for-the-badge)](docs/README.md)

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square) ![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-0B3D91?style=flat-square) ![TCP/IP](https://img.shields.io/badge/TCP%2FIP-2563EB?style=flat-square) ![IPv4](https://img.shields.io/badge/IPv4-475569?style=flat-square) ![VLAN](https://img.shields.io/badge/VLAN-D97706?style=flat-square) ![DHCP](https://img.shields.io/badge/DHCP-0E7490?style=flat-square) ![DNS](https://img.shields.io/badge/DNS-0E7490?style=flat-square) ![OSPF](https://img.shields.io/badge/OSPF-2563EB?style=flat-square) ![NAT/PAT](https://img.shields.io/badge/NAT%2FPAT-475569?style=flat-square)
[![MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-2563EB?style=flat-square)](../LICENSE)

</div>

Uma coleção crescente de laboratórios práticos de redes feitos no Cisco Packet
Tracer enquanto aprendo os fundamentos de redes desde o início.

Cada laboratório documenta a topologia, os passos de configuração, os problemas que
encontrei ao longo do caminho e o que realmente aprendi ao resolvê-los,
não apenas a configuração final funcionando.

## Sobre a documentação

Meu estilo de documentação evoluiu ao longo do aprendizado, por isso os laboratórios
mais recentes são naturalmente mais detalhados que os primeiros. Cada entrada abaixo
leva diretamente às anotações do laboratório, onde é possível conferir exatamente
seu nível de detalhe.

[Arquivos dos laboratórios e simulações adicionais](docs/README.md)

> Os 11 laboratórios e os quatro registros complementares de OSPF estão disponíveis integralmente em inglês e português brasileiro. As simulações e evidências são compartilhadas.

## Laboratórios

| # | Tema | Conceitos | EN |
|---|---|---|---|
| 01 | [Duas redes, um roteador](docs/laboratorios/01-duas-redes-um-roteador/README.md) | Roteamento, gateway padrão, DHCP, subdivisão de redes | [EN](../docs/labs/01-two-networks-one-router/README.md) |
| 02 | [Três redes, dois roteadores](docs/laboratorios/02-tres-redes-dois-roteadores/README.md) | Roteamento estático, múltiplos roteadores, DHCP | [EN](../docs/labs/02-three-networks-two-routers/README.md) |
| 03 | [Filial e matriz](docs/laboratorios/03-interligacao-de-filial-e-matriz/README.md) | Comunicação entre unidades, roteamento estático, DHCP, cliente/servidor | [EN](../docs/labs/03-interconnection-of-branch-with-central-server/README.md) |
| 04 | [Servidor DNS](docs/laboratorios/04-servidor-dns/README.md) | Resolução DNS, registro A, IP estático, serviço HTTP | [EN](../docs/labs/04-dns-server/README.md) |
| 05 | [Sub-redes, DNS e servidor web](docs/laboratorios/05-sub-redes-dns-e-servidor-web/README.md) | Sub-redes de tamanho fixo (/28), IP estático, DNS, serviço HTTP/web | [EN](../docs/labs/05-subnetting-dns-and-web-server/README.md) |
| 06 | [VLANs com Router on a Stick](docs/laboratorios/06-vlan-router-on-a-stick/README.md) | VLAN, trunk, subinterfaces, encapsulamento dot1Q | [EN](../docs/labs/06-vlan-router-on-a-stick/README.md) |
| 07 | [TechNova Solutions](docs/laboratorios/07-technova-solutions/README.md) | VLAN, sub-redes, filial e matriz, comunicação entre unidades, DHCP | [EN](../docs/labs/07-technova-solutions/README.md) |
| 08 | [OSPF entre 4 cidades (topologia em anel)](docs/laboratorios/08-ospf/README.md) | OSPF, VLAN, Router on a Stick, DHCP, topologia em anel, diagnóstico | [EN](../docs/labs/08-ospf/README.md) |
| 09 | [Rede OSPF multiárea entre dois locais simulados](docs/laboratorios/09-rede-ospf-multiarea-entre-dois-locais-simulados/README.md) | OSPF multiárea, área 0, ABR, roteamento intra-área e interárea, VLAN, Router on a Stick, DHCP, diagnóstico | [EN](../docs/labs/09-ospf-multi-area-network-between-two-simulated-sites/README.md) |
| 10 | [Tradução de endereços de rede (NAT)](docs/laboratorios/10-nat/README.md) | NAT estático, NAT dinâmico, PAT, NAT Overload, ACL, pool NAT | [EN](../docs/labs/10-nat/README.md) |
| 11 | [Backbone OSPF do Pará (topologia em anel com 10 locais)](docs/laboratorios/11-backbone-ospf-do-para/README.md) | OSPF de área única (10 roteadores), topologia em anel, VLAN, Router on a Stick, DHCP, NAT/PAT, redistribuição de rota padrão, tolerância a falhas | [EN](../docs/labs/11-para-state-ospf-backbone/README.md) |

## Documentação complementar

[Trilha de aprendizado](docs/trilha-de-aprendizado.md) · [Referência técnica](docs/referencia-tecnica.md)

## Projetos planejados

Conforme aprofundo meus estudos de redes, pretendo acrescentar desafios maiores, nos quais projeto a topologia, o endereçamento e a arquitetura a partir de um conjunto de requisitos.

## Licença

[MIT](../LICENSE).
