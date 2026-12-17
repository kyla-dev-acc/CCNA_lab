# Day 40 Lab: SNMP Communities, Get and Set Messages

## Objective

Configure read-only and read-write SNMP communities on a router (R1), use SNMP **Get** messages from PC1's MIB browser to read information about R1 (uptime, hostname, and interfaces), and use an SNMP **Set** message to change R1's hostname.

SNMP functionality in Packet Tracer is very limited, so only a small part of the MIB is available.

## Topology

![Network Topology](../lab-photos/day-40-snmp.png)

## Networks

| Network | Link |
|---------|------|
| 192.168.1.0/24 | R1 G0/0 - SW1 - PC1 |

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|--------|-----------|------------|-------------|-----------------|
| R1 | G0/0 | 192.168.1.254 | 255.255.255.0 | N/A |
| PC1 | NIC | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |

## Steps Performed

1. **Configure the SNMP communities on R1**
   Created a read-only community (`Cisco1`) and a read-write community (`Cisco2`).

2. **Use SNMP Get messages from PC1**
   Used the MIB browser on PC1 to read R1's system uptime, hostname, number of interfaces, and interface names, and checked what other information R1 provides.

3. **Use an SNMP Set message to change the hostname**
   Used the MIB browser on PC1 to change R1's hostname.

## Key Commands Used

### Step 1: SNMP Communities

```
! R1
enable
configure terminal
snmp-server community Cisco1 ro
snmp-server community Cisco2 rw
```

- `ro` (read-only) lets an SNMP manager **Get** information but not change anything.
- `rw` (read-write) lets an SNMP manager **Get** and **Set** (change) values.
- A community string works like a password between the SNMP manager (PC1) and the SNMP agent (R1).

### Verification Commands

```
show running-config | include snmp
show snmp
```

## SNMP Concepts

| Term | Meaning |
|------|---------|
| SNMP manager | The system that queries and controls devices (PC1 with the MIB browser) |
| SNMP agent | The software on the managed device that answers the manager (R1) |
| MIB | Management Information Base. The database of values on the device |
| OID | Object Identifier. The numeric address of a value in the MIB |
| Get | Reads a value from the device |
| Set | Changes a value on the device |

## Step 2: SNMP Get Messages from PC1

On PC1, open **Desktop > MIB Browser**, then open the advanced settings and enter:

| Setting | Value |
|---------|-------|
| Address | 192.168.1.254 |
| Read community | Cisco1 |
| Write community | Cisco2 |
| SNMP version | v2c |

Then browse the MIB tree (iso > org > dod > internet > mgmt > mib-2) and use **Get** on each of these objects:

| Question | MIB Object | OID | Operation |
|----------|------------|-----|-----------|
| How long has R1 been running? | `sysUpTime` | 1.3.6.1.2.1.1.3.0 | Get |
| What is the configured hostname? | `sysName` | 1.3.6.1.2.1.1.5.0 | Get |
| How many interfaces does R1 have? | `ifNumber` | 1.3.6.1.2.1.2.1.0 | Get |
| What are those interfaces? | `ifDescr` | 1.3.6.1.2.1.2.2.1.2 | Get Next / Table view |

> Record the values that the MIB browser returns for each object (the uptime, the hostname, the number of interfaces, and the interface names).

- The uptime is returned in **timeticks** (hundredths of a second since R1 started).
- `ifDescr` is a table with one entry per interface, so use Get Next (or the table view) to step through every interface name.
- The `.0` at the end of an OID is used for a single value (a scalar object). Table entries are indexed by the interface number (`.1`, `.2`, and so on).

### Other information available from R1

Other objects in the `system` group of `mib-2` can also be read with Get:

| Object | OID | Information |
|--------|-----|-------------|
| `sysDescr` | 1.3.6.1.2.1.1.1.0 | Description of the device (model and software version) |
| `sysObjectID` | 1.3.6.1.2.1.1.2.0 | Vendor identifier of the device |
| `sysContact` | 1.3.6.1.2.1.1.4.0 | Contact person for the device |
| `sysLocation` | 1.3.6.1.2.1.1.6.0 | Physical location of the device |

The `interfaces` group also holds per-interface information such as the type, speed, MAC address, and operational status.

## Step 3: SNMP Set Message to Change the Hostname

In the MIB browser, select `sysName` (1.3.6.1.2.1.1.5.0) and use the **Set** operation with a new value, for example `ROUTER1`.

- A Set message needs a **read-write** community. The browser must use `Cisco2` as the write community.
- Sending the Set with the read-only community (`Cisco1`) fails, because that community cannot change values.
- After the Set succeeds, R1's CLI prompt changes to the new hostname, and a Get on `sysName` returns the new value.

## Security Notes

- SNMP versions 1 and 2c send the community string in **plain text**, so anyone who captures the traffic can read it. SNMPv3 adds authentication and encryption.
- A read-write community lets whoever knows the string change the device configuration. In a real network, use strong community strings, limit access with an ACL, and prefer SNMPv3.

## Verification

- `show running-config | include snmp` on R1 lists both `snmp-server community` lines.
- Get messages with the `Cisco1` and `Cisco2` communities return values from R1, including the uptime, hostname, interface count, and interface names.
- A Set message on `sysName` with the `Cisco2` community changes the hostname, which is visible at R1's prompt.

## Skills Demonstrated

- Configuring SNMP read-only and read-write communities
- Using an SNMP manager (MIB browser) to query a device
- Understanding MIBs, OIDs, and the SNMP Get and Set operations
- Reading system and interface information through SNMP
- Changing a device setting remotely with an SNMP Set message
- Understanding the security limits of SNMPv1 and v2c
