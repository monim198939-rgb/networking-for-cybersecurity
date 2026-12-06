# IPv4 and Binary Basics

An IPv4 address is 32 bits long and is commonly written as four decimal octets separated by dots.

Example: `192.168.1.10`

## Binary and decimal
Each octet contains 8 bits. The bit positions represent:

| Position | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|

To convert binary to decimal, add the place values for every bit set to 1.

Example: `00001010` = 8 + 2 = 10.

## Address categories
- **Private IPv4 ranges:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
- **Loopback:** 127.0.0.0/8 (commonly 127.0.0.1).
- **Link-local:** 169.254.0.0/16.

## Important
An IP address identifies a network interface logically; a MAC address is used for local-link delivery.
