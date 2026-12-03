# Day 37 Lab: NTP (Clock, Time Zone, Server, Master and Authentication)

## Objective

Set the software clock and time zone on three routers, synchronize R1 to an NTP server over the Internet, configure R1 as an NTP master that provides time to R2 and R3 with authentication, and configure NTP to update the routers' hardware calendars.

## Topology

![Network Topology](../day-37-ntp.png)

## Networks

| Network | Link |
|---------|------|
| 203.0.113.0/30 | R1 G0/0 - INTERNET (path to SRV1, the NTP server) |
| 192.168.12.0/30 | R1 G0/1 - R2 G0/0 |
| 192.168.13.0/30 | R1 G0/2 - R3 G0/0 |
| 192.168.23.0/30 | R2 G0/1 - R3 G0/1 |

Routing was preconfigured: R1 has a default route to the Internet, and OSPF is enabled on all routers with `network 0.0.0.0 255.255.255.255 area 0`.

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| R1 | G0/0 | 203.0.113.1 | 255.255.255.252 |
| R1 | G0/1 | 192.168.12.1 | 255.255.255.252 |
| R1 | G0/2 | 192.168.13.1 | 255.255.255.252 |
| R2 | G0/0 | 192.168.12.2 | 255.255.255.252 |
| R2 | G0/1 | 192.168.23.1 | 255.255.255.252 |
| R3 | G0/0 | 192.168.13.2 | 255.255.255.252 |
| R3 | G0/1 | 192.168.23.2 | 255.255.255.252 |
| INTERNET | (link to R1) | 203.0.113.2 | 255.255.255.252 |
| SRV1 | NIC | 1.1.1.1 | NTP server |

## Steps Performed

1. **Set the software clock**
   Set the clock on R1, R2, and R3 to 12:00:00 on Dec 30 2020 (UTC).

2. **Set the time zone**
   Configured the time zone of each router to match the local time zone (Philippine Time, UTC+8).

3. **Synchronize R1 with the Internet NTP server**
   Configured R1 to use `1.1.1.1` as its NTP server and checked the stratum of the server and of R1.

4. **Configure R1 as an NTP master and synchronize R2 and R3 with authentication**
   Configured R1 as an NTP master with stratum 8, and set up authenticated NTP associations from R2 and R3 to R1.

5. **Update the hardware calendars**
   Configured NTP to update the hardware calendar of each router.

## Key Commands Used

### Step 1: Software Clock

```
! R1, R2, and R3
enable
clock set 12:00:00 30 Dec 2020
```

`clock set` is entered in privileged EXEC mode. The default time zone is UTC, so the time entered here is UTC.

### Step 2: Time Zone

```
! R1, R2, and R3
configure terminal
clock timezone PHT 8
```

The format is `clock timezone <name> <hours offset from UTC>`. The Philippines is UTC+8 and does not use daylight saving time, so no `clock summer-time` command is needed.

After this, `show clock` displays the time in the local zone. The UTC time of 12:00:00 is shown as 20:00:00 PHT.

### Step 3: Synchronize R1 with the NTP Server

```
! R1
configure terminal
ntp server 1.1.1.1
```

Verify:

```
show ntp status
show ntp associations
show clock
```

### Step 4: NTP Master and Authentication

```
! R1 - NTP master and NTP server for R2 and R3
configure terminal
ntp master 8
ntp authenticate
ntp authentication-key 1 md5 NTPsecret
ntp trusted-key 1

! R2
configure terminal
ntp authenticate
ntp authentication-key 1 md5 NTPsecret
ntp trusted-key 1
ntp server 192.168.12.1 key 1

! R3
configure terminal
ntp authenticate
ntp authentication-key 1 md5 NTPsecret
ntp trusted-key 1
ntp server 192.168.13.1 key 1
```

- `ntp master 8` makes R1 an authoritative NTP source with stratum 8 using its own clock.
- `ntp authenticate` turns on NTP authentication.
- `ntp authentication-key 1 md5 <key>` defines key number 1 with an MD5 key string. The key must be identical on R1, R2, and R3.
- `ntp trusted-key 1` tells the router to accept time from sources that use key 1.
- `ntp server <address> key 1` on R2 and R3 points each to R1 and tells them to use key 1 for authentication.
- The `ntp source` command is not available in Packet Tracer, so R2 and R3 use the physical interface addresses of R1 that are on their own links (`192.168.12.1` for R2 and `192.168.13.1` for R3).
- `NTPsecret` is an example key. Use your own key string.

### Step 5: Update the Hardware Calendars

```
! R1, R2, and R3
configure terminal
ntp update-calendar
end
clock update-calendar
```

### Verification Commands

```
show clock detail
show ntp status
show ntp associations
show ntp associations detail
show running-config | include ntp
```

## Step 3: NTP Stratum

The **stratum** is the distance of a device from a reference clock. A stratum 0 device is the reference clock itself, a stratum 1 server gets its time directly from it, and each additional NTP hop adds 1. A higher number means a less accurate source, and the maximum is 15.

| Device | Stratum |
|--------|---------|
| 1.1.1.1 (SRV1) | the value in the `st` column of `show ntp associations` on R1 |
| R1 | the server's stratum + 1 |

> Record the stratum values that your `show ntp associations` and `show ntp status` display.

NTP can take several minutes to synchronize. Until it does, `show ntp status` reports the clock as unsynchronized.

## Step 4: How the NTP Hierarchy Works

```
SRV1 (1.1.1.1)
   |
   R1  (client of SRV1, master with stratum 8)
   |-- R2  (client of R1)
   |-- R3  (client of R1)
```

- R1 is synchronized to `1.1.1.1`, so its stratum is the server's stratum + 1, which is lower (better) than 8.
- The `ntp master 8` command makes R1 act as a source of time using its own clock **only if it cannot reach a better source**. If the Internet server becomes unreachable, R1 falls back to its own clock and advertises stratum 8.
- R2 and R3 are clients of R1, so their stratum is R1's stratum + 1.
- If R1 falls back to its own clock, R2 and R3 are at stratum 9.

### Why Authenticate?

Without authentication, any device that can reach R2 or R3 could act as an NTP server and send the wrong time. Incorrect time can break log correlation, certificates, and time-based security features. With authentication, a router only accepts time from a source that has the same key.

### Verification

- `show ntp status` on R2 and R3 reports the clock as synchronized, with R1's address as the reference and a stratum one higher than R1.
- `show ntp associations` on R2 and R3 lists R1 with an asterisk (`*`) in the first column, which marks the peer the router is synchronized to.
- `show clock` shows the same time on all three routers.

## Step 5: Hardware Calendar

A router has two clocks:

| Clock | Description |
|-------|-------------|
| Software clock | Runs while the router is on, and is lost when the router reloads. This is the clock NTP updates |
| Hardware calendar | A battery-backed clock that keeps time when the router is powered off, and sets the software clock when the router boots |

- `ntp update-calendar` makes the router periodically copy the NTP-synchronized time to the hardware calendar. This keeps the calendar accurate, so the router starts with the correct time after a reload.
- `clock update-calendar` copies the software clock to the hardware calendar once, immediately.

The calendar cannot be viewed in Packet Tracer (`show calendar` is not available), so these commands cannot be verified there.

## Skills Demonstrated

- Setting the software clock and time zone on a router
- Configuring a router as an NTP client (`ntp server`)
- Configuring a router as an NTP master (`ntp master`)
- Understanding NTP stratum and the NTP hierarchy
- Configuring NTP authentication with MD5 keys
- Updating the hardware calendar with `ntp update-calendar`
- Verification with `show clock`, `show ntp status`, and `show ntp associations`
