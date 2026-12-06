# Networking for Cybersecurity

A structured, beginner-friendly networking knowledge base for cybersecurity learners. This repository covers networking fundamentals, OSI and TCP/IP models, core protocols, IP addressing, subnetting, common ports, network security, Wireshark, and practical Linux commands.

> **Learning focus:** Build the networking foundation needed for SOC analysis, blue-team operations, troubleshooting, and ethical cybersecurity labs.

## Contents

| Section | Topics |
|---|---|
| [01 — Networking Fundamentals](01-networking-fundamentals/Applications-and-Use-Cases.md) | Network concepts, devices, types, and real-world uses |
| [02 — OSI and TCP/IP Models](02-osi-and-tcp-ip-model/) | OSI seven layers and TCP/IP architecture |
| [03 — Network Protocols](02-network-protocols/) | [TCP](02-network-protocols/TCP-Protocol.md), [UDP](02-network-protocols/UDP-Protocol.md), [TCP vs UDP](02-network-protocols/TCP-vs-UDP.md), [ARP](02-network-protocols/ARP.md), [DNS](02-network-protocols/DNS.md), [DHCP/DORA](02-network-protocols/DHCP-and-DORA.md) |
| [04 — IP Addressing](03-ip-addressing/) | IPv4, binary conversion, subnetting, and VLSM |
| [05 — Ports and Services](04-ports-and-services/Common-Ports.md) | Common ports, transport protocols, and services |
| [06 — Network Security](08-network-security/Network-Security-Fundamentals.md) | Firewall, VPN, IDS, IPS, NAT, and proxy |
| [07 — Wireshark](09-wireshark/Wireshark-Basics.md) | Packet capture and beginner traffic analysis |
| [08 — Linux Networking Labs](06-practical-labs/Linux-Networking-Commands.md) | Safe Linux networking commands |

## Suggested learning path

1. Understand network devices, network types, and basic architectures.
2. Study the OSI and TCP/IP models.
3. Learn MAC addresses, IPv4, binary conversion, and subnetting.
4. Study Ethernet, ARP, DNS, DHCP, TCP, and UDP.
5. Learn common service ports and basic network security concepts.
6. Practise inspecting your own network with Linux commands.
7. Capture and analyze your own lab traffic with Wireshark.
8. Connect these foundations to SOC monitoring and defensive investigations.

## Repository structure

```text
.
├── 01-networking-fundamentals/
├── 02-osi-and-tcp-ip-model/
├── 02-network-protocols/
│   ├── ARP.md
│   ├── DNS.md
│   ├── DHCP-and-DORA.md
│   ├── TCP-Protocol.md
│   ├── TCP-vs-UDP.md
│   └── UDP-Protocol.md
├── 03-ip-addressing/
├── 04-ports-and-services/
├── 06-practical-labs/
├── 08-network-security/
├── 09-wireshark/
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Quality and accuracy notes

Protocol descriptions are written for learning and should be checked against the linked standards when implementing or troubleshooting real systems. Port numbers are conventions, not proof of an application's identity. Packet observations should be interpreted in context and correlated with other evidence.

## Safe and responsible use

All practical exercises are intended for systems you own or have explicit permission to test. Do not capture, scan, access, or interfere with networks or devices without authorization. Protect packet captures and logs because they may contain private information.

## How to use these notes

- Read each topic in order.
- Reproduce calculations by hand before checking examples.
- Practise commands only on your own computer or a permitted lab.
- Keep improving the notes as you learn; verify commands and protocol details against trusted documentation.

## Progress

This is a learning project and will evolve as new topics and practical examples are added.

## License

Released under the MIT License. See [LICENSE](LICENSE).
