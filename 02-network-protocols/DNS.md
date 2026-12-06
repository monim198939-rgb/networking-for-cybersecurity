# DNS (Domain Name System)

DNS translates human-readable domain names into records used by network services. It is often described as the internet's naming system.

## Common record types
- **A:** Maps a name to an IPv4 address.
- **AAAA:** Maps a name to an IPv6 address.
- **CNAME:** Alias for another domain name.
- **MX:** Mail server information.
- **NS:** Authoritative name server.
- **TXT:** Text data, often used for verification and email security policies.

## Typical lookup
A client asks a DNS resolver for a record. The resolver may answer from cache or query other DNS servers to obtain the answer.

## Common port
DNS commonly uses port 53 over UDP; TCP is also used in specific situations.

## Safe commands
- `nslookup example.com`
- `dig example.com`

Only query domains in ways permitted by their owners and applicable policies.
