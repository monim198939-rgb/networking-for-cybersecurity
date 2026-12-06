# Linux Networking Commands

These commands help inspect the network configuration of your own Linux machine or an authorized lab system.

| Command | Purpose |
|---|---|
| `ip addr` | Show network interfaces and IP addresses |
| `ip link` | Show link-layer interface state |
| `ip route` | Show the routing table |
| `ip neigh` | Show neighbor (ARP/NDP) entries |
| `ping -c 4 1.1.1.1` | Test basic IP reachability |
| `getent hosts example.com` | Check name resolution |
| `ss -tuln` | Show listening sockets |
| `hostname -I` | Print assigned IP addresses |

## Safe practice routine
1. Run `ip addr` and identify your active interface.
2. Run `ip route` and identify the default gateway.
3. Check name resolution with `getent hosts example.com`.
4. Review listening sockets with `ss -tuln`.

## Safety
Do not run scans or tests against networks or devices without explicit authorization.
