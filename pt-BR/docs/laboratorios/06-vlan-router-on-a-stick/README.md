# Lab 06 — VLANs com Router on a Stick

[English](../../../../docs/labs/06-vlan-router-on-a-stick/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/06-vlan-router-on-a-stick.pkt) · [Laboratório anterior](../05-sub-redes-dns-e-servidor-web/README.md) · [Próximo laboratório](../07-technova-solutions/README.md)

## Objetivo
Aprender VLANs pela primeira vez, dividindo um único switch em duas redes
lógicas (em vez de usar dois switches físicos separados como nos
laboratórios anteriores), e conectá-las por um roteador usando uma única interface
física dividida em subinterfaces (Router on a Stick).

## Topologia
![topologia](../../../../assets/images/06-vlan-router-on-a-stick/topology.png)

```
PC0 (VLAN 10)                              PC1 (VLAN 20)
      |                                          |
      +------------------ Switch0 ---------------+
                              |
                          (trunk link)
                              |
                          Router1
                    (Gi0/0.10 and Gi0/0.20,
                     subinterfaces on the same
                     physical port)
```

- 1 roteador (Cisco 2911), 1 switch (Cisco 2960), 2 PCs
- Ambos os PCs se conectam ao mesmo switch físico, mas estão em VLANs
  diferentes, não em switches diferentes como nos laboratórios anteriores
- O switch se conecta ao roteador por um único enlace trunk

## Endereçamento

| VLAN | Rede | Máscara | Gateway (subinterface do roteador) | PC |
|------|---------|------|----------------------------------|-----|
| 10 (IT) | 192.168.1.0/28 | 255.255.255.240 | 192.168.1.1 (Gi0/0.10) | PC0, 192.168.1.10 |
| 20 (HR) | 192.168.1.16/28 | 255.255.255.240 | 192.168.1.17 (Gi0/0.20) | PC1, 192.168.1.20 |

## Resumo da configuração

### Switch
```
vlan 10
name IT
exit

vlan 20
name HR
exit

interface fastEthernet0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet0/2
switchport mode access
switchport access vlan 20
exit
```

A porta que conecta ao roteador foi configurada em modo trunk para poder
transportar tráfego das duas VLANs simultaneamente:
```
interface fastEthernet0/[trunk port]
switchport mode trunk
exit
```

Confirmado com `show vlan brief`:
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/3, Fa0/4, Fa0/5, Fa0/6
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24, Gig0/1, Gig0/2
10   IT                               active    Fa0/1
20   HR                               active    Fa0/2
```

### Roteador (subinterfaces)
```
interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.1.1 255.255.255.240
exit

interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.1.17 255.255.255.240
exit

interface GigabitEthernet0/0
no shutdown
exit
```

A interface física (`GigabitEthernet0/0`) não tem endereço IP
próprio, apenas as subinterfaces têm. Confirmado com `show ip interface brief`:
```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES manual up                    up
GigabitEthernet0/0.10  192.168.1.1     YES manual up                    up
GigabitEthernet0/0.20  192.168.1.17    YES manual up                    up
```

### PCs
Endereçamento IP estático:
- PC0: `192.168.1.10`, máscara `255.255.255.240`, gateway `192.168.1.1`
- PC1: `192.168.1.20`, máscara `255.255.255.240`, gateway `192.168.1.17`

## Problemas e diagnóstico
Este laboratório teve mais pequenos erros ao longo do caminho que os anteriores, todos
dignos de serem mantidos na documentação, pois fizeram parte do aprendizado da sintaxe
de VLAN pela primeira vez.

- **Espaço ausente em um comando.** Digitei `vlan10` em vez de `vlan 10`;
  o switch rejeitou como entrada inválida. Corrigido adicionando o espaço.
- **Erro de digitação em `access`.** Digitei `switchport mode acess` (faltando um "s"),
  rejeitado e corrigido na linha seguinte.
- **Palavra-chave incompleta.** Digitei `switch access vlan 20` em vez de
  `switchport access vlan 20`, faltando a palavra completa `switchport`, também
  rejeitado e corrigido.
- **`show vlan brief` executado no modo errado.** Tentei executá-lo enquanto
  ainda estava no modo de configuração global, onde não é válido; precisei
  usar `exit` para voltar ao modo privilegiado primeiro.
- **Erro de digitação em `ip address`.** Escrevi `ip adress` (faltando um "d") ao
  configurar uma subinterface, rejeitado e corrigido imediatamente.
- **Confusão sobre IP na interface física.** Antes de compreender completamente
  Router on a Stick, tentei atribuir um endereço IP
  diretamente a `GigabitEthernet0/0` (a interface física, sem uma
  subinterface). Não é assim que esta configuração funciona; a interface física
  deve ficar sem IP próprio, apenas as subinterfaces (`.10` e
  `.20`) recebem endereços. Removi-o com `no ip address` quando
  compreendi isso.
- **Sem roteador na topologia inicialmente.** Testei inicialmente os dois PCs
  conectados apenas pelo switch, sem roteador, para observar
  o que aconteceria. O ping falhou; PC0 e PC1 em VLANs diferentes ficam
  completamente isolados entre si sem algo para rotear entre
  elas. Isso confirmou o funcionamento do isolamento por VLAN e deixou
  claro por que a etapa do roteador era necessária.
- **Ping falhando mesmo com todo o restante configurado.** Após configurar trunk,
  VLANs e subinterfaces, o ping entre PC0 e PC1
  ainda falhava com 100% de perda. A causa real era muito mais simples que
  o esperado: ambos os PCs ainda tinham `0.0.0.0` como Gateway Padrão, nunca
  configurado. Depois de definir o gateway correto em cada PC (`192.168.1.1`
  no PC0, `192.168.1.17` no PC1), o ping funcionou.

## Resultado
Ping do PC0 para PC1 (192.168.1.20):
```
C:\>ping 192.168.1.20

Pinging 192.168.1.20 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.20: bytes=32 time<1ms TTL=127
Reply from 192.168.1.20: bytes=32 time<1ms TTL=127
Reply from 192.168.1.20: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.1.20:
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

Ping do PC1 para PC0 (192.168.1.10):
```
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=25ms TTL=127
Reply from 192.168.1.10: bytes=32 time<1ms TTL=127
Reply from 192.168.1.10: bytes=32 time<1ms TTL=127
Reply from 192.168.1.10: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.1.10:
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

O TTL de 127 confirma que o pacote passou por exatamente um roteador, o
mesmo roteador que atende ambas as VLANs por suas subinterfaces. O único
timeout no primeiro ping é compatível com o atraso habitual de resolução
ARP observado na primeira tentativa nos laboratórios anteriores.

## O que aprendi
- Uma VLAN divide um único switch físico em redes lógicas separadas,
  como alternativa ao uso de vários switches físicos. Dois dispositivos em
  VLANs diferentes, conectados ao mesmo switch, não conseguem alcançar um ao
  outro sem algo roteando entre as VLANs, exatamente o mesmo
  isolamento que redes físicas separadas têm.
- Uma porta trunk transporta tráfego de múltiplas VLANs por um único enlace
  físico, marcando cada quadro para que o destino saiba a qual VLAN ele
  pertence.
- Router on a Stick permite que uma interface física do roteador atenda múltiplas
  VLANs, dividindo-a em subinterfaces, cada uma com sua própria
  marcação `encapsulation dot1Q` e seu próprio endereço IP.
- A interface física usada para subinterfaces não deve ter seu próprio
  endereço IP; as subinterfaces carregam o endereçamento, e a interface física
  apenas precisa estar ativa.
- Não importa quão correta seja a configuração de VLANs, trunk e subinterfaces,
  nada disso funciona se os PCs não tiverem o gateway
  padrão correto. Essa única configuração ausente foi a razão real
  pela qual a conectividade falhou mesmo com todo o restante correto.
- Testar propositalmente o cenário de falha (ping entre VLANs sem
  roteador presente) foi uma maneira útil de confirmar que o isolamento por VLAN
  funcionava antes de acrescentar o roteador à topologia.
