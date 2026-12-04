<div align="center">

# Chat Cliente-Servidor em Delphi 7

Português | [English](README.en.md)

Chat em Delphi 7 com arquitetura **cliente-servidor sobre TCP**: um servidor aceita várias conexões e conversa com todos os clientes conectados.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)
![TCP](https://img.shields.io/badge/TCP_Sockets-4A4A4A?style=for-the-badge&logoColor=white)

</div>

## Sobre

Projeto de estudo de sockets no Delphi 7. É a base que depois evoluiu para o [chat peer-to-peer](https://github.com/Valentim-Gab/ChatPeerToPeer_Delphi-7), onde não existe servidor central.

## Como funciona

```mermaid
flowchart LR
    C1["Cliente 1"] -- "TCP :8081" --> S["Servidor<br/>TServerSocket"]
    C2["Cliente 2"] -- "TCP :8081" --> S
    S -- "mensagem para todas as conexões" --> C1
    S -- "mensagem para todas as conexões" --> C2
```

- **Servidor** (`Server.pas`): inicia o `TServerSocket` na porta 8081, responde "Connected" a cada novo cliente, mostra no histórico quem enviou cada mensagem e envia as próprias mensagens para todas as conexões abertas.
- **Cliente** (`Client.pas`): conecta ao servidor com `TClientSocket`, envia mensagens com `SendText` e exibe as respostas recebidas, tratando desconexão e erros de conexão.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Delphi 7 / Object Pascal | Aplicação com dois formulários (cliente e servidor) |
| `TServerSocket` / `TClientSocket` | Eventos de conexão, leitura, desconexão e erro |
| WinSock | Base dos componentes de socket |
| VCL | Interface com histórico de mensagens e botões de controle |

## Como executar

1. Abra `ChatClientServer.dpr` no Delphi 7, compile e execute.
2. Inicie o servidor e conecte um ou mais clientes informando o endereço do servidor (porta 8081).

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
