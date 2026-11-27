# Lab 11 — Backbone OSPF do Pará (topologia em anel com 10 locais + acesso à Internet via NAT)

[English](../../../../docs/labs/11-para-state-ospf-backbone/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/11-para-state-ospf-backbone.pkt) · [Laboratório anterior](../10-nat/README.md)

[Guia de cabeamento](#guia-de-cabeamento) · [Endereçamento IP](#plano-de-endereçamento-ip-24) · [Configuração OSPF](#configuração-ospf-área-0-todos-os-10-roteadores) · [Acesso à Internet via PAT](#bônus-acesso-à-internet-via-nat-pat) · [Erros e correções](#erros-e-correções)

## Visão geral

![Diagrama da topologia do backbone](../../../../assets/images/11-para-state-ospf-backbone/topology-backbone.png)

Este laboratório simula um backbone corporativo estadual interligando **10 locais** no estado do Pará (Belém, Castanhal, Paragominas, Marabá, Redenção, Altamira, Itaituba, Santarém, Óbidos e Oriximiná), construído no Cisco Packet Tracer como parte da minha formação em Administrador de Redes (SENAC).

A missão foi dividida em quatro etapas:

1. **Cabeamento físico** — conectar os 10 roteadores em **topologia de anel**, com cada local também conectado ao seu switch de acesso local.
2. **Configuração básica** — aplicar VLANs, trunking, subinterfaces Router on a Stick e DHCP por local (fornecidos como script base, ainda sem roteamento).
3. **Roteamento dinâmico** — ativar **OSPF (área 0)** nos 10 roteadores para que todos os locais possam alcançar os demais, com as interfaces LAN definidas como passivas.
4. **Borda de Internet (bônus)** — transformar o roteador de Belém (R1) no gateway de Internet de todo o estado utilizando **NAT/PAT**, conectado a um roteador ISP simulado.

Um "teste de caos" valida a convergência do OSPF: enquanto um ping contínuo é executado de Belém para Santarém, o enlace de Castanhal é desativado, e o OSPF recalcula o caminho em segundos.

## Topologia

- 10 locais, cada um com **1 roteador + 1 switch de acesso + 1 PC**, em um anel físico:

```
R1(Belém) - R2(Castanhal) - R3(Paragominas) - R4(Marabá) - R5(Redenção) -
R6(Altamira) - R7(Itaituba) - R8(Santarém) - R9(Óbidos) - R10(Oriximiná) - back to R1
```

- Cada roteador utiliza:
  - `Gig0/0` (com uma subinterface dot1Q) → conectado ao switch de acesso local (LAN/VLAN)
  - `Gig0/1` → enlace WAN para o **próximo** local no anel
  - `Gig0/2` → enlace WAN para o local **anterior** no anel
- Borda de Internet (bônus): `R1 (Belém)` recebe um módulo serial WIC e conecta-se por um cabo serial a um roteador `ISP_PROVEDOR`, ao qual está conectado um servidor (`8.8.8.8`).

## Guia de cabeamento

| Origem | Porta de origem | → | Porta de destino | Destino |
|---|---|---|---|---|
| R1 (Belém) | Gig0/1 | → | Gig0/2 | R2 (Castanhal) |
| R2 (Castanhal) | Gig0/1 | → | Gig0/2 | R3 (Paragominas) |
| R3 (Paragominas) | Gig0/1 | → | Gig0/2 | R4 (Marabá) |
| R4 (Marabá) | Gig0/1 | → | Gig0/2 | R5 (Redenção) |
| R5 (Redenção) | Gig0/1 | → | Gig0/2 | R6 (Altamira) |
| R6 (Altamira) | Gig0/1 | → | Gig0/2 | R7 (Itaituba) |
| R7 (Itaituba) | Gig0/1 | → | Gig0/2 | R8 (Santarém) |
| R8 (Santarém) | Gig0/1 | → | Gig0/2 | R9 (Óbidos) |
| R9 (Óbidos) | Gig0/1 | → | Gig0/2 | R10 (Oriximiná) |
| R10 (Oriximiná) | Gig0/1 | → | Gig0/2 | R1 (Belém) |

A `Gig0/0` de cada roteador conecta-se ao seu próprio switch local.

## Plano de endereçamento IP (/24)

> ⚠️ **Correção aplicada:** a folha original da atividade continha um erro de digitação no enlace R9↔R10, indicando `172.16.910.9` / `172.16.910.10` (não é uma rede /24 válida — "910" não é um octeto válido). A rede correta é **`172.16.90.0/24`**, utilizada abaixo. Isso está refletido em todos os scripts deste documento.

| Roteador | Subinterface LAN (gateway) | IP WAN 1 (Gig0/1) | IP WAN 2 (Gig0/2) |
|---|---|---|---|
| R1 (Belém) | Gig0/0.10 – 192.168.10.1 | 172.16.12.1 | 172.16.101.1 |
| R2 (Castanhal) | Gig0/0.20 – 192.168.20.1 | 172.16.23.2 | 172.16.12.2 |
| R3 (Paragominas) | Gig0/0.30 – 192.168.30.1 | 172.16.34.3 | 172.16.23.3 |
| R4 (Marabá) | Gig0/0.40 – 192.168.40.1 | 172.16.45.4 | 172.16.34.4 |
| R5 (Redenção) | Gig0/0.50 – 192.168.50.1 | 172.16.56.5 | 172.16.45.5 |
| R6 (Altamira) | Gig0/0.60 – 192.168.60.1 | 172.16.67.6 | 172.16.56.6 |
| R7 (Itaituba) | Gig0/0.70 – 192.168.70.1 | 172.16.78.7 | 172.16.67.7 |
| R8 (Santarém) | Gig0/0.80 – 192.168.80.1 | 172.16.89.8 | 172.16.78.8 |
| R9 (Óbidos) | Gig0/0.90 – 192.168.90.1 | **172.16.90.9** | 172.16.89.9 |
| R10 (Oriximiná) | Gig0/0.100 – 192.168.100.1 | 172.16.101.10 | **172.16.90.10** |

## Scripts de configuração básica (VLAN, trunk, IP, DHCP)

Esses scripts foram aplicados primeiro em cada local, antes de qualquer protocolo de roteamento — apenas ativam VLANs, trunking, IPs de interfaces e pools DHCP.

### R1 (Belém) + Switch 1

```
! SWITCH 1
enable
configure terminal
vlan 10
 name BELEM
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 1
enable
configure terminal
interface gig0/1
 ip address 172.16.12.1 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.101.1 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.10.1
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.254
end
```

### R2 (Castanhal) + Switch 2

```
! SWITCH 2
enable
configure terminal
vlan 20
 name CASTANHAL
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 20
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 2
enable
configure terminal
interface gig0/1
 ip address 172.16.23.2 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.12.2 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.20.1
ip dhcp pool VLAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.10.254
end
```

### R3 (Paragominas) + Switch 3

```
! SWITCH 3
enable
configure terminal
vlan 30
 name PARAGOMINAS
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 30
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 3
enable
configure terminal
interface gig0/1
 ip address 172.16.34.3 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.23.3 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.30.1
ip dhcp pool VLAN30
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.10.254
end
```

### R4 (Marabá) + Switch 4

```
! SWITCH 4
enable
configure terminal
vlan 40
 name MARABA
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 40
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 4
enable
configure terminal
interface gig0/1
 ip address 172.16.45.4 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.34.4 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.40.1
ip dhcp pool VLAN40
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 192.168.10.254
end
```

### R5 (Redenção) + Switch 5

```
! SWITCH 5
enable
configure terminal
vlan 50
 name REDENCAO
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 50
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 5
enable
configure terminal
interface gig0/1
 ip address 172.16.56.5 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.45.5 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.50.1
ip dhcp pool VLAN50
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
 dns-server 192.168.10.254
end
```

### R6 (Altamira) + Switch 6

```
! SWITCH 6
enable
configure terminal
vlan 60
 name ALTAMIRA
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 60
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 6
enable
configure terminal
interface gig0/1
 ip address 172.16.67.6 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.56.6 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.60.1
ip dhcp pool VLAN60
 network 192.168.60.0 255.255.255.0
 default-router 192.168.60.1
 dns-server 192.168.10.254
end
```

### R7 (Itaituba) + Switch 7

```
! SWITCH 7
enable
configure terminal
vlan 70
 name ITAITUBA
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 70
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 7
enable
configure terminal
interface gig0/1
 ip address 172.16.78.7 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.67.7 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.70
 encapsulation dot1Q 70
 ip address 192.168.70.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.70.1
ip dhcp pool VLAN70
 network 192.168.70.0 255.255.255.0
 default-router 192.168.70.1
 dns-server 192.168.10.254
end
```

### R8 (Santarém) + Switch 8

```
! SWITCH 8
enable
configure terminal
vlan 80
 name SANTAREM
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 80
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 8
enable
configure terminal
interface gig0/1
 ip address 172.16.89.8 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.78.8 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.80
 encapsulation dot1Q 80
 ip address 192.168.80.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.80.1
ip dhcp pool VLAN80
 network 192.168.80.0 255.255.255.0
 default-router 192.168.80.1
 dns-server 192.168.10.254
end
```

### R9 (Óbidos) + Switch 9

> Corrigido: `Gig0/1` utiliza `172.16.90.9/24` (a folha original continha o inválido `172.16.910.9`).

```
! SWITCH 9
enable
configure terminal
vlan 90
 name OBIDOS
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 90
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 9
enable
configure terminal
interface gig0/1
 ip address 172.16.90.9 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.89.9 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.90
 encapsulation dot1Q 90
 ip address 192.168.90.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.90.1
ip dhcp pool VLAN90
 network 192.168.90.0 255.255.255.0
 default-router 192.168.90.1
 dns-server 192.168.10.254
end
```

### R10 (Oriximiná) + Switch 10

> Corrigido: `Gig0/2` utiliza `172.16.90.10/24` (a folha original continha o inválido `172.16.910.10`).

```
! SWITCH 10
enable
configure terminal
vlan 100
 name ORIXIMINA
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 100
 exit
interface gig0/1
 switchport mode trunk
 exit

! ROUTER 10
enable
configure terminal
interface gig0/1
 ip address 172.16.101.10 255.255.255.0
 no shutdown
 exit
interface gig0/2
 ip address 172.16.90.10 255.255.255.0
 no shutdown
 exit
interface gig0/0
 no shutdown
 exit
interface gig0/0.100
 encapsulation dot1Q 100
 ip address 192.168.100.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.100.1
ip dhcp pool VLAN100
 network 192.168.100.0 255.255.255.0
 default-router 192.168.100.1
 dns-server 192.168.10.254
end
```

## Configuração OSPF (área 0, todos os 10 roteadores)

Com os scripts base aplicados em todos os locais, o anel está ativo, mas cada local está isolado — o roteamento ainda não foi configurado. A missão era habilitar **OSPF na área 0** em cada roteador, anunciando a LAN e ambas as redes WAN, e manter a subinterface LAN **passiva** (sem enviar pacotes Hello OSPF à VLAN de usuários finais).

Padrão geral utilizado em cada roteador:

```
router ospf 1
 network [LAN_NETWORK] 0.0.0.255 area 0
 network [WAN1_NETWORK] 0.0.0.255 area 0
 network [WAN2_NETWORK] 0.0.0.255 area 0
 passive-interface gig0/0.XX
```

Aplicado por roteador:

```
! R1 (Belém)
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
 network 172.16.101.0 0.0.0.255 area 0
 passive-interface gig0/0.10

! R2 (Castanhal)
router ospf 1
 network 192.168.20.0 0.0.0.255 area 0
 network 172.16.23.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
 passive-interface gig0/0.20

! R3 (Paragominas)
router ospf 1
 network 192.168.30.0 0.0.0.255 area 0
 network 172.16.34.0 0.0.0.255 area 0
 network 172.16.23.0 0.0.0.255 area 0
 passive-interface gig0/0.30

! R4 (Marabá)
router ospf 1
 network 192.168.40.0 0.0.0.255 area 0
 network 172.16.45.0 0.0.0.255 area 0
 network 172.16.34.0 0.0.0.255 area 0
 passive-interface gig0/0.40

! R5 (Redenção)
router ospf 1
 network 192.168.50.0 0.0.0.255 area 0
 network 172.16.56.0 0.0.0.255 area 0
 network 172.16.45.0 0.0.0.255 area 0
 passive-interface gig0/0.50

! R6 (Altamira)
router ospf 1
 network 192.168.60.0 0.0.0.255 area 0
 network 172.16.67.0 0.0.0.255 area 0
 network 172.16.56.0 0.0.0.255 area 0
 passive-interface gig0/0.60

! R7 (Itaituba)
router ospf 1
 network 192.168.70.0 0.0.0.255 area 0
 network 172.16.78.0 0.0.0.255 area 0
 network 172.16.67.0 0.0.0.255 area 0
 passive-interface gig0/0.70

! R8 (Santarém)
router ospf 1
 network 192.168.80.0 0.0.0.255 area 0
 network 172.16.89.0 0.0.0.255 area 0
 network 172.16.78.0 0.0.0.255 area 0
 passive-interface gig0/0.80

! R9 (Óbidos)
router ospf 1
 network 192.168.90.0 0.0.0.255 area 0
 network 172.16.90.0 0.0.0.255 area 0
 network 172.16.89.0 0.0.0.255 area 0
 passive-interface gig0/0.90

! R10 (Oriximiná)
router ospf 1
 network 192.168.100.0 0.0.0.255 area 0
 network 172.16.101.0 0.0.0.255 area 0
 network 172.16.90.0 0.0.0.255 area 0
 passive-interface gig0/0.100
```

### Teste de caos (validação de alta disponibilidade)

1. No PC de Belém, iniciar um ping contínuo para o PC de Santarém: `ping -t [Santarém PC IP]`.
2. Em R2 (Castanhal), desativar o enlace em direção a Belém: `interface gig0/2` → `shutdown`.
3. Observar alguns pings perdidos enquanto o OSPF recalcula, então o tráfego retorna automaticamente pelo caminho alternativo no anel (via R10 → R9 → R8) — sem intervenção manual.

## Bônus: acesso à Internet via NAT (PAT)

Para fornecer acesso à Internet a todo o estado, um módulo serial `HWIC-2T` foi adicionado ao R1 (Belém) e a um novo roteador `ISP_PROVEDOR`, conectados por um cabo serial, com um servidor (`8.8.8.8`) conectado ao lado do ISP.

### Script do roteador ISP

```
enable
configure terminal
hostname ISP_PROVEDOR
interface serial 0/0/0
 ip address 200.100.50.2 255.255.255.252
 clock rate 64000
 no shutdown
 exit
interface gigabitEthernet 0/0
 ip address 8.8.8.1 255.255.255.0
 no shutdown
 exit
end
```

### R1 (Belém) — configuração da borda de Internet

```
enable
configure terminal
interface serial 0/0/0
 ip address 200.100.50.1 255.255.255.252
 no shutdown
 exit

! Default route toward the ISP
ip route 0.0.0.0 0.0.0.0 200.100.50.2

! Access-list permitting the internal networks (state backbone) to be NATed
access-list 1 permit 192.168.0.0 0.0.255.255
access-list 1 permit 172.16.0.0 0.0.255.255

! NAT overload (PAT) on the outside (Internet-facing) interface
ip nat inside source list 1 interface serial 0/0/0 overload

! Mark inside vs outside interfaces
interface gig0/1
 ip nat inside
 exit
interface gig0/2
 ip nat inside
 exit
interface gig0/0
 ip nat inside
 exit
interface serial 0/0/0
 ip nat outside
 exit

! Inject the default route into OSPF so every site learns the Internet path
router ospf 1
 default-information originate
end
```

### Teste de Internet

A partir do PC de Santarém, fazer ping em `8.8.8.8` — o pacote atravessa o backbone OSPF até Belém, sofre tradução NAT (PAT) na interface serial de R1 e alcança o servidor ISP simulado.

## Comandos de verificação utilizados

| Comando | Finalidade |
|---|---|
| `show ip ospf neighbor` | Confirma a adjacência OSPF (estado FULL) com os roteadores vizinhos no anel |
| `show ip route` | Confirma que cada sub-rede de VLAN/local é aprendida via OSPF (`O`), além da rota padrão (`O*E2`) após o bônus de NAT |
| `show ip interface brief` | Confirma que todas as interfaces físicas/lógicas estão up/up com os IPs corretos |
| `show ip nat translations` | Confirma traduções PAT em R1 durante os testes de acesso à Internet |
| `ping` (a partir do PC de cada local) | Teste de alcance de ponta a ponta entre VLANs por todo o estado |

## Erros e correções

| Problema | Original (incorreto) | Corrigido | Onde |
|---|---|---|---|
| Rede /24 inválida no enlace R9↔R10 | `172.16.910.9` / `172.16.910.10` | `172.16.90.9` / `172.16.90.10` | R9 Gig0/1, R10 Gig0/2, scripts base e instruções `network` do OSPF |

## Habilidades praticadas

- Criação de VLANs e atribuição de portas de acesso em switches Cisco
- Trunking 802.1Q entre switch e roteador
- Router on a Stick (subinterfaces) para roteamento inter-VLAN
- Configuração de pools DHCP no Cisco IOS
- Projeto e configuração de OSPF de área única (área 0) em topologia de anel com 10 roteadores
- Interfaces passivas OSPF para evitar pacotes Hello desnecessários em direção às VLANs de usuários finais
- Roteamento padrão estático + `default-information originate` para distribuir uma rota de Internet via OSPF
- NAT Overload (PAT) com ACLs padrão para fornecer acesso compartilhado à Internet a todo um domínio roteado
- Validação de tolerância a falhas em topologia de anel (falha de enlace + reconvergência automática do OSPF)
