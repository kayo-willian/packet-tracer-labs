# Lab 10 — Tradução de endereços de rede (NAT)

[English](../../../../docs/labs/10-nat/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/10-nat.pkt) · [Laboratório anterior](../09-rede-ospf-multiarea-entre-dois-locais-simulados/README.md) · [Próximo laboratório](../11-backbone-ospf-do-para/README.md)

[NAT estático](#parte-1--nat-estático) · [NAT dinâmico](#parte-2--nat-dinâmico) · [PAT](#parte-3--pat--nat-overload) · [Testes](#testando-os-três-tipos-de-nat) · [Diagnóstico](#diagnóstico)

![Topologia de rede](../../../../assets/images/10-nat/topology.png)

## Visão geral

Este laboratório explora a **tradução de endereços de rede (NAT)** no Cisco IOS utilizando uma rede privada simulada conectada a um ISP.

O objetivo é compreender e configurar as três principais abordagens de NAT:

- **NAT estático** — tradução permanente de um para um;
- **NAT dinâmico** — tradução temporária utilizando um pool de IPs públicos;
- **PAT / NAT Overload** — múltiplos hosts privados compartilham um endereço IP público utilizando diferentes números de porta da camada 4.

A topologia contém uma LAN interna com dois PCs clientes e um servidor, um roteador de borda responsável pelo NAT, um roteador ISP e um host externo representando um dispositivo na Internet.

---

## Objetivos

Ao final deste laboratório, são praticados os seguintes conceitos e habilidades:

- Compreender por que o NAT é utilizado entre redes privadas e públicas;
- Identificar interfaces NAT **inside** e **outside**;
- Compreender endereços **Inside Local** e **Inside Global**;
- Configurar e verificar **NAT estático**;
- Configurar e verificar **NAT dinâmico** utilizando um pool de endereços públicos;
- Configurar e verificar **PAT / NAT Overload**;
- Utilizar listas de controle de acesso para identificar os endereços que devem ser traduzidos;
- Configurar uma rota padrão em direção ao ISP;
- Testar a conectividade da LAN privada com a Internet simulada;
- Testar o acesso de um host externo a um servidor interno por NAT estático;
- Inspecionar traduções ativas com comandos de verificação do Cisco IOS;
- Diagnosticar problemas de configuração de NAT.

---

## Cenário

Uma pequena organização utiliza a rede privada `192.168.10.0/24` para sua LAN interna.

Como endereços IPv4 privados não são roteáveis globalmente na Internet, o roteador de borda **R1** traduz os endereços internos antes de encaminhar o tráfego ao ISP.

A conexão entre R1 e o ISP utiliza a rede pública:

```text
200.200.200.0/29
```

O ISP também se conecta a uma rede externa simulada:

```text
8.8.8.0/24
```

Três cenários diferentes de NAT são testados:

1. O servidor interno recebe um endereço público permanente utilizando **NAT estático**.
2. Os hosts internos recebem temporariamente endereços públicos de um pool utilizando **NAT dinâmico**.
3. PC1 e PC2 compartilham o endereço IP público de R1 utilizando **PAT / NAT Overload**.

---

## Topologia

```text
                         INTERNAL LAN
                       192.168.10.0/24

          PC1                PC2               Server
   192.168.10.12/24   192.168.10.11/24   192.168.10.10/24
           |                  |                  |
           +------------------+------------------+
                              |
                             SW1
                              |
                              |
                     G0/0 192.168.10.1/24
                         +----------+
                         |    R1    |
                         |   NAT    |
                         +----------+
                     G0/1 200.200.200.1/29
                              |
                              |
                       200.200.200.0/29
                              |
                     G0/1 200.200.200.2/29
                         +----------+
                         |   ISP    |
                         +----------+
                     G0/0 8.8.8.1/24
                              |
                              |
                          8.8.8.0/24
                              |
                         External PC
```

---

## Dispositivos

| Dispositivo | Função |
|---|---|
| **R1** | Roteador de borda responsável pelo NAT |
| **ISP** | Roteador simulando o provedor de serviços de Internet |
| **SW1** | Switch de camada 2 para a LAN interna |
| **PC1** | Cliente interno |
| **PC2** | Cliente interno |
| **Server** | Servidor interno utilizado para testar NAT estático |
| **External PC** | Host representando um dispositivo na Internet |

---

## Tabela de endereçamento

### LAN interna

| Dispositivo | Interface | Endereço IP | Máscara de sub-rede | Gateway padrão |
|---|---|---:|---:|---:|
| R1 | G0/0 | `192.168.10.1` | `255.255.255.0` | — |
| Server | Fa0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC2 | Fa0 | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| PC1 | Fa0 | `192.168.10.12` | `255.255.255.0` | `192.168.10.1` |

### Rede pública R1 ↔ ISP

| Dispositivo | Interface | Endereço IP | Máscara de sub-rede |
|---|---|---:|---:|
| R1 | G0/1 | `200.200.200.1` | `255.255.255.248` |
| ISP | G0/1 | `200.200.200.2` | `255.255.255.248` |

Rede:

```text
200.200.200.0/29
```

Endereços disponíveis nesta sub-rede:

```text
Network:     200.200.200.0
R1:          200.200.200.1
ISP:         200.200.200.2
Static NAT:  200.200.200.3
Dynamic NAT: 200.200.200.4 - 200.200.200.6
Broadcast:   200.200.200.7
```

### Rede externa

| Dispositivo | Interface | Endereço IP | Máscara de sub-rede |
|---|---|---:|---:|
| ISP | G0/0 | `8.8.8.1` | `255.255.255.0` |
| External PC | Fa0 | `8.8.8.2` | `255.255.255.0` |

Gateway padrão do External PC:

```text
8.8.8.1
```

---

## Fundamentos de NAT

### O que é NAT?

A **tradução de endereços de rede (NAT)** traduz endereços IP conforme os pacotes transitam entre redes diferentes.

Um uso comum é traduzir endereços IPv4 privados em endereços IPv4 públicos antes de encaminhar o tráfego à Internet.

Exemplo:

```text
Inside host
192.168.10.12
      |
      | NAT
      v
Public address
200.200.200.1
```

O host interno continua utilizando seu endereço privado. A tradução ocorre no roteador de borda.

---

### NAT Inside e Outside

O Cisco IOS precisa saber qual interface pertence à rede privada e qual interface pertence à rede pública.

Neste laboratório:

```text
R1 G0/0 -> NAT Inside
R1 G0/1 -> NAT Outside
```

Configuração:

```cisco
interface GigabitEthernet0/0
 ip nat inside

interface GigabitEthernet0/1
 ip nat outside
```

---

### Terminologia de NAT

Dois termos importantes observados neste laboratório são:

| Termo | Significado | Exemplo |
|---|---|---|
| **Inside Local** | Endereço privado real de um host interno | `192.168.10.12` |
| **Inside Global** | Endereço público representando esse host externamente | `200.200.200.1` |

Para NAT estático, por exemplo:

```text
Inside Local:  192.168.10.10
Inside Global: 200.200.200.3
```

---

## Configuração básica da rede

Antes de configurar o NAT, deve existir conectividade básica de camada 3.

### R1

```cisco
R1> enable
R1# configure terminal

R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 200.200.200.1 255.255.255.248
R1(config-if)# no shutdown
R1(config-if)# exit
```

Configurar as funções NAT nas interfaces:

```cisco
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip nat inside
R1(config-if)# exit

R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip nat outside
R1(config-if)# exit
```

R1 também precisa de uma rota em direção às redes externas à organização.

```cisco
R1(config)# ip route 0.0.0.0 0.0.0.0 200.200.200.2
```

A rota padrão significa:

> Qualquer destino que ainda não esteja presente na tabela de roteamento de R1 deve ser encaminhado ao ISP em `200.200.200.2`.

---

### Roteador ISP

```cisco
ISP> enable
ISP# configure terminal

ISP(config)# interface GigabitEthernet0/1
ISP(config-if)# ip address 200.200.200.2 255.255.255.248
ISP(config-if)# no shutdown
ISP(config-if)# exit

ISP(config)# interface GigabitEthernet0/0
ISP(config-if)# ip address 8.8.8.1 255.255.255.0
ISP(config-if)# no shutdown
ISP(config-if)# exit
```

O ISP não precisa de uma rota para `192.168.10.0/24` para a operação normal de NAT de saída, pois os endereços privados são traduzidos por R1 antes de alcançar o ISP.

---

## Parte 1 — NAT estático

### Conceito

O NAT estático cria uma relação permanente de um para um entre um endereço privado interno e um endereço público.

Neste laboratório, o servidor interno utiliza:

```text
192.168.10.10
```

Ele é mapeado para:

```text
200.200.200.3
```

Portanto:

```text
192.168.10.10 <------ Static NAT ------> 200.200.200.3
```

Isso permite que um host externo se comunique com o servidor interno utilizando o endereço público do servidor.

---

### Configuração de NAT estático

Em R1:

```cisco
R1(config)# ip nat inside source static 192.168.10.10 200.200.200.3
```

Significado:

```text
Inside Local  = 192.168.10.10
Inside Global = 200.200.200.3
```

O mapeamento é permanente e não depende de o servidor iniciar o tráfego primeiro.

---

### Verificação

```cisco
R1# show ip nat translations
```

Uma entrada estática deve aparecer de maneira semelhante a:

```text
Pro  Inside global      Inside local       Outside local      Outside global
---  200.200.200.3      192.168.10.10      ---                ---
```

---

### Teste de NAT estático

A partir do External PC, testar o endereço público:

```text
ping 200.200.200.3
```

Fluxo do pacote:

```text
External PC
8.8.8.2
   |
   v
ISP
   |
   v
200.200.200.3
   |
   | R1 performs Static NAT
   v
192.168.10.10
   |
 Server
```

O host externo utiliza apenas o endereço público. R1 traduz o destino de volta para o endereço privado do servidor.

---

## Parte 2 — NAT dinâmico

### Conceito

O NAT dinâmico também realiza tradução de um para um, mas o endereço público não está permanentemente associado a um host privado específico.

Em vez disso, o roteador escolhe um endereço disponível de um pool público configurado.

Este laboratório utiliza os endereços restantes da sub-rede pública `/29` como pool de NAT dinâmico:

```text
200.200.200.4
200.200.200.5
200.200.200.6
```

Representação do pool:

```text
Internal hosts
      |
      v
+-------------------+
| Dynamic NAT Pool  |
+-------------------+
| 200.200.200.4     |
| 200.200.200.5     |
| 200.200.200.6     |
+-------------------+
```

---

### Etapa 1 — Identificar endereços internos

Uma ACL padrão identifica quais endereços privados são elegíveis para tradução.

```cisco
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
```

Máscara wildcard:

```text
255.255.255.0  -> subnet mask
0.0.0.255      -> wildcard mask
```

A ACL **não** bloqueia tráfego neste contexto. Ela identifica quais endereços de origem podem ser traduzidos pelo NAT.

---

### Etapa 2 — Criar o pool de NAT público

```cisco
R1(config)# ip nat pool NAT-POOL 200.200.200.4 200.200.200.6 netmask 255.255.255.248
```

Nome do pool:

```text
NAT-POOL
```

Intervalo de endereços:

```text
200.200.200.4 - 200.200.200.6
```

---

### Etapa 3 — Associar a ACL ao pool

```cisco
R1(config)# ip nat inside source list 1 pool NAT-POOL
```

Lógica:

```text
Source matches ACL 1
        |
        v
Choose free address from NAT-POOL
        |
        v
Translate private -> public
```

---

### Teste de NAT dinâmico

Gerar tráfego de um PC interno em direção ao host externo.

A partir de PC1:

```text
ping 8.8.8.2
```

Em seguida, verificar R1:

```cisco
R1# show ip nat translations
```

Um endereço interno como:

```text
192.168.10.12
```

deve receber um endereço disponível de:

```text
200.200.200.4 - 200.200.200.6
```

Ao contrário do NAT estático, essa relação é criada dinamicamente.

---

### Limitação do NAT dinâmico

O NAT dinâmico exige um endereço público disponível para cada host traduzido simultaneamente.

Com este pool:

```text
200.200.200.4
200.200.200.5
200.200.200.6
```

apenas três endereços públicos estão disponíveis.

Se todos os endereços estiverem em uso, outro host interno não poderá obter uma nova tradução de NAT dinâmico até que um endereço esteja disponível.

Essa limitação ajuda a explicar por que o **PAT** é muito mais comum para acesso geral à Internet.

---

## Parte 3 — PAT / NAT Overload

### Conceito

PAT significa **Port Address Translation** (tradução de endereços de porta) e é comumente chamado de **NAT Overload** no Cisco IOS.

Em vez de atribuir um endereço público a cada host interno, o PAT permite que vários hosts privados compartilhem um único endereço IP público.

Neste laboratório, o endereço público da interface outside de R1 é:

```text
200.200.200.1
```

Portanto, tanto PC1 quanto PC2 podem ser representados pelo mesmo endereço público.

```text
PC1 192.168.10.12 ----\
                       \
                        >---- 200.200.200.1
                       /
PC2 192.168.10.11 ----/
```

O roteador mantém as sessões separadas acompanhando informações da camada 4, como números de portas TCP ou UDP.

Conceitualmente:

```text
192.168.10.11:port-A -> 200.200.200.1:translated-port-A
192.168.10.12:port-B -> 200.200.200.1:translated-port-B
```

---

### Configuração de PAT

A ACL identifica os endereços privados que podem ser traduzidos:

```cisco
R1(config)# access-list 2 permit 192.168.10.0 0.0.0.255
```

O PAT então utiliza o endereço IP configurado na interface outside de R1:

```cisco
R1(config)# ip nat inside source list 2 interface GigabitEthernet0/1 overload
```

A palavra-chave importante é:

```text
overload
```

Isso habilita a tradução de muitos para um.

---

### Teste de PAT

Gerar tráfego externo a partir dos dois PCs internos.

PC1:

```text
ping 8.8.8.2
```

PC2:

```text
ping 8.8.8.2
```

Em seguida, inspecionar R1:

```cisco
R1# show ip nat translations
```

A observação importante é que **PC1 e PC2 podem utilizar simultaneamente o mesmo endereço IP público `200.200.200.1`**.

O PAT diferencia suas sessões utilizando informações da camada de transporte.

Esse comportamento é a base do mecanismo NAT comumente utilizado por roteadores domésticos e de pequenos escritórios.

---

## Testando os três tipos de NAT

O laboratório deve ser testado em etapas para que cada mecanismo NAT possa ser observado claramente.

### Teste 1 — NAT estático

Objetivo:

```text
External PC -> 200.200.200.3 -> Server 192.168.10.10
```

Comandos úteis:

```cisco
show ip nat translations
show ip nat statistics
```

Conceito esperado:

```text
192.168.10.10 <-> 200.200.200.3
```

---

### Teste 2 — NAT dinâmico

Objetivo:

```text
Internal PC -> Dynamic public address -> External network
```

Gerar tráfego e verificar:

```cisco
show ip nat translations
```

Conceito esperado:

```text
192.168.10.x -> one address from 200.200.200.4 - 200.200.200.6
```

---

### Teste 3 — PAT

Objetivo:

```text
PC1 ----\
         >---- 200.200.200.1 ---- External network
PC2 ----/
```

Gerar tráfego de ambos os hosts e verificar:

```cisco
show ip nat translations
```

Resultado esperado:

- PC1 e PC2 comunicam-se externamente;
- ambos são representados por `200.200.200.1`;
- o roteador mantém entradas de tradução separadas.

---

## Comandos de verificação de NAT

### Exibir traduções ativas

```cisco
R1# show ip nat translations
```

Este é o principal comando utilizado para visualizar os mapeamentos NAT atuais.

Os campos típicos incluem:

```text
Pro
Inside global
Inside local
Outside local
Outside global
```

---

### Exibir estatísticas de NAT

```cisco
R1# show ip nat statistics
```

Este comando pode exibir:

- Total de traduções ativas;
- Interfaces NAT inside;
- Interfaces NAT outside;
- Mapeamentos dinâmicos;
- Pools NAT;
- Utilização dos endereços do pool;
- Contadores de tradução.

---

### Verificar o estado das interfaces

```cisco
R1# show ip interface brief
```

As interfaces relevantes devem estar operacionais:

```text
GigabitEthernet0/0    up    up
GigabitEthernet0/1    up    up
```

---

### Verificar roteamento

```cisco
R1# show ip route
```

R1 deve conter as redes conectadas e a rota padrão em direção ao ISP.

As rotas esperadas incluem:

```text
192.168.10.0/24
200.200.200.0/29
0.0.0.0/0 via 200.200.200.2
```

---

### Limpar traduções de NAT dinâmico

Ao alternar entre testes de NAT dinâmico e PAT, pode ser necessário limpar as traduções dinâmicas existentes.

```cisco
R1# clear ip nat translation *
```

As traduções estáticas permanecem definidas na configuração.

---

### Depurar NAT

Para diagnóstico:

```cisco
R1# debug ip nat
```

Desabilitar a depuração após o teste:

```cisco
R1# undebug all
```

> Os comandos `debug` devem ser usados com cuidado em equipamentos de produção, pois podem gerar grandes volumes de saída e consumir recursos do dispositivo.

---

## Diagnóstico

### 1. Verificar a configuração IP dos hosts

Os hosts internos devem estar na sub-rede correta e utilizar R1 como gateway padrão.

```text
Network:         192.168.10.0/24
Default Gateway: 192.168.10.1
```

Se o gateway padrão estiver ausente ou incorreto, os pacotes destinados a redes externas nunca alcançarão R1.

---

### 2. Verificar as interfaces de R1

```cisco
show ip interface brief
```

Ambas as interfaces devem estar `up/up`.

Se necessário:

```cisco
interface GigabitEthernet0/0
 no shutdown

interface GigabitEthernet0/1
 no shutdown
```

---

### 3. Verificar NAT Inside / Outside

Verificar a configuração em execução:

```cisco
show running-config
```

R1 deve conter:

```cisco
interface GigabitEthernet0/0
 ip nat inside

interface GigabitEthernet0/1
 ip nat outside
```

Inverter essas funções impede o funcionamento correto do NAT.

---

### 4. Verificar a rota padrão

```cisco
show ip route
```

R1 precisa saber para onde encaminhar destinos desconhecidos.

```cisco
ip route 0.0.0.0 0.0.0.0 200.200.200.2
```

---

### 5. Verificar a ACL

Para NAT dinâmico ou PAT, confirmar que a ACL corresponde aos endereços internos.

```cisco
show access-lists
```

Rede esperada:

```text
192.168.10.0 0.0.0.255
```

Lembre-se de que a ACL de NAT identifica tráfego para tradução; ela não está sendo utilizada aqui como uma ACL normal de filtragem de pacotes em uma interface.

---

### 6. Verificar o pool NAT

```cisco
show ip nat statistics
```

Para NAT dinâmico, verificar o pool:

```text
NAT-POOL
200.200.200.4 - 200.200.200.6
```

---

### 7. Gerar tráfego antes de verificar entradas dinâmicas

As traduções de NAT dinâmico e PAT normalmente são criadas quando o tráfego passa pelo roteador.

Se:

```cisco
show ip nat translations
```

não mostrar entradas dinâmicas, primeiro gerar tráfego de um PC interno em direção à rede externa.

---

### 8. Limpar traduções antigas entre testes

Entradas dinâmicas antigas podem permanecer temporariamente e tornar a verificação confusa.

Utilizar:

```cisco
clear ip nat translation *
```

Em seguida, gerar novo tráfego e verificar novamente a tabela de traduções.

---

## Comparação: NAT estático versus NAT dinâmico versus PAT

| Característica | NAT estático | NAT dinâmico | PAT / Overload |
|---|---|---|---|
| Mapeamento | 1:1 | 1:1 enquanto ativo | Muitos:1 |
| Atribuição de endereço público | Permanente | Temporária | Compartilhada |
| Pool de IPs públicos necessário | Não | Sim | Não, quando utiliza o endereço da interface |
| Usa portas para separar hosts | Não | Não | Sim |
| Melhor uso neste laboratório | Servidor interno | Demonstração de pools de endereços | Acesso dos clientes à Internet |
| Eficiência de endereços públicos | Baixa | Média | Alta |

---

## Comparação visual

### NAT estático

```text
192.168.10.10  <---------------->  200.200.200.3
   Server               1:1           Public IP
```

### NAT dinâmico

```text
192.168.10.11 ----\
                    >---- NAT Pool ---- 200.200.200.4
192.168.10.12 ----/                    200.200.200.5
                                      200.200.200.6
```

Cada host ativo consome um endereço público do pool.

### PAT

```text
192.168.10.11 ----\
                    >---- 200.200.200.1
192.168.10.12 ----/

          Same public IP
       Different translations
```

---

## Referência completa de configuração de R1

A seguir está o resumo da configuração principal utilizada ao longo do laboratório.

```cisco
hostname R1

interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown

interface GigabitEthernet0/1
 ip address 200.200.200.1 255.255.255.248
 ip nat outside
 no shutdown

ip route 0.0.0.0 0.0.0.0 200.200.200.2

! Static NAT
ip nat inside source static 192.168.10.10 200.200.200.3

! Dynamic NAT identification
access-list 1 permit 192.168.10.0 0.0.0.255

! Dynamic NAT pool
ip nat pool NAT-POOL 200.200.200.4 200.200.200.6 netmask 255.255.255.248

! Dynamic NAT mapping
ip nat inside source list 1 pool NAT-POOL

! PAT identification
access-list 2 permit 192.168.10.0 0.0.0.255

! PAT / NAT Overload
ip nat inside source list 2 interface GigabitEthernet0/1 overload
```

> Durante os testes práticos, NAT dinâmico e PAT são mais bem observados em etapas separadas. Limpe as traduções dinâmicas anteriores e habilite o método NAT em teste para facilitar a interpretação da tabela de traduções resultante.

---

## Referência completa de configuração do ISP

```cisco
hostname ISP

interface GigabitEthernet0/1
 ip address 200.200.200.2 255.255.255.248
 no shutdown

interface GigabitEthernet0/0
 ip address 8.8.8.1 255.255.255.0
 no shutdown
```

---

## Comandos úteis do Cisco IOS

| Comando | Finalidade |
|---|---|
| `show ip interface brief` | Verificar estado das interfaces e endereços IP |
| `show ip route` | Exibir a tabela de roteamento |
| `show running-config` | Revisar a configuração ativa |
| `show access-lists` | Verificar correspondências de ACL |
| `show ip nat translations` | Exibir entradas de tradução NAT |
| `show ip nat statistics` | Exibir estatísticas e pools NAT |
| `clear ip nat translation *` | Limpar traduções dinâmicas |
| `debug ip nat` | Exibir atividade NAT em tempo real |
| `undebug all` | Desabilitar toda a depuração |

---

## O que foi aprendido

Este laboratório demonstrou que **NAT não é um único método de tradução**. O Cisco IOS fornece diferentes técnicas de NAT para diferentes requisitos de rede.

### NAT estático

O NAT estático cria uma relação permanente:

```text
192.168.10.10 <-> 200.200.200.3
```

Isso é adequado para um servidor que precisa estar sempre acessível pelo mesmo endereço público.

### NAT dinâmico

O NAT dinâmico atribui um endereço público disponível de um pool:

```text
192.168.10.x -> 200.200.200.4 - 200.200.200.6
```

A tradução é temporária e depende da disponibilidade de endereços.

### PAT / NAT Overload

O PAT permite que múltiplos hosts privados compartilhem um endereço IP público:

```text
192.168.10.11 ----\
                    >---- 200.200.200.1
192.168.10.12 ----/
```

O teste bem-sucedido de PAT demonstrou que **PC1 e PC2 podem comunicar-se externamente utilizando o mesmo IP público enquanto o roteador mantém traduções separadas**.

Isso é significativamente mais eficiente que atribuir um endereço IPv4 público diferente a cada dispositivo interno.

---

## Principais aprendizados

- O NAT traduz endereços entre redes privadas e públicas.
- R1 atua como roteador de borda NAT da organização.
- `ip nat inside` identifica a interface voltada à rede privada.
- `ip nat outside` identifica a interface voltada à rede pública.
- O NAT estático fornece um mapeamento permanente **1:1**.
- O servidor `192.168.10.10` é representado externamente como `200.200.200.3`.
- O NAT dinâmico obtém endereços públicos de um pool configurado.
- O pool de NAT dinâmico utiliza de `200.200.200.4` até `200.200.200.6`.
- O NAT dinâmico ainda exige um IP público para cada host traduzido simultaneamente.
- O PAT permite que vários dispositivos internos compartilhem um único IP público.
- PC1 e PC2 compartilham `200.200.200.1` durante o teste de PAT.
- A palavra-chave `overload` habilita PAT no Cisco IOS.
- ACLs padrão podem identificar quais endereços internos devem ser traduzidos.
- O NAT não substitui o roteamento; R1 ainda exige uma rota em direção ao ISP.
- `show ip nat translations` é o principal comando para observar traduções.
- `show ip nat statistics` é útil para verificar interfaces, pools, contadores e comportamento ativo do NAT.
- `clear ip nat translation *` é útil ao alternar entre cenários de teste de NAT.
- O NAT estático é útil para serviços internos publicados, enquanto o PAT é o método mais eficiente para o acesso normal dos clientes à Internet.

---

## Resumo do laboratório

**Lab:** 10 — Tradução de endereços de rede (NAT)  
**Plataforma:** Cisco Packet Tracer  
**Roteador de borda:** Cisco 1941  
**Temas principais:** NAT estático, NAT dinâmico, PAT / NAT Overload, pools NAT, ACLs, interfaces Inside/Outside, roteamento, verificação e diagnóstico.

Este laboratório simula uma organização conectada a um ISP e demonstra como um roteador Cisco traduz endereços IPv4 privados em endereços públicos sob diferentes estratégias de NAT.
