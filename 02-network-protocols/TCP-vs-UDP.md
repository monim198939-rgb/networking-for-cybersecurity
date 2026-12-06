# TCP vs UDP — Transport Layer Protocols

TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are core transport-layer protocols in the Internet protocol suite. Both use port numbers to deliver data to the appropriate application process, but they provide different services.

## At a glance

| Feature | TCP | UDP |
|---|---|---|
| Communication model | Connection-oriented | Connectionless |
| Data model | Ordered byte stream | Individual datagrams |
| Delivery guarantee at transport layer | Acknowledgements and retransmission provide reliable delivery | No delivery guarantee |
| Ordering | Preserves byte order | No ordering guarantee |
| Duplicate handling | Sequence numbers help detect/recover from retransmission | No built-in duplicate suppression |
| Flow control | Yes | No |
| Congestion control | Yes | No |
| Connection setup | TCP handshake | No transport-level handshake |
| Header size | 20–60 bytes | 8 bytes |
| Typical use | Applications needing reliable ordered delivery | Applications prioritizing low overhead, timeliness, or implementing their own reliability |

> **Important:** UDP is not inherently “faster” in every situation, and TCP is not always the right choice. Performance depends on the application, network conditions, and implementation. Applications built on UDP can add reliability, congestion control, and encryption themselves.

## TCP

TCP establishes a connection and provides a reliable, ordered byte stream. It uses sequence numbers, acknowledgements, retransmissions, flow control, and congestion control.

Read the detailed guide: [TCP Protocol](TCP-Protocol.md).

## UDP

UDP sends independent datagrams without establishing a connection at the transport layer. Its small header and minimal protocol machinery are useful for time-sensitive traffic and protocols that implement their own control mechanisms.

Read the detailed guide: [UDP Protocol](UDP-Protocol.md).

## TCP three-way handshake

1. **SYN:** The client requests to start a TCP connection and provides an initial sequence number.
2. **SYN-ACK:** The server acknowledges the client's sequence number and provides its own initial sequence number.
3. **ACK:** The client acknowledges the server's sequence number. The connection is established.

The handshake synchronizes sequence-number state. It does not, by itself, encrypt the application data.

## Ports and sockets

- TCP and UDP have separate port-number spaces.
- Port numbers range from 0 to 65535.
- A transport endpoint is identified by an IP address, transport protocol, and port.
- A connection is commonly distinguished by the source IP, source port, destination IP, destination port, and protocol.

A familiar port number is only a clue; it does not prove which application is actually using that port.

## Common examples

| Application or service | Common transport | Notes |
|---|---|---|
| SSH | TCP | Reliable remote terminal protocol |
| HTTP/1.1 and HTTP/2 | TCP | Commonly protected with TLS for HTTPS |
| HTTP/3 | UDP via QUIC | QUIC provides reliability and congestion control above UDP |
| DNS | Usually UDP; also TCP | TCP is used for cases including zone transfers and responses requiring TCP |
| DHCP for IPv4 | UDP | Uses client/server ports 68 and 67 |
| NTP | UDP | Commonly uses port 123 |
| Voice/video communication | Often UDP | Applications may prefer timely delivery and handle loss themselves |

## Inspecting TCP and UDP in Wireshark

Use a capture from your own device or an authorized lab.

| Display filter | What it shows |
|---|---|
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `tcp.port == 443` | TCP packets with source or destination port 443 |
| `udp.port == 53` | UDP packets with source or destination port 53 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP SYN packets (connection attempts) |

Wireshark display filters select packets already captured; they do not change network traffic.

## Cybersecurity and SOC relevance

When investigating network traffic, analysts may:

- Identify whether a flow uses TCP or UDP.
- Review source/destination IP addresses and ports.
- For TCP, inspect handshake completion, resets, retransmissions, and unusual connection patterns.
- For UDP, inspect datagram frequency, sizes, destinations, and related application behavior.
- Correlate packet observations with DNS records, firewall logs, endpoint telemetry, and timestamps.

**Do not treat one packet or port number as proof of malicious activity.** Establish a baseline and correlate multiple sources of evidence.

## Key takeaways

- TCP provides a reliable, ordered byte stream with flow and congestion control.
- UDP provides lightweight datagram delivery without built-in reliability or ordering.
- Neither protocol encrypts application data by itself.
- The application and its requirements determine which transport is appropriate.

## Further reading

- [TCP Protocol](TCP-Protocol.md)
- [UDP Protocol](UDP-Protocol.md)
- [Common Network Ports](../04-ports-and-services/Common-Ports.md)
- [Wireshark Basics](../09-wireshark/Wireshark-Basics.md)
