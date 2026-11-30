# Device Configurations

[← Back to README](../README.md)

These are the `running-config` of every router and switch, exported directly from [`GreenTech_Enterprise_Network.pkt`](../packet-tracer/GreenTech_Enterprise_Network.pkt), so they match the simulation exactly.

| File | Device | Highlights |
|---|---|---|
| [Router-A.cfg](Router-A.cfg) | Router A (Building A) | 3 LAN interfaces with DHCP relay, 2 serial links, RIPv2 + `default-information originate`, PAT |
| [Router-B.cfg](Router-B.cfg) | Router B (Building B) | 2 LAN interfaces with DHCP relay, serial link to Router A, RIPv2 |
| [ISP-Router.cfg](ISP-Router.cfg) | ISP Router | Internet-side LAN, serial WAN, static route to `192.168.0.0/22` |
| [switches/](switches/) | HR-SW, IT-SW, Server-SW, Dev-SW, Test-SW | Cisco 2960 access switches (hostname only, default VLAN 1) |

The ISP router keeps Packet Tracer's default hostname, `Router`.

## Reusing a configuration

1. Place a Cisco 2911 and, with the power off, add an **HWIC-2T** serial module on the Physical tab. If its ports don't come up as `Serial0/3/0` and `Serial0/3/1`, change those interface names in the file to match.
2. Open its CLI, enter `enable` then `configure terminal`.
3. Paste the contents of the `.cfg` file.
4. Save with `copy running-config startup-config`.
