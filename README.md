<img src="assets/icon.svg" width="64" height="64" alt="">

# router-os-mikrotik-skill

An agent skill for MikroTik RouterOS v7, in the Agent Skills format used by Claude Code. It is one
skill, `routeros`, with 17 topic guides behind it. The agent loads the skill when a task involves
RouterOS, picks the guides it needs from a short index and gets
correct v7 menu paths, CLI and REST syntax, safe change workflows and the gotchas that usually
cost a lockout or an afternoon. Content is checked against RouterOS **7.25.2 stable** and
**7.24.7 long-term** (November 2026), using the official MikroTik documentation and changelogs.

## Why this skill

- **Current.** Written against 7.25.2, not against what a model remembers from v6 forums.
  Features newer than 7.12 carry the version that introduced them, and guides include
  tables of renamed and removed menus, so the agent stops suggesting `/ip route rule` or
  `wifiwave2`.
- **Sourced, not guessed.** Every fact traces back to manual.mikrotik.com or a changelog
  entry, and the facts were checked a second time by an independent pass. Where the docs are
  silent or contradict each other, the guide says so instead of inventing a parameter.
- **Fixes real mistakes.** Some of the errors corrected here: `streaming-server=IP:port`
  (invalid; the port is a separate parameter), RADIUS CoA on port 1700 (it is 3799), hotspot
  "RADIUS overrides local users" (local users are checked first), connected-route scope 0
  (it is 10, target-scope 5), and a scheduler `interval=1d` combined with `days=` (not
  supported).
- **Covers what breaks networks.** Dedicated guides cover bridge VLANs, Wi-Fi, routing, VPN and
  maintenance. These are the areas where a wrong command locks you out, and the guides
  include Safe Mode workflows for remote changes.
- **Light on context.** Only one description of under 500 characters is always in context. Version 1
  had 17 descriptions, 11,400 characters in total. Guides stay under 400 lines, and long tables
  live in each guide's `references/`. Both are read only when the task needs them.

## Topics

```text
skills/routeros/
├── SKILL.md              index: task -> guide
└── topics/<topic>/
    ├── guide.md
    └── references/       optional details
```

| Area | Guide | Purpose |
| --- | --- | --- |
| Core | [fundamentals](skills/routeros/topics/fundamentals/guide.md) | CLI path syntax, REST and binary API, `/ip/service`, users, versions and channels, packages, device-mode, licensing |
| | [scripting](skills/routeros/topics/scripting/guide.md) | `.rsc` scripting, `[find]` selectors, `print as-value`, `:onerror`/`:retry`, scheduler and Netwatch snippets |
| | [command-tree](skills/routeros/topics/command-tree/guide.md) | `/console/inspect` introspection, CLI-to-REST verb mapping, schema generation |
| | [maintenance](skills/routeros/topics/maintenance/guide.md) | Upgrades and firmware, backup vs `/export`, Safe Mode, syslog, NTP, certificates and ACME, DDNS |
| Switching and Wi-Fi | [bridge-vlan](skills/routeros/topics/bridge-vlan/guide.md) | Bridge VLAN filtering, switch-chip offload, STP/MSTP, IGMP snooping, port isolation, L3HW |
| | [wifi](skills/routeros/topics/wifi/guide.md) | `/interface/wifi` drivers, legacy wireless, WPA3 and roaming, VLANs on wifi, both CAPsMAN systems |
| Routing and security | [routing](skills/routeros/topics/routing/guide.md) | Static and policy routing, WAN failover, ECMP, VRF, v7 routing filters, OSPF, BGP, BFD |
| | [firewall](skills/routeros/topics/firewall/guide.md) | Filter, NAT, mangle, raw, conntrack, FastTrack, address/interface lists, DDoS protection |
| | [vpn](skills/routeros/topics/vpn/guide.md) | WireGuard, IPsec IKEv2 and xfrm, OpenVPN, L2TP, SSTP, ZeroTier, Back To Home |
| | [hotspot](skills/routeros/topics/hotspot/guide.md) | Captive portal, walled garden, RFC 8910 API, RADIUS/RadSec, User Manager |
| Containers | [container](skills/routeros/topics/container/guide.md) | `/container`: device-mode, VETH networking, images, env/mounts, limits, healthchecks |
| | [app-yaml](skills/routeros/topics/app-yaml/guide.md) | `/app` built-in and custom YAML apps, placeholders, secrets, validation errors |
| Lab and provisioning | [qemu-chr](skills/routeros/topics/qemu-chr/guide.md) | CHR under QEMU: images, VirtIO, SeaBIOS vs UEFI, port forwarding, CI |
| | [netinstall](skills/routeros/topics/netinstall/guide.md) | `netinstall-cli`, Windows GUI and the `/tool/netinstall` package |
| Protocols and debugging | [sniffer](skills/routeros/topics/sniffer/guide.md) | `/tool/sniffer`, TZSP streaming, `sniff-tzsp` mangle, torch, port mirroring |
| | [mndp](skills/routeros/topics/mndp/guide.md) | MNDP wire format, `/ip/neighbor`, CDP/LLDP discovery settings |
| | [mac-telnet](skills/routeros/topics/mac-telnet/guide.md) | MAC-Telnet protocol, MD5 and EC-SRP auth, `/tool/mac-server` |

## Install

Clone the repository and link the skill into your personal skills directory:

```sh
git clone https://github.com/yukij3/router-os-mikrotik-skill.git
cd router-os-mikrotik-skill
mkdir -p ~/.claude/skills && ln -sfn "$PWD/skills/routeros" ~/.claude/skills/routeros
```

Use `cp -R` instead of `ln -sfn` if you prefer a copy. For a single project, put the
`routeros` folder in `.claude/skills/` inside that project. Other tools that read the Agent Skills
format can use the same folder as-is.

### Upgrading from 1.x

The 17 `routeros-*` skills are now topics of the single `routeros` skill, so `/routeros-firewall`
and the other old names no longer exist. After `git pull`, run the install command above again and
remove the old links, which now point nowhere:

```sh
find ~/.claude/skills -maxdepth 1 -type l -name 'routeros-*' ! -exec test -e {} \; -delete
```

If you installed with `cp -R`, delete the old `routeros-*` folders by hand.

## Scope

- RouterOS 7.x only. RouterOS v6 is not covered; answers about v6 will be unreliable.
- Treat generated configuration as a draft. Test it on a lab router or a
  [CHR](skills/routeros/topics/qemu-chr/guide.md) first, and use Safe Mode (`Ctrl+X`) on remote devices.

## Credits

Twelve of the guides started as forks of [tikoci/routeros-skills](https://github.com/tikoci/routeros-skills)
and have since been revised for 7.24/7.25. `bridge-vlan`, `wifi`, `routing`,
`vpn` and `maintenance` are new.

## License

[MIT](LICENSE). Copyright (c) 2026 tikoci and dmitrijtretakov.
