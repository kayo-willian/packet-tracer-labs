# Lab 07 — TechNova Solutions, rede corporativa

[English](../../../../docs/labs/07-technova-solutions/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/07-technova-solutions.pkt) · [Laboratório anterior](../06-vlan-router-on-a-stick/README.md) · [Próximo laboratório](../08-ospf/README.md)

[Endereçamento IP](#endereçamento-ip) · [Configuração de VLANs](#configuração-de-vlans) · [Roteamento estático](#roteamento-estático) · [Diagnóstico](#diagnóstico) · [Verificação](#verificação)

## Visão geral

TechNova Solutions é um projeto prático de rede corporativa no Cisco Packet Tracer, desenvolvido para praticar segmentação por VLANs, roteamento inter-VLAN, DHCP, DNS, impressoras de rede e roteamento estático entre dois locais.

A rede conecta uma **filial no Rio de Janeiro** à **matriz em São Paulo** por meio de dois roteadores.

O projeto foi construído a partir dos requisitos, em vez de um plano de endereçamento predefinido. O endereçamento da rede, os IDs das VLANs, a configuração dos dispositivos e o roteamento foram definidos durante a implementação e depois verificados por diagnóstico e testes de conectividade.

---

## Objetivo

Os principais objetivos deste projeto foram:

- Construir uma rede corporativa segmentada usando VLANs.
- Separar departamentos e serviços de rede em redes lógicas diferentes.
- Configurar portas de acesso e enlaces trunk.
- Implementar Router on a Stick para roteamento inter-VLAN.
- Configurar DHCP para as VLANs.
- Implantar um servidor DNS na matriz em São Paulo.
- Configurar uma VLAN dedicada à impressora de rede.
- Conectar Rio de Janeiro e São Paulo por um enlace entre roteadores.
- Configurar rotas estáticas entre os dois locais.
- Verificar a conectividade de ponta a ponta entre VLANs e locais.
- Documentar erros de configuração e o processo de diagnóstico.

---

## Topologia de rede

![topologia](../../../../assets/images/07-technova-solutions/topology.png)

A topologia está dividida em dois locais:

```text
                    TECHNOVA SOLUTIONS

        RIO DE JANEIRO                 SÃO PAULO
             BRANCH                  HEADQUARTERS

        ┌──────────────┐             ┌──────────────┐
        │   Switch 0   │             │   Switch 1   │
        └──────┬───────┘             └──────┬───────┘
               │                            │
          End Devices                  End Devices
               │                            │
          Router 0 ─────────────────── Router 1
                   192.168.2.0/28
```

A conexão entre roteadores utiliza a rede de trânsito `192.168.2.0/28`.

```text
Router 0                         Router 1
192.168.2.1  ──────────────────  192.168.2.2
```

---

## Estrutura da empresa

### Rio de Janeiro — Filial

| VLAN | Departamento / Finalidade |
|---:|---|
| 10 | Suporte |
| 15 | Impressora |
| 20 | Vendas |

O switch do Rio de Janeiro utiliza portas de acesso para colocar os dispositivos finais em suas respectivas VLANs.

### São Paulo — Matriz

A matriz em São Paulo utiliza quatro VLANs:

| VLAN | Rede |
|---:|---|
| 30 | `192.168.3.0/28` |
| 35 | `192.168.3.16/28` |
| 40 | `192.168.3.32/28` |
| 50 | `192.168.3.48/28` |

---

## Endereçamento IP

### Rio de Janeiro

| VLAN | Rede | Gateway |
|---:|---|---|
| 10 | `192.168.1.0/28` | `192.168.1.1` |
| 15 | `192.168.1.16/28` | `192.168.1.17` |
| 20 | `192.168.1.32/28` | `192.168.1.33` |

### Enlace entre roteadores

| Dispositivo | Interface | Endereço |
|---|---|---|
| Router 0 | Gi0/1 | `192.168.2.1/28` |
| Router 1 | Gi0/1 | `192.168.2.2/28` |

### São Paulo

| VLAN | Rede | Gateway |
|---:|---|---|
| 30 | `192.168.3.0/28` | `192.168.3.1` |
| 35 | `192.168.3.16/28` | `192.168.3.17` |
| 40 | `192.168.3.32/28` | `192.168.3.33` |
| 50 | `192.168.3.48/28` | `192.168.3.49` |

---

## Configuração de VLANs

As VLANs foram criadas para separar logicamente departamentos e serviços de rede.

Exemplo do switch do Rio de Janeiro:

```cisco
vlan 10
name SUPPORT
exit

vlan 15
name PRINTER
exit

vlan 20
name SALES
exit
```

As atribuições de VLAN foram verificadas com:

```cisco
show vlan brief
```

O switch mostrou as portas de acesso esperadas atribuídas às VLANs 10, 15 e 20.

---

## Portas de acesso

Os dispositivos finais foram conectados por portas de acesso porque cada porta de acesso pertence a uma única VLAN.

Exemplo:

```cisco
interface range fastEthernet0/1-6
switchport mode access
switchport access vlan 10
exit
```

Impressora:

```cisco
interface fastEthernet0/7
switchport mode access
switchport access vlan 15
exit
```

Vendas:

```cisco
interface range fastEthernet0/8-13
switchport mode access
switchport access vlan 20
exit
```

Isso permite que múltiplas redes lógicas coexistam no mesmo switch físico.

---

## Configuração de trunk

A conexão entre o switch e o roteador foi configurada como trunk:

```cisco
interface gigabitEthernet0/1
switchport mode trunk
exit
```

O trunk transporta tráfego pertencente a múltiplas VLANs pelo mesmo enlace físico.

---

## Router on a Stick

Router 0 utiliza múltiplas subinterfaces na mesma interface física.

### VLAN 10

```cisco
interface GigabitEthernet0/0.10
encapsulation dot1q 10
ip address 192.168.1.1 255.255.255.240
exit
```

### VLAN 15

```cisco
interface GigabitEthernet0/0.15
encapsulation dot1q 15
ip address 192.168.1.17 255.255.255.240
exit
```

### VLAN 20

```cisco
interface GigabitEthernet0/0.20
encapsulation dot1q 20
ip address 192.168.1.33 255.255.255.240
exit
```

Router 1 segue o mesmo conceito de Router on a Stick para as VLANs 30, 35, 40 e 50.

A interface física transporta o tráfego das VLANs, enquanto as subinterfaces fornecem os gateways individuais de camada 3.

---

## Encapsulamento 802.1Q

O comando `encapsulation dot1q` associa uma subinterface do roteador a um ID de VLAN.

Por exemplo:

```cisco
encapsulation dot1q 20
```

significa que a subinterface trata o tráfego marcado para a VLAN 20.

Um dos problemas de configuração neste projeto ocorreu quando a subinterface da VLAN 20 estava sem seu encapsulamento 802.1Q. A configuração do endereço IP foi rejeitada até o encapsulamento ser configurado.

Isso ajudou a demonstrar que Router on a Stick depende da marcação da VLAN para determinar a qual rede lógica pertence um pacote.

---

## DHCP

DHCP foi configurado para as VLANs, de modo que os dispositivos finais pudessem receber automaticamente a configuração de rede.

O serviço DHCP fornece:

- Endereço IP
- Máscara de sub-rede
- Gateway padrão
- Informações do servidor DNS

Todos os PCs receberam endereços IP via DHCP com sucesso após a conclusão da configuração.

Um erro de digitação foi encontrado durante a configuração do DHCP e corrigido durante o diagnóstico.

---

## Servidor DNS

Um servidor DNS foi implantado na matriz em São Paulo.

O endereço configurado do servidor DNS é:

```text
192.168.3.19
```

O servidor fornece funcionalidade DNS centralizada e pode ser alcançado a partir dos locais da rede após a conclusão da configuração de roteamento.

---

## Impressora de rede

Uma VLAN dedicada à impressora foi criada no Rio de Janeiro:

```text
VLAN 15
Network: 192.168.1.16/28
Gateway: 192.168.1.17
```

A impressora está conectada a uma porta de acesso atribuída especificamente à VLAN 15.

Isso demonstra como dispositivos de infraestrutura também podem ser separados em sua própria rede lógica.

---

## Roteamento estático

Os dois locais comunicam-se pela rede de trânsito `192.168.2.0/28`.

```text
Rio de Janeiro                         São Paulo
Router 0                               Router 1
192.168.2.1 ───────────────────────── 192.168.2.2
```

Rotas estáticas foram configuradas nos dois roteadores para que cada lado pudesse alcançar as redes VLAN remotas.

### Router 0 — Rio de Janeiro

As redes de São Paulo são alcançadas por meio do Router 1:

```cisco
ip route 192.168.3.0 255.255.255.240 192.168.2.2
ip route 192.168.3.16 255.255.255.240 192.168.2.2
ip route 192.168.3.32 255.255.255.240 192.168.2.2
ip route 192.168.3.48 255.255.255.240 192.168.2.2
```

### Router 1 — São Paulo

As redes do Rio de Janeiro são alcançadas por meio do Router 0:

```cisco
ip route 192.168.1.0 255.255.255.240 192.168.2.1
ip route 192.168.1.16 255.255.255.240 192.168.2.1
ip route 192.168.1.32 255.255.255.240 192.168.2.1
```

As tabelas de roteamento foram verificadas com:

```cisco
show ip route
```

As rotas estáticas apareceram com a designação `S`.

---

## Diagnóstico

Este projeto não foi construído sem erros. Vários erros de configuração ocorreram durante a implementação e foram corrigidos durante o diagnóstico.

### Comando de VLAN incorreto

Um comando de VLAN foi inicialmente digitado sem o espaço obrigatório:

```text
vlan10
```

O switch rejeitou o comando.

Ele foi corrigido para:

```text
vlan 10
```

### Erro de digitação no modo de acesso

O comando a seguir continha um erro de digitação:

```text
switchport mode acess
```

Ele foi corrigido para:

```text
switchport mode access
```

### Comando switchport incompleto

Outra tentativa de configuração utilizou:

```text
switch access vlan 20
```

O comando correto é:

```text
switchport access vlan 20
```

### Encapsulamento 802.1Q ausente

A subinterface do roteador para a VLAN 20 inicialmente não tinha:

```cisco
encapsulation dot1q 20
```

O roteador rejeitou a configuração IP subsequente.

Depois de adicionar o encapsulamento, a subinterface pôde ser configurada corretamente.

### Comando DHCP incorreto

Um comando DHCP foi inicialmente digitado com um erro:

```text
ip dchp pool VLAN20
```

O comando foi corrigido para a sintaxe DHCP apropriada.

### Próximo salto incorreto na rota estática

Uma rota foi inicialmente configurada usando o próprio IP do roteador local como próximo salto.

O roteador retornou:

```text
%Invalid next hop address (it's this router)
```

A rota foi corrigida para usar o roteador vizinho:

```cisco
ip route 192.168.3.0 255.255.255.240 192.168.2.2
```

Isso reforçou a diferença entre o endereço próprio de um roteador e o endereço do roteador do próximo salto.

---

## Verificação

Os comandos Cisco IOS a seguir foram usados durante a implementação:

```cisco
show vlan brief
```

Utilizado para verificar a criação de VLANs e atribuições de portas.

```cisco
show ip interface brief
```

Utilizado para verificar interfaces e subinterfaces dos roteadores.

```cisco
show ip route
```

Utilizado para verificar redes conectadas e rotas estáticas.

A conectividade também foi testada a partir dos PCs com ping ICMP.

A rede final foi verificada com sucesso:

- Os PCs receberam endereços IP via DHCP.
- Os dispositivos comunicaram-se dentro de suas redes.
- A comunicação inter-VLAN funcionou por meio de Router on a Stick.
- A filial do Rio de Janeiro comunicou-se com a matriz em São Paulo.
- As redes VLAN remotas eram alcançáveis pelas rotas estáticas.
- O servidor DNS era alcançável.
- A impressora de rede estava conectada à sua VLAN dedicada.

As saídas individuais de ping não foram guardadas na documentação do projeto, portanto não são afirmados aqui valores específicos de perda de pacotes ou latência.

---

## Arquitetura final

```text
                         TECHNOVA SOLUTIONS

                    ┌────────────────────────┐
                    │     RIO DE JANEIRO     │
                    │         BRANCH         │
                    │                        │
                    │ VLAN 10 — SUPPORT      │
                    │ VLAN 15 — PRINTER      │
                    │ VLAN 20 — SALES        │
                    │                        │
                    │        Switch          │
                    │           │            │
                    │        Router 0        │
                    └───────────┬────────────┘
                                │
                         192.168.2.0/28
                                │
                    ┌───────────┴────────────┐
                    │        Router 1        │
                    │           │            │
                    │         Switch         │
                    │                        │
                    │ VLAN 30                │
                    │ VLAN 35                │
                    │ VLAN 40                │
                    │ VLAN 50                │
                    │                        │
                    │ DNS — 192.168.3.19     │
                    │                        │
                    │      SÃO PAULO         │
                    │     HEADQUARTERS       │
                    └────────────────────────┘
```

---

## O que aprendi

Este projeto reuniu vários conceitos de redes que haviam sido praticados separadamente.

Aprendi como a segmentação por VLANs pode separar departamentos e serviços, ainda utilizando a mesma infraestrutura física de comutação.

Também compreendi melhor a relação entre:

- Portas de acesso
- Portas trunk
- IDs de VLAN
- Marcação 802.1Q
- Subinterfaces do roteador
- Roteamento inter-VLAN

O processo de diagnóstico tornou Router on a Stick muito mais claro, pois a marcação de VLAN deixou de ser apenas um comando para memorizar. Tornou-se parte da compreensão de como o roteador identifica tráfego pertencente a cada rede lógica.

O roteamento estático também exigiu entender que todo roteador precisa ter um caminho para as redes remotas e que o próximo salto deve ser o roteador vizinho.

O projeto reforçou a importância de comandos de verificação como:

```cisco
show vlan brief
show ip interface brief
show ip route
```

Em vez de presumir que uma configuração funcionava, esses comandos forneciam evidências diretas do que os dispositivos conheciam sobre a rede.

---

## Resultado final

A rede corporativa TechNova Solutions foi implementada com sucesso no Cisco Packet Tracer.

A rede final fornece:

- Segmentação baseada em VLANs
- Configuração de portas de acesso e trunk
- Router on a Stick
- Encapsulamento 802.1Q
- Roteamento inter-VLAN
- DHCP
- DNS
- Conectividade da impressora de rede
- Roteamento estático
- Comunicação entre Rio de Janeiro e São Paulo
- Testes de conectividade de ponta a ponta
- Diagnóstico prático de Cisco IOS

O projeto representa a transição de exercícios isolados de redes para uma arquitetura maior de rede com múltiplos locais, construída a partir de requisitos e testada por meio de implementação prática.

---

## Tecnologias e conceitos

```text
Cisco Packet Tracer
Cisco IOS
IPv4
Subnetting
VLAN
802.1Q
Access Ports
Trunk Ports
Router on a Stick
Inter-VLAN Routing
Static Routing
DHCP
DNS
ICMP
Network Printers
Network Troubleshooting
```
