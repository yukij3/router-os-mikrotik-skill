---
name: routeros
description: "MikroTik RouterOS v7: configuration, scripting, REST API and troubleshooting. Use for any task involving MikroTik, RouterOS, CHR, WinBox, RouterBOARD, CRS/CCR/hAP devices or .rsc files: firewall, NAT, mangle, routing, BGP/OSPF, VLAN bridges, Wi-Fi/CAPsMAN, WireGuard/IPsec, hotspot, /container, /app YAML, upgrades, backups, netinstall, packet sniffer/TZSP, /console/inspect. Also for writing code that parses or speaks MNDP, MAC-Telnet or the RouterOS API. RouterOS 7.x only, not v6."
---

# RouterOS v7

This file is only an index. Before answering or changing anything, read the guide that matches
the task. If the task spans several topics, read each matching guide. Every guide links its own
`references/`; open those only when the task needs that detail.

| Task | Read |
|---|---|
| CLI paths, REST and binary API, users, packages, device-mode, licensing, versions, renamed or removed menus | [fundamentals](topics/fundamentals/guide.md) |
| `.rsc` files, `/system/script`, scheduler, netwatch, `[find]`, error handling, JSON | [scripting](topics/scripting/guide.md) |
| `/console/inspect`, command tree, schema or OpenAPI generation | [command-tree](topics/command-tree/guide.md) |
| Upgrades, backup and export, reset, Safe Mode, logging, certificates, `/ip/cloud` | [maintenance](topics/maintenance/guide.md) |
| Bridges, VLAN filtering, trunk/access ports, switch chips, STP, IGMP snooping, MLAG, L3HW | [bridge-vlan](topics/bridge-vlan/guide.md) |
| Wi-Fi (`/interface/wifi`), wireless packages, CAPsMAN, roaming | [wifi](topics/wifi/guide.md) |
| Static and policy routing, WAN failover, ECMP, VRF, routing filters, OSPF, BGP, BFD | [routing](topics/routing/guide.md) |
| Filter, NAT, port forwarding, mangle, raw, conntrack, FastTrack, address lists, DDoS protection | [firewall](topics/firewall/guide.md) |
| WireGuard, IPsec, OpenVPN, L2TP, SSTP, ZeroTier, Back To Home | [vpn](topics/vpn/guide.md) |
| Hotspot, captive portal, walled garden, RADIUS, User Manager | [hotspot](topics/hotspot/guide.md) |
| `/container`, VETH, images, mounts, limits, healthchecks | [container](topics/container/guide.md) |
| `/app` built-in and custom YAML apps | [app-yaml](topics/app-yaml/guide.md) |
| CHR in QEMU, test routers, CI | [qemu-chr](topics/qemu-chr/guide.md) |
| `netinstall-cli`, Etherboot, reflashing devices | [netinstall](topics/netinstall/guide.md) |
| Packet capture, `/tool/sniffer`, TZSP, torch, port mirroring | [sniffer](topics/sniffer/guide.md) |
| MNDP, `/ip/neighbor`, CDP/LLDP discovery | [mndp](topics/mndp/guide.md) |
| MAC-Telnet protocol, `/tool/mac-server` | [mac-telnet](topics/mac-telnet/guide.md) |

If no row fits, start with [fundamentals](topics/fundamentals/guide.md).
