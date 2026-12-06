# Wireshark Basics

Wireshark is a network protocol analyzer. It can capture and display packets so learners and defenders can understand how devices communicate.

## What you can learn
- Identify source and destination addresses.
- Recognize common protocols such as DNS, TCP, UDP, and HTTP.
- Follow a TCP conversation.
- Inspect DNS queries and responses.
- Understand packet timing and connection behavior.

## Beginner lab: inspect your own traffic
1. Open Wireshark on your own computer or an authorized lab machine.
2. Select the network interface that you are permitted to monitor.
3. Start a short capture.
4. Generate ordinary traffic, such as opening a website you use.
5. Stop the capture.
6. Select a packet and review its protocol details.
7. Save only lab captures that do not expose private or sensitive information.

## Useful display filters
| Filter | What it displays |
|---|---|
| `dns` | DNS packets |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `icmp` | ICMP packets |
| `arp` | ARP packets |
| `ip.addr == 192.0.2.10` | Packets involving the example IP address |

Display filters only change which captured packets are shown; they do not change the capture itself.

## Questions to answer during practice
- Which device sent the packet?
- Which device received it?
- Which protocol is shown?
- Is the packet part of a request or a response?
- What can you infer, and what cannot be concluded from this packet alone?

## Privacy and authorization
Capture traffic only on devices and networks you own or have explicit permission to monitor. Packet captures may contain sensitive information; store and share them carefully.
