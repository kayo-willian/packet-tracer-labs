# Lab 04 — Resolução DNS com um servidor web

[English](../../../../docs/labs/04-dns-server/README.md) · [Índice dos laboratórios](../../README.md) · [Repositório](../../../README.md) · [Simulação Packet Tracer](../../../../simulations/04-dns-server.pkt) · [Laboratório anterior](../03-interligacao-de-filial-e-matriz/README.md) · [Próximo laboratório](../05-sub-redes-dns-e-servidor-web/README.md)

## Objetivo
Configurar um servidor DNS para que um PC acesse um site digitando seu nome de domínio
em vez do endereço IP, e observar o que acontece quando um PC tenta
acessar esse nome antes de ter o DNS configurado.

## Topologia
![topologia](../../../../assets/images/04-dns-server/topology.png)

```
PC0, PC1 -- Switch0 -- Router0 -- Switch1 -- Server0 (DNS + Web)
```

- PC0 e PC1 estão em uma rede, conectados pelo Switch0 ao Router0.
- Server0 está em uma rede separada, conectado pelo Switch1 ao
  Router0. Ele executa tanto o serviço DNS quanto o HTTP.
- Todos os dispositivos utilizaram endereçamento IP estático, sem DHCP desta vez, para que
  o campo Servidor DNS de cada PC pudesse ser configurado manualmente.

## Tabela de endereçamento

| Dispositivo | IP | Máscara | Gateway | Servidor DNS |
|--------|----|----|---------|------------|
| Router0, Gi0/0 | `192.168.1.1` | `255.255.255.0` | n/a | n/a |
| Router0, Gi0/1 | `192.168.2.1` | `255.255.255.0` | n/a | n/a |
| PC0 | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | `192.168.2.10` |
| PC1 | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` | `192.168.2.10` |
| Server0 | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` | n/a |

## Configuração DNS
Serviço DNS habilitado no Server0, com um único registro A:

![configuração DNS](../../../../assets/images/04-dns-server/dns-config.png)

| Nome | Tipo | Endereço |
|------|------|---------|
| `www.empresa.com` | Registro A | `192.168.2.10` |

## A página web
Uma página HTML simples foi colocada no servidor para ter algo real para carregar
quando a resolução DNS funcionasse. Código-fonte completo abaixo.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Empresa Ltda.</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            color: #333;
            line-height: 1.6;
        }

        header {
            background-color: #6d4aff;
            color: white;
            padding: 2rem;
            text-align: center;
        }

        nav {
            background-color: #5a3fd6;
            padding: 1rem;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        nav a:hover {
            text-decoration: underline;
        }

        main {
            max-width: 900px;
            margin: 2rem auto;
            padding: 2rem;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        section {
            margin-bottom: 2rem;
        }

        h1 {
            margin-bottom: 1rem;
        }

        h2 {
            color: #6d4aff;
            margin-bottom: 1rem;
        }

        p {
            margin-bottom: 1rem;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 1rem;
            margin-top: 2rem;
        }

        .contact-info {
            background-color: #e8e4ff;
            padding: 1rem;
            border-left: 4px solid #6d4aff;
        }
    </style>
</head>
<body>
    <header>
        <h1>Bem-vindo à Empresa Ltda.</h1>
        <p>Soluções inovadoras para o seu negócio</p>
    </header>

    <nav>
        <a href="#home">Início</a>
        <a href="#sobre">Sobre</a>
        <a href="#servicos">Serviços</a>
        <a href="#contato">Contato</a>
    </nav>

    <main id="home">
        <section>
            <h2>Sobre Nós</h2>
            <p>Fundada em 2020, a Empresa Ltda. se dedica a oferecer as melhores soluções tecnológicas para empresas de todos os tamanhos.</p>
            <p>Nossa missão é transformar negócios através da inovação e excelência no atendimento.</p>
        </section>

        <section id="servicos">
            <h2>Nossos Serviços</h2>
            <ul>
                <li>Consultoria em TI</li>
                <li>Desenvolvimento de Software</li>
                <li>Infraestrutura de Rede</li>
                <li>Suporte Técnico 24/7</li>
                <li>Cibersegurança</li>
            </ul>
        </section>

        <section id="contato">
            <h2>Entre em Contato</h2>
            <div class="contact-info">
                <p><strong>Email:</strong> contato@empresa.com</p>
                <p><strong>Telefone:</strong> (11) 9999-9999</p>
                <p><strong>Endereço:</strong> Av. Principal, 1000 - São Paulo, SP</p>
                <p><strong>Horário:</strong> Seg-Sex: 08:00 às 18:00</p>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 Empresa Ltda. Todos os direitos reservados.</p>
        <p>Página hospedada via DNS - www.empresa.com</p>
    </footer>
</body>
</html>
```

## Antes e depois
Antes de preencher o campo Servidor DNS no PC, digitar o nome de domínio
falha, pois o PC não tem como traduzi-lo em um IP:

![antes, nome do host não resolvido](../../../../assets/images/04-dns-server/before.png)

Depois de configurar o campo Servidor DNS como `192.168.2.10`, a mesma URL
é resolvida corretamente e carrega a página:

![depois, página carregada](../../../../assets/images/04-dns-server/after.png)

## Problema encontrado
Ao revisar as capturas de configuração dos PCs para este README, uma
delas (PC1) mostra `198.168.1.1` no campo Gateway Padrão, com um erro
no primeiro octeto; deveria ser `192.168.1.1` para corresponder ao restante da
rede. Isso não apareceu nos testes porque o PC1 não foi o dispositivo
utilizado para testar a resolução DNS, mas vale corrigir antes de depender desse
PC para algo que precise sair de sua própria rede, pois um endereço incorreto de gateway
nesse campo impediria o acesso a dispositivos fora de sua própria
sub-rede.

## O que aprendi
- O DNS existe para traduzir um nome legível por humanos em um endereço IP; um PC
  não consegue resolver um domínio sozinho, precisa conhecer um servidor DNS que saiba
  alcançar, configurado em seus próprios parâmetros IP.
- O campo Servidor DNS no PC não é um enfeite opcional; sem ele,
  digitar um nome de domínio simplesmente falha, mesmo que a rede subjacente e
  o servidor web estejam funcionando perfeitamente.
- Um registro A é um elemento básico do DNS, mapeando um nome para um
  endereço IP.
- O mesmo dispositivo pode executar mais de um serviço simultaneamente; neste caso, o
  mesmo servidor atendia tanto DNS quanto HTTP.
- Conferir cuidadosamente cada campo IP é importante; um único erro de digitação no
  endereço do gateway pode passar despercebido e interromper silenciosamente a conectividade
  daquele dispositivo depois.
