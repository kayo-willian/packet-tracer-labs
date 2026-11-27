# Lab 02 — Três redes, dois roteadores (roteamento estático)

[English](../../../../docs/labs/02-three-networks-two-routers/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/02-three-networks-two-routers.pkt) · [Laboratório anterior](../01-duas-redes-um-roteador/README.md) · [Próximo laboratório](../03-interligacao-de-filial-e-matriz/README.md)

## Objetivo
Conectar três redes separadas por meio de dois roteadores, utilizando uma rota estática
para que cada roteador saiba alcançar a rede à qual não está diretamente
conectado.

## Topologia
![topologia](../../../../assets/images/02-three-networks-two-routers/topology.png)

```
PC0, PC1, PC2 -- Switch0 -- G0/1 [Router0] G0/0 --- G0/0 [Router1] G0/1 -- Switch1 -- PC3, PC4, PC5
```

Três redes no total:

- Rede A: `192.168.1.0/24`, conectada ao Router0 (onde estão os PCs)
- Rede B: `192.168.2.0/24`, o enlace entre Router0 e Router1, sem PCs
  aqui, apenas os dois roteadores se comunicando entre si
- Rede C: `192.168.3.0/24`, conectada ao Router1 (onde estão os PCs)

Router0 e Router1 estão conectados entre si com um cabo crossover em
suas portas Gigabit (mesmo tipo de dispositivo nas duas pontas do enlace).

## Configuração

- Router0
  - GigabitEthernet0/1: `192.168.1.1/24` (Rede A)
  - GigabitEthernet0/0: `192.168.2.1/24` (Rede B)
- Router1
  - GigabitEthernet0/0: `192.168.2.2/24` (Rede B)
  - GigabitEthernet0/1: `192.168.3.1/24` (Rede C)
- IPs dos PCs atribuídos via pools DHCP configurados em cada roteador (não
  estáticos desta vez, pois o foco deste laboratório eram os roteadores, não os PCs).

### Rotas estáticas
No Router0, informando como alcançar a Rede C por meio do Router1:
```
ip route 192.168.3.0 255.255.255.0 192.168.2.2
```

No Router1, informando como alcançar a Rede A por meio do Router0:
```
ip route 192.168.1.0 255.255.255.0 192.168.2.1
```

## Problemas encontrados e como os corrigi
Este laboratório exigiu muito mais tentativa e erro que o Lab 01. Sendo sincero
sobre o que realmente aconteceu:

- **Endereços IP duplicados entre interfaces.** Em determinado momento, atribuí
  o mesmo endereço a duas interfaces diferentes no mesmo roteador sem
  perceber, e o roteador indicou `%IP-4-DUPADDR: Duplicate address`.
  Tive que voltar a cada interface com `show ip route` e conferir
  qual endereço pertencia a cada uma antes de reatribuí-los corretamente.
- **Comandos incompletos.** Executei `ip address` várias vezes sem o
  IP e a máscara depois dele e recebi repetidamente `% Incomplete command.`.
  Um erro simples: digitei rápido demais e esqueci o restante da linha.
- **Conflito no pool DHCP.** Como usei DHCP para os PCs, encontrei um
  aviso `%DHCPD-4-PING_CONFLICT`, no qual o roteador detectou outro dispositivo
  já respondendo pelo endereço que estava prestes a distribuir. Isso aconteceu
  por causa do problema anterior de IP duplicado nas interfaces; assim que
  foi corrigido, o conflito deixou de ocorrer.
- **Esquecimento inicial da rota estática.** A primeira tentativa de ping
  do PC0 para um PC na Rede C falhou com `Destination host unreachable`
  vindo do meu próprio gateway. Foi nesse momento que percebi que os roteadores
  não conheciam automaticamente redes às quais não estavam diretamente
  conectados, exatamente a razão da existência das rotas estáticas. Executar
  `show ip route` em cada roteador antes de adicionar a rota confirmou que
  a rede ausente não estava na tabela.

Nenhum desses problemas foi um erro de lógica de roteamento; foram deslizes de digitação ou
configuração ao longo do caminho. Quando as interfaces receberam os endereços corretos,
sem conflitos, e ambas as rotas estáticas foram configuradas, tudo
funcionou.

## Resultado

Router0:
![show ip route router0](../../../../assets/images/02-three-networks-two-routers/show-ip-route-0.png)

Router1:
![show ip route router1](../../../../assets/images/02-three-networks-two-routers/show-ip-route-1.png)

Ping do PC0 para um PC na Rede C:
```
C:\>ping 192.168.3.4

Pinging 192.168.3.4 with 32 bytes of data:

Request timed out.
Request timed out.
Reply from 192.168.3.4: bytes=32 time<1ms TTL=126
Reply from 192.168.3.4: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.3.4:
Packets: Sent = 4, Received = 2, Lost = 2 (50% loss)
```

O tempo limite dos dois primeiros pacotes também era esperado aqui, pelo mesmo atraso de
resolução ARP do Lab 01, desta vez com dois saltos por roteadores em vez de
um. Assim que o caminho foi resolvido, as respostas chegaram normalmente. O TTL
de 126 (em vez de 127 como no Lab 01) confirma que o pacote passou por
dois roteadores em vez de um; cada salto reduz o TTL em 1.

## O que aprendi
- Um roteador conhece apenas as redes às quais está diretamente conectado, a menos
  que seja explicitamente informado sobre outras.
- `ip route <destination network> <mask> <next hop>` é como se ensina manualmente
  um roteador sobre uma rede que não está diretamente conectada a ele.
- `show ip route` é a maneira mais rápida de verificar o que um roteador realmente conhece
  antes de presumir que um problema de roteamento seja algo mais complexo.
- A maior parte da dificuldade real deste laboratório não foi o conceito de roteamento
  em si, mas erros de digitação e configurações duplicadas. Reduzir o ritmo
  e conferir cada interface antes de passar à próxima teria
  evitado muitas idas e vindas.
- O TTL diminuir em 1 por salto é uma maneira simples, mas útil, de confirmar por
  quantos roteadores um pacote realmente passou.
