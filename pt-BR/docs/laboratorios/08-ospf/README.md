# Lab 08 — Rede OSPF de área única entre 4 cidades simuladas

[English](../../../../docs/labs/08-ospf/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/08-ospf.pkt) · [Laboratório anterior](../07-technova-solutions/README.md) · [Próximo laboratório](../09-rede-ospf-multiarea-entre-dois-locais-simulados/README.md)

[Tabela de endereçamento IP](#tabela-de-endereçamento-ip) · [Configuração OSPF](#configuração-ospf) · [Verificação](#verificação) · [Registros originais de console](#registros-originais-de-console)

## Visão geral

Este laboratório simula uma pequena empresa com escritórios em quatro cidades diferentes do estado do Pará, Brasil: Santarém, Belém, Altamira e Marabá. Cada cidade possui seu próprio roteador, switch, VLAN e um PC representando a rede de usuários locais. Os quatro roteadores estão conectados em topologia de anel e trocam informações de roteamento usando OSPF (área única, área 0).

O objetivo deste laboratório era praticar:

- Criação de VLANs e trunking em switches Cisco
- Router on a Stick (subinterfaces com encapsulamento dot1Q)
- Configuração de pool DHCP por local
- Configuração OSPF, incluindo `passive-interface` nas subinterfaces voltadas à LAN
- Verificação de adjacências OSPF e da tabela de roteamento
- Testes de conectividade de ponta a ponta e diagnóstico

## Topologia

Os quatro roteadores formam um anel, portanto cada roteador tem exatamente dois vizinhos OSPF e existem dois caminhos possíveis entre quaisquer duas cidades.

![Topologia completa](../../../../assets/images/08-ospf/topology-full.png)

Abaixo estão vistas detalhadas de cada local.

### Santarém (Router01)

![Segmento de Santarém](../../../../assets/images/08-ospf/topology-santarem.png)

### Belém (Router02)

![Segmento de Belém](../../../../assets/images/08-ospf/topology-belem.png)

### Altamira (Router03)

![Segmento de Altamira](../../../../assets/images/08-ospf/topology-altamira.png)

### Marabá (Router04)

![Segmento de Marabá](../../../../assets/images/08-ospf/topology-maraba.png)

## Tabela de endereçamento IP

### Redes LAN (VLANs)

| Cidade   | VLAN | Rede             | Gateway         |
|----------|------|------------------|------------------|
| Santarém | 10   | 192.168.10.0/24  | 192.168.10.1     |
| Belém    | 20   | 192.168.20.0/24  | 192.168.20.1     |
| Altamira | 30   | 192.168.30.0/24  | 192.168.30.1     |
| Marabá   | 40   | 192.168.40.0/24  | 192.168.40.1     |

### Enlaces ponto a ponto entre roteadores (/30)

| Enlace       | Rede            | Roteador A           | Roteador B           |
|--------------|-----------------|----------------------|----------------------|
| R1 a R2      | 10.0.12.0/30    | Router01 Gi0/1 .1    | Router02 Gi0/1 .2    |
| R2 a R3      | 10.0.23.0/30    | Router02 Gi0/2 .1    | Router03 Gi0/1 .2    |
| R3 a R4      | 10.0.34.0/30    | Router03 Gi0/2 .1    | Router04 Gi0/1 .2    |
| R1 a R4      | 10.0.14.0/30    | Router04 Gi0/2 .1    | Router01 Gi0/2 .2    |

### Endereçamento dos PCs

| PC              | Endereço IP    | Gateway padrão    |
|-----------------|----------------|-------------------|
| PC Santarem     | 192.168.10.2   | 192.168.10.1      |
| PC Belem        | 192.168.20.2   | 192.168.20.1      |
| PC Altamira     | 192.168.30.2   | 192.168.30.1      |
| PC Maraba       | 192.168.40.2   | 192.168.40.1      |

## Configuração dos dispositivos

Todos os switches utilizados são Cisco 2960-24TT e todos os roteadores são Cisco 2911. O padrão repetido em cada local é o mesmo: criar a VLAN no switch, definir a porta voltada ao roteador como trunk, definir a porta voltada ao PC como acesso e, no roteador, configurar a interface principal, a subinterface dot1Q para a VLAN e um pool DHCP para essa VLAN.

### Switch01, Santarém

```
Switch(config)# vlan 10
Switch(config-vlan)# name SANTAREM
Switch(config-vlan)# exit
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit
```

### Router01, Santarém

```
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 10.0.12.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/2
Router(config-if)# ip address 10.0.14.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# ip dhcp excluded-address 192.168.10.1
Router(config)# ip dhcp pool POOL_SANTAREM
Router(dhcp-config)# network 192.168.10.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.10.1
Router(dhcp-config)# exit
```

### Switch02, Belém

```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 20
Switch(config-vlan)# name BELEM
Switch(config-vlan)# exit
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit
```

### Router02, Belém

```
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit
Router(config)# ip dhcp excluded-address 192.168.20.1
Router(config)# ip dhcp pool POOL_BELEM
Router(dhcp-config)# network 192.168.20.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.20.1
Router(dhcp-config)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 10.0.12.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/2
Router(config-if)# ip address 10.0.23.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

### Switch03, Altamira

```
Switch> enable
Switch# configure terminal
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
Switch(config)# vlan 30
Switch(config-vlan)# name ALTAMIRA
Switch(config-vlan)# exit
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 30
Switch(config-if)# exit
```

### Router03, Altamira

```
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit
Router(config)# ip dhcp excluded-address 192.168.30.1
Router(config)# ip dhcp pool POOL_ALTAMIRA
Router(dhcp-config)# network 192.168.30.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.30.1
Router(dhcp-config)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 10.0.23.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/2
Router(config-if)# ip address 10.0.34.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

### Switch04, Marabá

```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 40
Switch(config-vlan)# name MARABA
Switch(config-vlan)# exit
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 40
Switch(config-if)# exit
```

### Router04, Marabá

```
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/0.40
Router(config-subif)# encapsulation dot1Q 40
Router(config-subif)# ip address 192.168.40.1 255.255.255.0
Router(config-subif)# exit
Router(config)# ip dhcp excluded-address 192.168.40.1
Router(config)# ip dhcp pool POOL_MARABA
Router(dhcp-config)# network 192.168.40.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.40.1
Router(dhcp-config)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 10.0.34.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/2
Router(config-if)# ip address 10.0.14.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

## Configuração OSPF

O processo OSPF 1 foi utilizado em todos os roteadores, todos na área 0. Cada roteador anuncia sua rede VLAN local e os dois enlaces ponto a ponto que o conectam aos vizinhos no anel. O comando `passive-interface` foi aplicado à subinterface voltada à LAN de cada roteador, pois ali existem apenas PCs de usuários finais, sem outros dispositivos que executem OSPF; portanto, não há motivo para enviar pacotes Hello por essa interface. A própria rede continua sendo anunciada normalmente, apenas os pacotes Hello são suprimidos.

### Router01, Santarém

```
Router(config)# router ospf 1
Router(config-router)# router-id 1.1.1.1
Router(config-router)# network 192.168.10.0 0.0.0.255 area 0
Router(config-router)# network 10.0.12.0 0.0.0.3 area 0
Router(config-router)# network 10.0.14.0 0.0.0.3 area 0
Router(config-router)# passive-interface gigabitEthernet0/0.10
```

### Router02, Belém

```
Router(config)# router ospf 1
Router(config-router)# router-id 2.2.2.2
Router(config-router)# network 192.168.20.0 0.0.0.255 area 0
Router(config-router)# network 10.0.12.0 0.0.0.3 area 0
Router(config-router)# network 10.0.23.0 0.0.0.3 area 0
Router(config-router)# passive-interface gigabitEthernet0/0.20
```

### Router03, Altamira

```
Router(config)# router ospf 1
Router(config-router)# router-id 3.3.3.3
Router(config-router)# network 192.168.30.0 0.0.0.255 area 0
Router(config-router)# network 10.0.23.0 0.0.0.3 area 0
Router(config-router)# network 10.0.34.0 0.0.0.3 area 0
Router(config-router)# passive-interface gigabitEthernet0/0.30
```

### Router04, Marabá

```
Router(config)# router ospf 1
Router(config-router)# router-id 4.4.4.4
Router(config-router)# network 192.168.40.0 0.0.0.255 area 0
Router(config-router)# network 10.0.34.0 0.0.0.3 area 0
Router(config-router)# network 10.0.14.0 0.0.0.3 area 0
Router(config-router)# passive-interface gigabitEthernet0/0.40
```

## Verificação

### show ip ospf neighbor

Cada roteador formou exatamente duas adjacências FULL, uma por vizinho no anel, correspondendo à topologia física.

| Roteador  | Vizinho 1          | Vizinho 2          |
|-----------|--------------------|--------------------|
| Router01  | 2.2.2.2 (FULL/BDR) | 4.4.4.4 (FULL/BDR) |
| Router02  | 1.1.1.1 (FULL/DR)  | 3.3.3.3 (FULL/BDR) |
| Router03  | 2.2.2.2 (FULL/DR)  | 4.4.4.4 (FULL/BDR) |
| Router04  | 3.3.3.3 (FULL/DR)  | 1.1.1.1 (FULL/DR)  |

Combinando ambos os lados de cada enlace, o resultado da eleição de DR/BDR de cada segmento foi:

| Segmento       | DR              | BDR              |
|----------------|------------------|-------------------|
| R1 a R2        | Router01 (1.1.1.1) | Router02 (2.2.2.2) |
| R2 a R3        | Router02 (2.2.2.2) | Router03 (3.3.3.3) |
| R3 a R4        | Router03 (3.3.3.3) | Router04 (4.4.4.4) |
| R1 a R4        | Router01 (1.1.1.1) | Router04 (4.4.4.4) |

Observe que a eleição de DR/BDR tem pouco efeito prático aqui, pois cada segmento tem apenas dois roteadores; assim, não existe um terceiro roteador que se beneficie de comunicar-se apenas com o DR em vez de inundar todos os vizinhos.

### show ip route

Os quatro roteadores aprenderam as outras três redes VLAN por OSPF, marcadas com o código `O`. Como se trata de um anel, as cidades que estão a dois saltos em qualquer direção aparecem com dois caminhos de custo igual simultaneamente, demonstrando o balanceamento automático de carga de custo igual do OSPF. Por exemplo, no Router01, a rota para 192.168.30.0/24 (Altamira) aparece com custo 3 tanto via Router02 quanto via Router04, pois Altamira está exatamente a dois saltos em qualquer direção do anel.

## Erros encontrados e correções

Registro dos erros cometidos durante este laboratório e de como foram corrigidos, pois isso foi tão útil quanto acertar de primeira.

### 1. Endereço IP duplicado entre Router01 e Router02

Durante a configuração de Gi0/1 no Router02, foi digitado o endereço `10.0.12.1` em vez de `10.0.12.2`. Esse endereço já estava em uso pelo Router01 no mesmo enlace, e o Packet Tracer sinalizou o problema imediatamente:

```
%IP-4-DUPADDR: Duplicate address 10.0.12.1 on GigabitEthernet0/1, sourced by 0001.9728.5A02
```

A primeira tentativa de correção repetiu exatamente o mesmo endereço incorreto, portanto o erro persistiu. A correção adequada foi:

```
Router02(config)# interface gigabitEthernet 0/1
Router02(config-if)# no ip address
Router02(config-if)# ip address 10.0.12.2 255.255.255.252
```

### 2. Gateway padrão incorreto no pool DHCP de Santarém

O pool DHCP `POOL_SANTAREM` foi criado com `default-router 192.168.1.1`, que não pertence à rede 192.168.10.0/24. Qualquer PC que recebesse seu endereço desse pool receberia um gateway em uma rede que jamais conseguiria alcançar. Correção:

```
Router01(config)# ip dhcp pool POOL_SANTAREM
Router01(config-dhcp)# default-router 192.168.10.1
```

### 3. Gateway padrão incorreto configurado no PC Santarem

Mesmo após o OSPF convergir corretamente em todos os roteadores (confirmado com `show ip ospf neighbor` e `show ip route`), um ping do PC Santarem para o PC Maraba (192.168.40.2) falhou com 100% de perda. Como a tabela de roteamento já continha uma rota `O` válida para 192.168.40.0/24, os próprios roteadores foram descartados como causa logo no início. O diagnóstico ocorreu nesta ordem:

1. Verifiquei `ipconfig` no PC Santarem
2. Fiz ping para o gateway local 192.168.10.1 a partir do PC
3. Fiz ping entre roteadores (Router01 para 192.168.40.1) para confirmar que o backbone OSPF funcionava de ponta a ponta sem depender do PC de destino
4. Verifiquei `ipconfig` no PC Maraba
5. Executei `tracert 192.168.40.2` a partir do PC Santarem para identificar exatamente onde o pacote estava sendo descartado

Isso isolou o problema no próprio PC Santarem: seu gateway padrão estava configurado incorretamente. Após corrigir o gateway para `192.168.10.1`, o ping funcionou.

## Principais aprendizados

- OSPF não cria endereços IP nem corrige erros de endereçamento; apenas anuncia o que já está configurado, portanto um planejamento de IP incorreto ainda interrompe a conectividade mesmo com o roteamento funcionando perfeitamente.
- `passive-interface` interrompe os pacotes Hello em uma interface, mas a rede por trás dela continua sendo anunciada normalmente; apenas não haverá tentativa de formar uma relação de vizinhança ali.
- Em uma topologia em anel, o OSPF fornece naturalmente múltiplos caminhos de custo igual até o nó situado no lado oposto do anel, pois ambas as direções têm o mesmo custo total.
- Quando um ping falha, mas a tabela de roteamento parece correta, vale testar primeiro entre roteadores para descartar o backbone antes de presumir que o protocolo de roteamento seja o problema. Neste laboratório, a falha estava na configuração do PC, não no OSPF.

## Registros originais de console

[Transcrição de configuração](configuracao.md) · [DOCX original](../../../../resources/08-ospf/configuration.docx)

[Transcrição de verificação](verificacao.md) · [DOCX original](../../../../resources/08-ospf/verification.docx)
