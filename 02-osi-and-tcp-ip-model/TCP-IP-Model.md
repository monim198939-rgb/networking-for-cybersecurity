# TCP/IP Model

The TCP/IP model describes the protocol suite used for communication across modern IP networks, including the internet.

## Four-layer view

| TCP/IP layer | Purpose | Example protocols or technologies |
|---|---|---|
| Application | Provides network services to applications | HTTP, HTTPS, DNS, DHCP, SSH, SMTP |
| Transport | Communication between application processes | TCP, UDP |
| Internet | Logical addressing and routing between networks | IPv4, IPv6, ICMP |
| Network Access / Link | Communication over the local network medium | Ethernet, Wi-Fi, ARP |

Some learning materials split the bottom layer into Data Link and Physical, creating a five-layer teaching model.

## TCP/IP compared with OSI

- OSI has seven conceptual layers.
- The common TCP/IP model has four layers.
- OSI is often used to explain and troubleshoot networking concepts.
- TCP/IP describes the protocol suite used in real-world networks.

## Example: opening a secure website
1. DNS may resolve the website name to an IP address.
2. IP helps route packets toward the destination.
3. TCP commonly provides a reliable transport connection.
4. TLS protects the application communication.
5. HTTP carries the web request and response.

Modern HTTP/3 uses QUIC over UDP, so not every secure web connection follows the TCP example above.

## Key takeaway
Learn how application data is carried through transport, internet, and link layers. This makes packet analysis and network troubleshooting easier.
