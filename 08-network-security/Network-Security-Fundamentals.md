# Network Security Fundamentals

Network security uses policies, technologies, and monitoring to protect networked systems and data.

## Core concepts

| Concept | Purpose |
|---|---|
| Firewall | Applies rules to allow or block network traffic |
| VPN | Creates an encrypted tunnel between endpoints or networks |
| IDS | Detects and alerts on potentially suspicious activity |
| IPS | Can detect and actively block selected suspicious traffic |
| NAT | Translates address information between network domains |
| Proxy | Acts as an intermediary for client requests |
| Network segmentation | Separates systems into smaller security zones |

## Defensive principles
- Allow only the network communication that is needed.
- Keep network devices and services updated.
- Use secure management access and strong authentication.
- Separate sensitive systems from general user networks.
- Monitor logs and investigate unusual activity.
- Maintain and test configuration backups.

## IDS vs IPS
- An **Intrusion Detection System (IDS)** primarily monitors and alerts.
- An **Intrusion Prevention System (IPS)** can be deployed inline to block traffic according to configured rules.

## SOC connection
A SOC analyst may review firewall events, IDS/IPS alerts, DNS activity, connection metadata, and network logs to understand whether an event is expected or requires investigation.

## Safe learning
Practise configuration and monitoring in your own lab. Do not test controls or generate traffic against networks without authorization.
