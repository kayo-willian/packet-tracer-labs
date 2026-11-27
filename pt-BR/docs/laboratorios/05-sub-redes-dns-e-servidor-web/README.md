# Lab 05 — Sub-redes, DNS e servidor web

[English](../../../../docs/labs/05-subnetting-dns-and-web-server/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/05-subnetting-dns-and-web-server.pkt) · [Laboratório anterior](../04-servidor-dns/README.md) · [Próximo laboratório](../06-vlan-router-on-a-stick/README.md)

## Objetivo
Praticar subnetting pela primeira vez com endereçamento estático, dividindo
uma única rede `/24` em três sub-redes menores `/28`, e adicionar DNS e
serviços HTTP/web no mesmo servidor, acessíveis pelo nome em vez
do IP.

O objetivo principal era compreender, na prática, conceitos como endereço
de rede, intervalo de hosts, endereço de broadcast e como um roteador conecta
sub-redes separadas por interfaces diferentes.

## Topologia
![topologia](../../../../assets/images/05-subnetting-dns-and-web-server/topology.png)

```
IT SECTOR                HR SECTOR                SERVERS SECTOR

IT-0, IT-1, IT-2         HR-0, HR-1, HR-2          Server-PT (DNS + Web)
     |                        |                          |
  Switch-IT               Switch-HR                  Switch-SRV
     |                        |                          |
     +----------------------- Router ----------------------+
       (Gi0/0)              (Gi0/1)                  (Gi0/2)
```

- 1 roteador, 3 switches, 6 PCs, 1 servidor
- 3 sub-redes, todas derivadas da mesma faixa privada `192.168.1.0/24`,
  dividida usando `/28`
- Dispositivos conectados com cabos Copper Straight Through (cabo direto)
- O servidor executa os serviços DNS e HTTP/web na mesma máquina

## Endereçamento

| Rede | CIDR | Máscara | Gateway | Intervalo utilizável de hosts | Broadcast | Dispositivos |
|---------|------|------|---------|--------------------|-----------|---------|
| IT | `192.168.1.0/28` | `255.255.255.240` | `192.168.1.1` | `.2` a `.14` | `.15` | IT-0 (`.2`), IT-1 (`.3`), IT-2 (`.4`) |
| HR | `192.168.1.16/28` | `255.255.255.240` | `192.168.1.17` | `.18` a `.30` | `.31` | HR-0 (`.18`), HR-1 (`.19`), HR-2 (`.20`) |
| Servidores | `192.168.1.32/28` | `255.255.255.240` | `192.168.1.33` | `.34` a `.46` | `.47` | Server-PT (`.34`), executando DNS e HTTP/web |

Todos os PCs e o servidor receberam endereçamento estático. O campo Servidor DNS
de cada PC aponta para `192.168.1.34`, o mesmo servidor que executa o serviço DNS.

## Resumo da configuração
- Interfaces do roteador:
  - `GigabitEthernet0/0`: `192.168.1.1/28` (IT)
  - `GigabitEthernet0/1`: `192.168.1.17/28` (HR)
  - `GigabitEthernet0/2`: `192.168.1.33/28` (Servidores)
- Nenhuma rota estática foi necessária; as três sub-redes estão diretamente conectadas
  ao mesmo roteador, uma por interface.
- Endereçamento IP estático em cada PC e no servidor, sem DHCP neste laboratório.

Interfaces do roteador confirmadas como ativas com `show ip interface brief`:
![interfaces do roteador](../../../../assets/images/05-subnetting-dns-and-web-server/router-interfaces.png)

## Configuração DNS
Serviço DNS habilitado no Server-PT, com um único registro A:

![registro DNS](../../../../assets/images/05-subnetting-dns-and-web-server/dns-record.png)

| Nome | Tipo | Endereço |
|------|------|---------|
| `www.company.com` | Registro A | `192.168.1.34` |

## Servidor web
Uma página de teste simples foi criada para a empresa fictícia "Company", confirmando
que o servidor está online e identificando-o como um ambiente de laboratório.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Company Test Server</title>
</head>
<body>
    <h1>Welcome to Company</h1>
    <p>This is a test website hosted on the company's web server.</p>
    <hr>
    <h2>Server Status</h2>
    <p>Web server: <strong>Online</strong></p>
    <p>Domain: <strong>www.company.com</strong></p>
    <p>Network laboratory test environment.</p>
</body>
</html>
```

Acessada pelo nome de domínio (não pelo IP) a partir de um PC da sub-rede IT:
![página web acessada pelo domínio](../../../../assets/images/05-subnetting-dns-and-web-server/web-page.png)

## Testes de conectividade

Testados a partir do IT-0:

```
C:\>ping 192.168.1.18

Pinging 192.168.1.18 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.18: bytes=32 time<1ms TTL=127
Reply from 192.168.1.18: bytes=32 time<1ms TTL=127
Reply from 192.168.1.18: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.1.18:
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

C:\>ping 192.168.1.34

Pinging 192.168.1.34 with 32 bytes of data:

Reply from 192.168.1.34: bytes=32 time<1ms TTL=127
Reply from 192.168.1.34: bytes=32 time<1ms TTL=127
Reply from 192.168.1.34: bytes=32 time<1ms TTL=127
Reply from 192.168.1.34: bytes=32 time=1ms TTL=127

Ping statistics for 192.168.1.34:
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```
![teste de conectividade](../../../../assets/images/05-subnetting-dns-and-web-server/connectivity-test.png)

Isso confirma que IT-0 (sub-rede IT) alcançou HR-0 (sub-rede HR) com sucesso
através do roteador, além de alcançar o servidor (sub-rede Servidores) diretamente pelo
IP. O primeiro timeout no ping para HR é compatível com o atraso da resolução ARP
no primeiro pacote, mesmo padrão observado nos laboratórios anteriores.

O acesso a `www.company.com` pelo nome de domínio a partir de IT-0 e o acesso à
página web via HTTP usando esse mesmo domínio também foram testados e
confirmados com sucesso, como mostrado nas seções de DNS e servidor web acima.
O ping entre IT-0 e IT-1 (mesma sub-rede) e o acesso de HR-0 ao servidor
também foram testados com sucesso, embora não tenha sido guardada uma captura separada
dessas execuções específicas.

## Problemas e diagnóstico
A matemática de subnetting foi a principal dificuldade neste laboratório. Calcular o
endereço de rede, o intervalo de hosts e o endereço de broadcast à mão para cada bloco
`/28` não foi simples inicialmente. Uma calculadora online de sub-redes foi
usada para conferir os números e confirmar que estavam corretos antes de aplicá-los
no Packet Tracer. O objetivo não era simplesmente copiar o resultado da
calculadora, mas utilizá-la para verificar o raciocínio manual enquanto ainda
aprendia o conceito, sem deixar de compreendê-lo.

Um pequeno erro de digitação aconteceu durante os testes: um ping foi enviado por engano para
`192.168.1.334` (um dígito a mais), que corretamente falhou com erro de host não
encontrado porque esse não é um endereço válido. Não foi um problema de configuração,
apenas um erro de digitação, mas é um bom lembrete de que o Packet
Tracer valida o próprio formato do endereço.

## Raciocínio de subnetting
Partindo de `192.168.1.0/24` e usando uma máscara `/28`, cada bloco de sub-rede
tem exatamente 16 endereços, pois sobram 4 bits para endereçamento de hosts
(2^4 = 16). Por isso cada sub-rede começa em um múltiplo de 16: `.0`,
`.16`, `.32` e assim por diante. De cada bloco de 16 endereços, o primeiro
é reservado como endereço de rede, o último como endereço de broadcast,
restando 14 endereços utilizáveis para hosts e gateway entre eles.

Foi assim que as três sub-redes ficaram como `192.168.1.0/28` (IT),
`192.168.1.16/28` (HR) e `192.168.1.32/28` (Servidores), cada uma
uma parte separada do mesmo bloco `/24` original.

## Resultado
- As três sub-redes estão corretamente separadas e cada uma é acessível por
  sua própria interface do roteador.
- Hosts em sub-redes diferentes (IT e HR) conseguem se comunicar entre si
  através do roteador.
- O DNS resolve `www.company.com` para o IP do servidor.
- A página web é acessível pelo nome de domínio, não apenas pelo IP,
  confirmando que DNS e HTTP funcionam juntos.

## O que aprendi
- Uma máscara `/28` cria blocos de 16 endereços cada.
- Toda sub-rede tem um endereço de rede, um endereço de broadcast e um intervalo
  utilizável de hosts entre eles; os dois endereços reservados não podem ser atribuídos a um dispositivo.
- `255.255.255.240` é o mesmo que `/28`, apenas escrito de outra forma.
- `192.168.1.0/28` e `192.168.1.16/28` são duas sub-redes completamente
  separadas, embora venham do mesmo bloco `/24`.
- Um roteador pode conectar múltiplas sub-redes dando a cada uma sua própria
  interface, e hosts em sub-redes diferentes precisam passar pelo roteador
  para alcançar uns aos outros.
- Também compreendi melhor a diferença entre um endereço de rede,
  um endereço de host e um endereço de broadcast, três coisas fáceis de
  confundir inicialmente.
- Usar uma calculadora de sub-redes para conferir o trabalho manual é uma maneira razoável
  de aprender, desde que o objetivo continue sendo entender a matemática, não apenas
  obter os números corretos.
