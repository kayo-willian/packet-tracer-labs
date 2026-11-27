# Lab 03 — Filial e matriz (comunicação entre unidades)

[English](../../../../docs/labs/03-interconnection-of-branch-with-central-server/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/03-interconnection-of-branch-with-central-server.pkt) · [Laboratório anterior](../02-tres-redes-dois-roteadores/README.md) · [Próximo laboratório (EN)](../../../../docs/labs/04-dns-server/README.md)

## Objetivo
Simular a comunicação entre duas unidades, uma filial e uma
matriz, conectadas por meio de dois roteadores. O objetivo era permitir que
os PCs da rede da filial alcançassem um servidor localizado na rede
da matriz.

## Topologia
![topologia](../../../../assets/images/03-interconnection-of-branch-with-central-server/topology.png)

```
BRANCH                                          HEADQUARTERS

PC0, PC1, PC2, PC3, PC4                         PC5, PC6, PC7, PC8, Server0
        |                                                |
     Switch0                                          Switch1
        |                                                |
     Router0 ------------- link between routers ------ Router1
```

- Filial: 1 switch (Cisco 2960), 1 roteador (Cisco 2911), 5 PCs (PC0 a PC4)
- Matriz: 1 switch (Cisco 2960), 1 roteador (Cisco 2911), 4 PCs (PC5 a PC8), 1 servidor
- Router0 e Router1 estão conectados diretamente entre si.

## Tabela de endereçamento

| Rede | Endereço | Gateway | Observações |
|---------|---------|---------|-------|
| LAN da filial | `192.168.1.0/24` | `192.168.1.1` (Router0, Gi0/0) | PCs recebem endereços via DHCP |
| Enlace entre roteadores | `192.168.2.0/24` | n/a | Sem hosts aqui, apenas Router0 (Gi0/1, `192.168.2.1`) e Router1 (Gi0/1, `192.168.2.2`) comunicando-se entre si |
| LAN da matriz | `192.168.3.0/24` | `192.168.3.1` (Router1, Gi0/0) | PCs recebem endereços via DHCP, Server0 tem IP estático: `192.168.3.10` |

Nota: como o endereçamento dos PCs vem do DHCP, os endereços individuais dos PCs mudam
ligeiramente a cada reabertura da simulação. Os endereços de rede, gateway e
servidor acima permanecem fixos.

## Resumo da configuração

- DHCP configurado no Router0 para a rede da filial.
- DHCP configurado no Router1 para a rede da matriz.
- Endereçamento IP configurado em cada interface dos roteadores (lado da LAN e
  enlace entre os dois roteadores).
- Gateway padrão atribuído a cada LAN, correspondendo à interface do roteador
  conectada a ela.
- Server0 conectado à LAN da matriz.
- Rotas estáticas configuradas em ambos os roteadores para que cada um saiba alcançar
  a rede do outro lado.
- Conectividade testada com ping entre filial e matriz e por meio do
  acesso ao servidor a partir de um PC da filial.

### Rotas estáticas
No Router0, informando como alcançar a rede da matriz por meio do
Router1:
```
ip route 192.168.3.0 255.255.255.0 192.168.2.2
```

No Router1, informando como alcançar a rede da filial por meio do Router0:
```
ip route 192.168.1.0 255.255.255.0 192.168.2.1
```

## Problema encontrado e como o resolvi
A principal dificuldade deste laboratório não foi o DHCP; essa parte ocorreu sem problemas
porque eu já havia configurado isso nos laboratórios anteriores. O verdadeiro desafio foi
compreender corretamente o comando `ip route`, especificamente o conceito de
próximo salto.

No início, supus que a rota estática deveria apontar diretamente para a
própria rede de destino, como se eu simplesmente dissesse ao roteador "essa
rede existe lá". Os testes mostraram que isso não bastava. O que
realmente precisa constar na rota é o endereço IP da interface do roteador
vizinho na rede compartilhada entre os dois roteadores, não o endereço da
rede de destino final.

Em outras palavras, um roteador não envia um pacote diretamente a uma rede
distante à qual não está conectado. Ele envia o pacote ao próximo dispositivo da
sequência, o vizinho ao qual está diretamente conectado, e esse vizinho decide
para onde enviá-lo em seguida. Compreender que um pacote avança salto a salto
por interfaces diretamente conectadas, em vez de saltar diretamente ao seu
destino final, foi o principal entendimento que adquiri neste laboratório.

## Resultado

Tabela de roteamento do Router0, mostrando a rota estática para a rede
da matriz:
![show ip route router0](../../../../assets/images/03-interconnection-of-branch-with-central-server/show-ip-route-router0.png)

Tabela de roteamento do Router1, mostrando a rota estática para a rede da filial:
![show ip route router1](../../../../assets/images/03-interconnection-of-branch-with-central-server/show-ip-route-router1.png)

Um PC da filial (PC0) acessando a página web do servidor da matriz:
![acesso HTTP ao servidor](../../../../assets/images/03-interconnection-of-branch-with-central-server/http-server-access.png)

Ping de um PC da filial (PC0) para o servidor em `192.168.3.10`:
```
C:\>ping 192.168.3.10

Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time<1ms TTL=126
Reply from 192.168.3.10: bytes=32 time<1ms TTL=126
Reply from 192.168.3.10: bytes=32 time<1ms TTL=126
Reply from 192.168.3.10: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.3.10:
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

TTL de 126 confirma que o pacote passou por dois roteadores (Router0 e
Router1) para alcançar o servidor, um salto a mais que em uma configuração com um roteador.

- PCs da rede da filial conseguem fazer ping em dispositivos da rede
  da matriz.
- PCs da rede da filial conseguem acessar o servidor localizado na
  matriz.
- A comunicação entre as duas unidades está funcionando como esperado.

## O que aprendi
- O próximo salto de uma rota estática deve ser o endereço de um dispositivo vizinho
  diretamente conectado, não o endereço da rede de destino final.
- Os dados passam de roteador a roteador, um salto por vez; cada roteador só
  precisa saber para onde encaminhar o pacote em seguida, não o caminho inteiro.
- Configurar DHCP em múltiplas LANs é simples quando se entende como
  fazê-lo em uma rede; basta repetir por unidade.
- Essa topologia (filial e matriz conectadas por seus próprios
  roteadores) é uma versão simplificada de como empresas reais conectam
  escritórios em locais distintos.
