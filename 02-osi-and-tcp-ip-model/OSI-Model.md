# OSI Model

The Open Systems Interconnection (OSI) model is a conceptual framework that describes network communication in seven layers. It helps learners organize networking concepts and troubleshoot where a problem may occur.

## The seven layers

| Layer | Name | Main responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data format, encoding, encryption concepts | TLS-related presentation functions, formats |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | End-to-end delivery between applications | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, routers |
| 2 | Data Link | Local-link framing and MAC addressing | Ethernet, switches |
| 1 | Physical | Transmission of raw bits | Cables, radio, connectors |

## Encapsulation

As data moves down the layers before transmission, each layer may add control information. At the receiving side, the process is reversed; this is called decapsulation.

## Troubleshooting examples
- Layer 1: Check power, cable, or wireless signal.
- Layer 2: Check link state and local network connectivity.
- Layer 3: Check IP address, subnet, and routing.
- Layer 4: Check whether the required TCP/UDP service is reachable.
- Layer 7: Check application configuration and service behavior.

## Remember
The OSI model is a learning and troubleshooting model. Real protocols do not always map perfectly to only one layer.
