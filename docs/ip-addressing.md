# IP Addressing & Interface Plan

[← Back to README](../README.md)

## Address block

| Item | Value |
|---|---|
| Block | `192.168.0.0/22` (192.168.0.0 – 192.168.3.255) |
| Total / usable | 1,024 / 1,022 |
| Method | VLSM, largest subnet first |

## Department subnets

| Segment | Required hosts | Network | Prefix | Mask | Usable range | Broadcast |
|---|---|---|---|---|---|---|
| Development | up to 254 | 192.168.0.0 | /24 | 255.255.255.0 | 192.168.0.1 – 192.168.0.254 | 192.168.0.255 |
| Testing | up to 126 | 192.168.1.0 | /25 | 255.255.255.128 | 192.168.1.1 – 192.168.1.126 | 192.168.1.127 |
| IT | up to 126 | 192.168.1.128 | /25 | 255.255.255.128 | 192.168.1.129 – 192.168.1.254 | 192.168.1.255 |
| HR | up to 62 | 192.168.2.0 | /26 | 255.255.255.192 | 192.168.2.1 – 192.168.2.62 | 192.168.2.63 |
| Server Room | up to 14 | 192.168.2.64 | /28 | 255.255.255.240 | 192.168.2.65 – 192.168.2.78 | 192.168.2.79 |

**Unallocated (reserved for growth):** `192.168.2.80/28`, `192.168.2.96/27`, `192.168.2.128/25`, `192.168.3.0/24` — 432 addresses in total.

## Point-to-point links

| Link | Network | Side A | Side B | Medium |
|---|---|---|---|---|
| Router A ↔ Router B | 10.0.0.0/30 | Router A `Serial0/3/1` — 10.0.0.1 (DCE, clock rate 2000000) | Router B `Serial0/3/0` — 10.0.0.2 | Serial (HWIC-2T) |
| Router A ↔ ISP | 100.10.50.0/30 | Router A `Serial0/3/0` — 100.10.50.2 (DCE, clock rate 2000000) | ISP `Serial0/3/0` — 100.10.50.1 | Serial (HWIC-2T) |
| ISP ↔ External PC | 8.8.8.0/24 | ISP `Gi0/0` — 8.8.8.1 | External PC — 8.8.8.8 | Copper cross-over |

## Router interfaces

| Router | Interface | IP address / mask | Connects to | NAT role | DHCP relay |
|---|---|---|---|---|---|
| Router A | Gi0/0 | 192.168.2.1 /26 | HR-SW `Fa0/1` | inside | → 192.168.2.66 |
| Router A | Gi0/1 | 192.168.1.129 /25 | IT-SW `Fa0/1` | inside | → 192.168.2.66 |
| Router A | Gi0/2 | 192.168.2.65 /28 | Server-SW `Fa0/1` | inside | → 192.168.2.66 |
| Router A | S0/3/0 | 100.10.50.2 /30 | ISP Router `S0/3/0` | **outside** | — |
| Router A | S0/3/1 | 10.0.0.1 /30 | Router B `S0/3/0` | inside | — |
| Router B | Gi0/0 | 192.168.0.1 /24 | Dev-SW `Fa0/1` | — | → 192.168.2.66 |
| Router B | Gi0/1 | 192.168.1.1 /25 | Test-SW `Fa0/1` | — | → 192.168.2.66 |
| Router B | S0/3/0 | 10.0.0.2 /30 | Router A `S0/3/1` | — | — |
| ISP Router | Gi0/0 | 8.8.8.1 /24 | External PC | — | — |
| ISP Router | S0/3/0 | 100.10.50.1 /30 | Router A `S0/3/0` | — | — |

## Static hosts

| Host | IP address | Mask | Gateway | DNS |
|---|---|---|---|---|
| DHCP-Server | 192.168.2.66 | 255.255.255.240 | 192.168.2.65 | 192.168.2.67 |
| DNS-Server | 192.168.2.67 | 255.255.255.240 | 192.168.2.65 | 192.168.2.67 |
| Mail-Server | 192.168.2.68 | 255.255.255.240 | 192.168.2.65 | 192.168.2.67 |
| External PC | 8.8.8.8 | 255.255.255.0 | 8.8.8.1 | — |

All eight department PCs use DHCP (see [services.md](services.md)).

## Switch ports

| Switch | Fa0/1 (uplink) | Fa0/2 | Fa0/3 | Fa0/4 |
|---|---|---|---|---|
| HR-SW | Router A Gi0/0 | HR-PC1 | HR-PC2 | — |
| IT-SW | Router A Gi0/1 | IT-PC1 | IT-PC2 | — |
| Server-SW | Router A Gi0/2 | DHCP-Server | DNS-Server | Mail-Server |
| Dev-SW | Router B Gi0/0 | Dev-PC1 | Dev-PC2 | — |
| Test-SW | Router B Gi0/1 | Test-PC1 | Test-PC2 | — |

All switches run in the default VLAN 1; each department already has its own routed interface, so no VLAN configuration was needed.
