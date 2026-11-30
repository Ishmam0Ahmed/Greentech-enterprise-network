# GreenTech Solutions Ltd. — Enterprise Network Design & Implementation

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-RIPv2-blue)
![Services](https://img.shields.io/badge/Services-DHCP_%7C_DNS_%7C_Email_%7C_PAT-informational)
![Course](https://img.shields.io/badge/Course-CSE405_Computer_Networks-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

A two-building enterprise network for a fictional technology company, designed from a single `192.168.0.0/22` block with **VLSM**, routed with **RIPv2**, and served by **centralized DHCP, DNS and Email** servers, with **PAT** giving every internal host internet access through one public IP. Built and verified end-to-end in Cisco Packet Tracer.

> Course project for **CSE405 – Computer Networks**, Department of Computer Science and Engineering, East West University (Spring 2026).

![Network topology in Cisco Packet Tracer](docs/images/topology.png)

---

## Contents

- [Highlights](#highlights)
- [Scenario](#scenario)
- [Logical Topology](#logical-topology)
- [IP Addressing (VLSM)](#ip-addressing-vlsm)
- [Devices](#devices)
- [Implementation Highlights](#implementation-highlights)
- [Testing & Verification](#testing--verification)
- [Repository Structure](#repository-structure)
- [How to Run the Simulation](#how-to-run-the-simulation)
- [Skills Demonstrated](#skills-demonstrated)
- [Possible Improvements](#possible-improvements)
- [Author](#author)

---

## Highlights

| Area | What was built |
|---|---|
| **IP planning** | `192.168.0.0/22` split into 5 right-sized department subnets with VLSM (largest-first); 432 addresses left free for growth |
| **Routing** | RIPv2 (classless, `no auto-summary`) between two Cisco 2911 routers; default route injected with `default-information originate` |
| **WAN links** | Serial point-to-point links (HWIC-2T), Router A as DCE with clock rate |
| **DHCP** | One central DHCP server with 4 department pools, reached across routed boundaries via `ip helper-address` |
| **DNS** | Internal A records for `greentech.local` services, handed to every client through DHCP |
| **Email** | SMTP/POP3 mail server with 8 user accounts on the `greentech.com` mail domain |
| **Internet access** | NAT overload (PAT) on Router A — the whole `/22` shares public IP `100.10.50.2` |
| **Verification** | 12 structured test cases (DHCP, intra/inter-building ping, NAT, DNS, email) — all passed |

## Scenario

GreenTech Solutions Ltd. operates from two buildings:

- **Building A – Head Office:** HR, IT and the Server Room. Router A connects the three department switches, links to Building B, and is the company's only exit to the internet.
- **Building B – Development Center:** Development and Testing teams behind Router B.
- **ISP:** an ISP router and an external host (`8.8.8.8`) simulate the internet.

## Logical Topology

```mermaid
flowchart TB
    subgraph NET["Internet (simulated)"]
        EXT["External PC<br/>8.8.8.8"]
        ISP["ISP Router · Cisco 2911<br/>Gi0/0 8.8.8.1"]
    end

    subgraph BA["Building A — Head Office"]
        RA["Router A · Cisco 2911<br/>RIPv2 · PAT · DHCP relay"]
        HRSW["HR-SW"]
        ITSW["IT-SW"]
        SRVSW["Server-SW"]
        HR["HR-PC1, HR-PC2<br/>192.168.2.0/26"]
        IT["IT-PC1, IT-PC2<br/>192.168.1.128/25"]
        SRV["DHCP .66 · DNS .67 · Mail .68<br/>192.168.2.64/28"]
    end

    subgraph BB["Building B — Development Center"]
        RB["Router B · Cisco 2911<br/>RIPv2 · DHCP relay"]
        DEVSW["Dev-SW"]
        TESTSW["Test-SW"]
        DEV["Dev-PC1, Dev-PC2<br/>192.168.0.0/24"]
        TEST["Test-PC1, Test-PC2<br/>192.168.1.0/25"]
    end

    EXT --- ISP
    ISP ===|"Serial · 100.10.50.0/30"| RA
    RA ===|"Serial · 10.0.0.0/30"| RB
    RA ---|"Gi0/0"| HRSW --- HR
    RA ---|"Gi0/1"| ITSW --- IT
    RA ---|"Gi0/2"| SRVSW --- SRV
    RB ---|"Gi0/0"| DEVSW --- DEV
    RB ---|"Gi0/1"| TESTSW --- TEST
```

## IP Addressing (VLSM)

Subnets were allocated largest-first from `192.168.0.0/22` (1,022 usable hosts).

| Segment | Network | Mask | Usable range | Broadcast | Hosts | Gateway |
|---|---|---|---|---|---|---|
| Development | `192.168.0.0/24` | 255.255.255.0 | .0.1 – .0.254 | 192.168.0.255 | 254 | 192.168.0.1 (Router B) |
| Testing | `192.168.1.0/25` | 255.255.255.128 | .1.1 – .1.126 | 192.168.1.127 | 126 | 192.168.1.1 (Router B) |
| IT | `192.168.1.128/25` | 255.255.255.128 | .1.129 – .1.254 | 192.168.1.255 | 126 | 192.168.1.129 (Router A) |
| HR | `192.168.2.0/26` | 255.255.255.192 | .2.1 – .2.62 | 192.168.2.63 | 62 | 192.168.2.1 (Router A) |
| Server Room | `192.168.2.64/28` | 255.255.255.240 | .2.65 – .2.78 | 192.168.2.79 | 14 | 192.168.2.65 (Router A) |
| Router A ↔ Router B | `10.0.0.0/30` | 255.255.255.252 | .1 – .2 | 10.0.0.3 | 2 | — |
| Router A ↔ ISP (WAN) | `100.10.50.0/30` | 255.255.255.252 | .1 – .2 | 100.10.50.3 | 2 | — |

Free for future growth: `192.168.2.80/28`, `192.168.2.96/27`, `192.168.2.128/25`, `192.168.3.0/24`.

Full interface, port and static-IP tables: **[docs/ip-addressing.md](docs/ip-addressing.md)**

## Devices

| Device | Model | Role |
|---|---|---|
| Router A | Cisco 2911 + HWIC-2T | Building A gateway, RIPv2, PAT, DHCP relay |
| Router B | Cisco 2911 + HWIC-2T | Building B gateway, RIPv2, DHCP relay |
| ISP Router | Cisco 2911 + HWIC-2T | Simulated ISP |
| HR-SW, IT-SW, Server-SW, Dev-SW, Test-SW | Cisco 2960-24TT | Layer-2 access switches |
| DHCP-Server · DNS-Server · Mail-Server | Server-PT | `192.168.2.66` · `.67` · `.68` |
| 8 × workstations | PC-PT | HR, IT, Dev, Test (2 each), all on DHCP |
| External PC | PC-PT | Internet host `8.8.8.8` |

## Implementation Highlights

Complete running configurations, exported directly from the Packet Tracer file, are in **[`configs/`](configs/)**. The key parts:

**RIPv2 with default-route propagation (Router A)**

```
router rip
 version 2
 network 10.0.0.0
 network 192.168.0.0
 network 192.168.1.0
 network 192.168.2.0
 default-information originate
 no auto-summary
!
ip route 0.0.0.0 0.0.0.0 100.10.50.1
```

Router B learns every Building A subnet **and** the default route (`R* 0.0.0.0/0 via 10.0.0.1`), so Building B reaches the internet with no static routes of its own.

**Centralized DHCP across routers (every LAN interface)**

```
interface GigabitEthernet0/0
 ip address 192.168.0.1 255.255.255.0
 ip helper-address 192.168.2.66
```

`ip helper-address` turns each client's DHCP broadcast into a unicast to the server in Building A. Without it, DHCP requests from Building B would never cross the router.

**PAT for internet access (Router A)**

```
access-list 1 permit 192.168.0.0 0.0.3.255
ip nat inside source list 1 interface Serial0/3/0 overload
!
interface Serial0/3/0
 ip address 100.10.50.2 255.255.255.252
 ip nat outside
```

The wildcard `0.0.3.255` matches exactly the `/22`; all LAN-facing interfaces and the link to Router B are `ip nat inside`.

Service setup (DHCP pools, DNS records, mail accounts): **[docs/services.md](docs/services.md)**

## Testing & Verification

| # | Test | From → To | Result |
|---|---|---|---|
| 1–4 | DHCP assignment (HR, IT, Dev, Test) | PCs → DHCP-Server | ✅ Correct pool, gateway and DNS |
| 5 | Intra-building ping | HR-PC1 → IT-PC1 | ✅ |
| 6 | Inter-building ping (via RIP) | HR-PC1 → Dev-PC1 | ✅ |
| 7 | Ping to Server Room | IT-PC1 → 192.168.2.66 | ✅ |
| 8–9 | Internet access through PAT | Dev-PC1, HR-PC1 → 8.8.8.8 | ✅ |
| 10–11 | DNS resolution | `mail.greentech.local`, `dev.greentech.local` | ✅ |
| 12 | Email delivery | HRPC1@greentech.com → DEVPC1@greentech.com | ✅ |

<table>
  <tr>
    <td><img src="docs/images/router-b-routing-table.png" alt="Router B routing table showing RIP routes and default route"/></td>
    <td><img src="docs/images/ping-connectivity.png" alt="Ping tests across buildings and to the internet"/></td>
  </tr>
  <tr>
    <td align="center"><sub>Router B learns all routes + default route via RIP</sub></td>
    <td align="center"><sub>Inter-building and internet pings</sub></td>
  </tr>
</table>

All test screenshots with explanations: **[docs/testing.md](docs/testing.md)** · Full write-up: **[Project Report (PDF)](docs/Project_Report.pdf)**

## Repository Structure

```
greentech-enterprise-network/
├── packet-tracer/
│   └── GreenTech_Enterprise_Network.pkt   # the complete simulation
├── configs/
│   ├── README.md                          # what each config contains
│   ├── Router-A.cfg                       # running-config exports
│   ├── Router-B.cfg
│   ├── ISP-Router.cfg
│   └── switches/                          # 5 × Cisco 2960 configs
├── docs/
│   ├── Project_Report.pdf                 # course report (PDF)
│   ├── Project_Report.docx                # course report (Word)
│   ├── ip-addressing.md                   # subnets, interfaces, ports
│   ├── services.md                        # DHCP / DNS / Email setup
│   ├── testing.md                         # verification with screenshots
│   └── images/
├── LICENSE
└── README.md
```

## How to Run the Simulation

1. Install **Cisco Packet Tracer 9.0 or later** (free with a [Cisco Networking Academy](https://www.netacad.com/courses/packet-tracer) account). The file was saved in version 9.0 and will not open in older versions.
2. Open `packet-tracer/GreenTech_Enterprise_Network.pkt`.
3. Wait for all link lights to turn green (or click **Fast Forward Time** a few times so RIP converges).
4. Try it yourself:

   | Where | Command | What you should see |
   |---|---|---|
   | Any PC → Desktop → Command Prompt | `ipconfig` | An address from its department's pool (run `ipconfig /renew` if it shows 169.254.x.x) |
   | Any PC | `ping 8.8.8.8` | Replies from the "internet" through PAT |
   | Any PC | `nslookup mail.greentech.local` | `192.168.2.68` |
   | Router A → CLI | `show ip route` · `show ip nat translations` | RIP routes; live PAT entries after a ping |
   | Router B → CLI | `show ip route` | `R*` default route learned from Router A |
   | Any PC → Desktop → Email | Send to another user, e.g. `DEVPC1@greentech.com` | Message arrives in the recipient's inbox |

## Skills Demonstrated

- IP address planning and **VLSM subnetting**
- **Cisco IOS CLI** configuration of routers and switches
- Dynamic routing with **RIPv2**, including default-route redistribution
- **DHCP relay** (`ip helper-address`) for a centralized DHCP design
- **NAT/PAT** with standard ACLs and inside/outside interface roles
- **DNS** and **Email (SMTP/POP3)** service deployment
- Serial WAN links and DCE clocking
- Structured test planning and technical documentation

## Possible Improvements

Ideas for taking this design closer to production:

- **OSPF instead of RIPv2** for faster convergence and better scaling beyond 15 hops.
- **Device hardening:** `enable secret`, SSH-only VTY access, `service password-encryption`, and port security on access switches.
- **Inter-department ACLs**, e.g. allowing only DHCP/DNS/Email traffic into the Server Room.
- **Redundancy:** a second inter-building link or HSRP so one failure doesn't isolate a building.
- **Remove the ISP's static route to `192.168.0.0/22`:** with PAT in place the ISP only needs to reach `100.10.50.2`, which is how a real ISP treats private (RFC 1918) space.

## Author

**Ishmam Ahmed**
B.Sc. in Computer Science and Engineering (Data Science major), East West University, Dhaka
<!-- Add your links here, e.g.: [LinkedIn](https://www.linkedin.com/in/your-profile) · [Email](mailto:you@example.com) -->

| Course | Details |
|---|---|
| Course | CSE405 – Computer Networks (Section 12) |
| Semester | Spring 2026 |
| Instructor | Dr. Farhana Huq |
| Submitted | 2 May 2026 |

## License

The configurations and documentation in this repository are released under the [MIT License](LICENSE). The East West University name and logo in the report belong to the university.
