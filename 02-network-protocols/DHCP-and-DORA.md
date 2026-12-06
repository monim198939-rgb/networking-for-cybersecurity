# DHCP and the DORA Process

Dynamic Host Configuration Protocol (DHCP) automatically provides network configuration to clients.

## What DHCP can provide
- IPv4 address
- Subnet mask
- Default gateway
- DNS server addresses
- Lease duration

## DORA
1. **Discover:** Client broadcasts to find a DHCP server.
2. **Offer:** A server offers an available configuration.
3. **Request:** Client requests the offered configuration.
4. **Acknowledgement:** Server confirms the lease.

## Why leases matter
An address is generally assigned for a limited lease period. The client may renew the lease before it expires.

## Troubleshooting
Check the assigned address and routes with `ip address` and `ip route`. Use these commands only on systems you administer.
