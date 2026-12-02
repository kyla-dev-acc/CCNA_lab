# Day 36 Lab: CDP and LLDP Neighbor Discovery

## Objective

Use Cisco Discovery Protocol (CDP) to discover the devices, interfaces, and IP addresses in a network with an unlabeled topology, then disable CDP on the PC-facing switch interfaces and globally, and replace it with the vendor-neutral Link Layer Discovery Protocol (LLDP) on the links between network devices.

## Topology

![Network Topology](../lab-photos/day-36-cdp-lldp.png)

The topology has three routers (R1, R2, R3), three switches (SW1, SW2, SW3), and three PCs (PC1, PC2, PC3). The IP addresses and interface IDs were not labeled, and finding them was part of the lab.

| Link | Devices |
|------|---------|
| 1 | PC1 - SW1 |
| 2 | SW1 - R1 |
| 3 | R1 - R2 |
| 4 | R1 - R3 |
| 5 | R2 - R3 |
| 6 | R2 - SW2 |
| 7 | SW2 - PC2 |
| 8 | R3 - SW3 |
| 9 | SW3 - PC3 |

## Steps Performed

1. **Identify the missing IP addresses and interface IDs**
   Used CDP (and other show commands) on each device to discover its neighbors, the interfaces that connect them, and their IP addresses, then labeled the topology.

2. **Disable CDP on the PC-facing switch interfaces**
   Turned off CDP on the switch interfaces that connect to PCs.

3. **Disable CDP globally**
   Turned off CDP on every network device.

4. **Enable LLDP**
   Enabled LLDP globally on each network device and enabled LLDP transmit and receive on the interfaces connected to other network devices. Transmit and receive were disabled on all interfaces at the start.

## Key Commands Used

### Step 1: Discover the Network with CDP

```
show cdp
show cdp neighbors
show cdp neighbors detail
show ip interface brief
```

Start on one device and work outward to each neighbor, repeating the commands on every router and switch.

| Command | What It Shows |
|---------|---------------|
| `show cdp neighbors` | A summary of each neighbor: device ID, the **local interface**, the neighbor's **port ID** (its interface), capability, and platform |
| `show cdp neighbors detail` | The same information, plus the neighbor's **IP address**, the IOS version, and the VTP domain and duplex information |
| `show ip interface brief` | The IP address and status of each interface on the local device |

How to read the output:

- **Local Interface** is the interface on the device you are logged in to.
- **Port ID (outgoing port)** is the interface on the neighbor at the other end of the cable.
- **IP address** in the detailed output is the neighbor's address on that interface (or a management address).

CDP only shows Cisco devices. The PCs do not run CDP, so their addresses are read from the PCs' own configuration (Desktop > IP Configuration).

> The discovered values (interface IDs and IP addresses for each link) are recorded on the labeled version of the topology diagram.

### Step 2: Disable CDP on PC-Facing Switch Interfaces

```
! SW1, SW2, and SW3 - repeat for each interface that connects to a PC
configure terminal
interface <PC-facing interface>
 no cdp enable
```

`no cdp enable` stops the interface from sending and processing CDP messages. PCs do not need CDP, and the messages reveal information about the network (such as the device model, IOS version, and IP addresses) to whoever is connected to the port.

### Step 3: Disable CDP Globally

```
! R1, R2, R3, SW1, SW2, and SW3
configure terminal
no cdp run
```

Verify:

```
show cdp
show cdp neighbors
```

After `no cdp run`, `show cdp` reports that CDP is not enabled, and no neighbors are listed.

### Step 4: Enable LLDP

```
! R1, R2, R3, SW1, SW2, and SW3
configure terminal
lldp run

interface <interface connected to another network device>
 lldp transmit
 lldp receive
```

- `lldp run` enables LLDP globally.
- `lldp transmit` and `lldp receive` enable sending and receiving LLDP messages on a single interface. Both are needed for a device to send its own information and learn about its neighbors.
- Enable them only on the interfaces that connect to other network devices (router-to-router, router-to-switch). Leave them off on the PC-facing switch interfaces.
- Several interfaces can be configured at once with `interface range`.

Example for R1 (using the interfaces discovered in step 1):

```
interface range <R1 interfaces connected to R2, R3, and SW1>
 lldp transmit
 lldp receive
```

### Verification Commands

```
show lldp
show lldp interface
show lldp neighbors
show lldp neighbors detail
```

## CDP vs LLDP

| Feature | CDP | LLDP |
|---------|-----|------|
| Standard | Cisco proprietary | IEEE 802.1AB (open standard) |
| Works with other vendors | No | Yes |
| Enabled by default on Cisco devices | Yes | No |
| Default update timer | 60 seconds | 30 seconds |
| Default hold time | 180 seconds | 120 seconds |
| Destination multicast MAC | `0100.0CCC.CCCC` | `0180.C200.000E` |
| Enable globally | `cdp run` (default) | `lldp run` |
| Disable globally | `no cdp run` | `no lldp run` |
| Per-interface control | `cdp enable` / `no cdp enable` | `lldp transmit` and `lldp receive` |

Both protocols operate at Layer 2, so they only discover directly connected neighbors.

## Verification

- After step 3, `show cdp neighbors` on every device shows nothing, because CDP is disabled.
- After step 4, `show lldp neighbors` on each router lists the neighbors that are connected through LLDP-enabled interfaces, with the local interface, the neighbor's port ID, and the device ID. The routers see each other and their directly connected switches.
- `show lldp neighbors` on a switch lists its router neighbor, and does not list the PC, because the PC-facing interface does not have LLDP enabled and the PC does not run LLDP.
- `show lldp interface` shows which interfaces have transmit and receive enabled.

## Why Use LLDP Instead of CDP?

- **Interoperability:** LLDP is an open standard, so it works with network devices from any vendor. CDP only works between Cisco devices.
- **Security:** CDP is enabled by default on all interfaces, so it can leak device and network details. Using LLDP only on selected interfaces limits what is shared.

## Skills Demonstrated

- Discovering a network topology with CDP (`show cdp neighbors` and `show cdp neighbors detail`)
- Reading neighbor information (local interface, port ID, IP address, platform)
- Disabling CDP per interface (`no cdp enable`) and globally (`no cdp run`)
- Enabling LLDP globally and per interface (`lldp run`, `lldp transmit`, `lldp receive`)
- Comparing CDP and LLDP
- Verification with `show cdp`, `show lldp`, and `show lldp neighbors`
