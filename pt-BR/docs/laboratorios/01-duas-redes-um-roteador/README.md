# Lab 01 — Duas redes, um roteador

[English](../../../../docs/labs/01-two-networks-one-router/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/01-two-networks-one-router.pkt) · [Próximo laboratório](../02-tres-redes-dois-roteadores/README.md)

## Objetivo
Conectar dois PCs em redes diferentes (192.168.1.0/24 e 192.168.2.0/24)
por meio de um único roteador e fazer com que se comuniquem entre si.

## Topologia
![topologia](../../../../assets/images/01-two-networks-one-router/topology.png)

```
PC0 -- Switch0 -- G0/0 [Router] G0/1 -- Switch1 -- PC1
```

## Regras
- PC0 e PC1 NÃO devem estar na mesma rede.
- Cada lado do roteador deve pertencer a uma rede diferente.
- Endereçamento IP configurado via DHCP, com dois pools separados no roteador
  (um por rede).

## Configuração
- Rede A: `192.168.1.0/24` — gateway `192.168.1.1`
- Rede B: `192.168.2.0/24` — gateway `192.168.2.1`
- Endereços IP atribuídos via DHCP configurado diretamente no roteador.

### Comandos utilizados
```
ip dhcp pool MY_NETWORK1
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1

ip dhcp pool MY_NETWORK2
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
```

## Problema encontrado e correção
O PC1 não conseguia fazer ping no PC0. A causa era a configuração incompleta do pool DHCP —
o gateway padrão não estava sendo atribuído corretamente a um dos PCs.
Após revisar e completar a configuração do pool, o PC recebeu o
gateway correto e o ping funcionou, com TTL de 127 confirmando que o
pacote havia passado pelo roteador.

## Resultado
```
C:\>ping 192.168.1.2

Reply from 192.168.1.2: bytes=32 time<1ms TTL=127
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.1.2:
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

## O que aprendi
- Um host se comunica diretamente apenas com outros hosts da sua própria rede.
- Para qualquer destino fora da sua própria rede, um host encaminha o pacote
  ao seu gateway padrão.
- O roteador decide, com base na tabela de roteamento, por qual interface
  encaminhar o pacote.
- Um TTL menor na resposta de ping indica que o pacote passou por pelo
  menos um roteador (cada salto reduz o TTL em 1).
