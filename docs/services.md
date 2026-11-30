# Network Services

[← Back to README](../README.md)

All three servers sit in the Server Room (`192.168.2.64/28`) behind Router A.

## DHCP — `DHCP-Server` (192.168.2.66)

One server provides addresses for both buildings. Each router's LAN interface relays requests to it with `ip helper-address 192.168.2.66`; the server picks the pool whose gateway matches the relaying interface.

| Pool | Network | Default gateway | First address | Max users | DNS server |
|---|---|---|---|---|---|
| HRPool | 192.168.2.0 /26 | 192.168.2.1 | 192.168.2.2 | 62 | 192.168.2.67 |
| ITPool | 192.168.1.128 /25 | 192.168.1.129 | 192.168.1.130 | 126 | 192.168.2.67 |
| DEVPool | 192.168.0.0 /24 | 192.168.0.1 | 192.168.0.2 | 254 | 192.168.2.67 |
| TESTPool | 192.168.1.0 /25 | 192.168.1.1 | 192.168.1.2 | 126 | 192.168.2.67 |

Packet Tracer's built-in `serverPool` is left at its defaults; it hands out no leases because every server uses a static address. At the time the file was saved, each department pool held two active leases, one per PC.

![DHCP server pools](images/dhcp-server-pools.png)

## DNS — `DNS-Server` (192.168.2.67)

The DNS address is distributed by every DHCP pool, so all clients resolve internal names automatically.

| Name | Type | Address |
|---|---|---|
| greentech.local | A | 192.168.2.67 |
| greentech.com | A | 192.168.2.67 |
| mail.greentech.local | A | 192.168.2.68 |
| hr.greentech.local | A | 192.168.2.1 |
| it.greentech.local | A | 192.168.1.129 |
| dev.greentech.local | A | 192.168.0.1 |
| test.greentech.local | A | 192.168.1.1 |

![DNS records](images/dns-server-records.png)

## Email — `Mail-Server` (192.168.2.68)

| Setting | Value |
|---|---|
| Services | SMTP **on**, POP3 **on** |
| Mail domain | `greentech.com` |
| Accounts | HRPC1, HRPC2, ITPC1, ITPC2, DEVPC1, DEVPC2, TESTPC1, TESTPC2 |
| Client setup | Each PC → Desktop → Email, address `<USER>@greentech.com`, incoming (POP3) and outgoing (SMTP) server `192.168.2.68` |

![Mail server accounts](images/mail-server-accounts.png)
