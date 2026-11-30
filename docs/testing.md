# Testing & Verification

[← Back to README](../README.md)

Every service and routing path was tested after configuration. All 12 test cases passed.

| # | Test case | Source | Destination | Expected result | Result |
|---|---|---|---|---|---|
| 1 | DHCP assignment — HR | HR-PC1 | DHCP-Server | Address in 192.168.2.2 – .62 | ✅ Pass |
| 2 | DHCP assignment — IT | IT-PC1 | DHCP-Server | Address in 192.168.1.130 – .254 | ✅ Pass |
| 3 | DHCP assignment — Dev | Dev-PC1 | DHCP-Server | Address in 192.168.0.2 – .254 | ✅ Pass |
| 4 | DHCP assignment — Test | Test-PC1 | DHCP-Server | Address in 192.168.1.2 – .126 | ✅ Pass |
| 5 | Intra-building ping | HR-PC1 | IT-PC1 | Reply received | ✅ Pass |
| 6 | Inter-building ping | HR-PC1 | Dev-PC1 | Reply received via RIP route | ✅ Pass |
| 7 | Ping to Server Room | IT-PC1 | DHCP-Server (192.168.2.66) | Reply received | ✅ Pass |
| 8 | Internet access via PAT | Dev-PC1 | External PC (8.8.8.8) | Reply after NAT translation | ✅ Pass |
| 9 | Internet access via PAT | HR-PC1 | External PC (8.8.8.8) | Reply after NAT translation | ✅ Pass |
| 10 | DNS resolution | IT-PC1 | mail.greentech.local | Resolves to 192.168.2.68 | ✅ Pass |
| 11 | DNS resolution | HR-PC1 | dev.greentech.local | Resolves to 192.168.0.1 | ✅ Pass |
| 12 | Email | HRPC1@greentech.com | DEVPC1@greentech.com | Delivered to Dev-PC1 inbox | ✅ Pass |

---

## 1. DHCP

PCs were switched to DHCP mode; each received an address, gateway and DNS server from its own department's pool, including PCs in Building B whose requests are relayed across two routers.

| HR-PC1 (Building A) | Dev-PC1 (Building B) |
|---|---|
| ![DHCP on HR-PC1](images/dhcp-hr-pc1.png) | ![DHCP on Dev-PC1](images/dhcp-dev-pc1.png) |

## 2. Routing

Router B learns every Building A subnet and the default route (`R*`) from Router A through RIPv2.

![Router B routing table](images/router-b-routing-table.png)

The ISP router knows its directly connected networks plus a static route back to the company block.

![ISP router routing table](images/isp-router-routing-table.png)

## 3. Connectivity and NAT

Ping across buildings (to Dev-PC1 at 192.168.0.3) and to the internet host 8.8.8.8.

![Ping connectivity](images/ping-connectivity.png)

Internet reachability through Router A's PAT, and the NAT counters showing translated traffic (hits, expired translations) with `Serial0/3/0` as the outside interface:

![Ping to 8.8.8.8](images/internet-ping-via-nat.png)

![NAT statistics on Router A](images/nat-statistics.png)

## 4. DNS

Name resolution from a PC using the internal DNS server:

![DNS resolution test](images/dns-resolution-test.png)

## 5. Email

A message sent from HR (`HRPC1@greentech.com`) arrives at Development (`DEVPC1@greentech.com`), which exercises DNS, inter-building routing and SMTP/POP3 together.

![Email test](images/email-test.png)

## Running configurations (screenshots)

| Router A | Router B |
|---|---|
| ![Router A running-config](images/router-a-running-config.png) | ![Router B running-config](images/router-b-running-config.png) |

Text versions are in [`configs/`](../configs/).
