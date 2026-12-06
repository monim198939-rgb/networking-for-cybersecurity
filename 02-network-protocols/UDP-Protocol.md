# UDP — User Datagram Protocol

## 1. What is UDP?

User Datagram Protocol (UDP) is a connectionless transport-layer protocol in the Internet protocol suite. It sends independent messages called **datagrams**.

UDP has a small header and does not establish a transport-layer connection before sending data. It does not provide built-in delivery acknowledgements, retransmission, ordering, flow control, or congestion control.

UDP is specified by [RFC 768](https://www.rfc-editor.org/rfc/rfc768).

## 2. Main characteristics

- **Connectionless:** UDP does not perform a transport-layer handshake before sending datagrams.
- **Message-oriented:** Each UDP datagram is a separate unit; unlike TCP's byte stream, datagram boundaries are preserved.
- **Low protocol overhead:** The UDP header is only 8 bytes.
- **No built-in reliability:** UDP itself does not retransmit lost datagrams or guarantee delivery.
- **No built-in ordering:** Datagrams may arrive out of order or not arrive at all.
- **No built-in flow or congestion control:** Applications using UDP must account for network conditions and congestion responsibly.

UDP does not guarantee that data will be lost. It means the protocol itself does not guarantee delivery or repair loss. Applications can add their own reliability and congestion-control mechanisms.

## 3. UDP header

The UDP header is fixed at 8 bytes.

| Field | Size | Purpose |
|---|---:|---|
| Source port | 16 bits | Identifies the sending application endpoint; may be zero when not used |
| Destination port | 16 bits | Identifies the receiving application endpoint |
| Length | 16 bits | Length of the UDP header and data, in bytes |
| Checksum | 16 bits | Error detection for the UDP header and data, with an IP pseudo-header |

The UDP checksum is optional in IPv4, but when it is not used the checksum field is zero. UDP checksums are generally required in IPv6, subject to narrowly defined exceptions in the IPv6 specifications.

## 4. How UDP communication works

1. An application passes data to UDP.
2. UDP adds its header, including source and destination ports.
3. IP carries the resulting datagram across the network.
4. The destination host uses the destination port to deliver the datagram to the appropriate socket/application.

There is no UDP three-way handshake. The sender does not receive a UDP-level acknowledgement simply because a datagram was sent.

## 5. Common UDP uses

| Service or application | Common UDP port | Notes |
|---|---:|---|
| DNS | 53 | Commonly uses UDP for ordinary queries; TCP is also used |
| DHCP for IPv4 | 67 server / 68 client | Used for address configuration |
| TFTP | 69 | Simple file transfer protocol |
| NTP | 123 | Time synchronization |
| SNMP | 161 | Network management queries |
| Syslog | 514 | Traditional UDP syslog transport; other transports are also used |
| QUIC / HTTP/3 | Commonly UDP 443 | QUIC implements reliability and congestion control above UDP |

Voice, video, conferencing, and online games often use UDP where timely delivery can be more useful than waiting for retransmission. Their application protocols may add their own sequencing, loss recovery, or congestion-control behavior.

## 6. UDP and TCP compared

| Feature | UDP | TCP |
|---|---|---|
| Setup | No transport handshake | Three-way handshake |
| Data model | Datagrams | Ordered byte stream |
| Delivery | No built-in guarantee | Reliable delivery mechanisms |
| Ordering | Not guaranteed | Preserved |
| Header size | 8 bytes | 20–60 bytes |
| Flow control | Not provided by UDP | Provided |
| Congestion control | Not provided by UDP | Provided |

See [TCP vs UDP](TCP-vs-UDP.md) for the full comparison.

## 7. UDP in Wireshark

Capture traffic only on your own device or an authorized lab.

| Display filter | Purpose |
|---|---|
| `udp` | Show UDP packets |
| `udp.port == 53` | Show UDP packets using port 53 |
| `udp.port == 123` | Show UDP packets using port 123 |
| `udp.length > 100` | Show UDP packets whose UDP length field is greater than 100 bytes |

Inspect:

- Source and destination IP addresses and ports.
- Datagram length and timing.
- Whether the traffic matches the expected application.
- DNS query/response patterns when analyzing authorized DNS traffic.

A UDP packet without a visible response is not automatically malicious; the application may not require a response, or the response may not be in the capture.

## 8. Cybersecurity and SOC relevance

UDP traffic is common in normal network operations. Defensive analysts may investigate:

- Unexpected UDP services or destinations.
- Unusual volumes or repeated patterns of datagrams.
- Unexpected DNS behavior.
- Traffic that does not match an organization's normal baseline.
- UDP activity correlated with endpoint or firewall alerts.

Do not label traffic malicious based only on UDP use, a port number, or packet volume. Correlate it with asset ownership, application behavior, logs, and other evidence.

## 9. Key points to remember

- UDP is connectionless and message-oriented.
- Its header is 8 bytes.
- UDP does not provide built-in reliability, ordering, flow control, or congestion control.
- Applications can implement additional mechanisms on top of UDP.
- QUIC uses UDP while providing higher-level transport features.
- UDP itself does not encrypt application data.

## References

- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 8085 — UDP Usage Guidelines](https://www.rfc-editor.org/rfc/rfc8085)
- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
