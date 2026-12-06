# ARP (Address Resolution Protocol)

ARP is used on IPv4 local networks to discover the MAC address associated with an IPv4 address.

## Basic process
1. A device checks whether it already knows the destination MAC address.
2. If not, it broadcasts an ARP request on the local network.
3. The device that owns the requested IPv4 address sends an ARP reply.
4. The sender stores the mapping temporarily in its ARP cache.

## Important points
- ARP operates within a local network segment.
- ARP maps IPv4 addresses to MAC addresses.
- IPv6 uses Neighbor Discovery Protocol (NDP), not ARP.

## Safe Linux commands
- `ip neigh` — view the neighbor table.
- `ip neigh show` — display known neighbor entries.

## Security note
Unexpected ARP changes can be a clue during network investigations. Only perform testing in an authorized lab.
