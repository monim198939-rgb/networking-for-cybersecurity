# TCP vs UDP

TCP and UDP are transport-layer protocols used to carry application data.

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Delivery | Reliable, ordered byte stream | No built-in delivery guarantee |
| Overhead | Generally higher | Generally lower |
| Examples | HTTPS, SSH, email transport | DNS queries, voice/video, streaming |

## TCP three-way handshake
1. Client sends **SYN**.
2. Server responds with **SYN-ACK**.
3. Client sends **ACK**.

This establishes a TCP connection before application data is exchanged.

## Remember
UDP does not mean data can never arrive reliably; it means reliability is not provided by UDP itself. Applications can implement their own mechanisms.
