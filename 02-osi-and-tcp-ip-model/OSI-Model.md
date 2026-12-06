# OSI Model (7 Layers) — Beginner-Friendly Explanation

The **Open Systems Interconnection (OSI) model** is a conceptual framework that explains how data moves between devices over a network. It divides communication into seven layers. Each layer has a different responsibility and works with the layers above and below it.

Think of sending a message from one computer to another: the data is prepared by the upper layers, transported across the network by the lower layers, and then processed in reverse order by the receiving device.

## Overview of the 7 layers

| Layer | Name | Main job | Common examples |
|---:|---|---|---|
| 7 | Application | Provides network services to user applications | HTTP, DNS, SMTP, SSH |
| 6 | Presentation | Handles data representation, formatting, encoding, and encryption concepts | Text encoding, data formats, encryption |
| 5 | Session | Establishes, manages, and ends communication sessions | Session control and dialog management |
| 4 | Transport | Provides communication between applications on different hosts | TCP, UDP |
| 3 | Network | Handles logical addressing and routing between networks | IPv4, IPv6, routers |
| 2 | Data Link | Delivers frames across a local network link | Ethernet, Wi-Fi, MAC addresses, switches |
| 1 | Physical | Transmits raw bits over a physical or wireless medium | Copper cable, fiber, radio signals |

---

## Layer 7 — Application

**What it does:** The Application layer provides network services that applications use to communicate. It is the layer closest to the user.

**Examples:**
- HTTP/HTTPS — used by web browsers and web servers.
- DNS — helps find the IP address associated with a domain name.
- SMTP — used to send email.
- SSH — provides secure remote command-line access.

**Simple example:** When you enter a website address in a browser, the browser uses application-layer protocols to communicate with the website's services.

**Remember:** The Application layer is not the browser itself; it is the network-service layer used by applications.

## Layer 6 — Presentation

**What it does:** The Presentation layer describes how data is represented so that the receiving system can understand it. Its traditional responsibilities include data formatting, character encoding, compression, and encryption/decryption concepts.

**Examples:**
- Character encoding such as UTF-8.
- Data formats such as JSON and XML.
- Compression and data representation.
- Encryption concepts used to protect information.

**Simple example:** Two systems need to interpret the same text or structured data consistently. The data must use a format and encoding that both systems understand.

**Remember:** In modern networks, presentation functions are often handled by application libraries and protocols rather than a separate OSI layer.

## Layer 5 — Session

**What it does:** The Session layer describes how communication sessions are started, maintained, coordinated, and ended between applications.

**Responsibilities:**
- Establish a communication session.
- Keep track of an ongoing dialog.
- Coordinate exchanges between communicating applications.
- End a session when communication is complete.

**Simple example:** An application may need to keep a logical conversation active while multiple pieces of information are exchanged.

**Remember:** Session-layer functions are often implemented inside application protocols and software. They are not always visible as a separate protocol.

## Layer 4 — Transport

**What it does:** The Transport layer provides communication between applications running on different devices. It uses port numbers to help deliver data to the correct application process.

**Main protocols:**
- **TCP:** Connection-oriented. Provides ordered delivery and retransmission when needed.
- **UDP:** Connectionless. Has lower protocol overhead and does not provide delivery or ordering guarantees by itself.

**Important terms:**
- **Port number:** Identifies an application service or process endpoint.
- **Segmentation:** Divides application data into manageable pieces for transport.
- **Reliability:** TCP can detect missing data and retransmit it.

**Simple example:** A computer can use a web service and a DNS service at the same time. Transport-layer port numbers help the operating system deliver incoming data to the appropriate service.

**PDU (data unit):** Commonly called a TCP segment or UDP datagram.

## Layer 3 — Network

**What it does:** The Network layer handles logical addressing and routing so data can travel between different networks.

**Main concepts:**
- IPv4 and IPv6 addresses.
- Routing between networks.
- Selecting a path toward a destination.
- Packet forwarding by routers.

**Simple example:** Your computer sends data to a server on another network. Routers use IP addressing and routing information to forward packets toward that destination.

**Remember:** IP addresses are logical addresses. They help identify the source and destination across interconnected networks.

**PDU (data unit):** Packet.

## Layer 2 — Data Link

**What it does:** The Data Link layer moves data across a local network link. It organizes data into frames and uses link-layer addressing, such as MAC addresses in Ethernet and Wi-Fi networks.

**Main concepts:**
- MAC addresses.
- Frames.
- Local network delivery.
- Error detection on a link.
- Switching within a LAN.

**Simple example:** When two devices communicate on the same Ethernet or Wi-Fi network, link-layer mechanisms help deliver frames to the correct local interface.

**Network device example:** Ethernet switches commonly forward frames using MAC address information.

**PDU (data unit):** Frame.

## Layer 1 — Physical

**What it does:** The Physical layer transmits raw bits over a communication medium. It describes the electrical, optical, radio, connector, and signaling characteristics involved in sending bits.

**Examples:**
- Ethernet cables.
- Fiber-optic cables.
- Wi-Fi radio signals.
- Network connectors and physical interfaces.
- Signal and transmission characteristics.

**Simple example:** The bits represented by network data are carried through electrical signals on copper, light through fiber, or radio waves over wireless connections.

**PDU (data unit):** Bits.

---

## Encapsulation and Decapsulation

When data is sent, it moves from the upper layers toward the Physical layer. Each layer may add its own header or other control information. This process is called **encapsulation**.

When the receiving device gets the data, it processes the information in the reverse direction. This is called **decapsulation**.

A simplified view:

```text
Sending device                         Receiving device

Application Data  ------------------>  Application Data
Transport Segment ------------------>  Transport Segment
Network Packet    ------------------>  Network Packet
Data Link Frame   ------------------>  Data Link Frame
Physical Bits     ==================>  Physical Bits
```

## PDU (Protocol Data Unit) summary

| OSI layer | Common data-unit name |
|---:|---|
| 7–5 | Data |
| 4 | Segment (TCP) / Datagram (UDP) |
| 3 | Packet |
| 2 | Frame |
| 1 | Bits |

## How to remember the layers

From Layer 7 down to Layer 1:

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

- Application
- Presentation
- Session
- Transport
- Network
- Data Link
- Physical

From Layer 1 up to Layer 7:

**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

## OSI model and troubleshooting

| Layer | Example problem to investigate |
|---:|---|
| 7 — Application | Website or application service is not responding |
| 6 — Presentation | Data format, encoding, or encryption compatibility issue |
| 5 — Session | Application session cannot be maintained |
| 4 — Transport | Required TCP/UDP port or transport connection problem |
| 3 — Network | Incorrect IP configuration or routing issue |
| 2 — Data Link | Local link, VLAN, or MAC-related issue |
| 1 — Physical | Cable, connector, power, or wireless signal issue |

## Why OSI matters in cybersecurity

- Helps organize network concepts and understand where protocols operate.
- Makes network troubleshooting more systematic.
- Helps interpret packet captures in tools such as Wireshark.
- Helps SOC analysts discuss whether an event relates to an application, transport connection, IP routing, or local network link.

## Important note

The OSI model is a conceptual learning and troubleshooting framework. Real-world protocols and technologies do not always fit neatly into one layer. Use it as a guide, not as a strict map of every implementation.
