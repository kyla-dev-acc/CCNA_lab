# Lab: DHCP Server, DHCP Client and DHCP Relay

## Objective

Configure a router (R2) as a DHCP server with three address pools, configure another router's interface (R1 G0/0) as a DHCP client, configure R1 as a DHCP relay agent so PC1 can get an address from a server on a different network, and make the PCs request their addresses from the command line.

## Topology

![Network Topology](../lab-photos/day-39-dhcp.png)

## Networks

| Network | Link |
|---------|------|
| 192.168.1.0/24 | R1 G0/1 - SW1 - PC1 |
| 192.168.2.0/24 | R2 G0/1 - SW2 - PC2 |
| 203.0.113.0/30 | R2 G0/0 - R1 G0/0 |

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Method |
|--------|-----------|------------|-------------|--------|
| R2 | G0/0 | 203.0.113.1 | 255.255.255.252 | Static |
| R2 | G0/1 | 192.168.2.1 | 255.255.255.0 | Static |
| R1 | G0/0 | 203.0.113.2 | 255.255.255.252 | DHCP (from POOL3) |
| R1 | G0/1 | 192.168.1.1 | 255.255.255.0 | Static |
| PC1 | NIC | DHCP (192.168.1.0/24) | | DHCP through R1 (relay) |
| PC2 | NIC | DHCP (192.168.2.0/24) | | DHCP from R2 |

## DHCP Pools on R2

| Pool | Network | Excluded Addresses | DNS Server | Domain | Default Gateway |
|------|---------|--------------------|------------|--------|-----------------|
| POOL1 | 192.168.1.0/24 | 192.168.1.1 - 192.168.1.10 | 8.8.8.8 | jeremysitlab.com | 192.168.1.1 (R1) |
| POOL2 | 192.168.2.0/24 | 192.168.2.1 - 192.168.2.10 | 8.8.8.8 | jeremysitlab.com | 192.168.2.1 (R2) |
| POOL3 | 203.0.113.0/30 | 203.0.113.1 | | | |

## Steps Performed

1. **Configure the DHCP pools on R2**
   Excluded the reserved addresses from each pool and created POOL1, POOL2, and POOL3 with the DNS server, domain name, and default gateway settings.

2. **Configure R1's G0/0 as a DHCP client**
   Set R1's G0/0 interface to get its IP address from DHCP and checked which address it received.

3. **Configure R1 as a DHCP relay agent**
   Configured R1 to forward DHCP requests from the 192.168.1.0/24 subnet to the DHCP server on R2.

4. **Request addresses on the PCs**
   Used the command prompt on PC1 and PC2 to request addresses from DHCP.

## Key Commands Used

### Step 1: DHCP Server on R2

```
! R2
enable
configure terminal

ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp excluded-address 203.0.113.1

ip dhcp pool POOL1
 network 192.168.1.0 255.255.255.0
 dns-server 8.8.8.8
 domain-name jeremysitlab.com
 default-router 192.168.1.1

ip dhcp pool POOL2
 network 192.168.2.0 255.255.255.0
 dns-server 8.8.8.8
 domain-name jeremysitlab.com
 default-router 192.168.2.1

ip dhcp pool POOL3
 network 203.0.113.0 255.255.255.252
```

- `ip dhcp excluded-address` is a **global** command. It removes addresses from the range handed out, so they can be used for routers and other static devices. It is entered before or outside the pool.
- `network` defines the subnet that the pool hands out addresses from.
- `dns-server`, `domain-name`, and `default-router` are the extra settings sent to the client along with its address.
- POOL3 has no DNS, domain, or default gateway, because only an address is needed for R1's G0/0 interface.

### Step 2: DHCP Client on R1

```
! R1
configure terminal
interface g0/0
 ip address dhcp
 no shutdown
```

`ip address dhcp` makes the interface send a DHCP request instead of using a manually configured address.

### Step 3: DHCP Relay on R1

```
! R1
configure terminal
interface g0/1
 ip helper-address 203.0.113.1
```

The `ip helper-address` command is entered on the interface that faces the DHCP clients (G0/1, facing PC1), and the address is the **DHCP server** (R2's G0/0).

R2 also needs a route back to `192.168.1.0/24` through R1 (`203.0.113.2`) so it can reply to the relay agent. If it is not already present:

```
! R2
ip route 192.168.1.0 255.255.255.0 203.0.113.2
```

### Step 4: Request Addresses on the PCs

On PC1 and PC2, make sure the IP configuration is set to DHCP (Desktop > IP Configuration), then open the command prompt:

```
ipconfig /renew
ipconfig /all
```

### Verification Commands

```
! R2
show ip dhcp binding
show ip dhcp pool
show ip dhcp conflict

! R1
show ip interface brief
show dhcp lease
```

## Step 2: IP Address of R1's G0/0

R1's G0/0 interface receives **203.0.113.2/30** from POOL3.

- The `203.0.113.0/30` network only has two usable addresses, `.1` and `.2`.
- `.1` is excluded from the pool because it is R2's own G0/0 address.
- The only remaining address is `.2`, so R1 receives it.

`show ip interface brief` on R1 lists the address with the method **DHCP**.

## Step 3: Why a Relay Agent Is Needed

When a client such as PC1 needs an address, it sends a DHCPDISCOVER message as a **broadcast**. Routers do not forward broadcasts, so a DHCP server on a different network would never see it. Here, PC1 is on `192.168.1.0/24` and the DHCP server (R2) is on another network.

With `ip helper-address` configured on R1's G0/1:

1. R1 receives PC1's broadcast and converts it into a **unicast** packet addressed to the DHCP server (`203.0.113.1`).
2. R1 fills in the **giaddr** (gateway IP address) field of the message with its own address on the client's subnet (`192.168.1.1`).
3. R2 uses the giaddr to choose the correct pool. Since `192.168.1.1` is in `192.168.1.0/24`, R2 offers an address from **POOL1**.
4. R2 sends its reply to the giaddr, and R1 passes it to PC1.

PC2 is on the same network as R2's G0/1, so it does not need a relay agent. R2 sees its broadcast directly and picks POOL2 because the request arrived on an interface in `192.168.2.0/24`.

## The DHCP Process (DORA)

| Step | Message | Description |
|------|---------|-------------|
| 1 | **D**iscover | The client broadcasts a request to find a DHCP server |
| 2 | **O**ffer | The server offers an address from the matching pool |
| 3 | **R**equest | The client requests the offered address |
| 4 | **A**cknowledge | The server confirms the lease |

## Verification

### PC1 (through the relay agent)

`ipconfig /all` on PC1 shows:

| Setting | Expected Value |
|---------|----------------|
| IP address | The first free address in 192.168.1.0/24 after the excluded range (`192.168.1.11`) |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 (R1) |
| DNS server | 8.8.8.8 |
| Domain | jeremysitlab.com |

### PC2

`ipconfig /all` on PC2 shows:

| Setting | Expected Value |
|---------|----------------|
| IP address | The first free address in 192.168.2.0/24 after the excluded range (`192.168.2.11`) |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.2.1 (R2) |
| DNS server | 8.8.8.8 |
| Domain | jeremysitlab.com |

### R2: `show ip dhcp binding`

Lists each address that was leased (`203.0.113.2` for R1, an address in `192.168.1.0/24` for PC1, and an address in `192.168.2.0/24` for PC2) together with the client's identifier (MAC address) and the lease expiry.

## Skills Demonstrated

- Configuring a router as a DHCP server with multiple pools
- Excluding addresses from a DHCP pool
- Configuring DHCP options (DNS server, domain name, default gateway)
- Configuring a router interface as a DHCP client (`ip address dhcp`)
- Configuring a DHCP relay agent (`ip helper-address`)
- Understanding the DHCP process and the role of the giaddr field
- Requesting an address from the command line (`ipconfig /renew`)
- Verification with `show ip dhcp binding`, `show ip interface brief`, and `ipconfig /all`
