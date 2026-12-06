# TCP — Transmission Control Protocol

## 1. What is TCP?

Transmission Control Protocol (TCP) is a connection-oriented transport-layer protocol in the Internet protocol suite. It provides applications with a reliable, ordered **byte stream** between two endpoints.

TCP is specified primarily by [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293).

TCP is used when an application needs data to arrive correctly and in order. Examples include SSH and many web, email, and file-transfer connections.

## 2. Main characteristics

- **Connection-oriented:** Endpoints establish connection state before exchanging application data.
- **Reliable delivery:** TCP uses acknowledgements and retransmissions to recover from lost data.
- **Ordered stream:** The receiving application reads bytes in sequence.
- **Error detection:** A checksum helps detect corruption in the TCP segment.
- **Flow control:** The receiver advertises how much data it can accept, helping prevent a sender from overwhelming its receive buffer.
- **Congestion control:** TCP adjusts sending behavior in response to network congestion.
- **Full-duplex:** Both endpoints can send and receive data at the same time.

TCP does not preserve application message boundaries. If an application writes two separate messages, the receiver may read them in different-sized chunks. Applications must define their own message framing.

## 3. TCP three-way handshake

The handshake establishes connection state and synchronizes initial sequence numbers.

1. **SYN:** The client sends a SYN segment with its initial sequence number.
2. **SYN-ACK:** The server replies with SYN and ACK flags, acknowledging the client's SYN and sending its own initial sequence number.
3. **ACK:** The client acknowledges the server's SYN.

After the handshake, application data can be exchanged.

### Simplified diagram

```text
Client                         Server
  | -------- SYN -------------> |
  | <------ SYN + ACK ---------- |
  | -------- ACK -------------> |
  |                             |
  |       Connection ready      |
```

The handshake is not encryption. HTTPS typically uses TLS to protect application data; TCP itself does not provide confidentiality.

## 4. TCP header

A TCP header is at least 20 bytes and can be up to 60 bytes when options are present.

| Field | Purpose |
|---|---|
| Source port | Identifies the sending application endpoint |
| Destination port | Identifies the receiving application endpoint |
| Sequence number | Identifies the position of data in the byte stream |
| Acknowledgement number | Indicates the next sequence number expected from the other side when ACK is set |
| Data offset | Indicates the TCP header length |
| Flags | Control connection behavior |
| Window size | Advertises the receiver's available receive window |
| Checksum | Detects corruption in the TCP segment and relevant IP pseudo-header |
| Urgent pointer | Used with the URG flag |
| Options and padding | Carry optional parameters and align the header |

### Common TCP flags

| Flag | Meaning |
|---|---|
| SYN | Synchronize sequence numbers; used to initiate a connection |
| ACK | Acknowledgement field is valid |
| FIN | Sender has finished sending data |
| RST | Reset or abort a connection |
| PSH | Requests prompt delivery of buffered data to the receiving application |
| URG | Indicates urgent pointer field is significant |

Flags should be interpreted in context; an individual flag is not automatically evidence of an attack.

## 5. Reliability, flow control, and congestion control

These are related but different mechanisms:

- **Reliability:** Sequence numbers and acknowledgements help TCP detect missing data; retransmission can recover it.
- **Flow control:** The receiver-advertised window helps protect the receiver from being overwhelmed.
- **Congestion control:** The sender adjusts its transmission rate to respond to network congestion.

TCP implementations use algorithms and timers to manage these functions. Exact behavior can vary by operating system and implementation.

## 6. Connection termination

A normal TCP close commonly uses FIN and ACK exchanges in both directions because each direction can be closed independently. A connection can also be reset with RST when it is aborted.

A simplified graceful close may involve four segments:

1. One endpoint sends FIN.
2. The peer acknowledges with ACK.
3. The peer later sends its own FIN.
4. The first endpoint acknowledges it.

Actual packet sequences can vary.

## 7. Common TCP uses

| Service | Common TCP port | Purpose |
|---|---:|---|
| HTTP | 80 | Web traffic |
| HTTPS over HTTP/1.1 or HTTP/2 | 443 | Encrypted web traffic using TLS |
| SSH | 22 | Secure remote administration |
| SMTP | 25 | Mail transfer between servers |
| IMAP | 143 | Email access |
| POP3 | 110 | Email retrieval |
| SMB | 445 | File and printer sharing in many Windows networks |

Ports are conventions, not guarantees. Services can be configured to use other ports. HTTP/3 is an important exception to the common HTTPS-over-TCP pattern: it uses QUIC over UDP.

## 8. TCP in Wireshark

Capture traffic only on your own device or an authorized lab.

| Display filter | Purpose |
|---|---|
| `tcp` | Show TCP packets |
| `tcp.port == 443` | Show packets using TCP port 443 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Show initial SYN packets |
| `tcp.flags.reset == 1` | Show TCP reset packets |
| `tcp.analysis.retransmission` | Show packets Wireshark identifies as retransmissions |

Useful things to inspect:

- Source and destination addresses and ports.
- Whether a handshake completes.
- Sequence and acknowledgement numbers.
- Retransmissions, duplicate acknowledgements, and resets.
- Whether the observed traffic matches the expected application behavior.

Wireshark's analysis labels are clues, not definitive diagnoses. Capture location, packet loss, offloading, and timing can affect what is visible.

## 9. Cybersecurity and SOC relevance

TCP analysis can help defenders investigate:

- Repeated connection attempts or unexpected listening services.
- Unusual outbound connections.
- Repeated resets or incomplete handshakes.
- Retransmissions and possible network reliability problems.
- Unexpected traffic to sensitive services.

A SYN packet alone does not prove a port scan or an attack. Validate observations against firewall, endpoint, DNS, and network context.

## 10. Key points to remember

- TCP is connection-oriented and provides a reliable, ordered byte stream.
- Its minimum header size is 20 bytes.
- The three-way handshake uses SYN, SYN-ACK, and ACK.
- TCP provides flow control and congestion control.
- TCP does not encrypt data by itself.
- HTTP/3 uses QUIC over UDP, not TCP.

## References

- [RFC 9293 — Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 5681 — TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
