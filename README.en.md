<div align="center">

# Client-Server Chat in Delphi 7

[Português](README.md) | English

A Delphi 7 chat with a **client-server architecture over TCP**: one server accepts several connections and talks to every connected client.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)
![TCP](https://img.shields.io/badge/TCP_Sockets-4A4A4A?style=for-the-badge&logoColor=white)

</div>

## About

A study project on sockets in Delphi 7. It is the base that later evolved into the [peer-to-peer chat](https://github.com/Valentim-Gab/ChatPeerToPeer_Delphi-7), which has no central server.

## How it works

```mermaid
flowchart LR
    C1["Client 1"] -- "TCP :8081" --> S["Server<br/>TServerSocket"]
    C2["Client 2"] -- "TCP :8081" --> S
    S -- "message to every connection" --> C1
    S -- "message to every connection" --> C2
```

- **Server** (`Server.pas`): starts `TServerSocket` on port 8081, replies "Connected" to each new client, shows in the history who sent each message and sends its own messages to every open connection.
- **Client** (`Client.pas`): connects to the server with `TClientSocket`, sends messages with `SendText` and shows the replies, handling disconnects and connection errors.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Delphi 7 / Object Pascal | App with two forms (client and server) |
| `TServerSocket` / `TClientSocket` | Connect, read, disconnect and error events |
| WinSock | Foundation of the socket components |
| VCL | UI with message history and control buttons |

## Getting started

1. Open `ChatClientServer.dpr` in Delphi 7, build and run.
2. Start the server and connect one or more clients using the server address (port 8081).

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
