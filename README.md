# Multivendor Router Config — Claude Skill

A [Claude](https://claude.com) skill that writes, converts and reviews router configurations for five platforms:

- Cisco IOS / IOS-XE
- Cisco IOS-XR
- Juniper Junos (MX, SRX)
- Huawei VRP (AR, NE)
- MikroTik RouterOS v7

It covers interfaces and dot1q sub-interfaces, loopbacks, static routes, OSPF, eBGP with prefix filters and max-prefix, NAT/PAT, DHCP server, VRRP/HSRP, management-plane protection, SSH, NTP, syslog and SNMP. Every answer includes verification commands and a rollback plan.

## What it does

- **Generate**: describe the router in plain English, get paste-ready config.
- **Convert**: paste a Cisco IOS-XE config, get the IOS-XR, Juniper, Huawei or MikroTik version.
- **Review**: paste a config, get a list of problems (eBGP with no filters, no max-prefix, OSPF without authentication, open management, SNMP `public`, and more) and the fixed lines.

## Install

### Claude Code
```bash
git clone https://github.com/<your-username>/claude-skill-multivendor-router-config.git
cp -r claude-skill-multivendor-router-config/multivendor-router-config ~/.claude/skills/
```
Start a new Claude Code session. The skill loads when you ask for a router config.

### Claude.ai
Zip the `multivendor-router-config` folder. Upload it in **Settings → Capabilities → Skills**.

## Example prompts

```
Juniper MX: eBGP to ISP 198.51.100.1 AS 64500, our AS 65001,
advertise 203.0.113.0/24, accept default only, max-prefix 100.
```
```
MikroTik CCR2004 v7: WAN ether1 static 198.51.100.2/30,
LAN VLAN 100 192.168.1.0/24 with DHCP and NAT, OSPF area 0 on ether3.
```
```
Convert this Cisco IOS-XE BGP config to IOS-XR:
<paste config>
```
```
Review this Huawei AR config for problems:
<paste config>
```

## Structure

```
multivendor-router-config/
├── SKILL.md                    # workflow, defaults, safety rules
├── references/
│   ├── concept-map.md          # feature mapping across vendors
│   ├── cisco-iosxe.md
│   ├── cisco-iosxr.md
│   ├── juniper-junos.md
│   ├── huawei-vrp.md
│   └── mikrotik-routeros.md
└── templates/
    └── requirements.yaml       # input checklist
```

## Disclaimer

Commands differ by platform and software version. BGP and OSPF changes affect live traffic. Test generated config in a lab or a maintenance window, under your change process, before production. Replace every `<PLACEHOLDER>` with your own values.

## License

MIT
