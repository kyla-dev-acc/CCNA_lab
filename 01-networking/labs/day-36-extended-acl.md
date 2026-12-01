# Day 36 Lab: Extended ACLs

## Objective

Configure extended access control lists (ACLs) on R1 to enforce three network policies that depend on the source, destination, protocol, and port: blocking a LAN from reaching a specific host, blocking a service (DNS) on a server, and blocking web services (HTTP and HTTPS) on another server.

## Topology

![Network Topology](../lab-photos/day-36-extended-acl.png)

## Networks

| Network | Link |
|---------|------|
| 172.16.1.0/24 | R1 G0/0 - SW1 - PC1, PC2 |
| 172.16.2.0/24 | R1 G0/1 - SW2 - PC3, PC4 |
| 203.0.113.0/30 | R1 S0/0/0 - R2 S0/0/0 (serial link) |
| 192.168.1.0/24 | R2 G0/0 - SW3 - SRV1 |
| 192.168.2.0/24 | R2 G0/1 - SW4 - SRV2 |

The network was already configured with full connectivity between all hosts. Only the ACLs were added in this lab.

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| R1 | G0/0 | 172.16.1.254 | 255.255.255.0 |
| R1 | G0/1 | 172.16.2.254 | 255.255.255.0 |
| R1 | S0/0/0 | 203.0.113.1 | 255.255.255.252 |
| R2 | S0/0/0 | 203.0.113.2 | 255.255.255.252 |
| R2 | G0/0 | 192.168.1.254 | 255.255.255.0 |
| R2 | G0/1 | 192.168.2.254 | 255.255.255.0 |
| PC1 | NIC | 172.16.1.1 | 255.255.255.0 |
| PC2 | NIC | 172.16.1.2 | 255.255.255.0 |
| PC3 | NIC | 172.16.2.1 | 255.255.255.0 |
| PC4 | NIC | 172.16.2.2 | 255.255.255.0 |
| SRV1 | NIC | 192.168.1.100 | 255.255.255.0 |
| SRV2 | NIC | 192.168.2.100 | 255.255.255.0 |

## Network Policies

| # | Policy | Match |
|---|--------|-------|
| 1 | Hosts in 172.16.2.0/24 cannot communicate with PC1 | Any IP traffic from 172.16.2.0/24 to 172.16.1.1 |
| 2 | Hosts in 172.16.1.0/24 cannot access the DNS service on SRV1 | UDP (and TCP) port 53 from 172.16.1.0/24 to 192.168.1.100 |
| 3 | Hosts in 172.16.2.0/24 cannot access the HTTP or HTTPS services on SRV2 | TCP ports 80 and 443 from 172.16.2.0/24 to 192.168.2.100 |

## Steps Performed

1. **Plan the ACLs**
   Worked out where each ACL should go. Extended ACLs can match the destination, so they are placed as close to the **source** as possible, which stops unwanted traffic before it crosses the network.

2. **Configure an ACL for 172.16.2.0/24 on R1 (policies 1 and 3)**
   Created one extended ACL that blocks traffic from 172.16.2.0/24 to PC1 and to the web services on SRV2, and permits everything else. Applied it inbound on R1 G0/1.

3. **Configure an ACL for 172.16.1.0/24 on R1 (policy 2)**
   Created an extended ACL that blocks DNS traffic from 172.16.1.0/24 to SRV1 and permits everything else. Applied it inbound on R1 G0/0.

4. **Test the policies**
   Tested each policy, and tested that traffic that should still be allowed works.

## Key Commands Used

### ACL for 172.16.2.0/24 (Policies 1 and 3)

```
! R1
configure terminal

ip access-list extended LAN2_IN
 deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1
 deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 80
 deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443
 permit ip any any

interface g0/1
 ip access-group LAN2_IN in
```

### ACL for 172.16.1.0/24 (Policy 2)

```
! R1
ip access-list extended LAN1_IN
 deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
 deny tcp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
 permit ip any any

interface g0/0
 ip access-group LAN1_IN in
```

DNS normally uses UDP port 53 for queries. The TCP entry also blocks DNS zone transfers and large responses that fall back to TCP.

### Verification Commands

```
show access-lists
show ip interface g0/0
show ip interface g0/1
```

## How Extended ACLs Work

The syntax of an extended ACL entry is:

```
{permit | deny} <protocol> <source> <source wildcard> [source port] <destination> <destination wildcard> [destination port]
```

- Unlike a standard ACL, an extended ACL can match the **protocol** (`ip`, `tcp`, `udp`, `icmp`), the **source and destination addresses**, and the **source and destination ports**.
- Port numbers are matched with operators such as `eq` (equal), `gt`, `lt`, and `range`. HTTP is TCP port 80, HTTPS is TCP port 443, and DNS is port 53.
- `host x.x.x.x` matches a single address, and `any` matches every address.
- Entries are checked from top to bottom and the first match is used. The ACL ends with an **implicit deny any**, so `permit ip any any` is added at the end to allow all the traffic that is not specifically blocked.
- The `deny` entries must come before the `permit ip any any` entry, because an entry after a matching `permit` is never reached.

### ACL Placement

| ACL | Applied On | Direction | Why |
|-----|-----------|-----------|-----|
| LAN2_IN | R1 G0/1 | In | Filters traffic from 172.16.2.0/24 as soon as it enters R1, before it is routed anywhere |
| LAN1_IN | R1 G0/0 | In | Filters traffic from 172.16.1.0/24 as soon as it enters R1 |

Because the denied traffic is stopped at the first router, it never crosses the serial link to R2.

### How Policy 1 Blocks Communication in Both Directions

The ACL blocks packets from 172.16.2.0/24 to PC1. If PC1 starts the conversation (for example, pinging PC3), the request still reaches PC3, but PC3's reply is a packet from 172.16.2.0/24 to PC1 and is blocked. The ping times out. If PC3 starts the conversation, the request itself is blocked. Either way, the hosts in 172.16.2.0/24 cannot communicate with PC1.

## Verification

`show access-lists` lists each ACL with the number of matches next to each entry. The counters increase when traffic matches an entry, which shows which rule is stopping the traffic.

### Expected Results

| Test | Source | Destination | Result | Reason |
|------|--------|-------------|--------|--------|
| 1 | PC3 | PC1 | Blocked | Policy 1 |
| 2 | PC4 | PC1 | Blocked | Policy 1 |
| 3 | PC1 | PC3 | Blocked (request times out) | Policy 1 blocks the reply |
| 4 | PC3 | PC2 | Success | Only PC1 is blocked |
| 5 | PC1 or PC2 | SRV1 (ping) | Success | Only DNS is blocked |
| 6 | PC1 or PC2 | SRV1 (DNS) | Blocked | Policy 2 |
| 7 | PC1 or PC2 | SRV1 (HTTP) | Success | Only DNS is blocked |
| 8 | PC3 or PC4 | SRV1 (DNS) | Success | Policy 2 only applies to 172.16.1.0/24 |
| 9 | PC3 or PC4 | SRV2 (ping) | Success | Only HTTP and HTTPS are blocked |
| 10 | PC3 or PC4 | SRV2 (HTTP or HTTPS) | Blocked | Policy 3 |
| 11 | PC1 or PC2 | SRV2 (HTTP or HTTPS) | Success | Policy 3 only applies to 172.16.2.0/24 |

- A blocked packet that is rejected at R1 returns "Destination host unreachable" to the sender.
- DNS can be tested from a PC by using `nslookup` against SRV1, and the HTTP and HTTPS services can be tested with the PC's web browser (Desktop > Web Browser) using `http://192.168.2.100` and `https://192.168.2.100`.

## Skills Demonstrated

- Writing extended ACLs that match protocol, source, destination, and port
- Using wildcard masks, the `host` keyword, and port operators such as `eq`
- Placing extended ACLs close to the source
- Applying ACLs inbound on router interfaces
- Understanding the implicit deny and top-down ACL processing
- Verification with `show access-lists`, `show ip interface`, `ping`, and the web browser
