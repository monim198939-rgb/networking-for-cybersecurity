# Common Network Ports and Services

A port number helps identify the application or service associated with network traffic. Port numbers are used with transport protocols such as TCP and UDP.

| Port | Protocol | Common service |
|---:|---|---|
| 20/21 | TCP | FTP data/control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3389 | TCP | RDP |

## Notes
- A service may use a different port if configured to do so.
- Seeing a port does not prove which application is running.
- Use service identification only on systems you own or are authorized to assess.

## Useful local command
`ss -tuln` displays listening TCP and UDP sockets on many Linux systems.
