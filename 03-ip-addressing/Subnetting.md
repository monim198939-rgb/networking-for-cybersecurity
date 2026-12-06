# Subnetting

Subnetting divides an IP network into smaller logical networks.

## Key terms
- **Subnet mask / prefix:** Identifies the network portion of an address.
- **Network address:** Identifies the subnet itself.
- **Broadcast address:** IPv4 address used to reach all hosts on a subnet.
- **Usable host addresses:** Addresses available for devices in a conventional IPv4 subnet.

## Prefix example
A `/24` prefix means 24 network bits and 8 host bits.

For a conventional `/24` IPv4 subnet:
- Total addresses: 2^8 = 256
- Commonly usable host addresses: 254

## Method
1. Identify the prefix length.
2. Determine the subnet mask.
3. Find the network boundary.
4. Calculate the network and broadcast addresses.
5. Identify the usable host range.

Special-purpose prefixes such as /31 and /32 have different usage rules.
