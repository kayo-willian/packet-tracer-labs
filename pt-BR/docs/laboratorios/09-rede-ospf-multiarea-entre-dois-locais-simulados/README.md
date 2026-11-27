# Lab 09 — Rede OSPF multiárea entre dois locais simulados

[English](../../../../docs/labs/09-ospf-multi-area-network-between-two-simulated-sites/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/09-ospf-multi-area-network-between-two-simulated-sites.pkt) · [Laboratório anterior](../08-ospf/README.md) · [Próximo laboratório](../10-nat/README.md)

[Projeto de áreas OSPF](#projeto-de-áreas-ospf) · [Configuração dos dispositivos](#configuração-dos-dispositivos) · [Verificação](#verificação) · [Registros originais de console](#registros-originais-de-console)

![Topologia de rede](../../../../assets/images/09-ospf-multi-area-network-between-two-simulated-sites/topology.png)

## Visão geral

Este laboratório simula uma pequena empresa com dois locais diferentes no estado do Pará, Brasil: Castanhal e Abaetetuba. Cada local possui seu próprio roteador, switch, VLAN e PC representando a rede de usuários locais. Os locais são conectados por quatro roteadores utilizando OSPF em um projeto multiárea.

A topologia foi construída intencionalmente em linha reta:

`PC -- Switch -- R1 -- R2 -- R3 -- R4 -- Switch -- PC`

Diferentemente de um projeto OSPF de área única, este laboratório separa a rede em três áreas OSPF. Castanhal fica na área 1, o enlace de backbone de R2 a R3 utiliza a área 0 e Abaetetuba fica na área 2. R2 e R3 atuam como roteadores de borda de área (ABRs), conectando as áreas que não são backbone à área 0.

O objetivo principal deste laboratório era compreender como o OSPF se comporta quando as rotas precisam cruzar limites de áreas, especialmente a diferença entre rotas `O` (OSPF intra-área) e `O IA` (OSPF interárea).

O laboratório também abordou:

- Criação de VLANs e configuração de portas de acesso/trunk em switches Cisco
- Router on a Stick utilizando subinterfaces 802.1Q
- Configuração de pools DHCP por local
- Configuração OSPF multiárea
- IDs de roteadores OSPF
- OSPF `passive-interface` nas subinterfaces voltadas à LAN
- ABRs e o backbone OSPF da área 0
- Verificação das adjacências de vizinhos OSPF
- Leitura da tabela de roteamento e identificação de `O` versus `O IA`
- Diagnóstico de erros de configuração IOS

## Topologia

A rede está dividida em três áreas OSPF.

- A área 1 contém R1 e a LAN de Castanhal.
- A área 0 é o backbone OSPF entre R2 e R3.
- A área 2 contém R4 e a LAN de Abaetetuba.
- R2 conecta a área 1 à área 0 e opera como ABR.
- R3 conecta a área 0 à área 2 e opera como ABR.

A topologia física é uma linha reta sem segmento multiacesso entre vários roteadores. Cada conexão ponto a ponto contém apenas dois roteadores.

### Local de Castanhal

A LAN de Castanhal utiliza VLAN 10 e está conectada a R1 por um enlace trunk. R1 utiliza a subinterface `GigabitEthernet0/0.10` como gateway padrão e servidor DHCP da LAN.

### Local de Abaetetuba

A LAN de Abaetetuba utiliza VLAN 20 e está conectada a R4 por um enlace trunk. R4 utiliza a subinterface `GigabitEthernet0/0.20` como gateway padrão e servidor DHCP da LAN.

### Disposição das áreas OSPF

```text
                    AREA 1                 AREA 0                 AREA 2

PC -- Switch -- R1 -------- R2 -------- R3 -------- R4 -- Switch -- PC
                |            |            |            |
           172.16.1.0/30  172.16.2.0/30  172.16.3.0/30
                              BACKBONE

           Castanhal LAN                                Abaetetuba LAN
           172.16.10.0/24                              172.16.20.0/24

                         ABR        ABR
```

## Tabela de endereçamento IP

### Redes LAN (VLANs)

| Local | VLAN | Nome | Rede | Gateway |
|------|------|------|---------|---------|
| Castanhal | 10 | CASTANHAL | 172.16.10.0/24 | 172.16.10.1 |
| Abaetetuba | 20 | ABAETETUBA | 172.16.20.0/24 | 172.16.20.1 |

### Enlaces ponto a ponto entre roteadores (/30)

| Enlace | Área | Rede | Roteador A | Roteador B |
|------|------|---------|----------|----------|
| R1 a R2 | Área 1 | 172.16.1.0/30 | R1 Gi0/1 .1 | R2 Gi0/0 .2 |
| R2 a R3 | Área 0 | 172.16.2.0/30 | R2 Gi0/1 .1 | R3 Gi0/0 .2 |
| R3 a R4 | Área 2 | 172.16.3.0/30 | R3 Gi0/1 .1 | R4 Gi0/1 .2 |

### Endereçamento das interfaces

| Roteador | Interface | Endereço IP | Área | Finalidade |
|--------|-----------|------------|------|---------|
| R1 | Gi0/0.10 | 172.16.10.1/24 | Área 1 | Gateway da VLAN de Castanhal |
| R1 | Gi0/1 | 172.16.1.1/30 | Área 1 | R1 a R2 |
| R2 | Gi0/0 | 172.16.1.2/30 | Área 1 | R2 a R1 |
| R2 | Gi0/1 | 172.16.2.1/30 | Área 0 | R2 a R3 |
| R3 | Gi0/0 | 172.16.2.2/30 | Área 0 | R3 a R2 |
| R3 | Gi0/1 | 172.16.3.1/30 | Área 2 | R3 a R4 |
| R4 | Gi0/1 | 172.16.3.2/30 | Área 2 | R4 a R3 |
| R4 | Gi0/0.20 | 172.16.20.1/24 | Área 2 | Gateway da VLAN de Abaetetuba |

### Endereçamento dos PCs

| PC | Endereço IP | Gateway padrão |
|----|------------|-----------------|
| PC Castanhal | 172.16.10.2 | 172.16.10.1 |
| PC Abaetetuba | 172.16.20.2 | 172.16.20.1 |

## Projeto de áreas OSPF

O projeto OSPF utiliza o ID de processo `1` nos quatro roteadores.

| Roteador | ID do roteador | Área 1 | Área 0 | Área 2 | Função |
|--------|-----------|--------|--------|--------|------|
| R1 | 1.1.1.1 | Sim | Não | Não | Roteador interno |
| R2 | 2.2.2.2 | Sim | Sim | Não | ABR |
| R3 | 3.3.3.3 | Não | Sim | Sim | ABR |
| R4 | 4.4.4.4 | Não | Não | Sim | Roteador interno |

O princípio importante do projeto é que a área 0 fornece o backbone entre as áreas 1 e 2. R2 e R3 são ABRs porque cada um possui interfaces participantes da área 0 e de outra área OSPF.

## Configuração dos dispositivos

Todos os roteadores utilizados neste laboratório são Cisco 2911 e os switches são Cisco 2960-24TT.

### Switch01, Castanhal

```text
Switch>enable
Switch#conf t
Switch(config)#vlan 10
Switch(config-vlan)#name CASTANHAL
Switch(config-vlan)#exit
Switch(config)#interface fa0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 10
Switch(config-if)#exit
Switch(config)#interface gig0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#exit
```

### Router01, Castanhal

```text
Router>enable
Router#conf t
Router(config)#interface gig0/0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface gig0/0.10
Router(config-subif)#encapsulation dot1Q 10
Router(config-subif)#ip address 172.16.10.1 255.255.255.0
Router(config-subif)#exit
Router(config)#ip dhcp excluded-address 172.16.10.1
Router(config)#ip dhcp pool POOL_CASTANHAL
Router(dhcp-config)#network 172.16.10.0 255.255.255.0
Router(dhcp-config)#default-router 172.16.10.1
Router(dhcp-config)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 172.16.1.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
```

### Router02, ABR

```text
Router>enable
Router#conf t
Router(config)#interface gig0/0
Router(config-if)#ip address 172.16.1.2 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 172.16.2.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
```

### Router03, ABR

```text
Router>enable
Router#conf t
Router(config)#interface gig0/0
Router(config-if)#ip address 172.16.2.2 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 172.16.3.1 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
```

### Switch02, Abaetetuba

```text
Switch>enable
Switch#conf t
Switch(config)#interface gig0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#exit
Switch(config)#interface fa0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 20
Switch(config-if)#exit
Switch(config)#vlan 20
Switch(config-vlan)#name ABAETETUBA
Switch(config-vlan)#exit
```

### Router04, Abaetetuba

```text
Router>enable
Router#configure terminal
Router(config)#interface GigabitEthernet0/0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface gigabitEthernet0/0.20
Router(config-subif)#encapsulation dot1Q 20
Router(config-subif)#ip address 172.16.20.1 255.255.255.0
Router(config-subif)#exit
Router(config)#ip dhcp excluded-address 172.16.20.1
Router(config)#ip dhcp pool POOL_ABAETETUBA
Router(dhcp-config)#network 172.16.20.0 255.255.255.0
Router(dhcp-config)#default-router 172.16.20.1
Router(dhcp-config)#exit
Router(config)#interface gig0/1
Router(config-if)#ip address 172.16.3.2 255.255.255.252
Router(config-if)#no shutdown
Router(config-if)#exit
```

## Configuração OSPF

### Router01, Castanhal

R1 pertence inteiramente à área 1. A LAN de Castanhal é anunciada na área 1, e o enlace ponto a ponto de R1 a R2 também fica na área 1. A interface LAN é passiva porque não existe vizinho que execute OSPF na VLAN de usuários.

```text
Router(config)#router ospf 1
Router(config-router)#router-id 1.1.1.1
Router(config-router)#network 172.16.10.0 0.0.0.255 area 1
Router(config-router)#network 172.16.1.0 0.0.0.3 area 1
Router(config-router)#passive-interface gig0/0.10
```

### Router02, ABR

R2 participa tanto da área 1 quanto da área 0. Isso faz de R2 o ABR entre a área de Castanhal e o backbone OSPF.

```text
Router(config)#router ospf 1
Router(config-router)#router-id 2.2.2.2
Router(config-router)#network 172.16.1.0 0.0.0.3 area 1
Router(config-router)#network 172.16.2.0 0.0.0.3 area 0
```

### Router03, ABR

R3 participa das áreas 0 e 2. Isso faz de R3 o ABR entre o backbone OSPF e a área de Abaetetuba.

```text
Router(config)#router ospf 1
Router(config-router)#router-id 3.3.3.3
Router(config-router)#network 172.16.2.0 0.0.0.3 area 0
Router(config-router)#network 172.16.3.0 0.0.0.3 area 2
```

### Router04, Abaetetuba

R4 pertence inteiramente à área 2. A LAN de Abaetetuba e o enlace ponto a ponto de R3 a R4 são anunciados na área 2. A interface LAN é passiva porque não existe vizinho que execute OSPF na VLAN de usuários.

```text
Router(config)#router ospf 1
Router(config-router)#router-id 4.4.4.4
Router(config-router)#network 172.16.20.0 0.0.0.255 area 2
Router(config-router)#network 172.16.3.0 0.0.0.3 area 2
Router(config-router)#passive-interface gig0/0.20
```

## Verificação

### show ip ospf neighbor

A saída final dos vizinhos mostra que as adjacências OSPF atingiram o estado `FULL` nos três enlaces ponto a ponto.

R1 tem um vizinho, R2:

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:38    172.16.1.2
                                                            GigabitEthernet0/1
```

R2 tem dois vizinhos, R1 e R3:

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:33    172.16.1.1
                                                            GigabitEthernet0/0
3.3.3.3           1   FULL/BDR        00:00:35    172.16.2.2
                                                            GigabitEthernet0/1
```

R3 tem dois vizinhos, R2 e R4:

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:34    172.16.2.1
                                                            GigabitEthernet0/0
4.4.4.4           1   FULL/BDR        00:00:36    172.16.3.2
                                                            GigabitEthernet0/1
```

R4 tem um vizinho, R3:

```text
Router#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:31    172.16.3.1
                                                            GigabitEthernet0/1
```

O padrão de adjacências corresponde à topologia física: R1 e R4 têm um vizinho OSPF cada, enquanto R2 e R3 têm dois.

### show ip ospf interface

A verificação das interfaces confirma as atribuições de áreas pretendidas.

Em R1, a subinterface LAN está na área 1 e é passiva:

```text
GigabitEthernet0/0.10 is up, line protocol is up
Internet address is 172.16.10.1/24, Area 1
Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
No Hellos (Passive interface)
Neighbor Count is 0, Adjacent neighbor count is 0
```

O enlace de R1 a R2 também está na área 1:

```text
GigabitEthernet0/1 is up, line protocol is up
Internet address is 172.16.1.1/30, Area 1
Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
State DR
Designated Router (ID) 1.1.1.1
Backup Designated Router (ID) 2.2.2.2
Neighbor Count is 1, Adjacent neighbor count is 1
```

Em R2, as duas interfaces pertencem a áreas diferentes, confirmando seu papel de ABR:

```text
GigabitEthernet0/0 is up, line protocol is up
Internet address is 172.16.1.2/30, Area 1
...
GigabitEthernet0/1 is up, line protocol is up
Internet address is 172.16.2.1/30, Area 0
```

Em R3, as interfaces conectam de forma semelhante as áreas 0 e 2:

```text
GigabitEthernet0/0 is up, line protocol is up
Internet address is 172.16.2.2/30, Area 0
...
GigabitEthernet0/1 is up, line protocol is up
Internet address is 172.16.3.1/30, Area 2
```

Em R4, a subinterface LAN é passiva na área 2:

```text
GigabitEthernet0/0.20 is up, line protocol is up
Internet address is 172.16.20.1/24, Area 2
Process ID 1, Router ID 4.4.4.4, Network Type BROADCAST, Cost: 1
No Hellos (Passive interface)
Neighbor Count is 0, Adjacent neighbor count is 0
```

### show ip route

As tabelas de roteamento fornecem a demonstração mais clara da diferença entre rotas OSPF intra-área e interárea.

#### Router01

R1 está dentro da área 1. Sua LAN de Castanhal diretamente conectada não é uma rota OSPF, enquanto redes aprendidas de outras áreas aparecem como `O IA`:

```text
C       172.16.1.0/30 is directly connected, GigabitEthernet0/1
O IA    172.16.2.0/30 [110/2] via 172.16.1.2, GigabitEthernet0/1
O IA    172.16.3.0/30 [110/3] via 172.16.1.2, GigabitEthernet0/1
C       172.16.10.0/24 is directly connected, GigabitEthernet0/0.10
O IA    172.16.20.0/24 [110/4] via 172.16.1.2, GigabitEthernet0/1
```

A observação importante é que R1 não mostra as redes remotas simplesmente como `O`. São `O IA` porque esses destinos pertencem a áreas diferentes da área 1.

#### Router02

R2 é um ABR entre as áreas 1 e 0. Sua tabela de roteamento contém uma rota OSPF intra-área para a LAN de Castanhal e rotas interárea em direção à área 2:

```text
C       172.16.1.0/30 is directly connected, GigabitEthernet0/0
C       172.16.2.0/30 is directly connected, GigabitEthernet0/1
O IA    172.16.3.0/30 [110/2] via 172.16.2.2, GigabitEthernet0/1
O       172.16.10.0/24 [110/2] via 172.16.1.1, GigabitEthernet0/0
O IA    172.16.20.0/24 [110/3] via 172.16.2.2, GigabitEthernet0/1
```

A rota `O` para `172.16.10.0/24` é intra-área porque a interface de R2 voltada a essa rede pertence à área 1.

A rota `O IA` para `172.16.20.0/24` é interárea porque o destino está na área 2.

#### Router03

R3 é um ABR entre as áreas 0 e 2:

```text
O IA    172.16.1.0/30 [110/2] via 172.16.2.1, GigabitEthernet0/0
C       172.16.2.0/30 is directly connected, GigabitEthernet0/0
C       172.16.3.0/30 is directly connected, GigabitEthernet0/1
O IA    172.16.10.0/24 [110/3] via 172.16.2.1, GigabitEthernet0/0
O       172.16.20.0/24 [110/2] via 172.16.3.2, GigabitEthernet0/1
```

A rota `O` para `172.16.20.0/24` é intra-área porque a interface de R3 voltada a R4 pertence à área 2.

A rota `O IA` para `172.16.10.0/24` é interárea porque o destino está na área 1.

#### Router04

R4 está inteiramente dentro da área 2. A rede de Castanhal é, portanto, uma rota interárea da perspectiva de R4:

```text
O IA    172.16.1.0/30 [110/3] via 172.16.3.1, GigabitEthernet0/1
O IA    172.16.2.0/30 [110/2] via 172.16.3.1, GigabitEthernet0/1
C       172.16.3.0/30 is directly connected, GigabitEthernet0/1
O IA    172.16.10.0/24 [110/4] via 172.16.3.1, GigabitEthernet0/1
C       172.16.20.0/24 is directly connected, GigabitEthernet0/0.20
```

### Compreendendo O versus O IA

O conceito mais importante deste laboratório é a distinção entre `O` e `O IA`.

`O` significa **OSPF intra-área**. A rede de destino pertence à mesma área OSPF do domínio OSPF relevante do roteador.

`O IA` significa **OSPF interárea**. A rede de destino pertence a uma área OSPF diferente e a rota cruzou um limite de área por meio de um ABR.

Nesta topologia:

```text
Area 1                         Area 0                         Area 2

R1 -------- R2 --------------- R3 -------- R4
             ABR             ABR

172.16.10.0/24                                      172.16.20.0/24
```

Da perspectiva de R1:

```text
172.16.10.0/24  -> directly connected
172.16.20.0/24  -> O IA
```

Da perspectiva de R4:

```text
172.16.20.0/24  -> directly connected
172.16.10.0/24  -> O IA
```

Da perspectiva de R2, a LAN de Castanhal está em sua área local 1, então aparece como `O`, enquanto a LAN de Abaetetuba está na área 2 e aparece como `O IA`.

Da perspectiva de R3, a LAN de Abaetetuba está em sua área local 2, então aparece como `O`, enquanto a LAN de Castanhal está na área 1 e aparece como `O IA`.

Isso é exatamente o que o projeto multiárea pretende demonstrar.

## Erros encontrados e correções

Documentar os erros de configuração cometidos durante o laboratório e como foram tratados faz parte do processo de aprendizado.

### 1. Comando de encapsulamento incompleto no Router01

Durante a configuração da subinterface de Castanhal, o comando foi inicialmente digitado sem os parâmetros obrigatórios:

```text
Router(config-subif)#encapsulation
% Incomplete command.
```

O comando foi então completado corretamente:

```text
Router(config-subif)#encapsulation dot1Q 10
```

O erro foi causado pela digitação de um comando IOS incompleto, não por um problema de projeto de rede.

### 2. Comando network OSPF incorreto no Router01

A primeira tentativa de configuração OSPF em R1 continha uma máscara wildcard inválida:

```text
Router(config-router)#network 172.16.10.0 0.0.0.0.255 area 1
```

O processo OSPF foi então acessado novamente e a máscara wildcard correta foi configurada:

```text
Router(config)#router ospf 1
Router(config-router)#router-id 1.1.1.1
Router(config-router)#network 172.16.10.0 0.0.0.255 area 1
Router(config-router)#network 172.16.1.0 0.0.0.3 area 1
Router(config-router)#passive-interface gig0/0.10
```

### 3. Mensagens de adjacência OSPF aparecendo durante a configuração

Durante a configuração de R2 e R3, mensagens de adjacência OSPF apareceram diretamente na CLI enquanto um comando `network` era digitado. Por exemplo:

```text
Router(config-router)#network 172.16.1
00:05:47: %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0 from LOADING to FULL, Loading Done
```

O Packet Tracer então exibiu um marcador de entrada inválida porque o comando foi interrompido pela mensagem OSPF assíncrona.

O ponto importante é que a mensagem `%OSPF-5-ADJCHG` em si não era uma falha OSPF. Ela indicava que a relação de vizinhança havia atingido `FULL` com sucesso. A configuração continuou com a instrução network correta:

```text
Router(config-router)#network 172.16.2.0 0.0.0.3 area 0
```

O mesmo tipo de mensagem assíncrona de adjacência apareceu durante a configuração de R3, seguido da instrução network correta da área 2.

## Validação OSPF final

O estado final confirmou o projeto multiárea pretendido.

- R1 formou uma adjacência `FULL` com R2.
- R2 formou adjacências `FULL` com R1 e R3.
- R3 formou adjacências `FULL` com R2 e R4.
- R4 formou uma adjacência `FULL` com R3.
- A interface LAN de R1 era passiva na área 1.
- A interface LAN de R4 era passiva na área 2.
- R2 tinha interfaces nas áreas 1 e 0, confirmando seu papel de ABR.
- R3 tinha interfaces nas áreas 0 e 2, confirmando seu papel de ABR.
- Redes remotas apareceram como `O IA` onde esperado.
- Redes pertencentes à área OSPF local apareceram como `O` onde esperado.

## Principais aprendizados

- Projetos OSPF multiárea dividem um domínio de roteamento em múltiplas áreas conectadas por meio do backbone da área 0.
- Um ABR conecta a área 0 a outra área OSPF. Neste laboratório, R2 conecta a área 1 à área 0 e R3 conecta a área 0 à área 2.
- `O` identifica uma rota OSPF intra-área, enquanto `O IA` identifica uma rota OSPF interárea.
- A mesma rede pode aparecer como `O` em um roteador e `O IA` em outro, dependendo da área em que cada roteador está.
- A área 0 é o backbone que permite que as áreas 1 e 2 troquem informações de roteamento.
- `passive-interface` impede que pacotes Hello OSPF sejam enviados aos dispositivos finais, mas ainda permite que a rede conectada seja anunciada pelo OSPF.
- Uma adjacência OSPF `FULL` confirma que os roteadores trocaram com sucesso as informações OSPF necessárias com seus vizinhos.
- O IOS pode exibir mensagens assíncronas de adjacência OSPF enquanto um comando é digitado. Essas mensagens podem tornar a linha de comando confusa, mas a própria mensagem de adjacência pode indicar convergência bem-sucedida em vez de erro.
- Diagnosticar OSPF exige verificar tanto o protocolo de roteamento quanto a configuração subjacente de interfaces, endereçamento e VLANs.

## Registros originais de console

[Transcrição de configuração](configuracao.md) · [DOCX original](../../../../resources/09-ospf-multi-area-network-between-two-simulated-sites/configuration.docx)

[Transcrição de verificação](verificacao.md) · [DOCX original](../../../../resources/09-ospf-multi-area-network-between-two-simulated-sites/verification.docx)
