# Theme: Network model

> Last reviewed: 2026-12-21 · [Open network issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Anetwork)

## Goal

Networks become first-class objects that node interfaces refer to, instead of
each interface repeating its own netmask, gateway and DNS settings. Addresses
can use CIDR notation throughout. IPv4 and IPv6 are treated consistently, from
`nodes.conf` through to every network overlay (NetworkManager, wicked,
netplan, ifcfg).

**Non-goals:** managing switch configuration. Switch-based discovery is a
separate request, [#924](https://github.com/warewulf/warewulf/issues/924).

## Rollout

**[v4.7.4](Release-v4.7.4): template fixes**

- [#1281](https://github.com/warewulf/warewulf/issues/1281) Bonding interfaces setting incorrectly a netmask for slaves (affecting network scripts and network interfaces templates)
- [#2049](https://github.com/warewulf/warewulf/issues/2049) Udev adds bond rule if it has a MAC address defined that conflicts with slaves: moved to [v4.7.3](Release-v4.7.3) and fixed by ✅ [#2431](https://github.com/warewulf/warewulf/pull/2431)
- [#2251](https://github.com/warewulf/warewulf/issues/2251) NetworkManager overlay renders an invalid keyfile when ipaddr6 is set without prefixlen6
- [#2254](https://github.com/warewulf/warewulf/issues/2254) NetworkManager overlay never emits dns=/dns-search= under [ipv6], DNS1/DNSSEARCH tags silently dropped for IPv6-only netdevs, with 🔄 [#2390](https://github.com/warewulf/warewulf/pull/2390)

**[v4.8.0](Release-v4.8.0): IPv6 and CIDR**

- Merged:
  - ✅ [#2227](https://github.com/warewulf/warewulf/pull/2227) Fix dnsmasq configuration for IPv6-only servers
  - ✅ [#2214](https://github.com/warewulf/warewulf/pull/2214) wwctl node status: fall back to ipaddr6 on IPv6-only servers
  - ✅ [#2217](https://github.com/warewulf/warewulf/pull/2217) Support ipv6 method via ipv6_method tag in NetworkManager overlay
  - ✅ [#2230](https://github.com/warewulf/warewulf/pull/2230) Fix ipv6_method tag being ignored when a static IPv6 address is set
  - ✅ [#2358](https://github.com/warewulf/warewulf/pull/2358) fix(ipxe): configure static IPv6 in the dracut_static entry
- [#478](https://github.com/warewulf/warewulf/issues/478) support CIDR syntax as an alternative to netmask: an OpenHPC priority.
- [#2243](https://github.com/warewulf/warewulf/issues/2243) Add NetworkCIDR(6) as a field in NetDev overlay templates, with 🔄 [#2246](https://github.com/warewulf/warewulf/pull/2246) added CIDR template functions
- [#1871](https://github.com/warewulf/warewulf/issues/1871) NetworkManager overlay should create files named .nmconnection, with 🔄 [#2414](https://github.com/warewulf/warewulf/pull/2414)
- [#1859](https://github.com/warewulf/warewulf/issues/1859) NetworkManger-wait-online.service does not wait until the node is fully online.
- [#2158](https://github.com/warewulf/warewulf/issues/2158) Infiniband non-deterministic MAC address handling - 2 (systemd.netname)

**[v4.9.0](Release-v4.9.0): shared network objects**

- [#451](https://github.com/warewulf/warewulf/issues/451) add first-class "network" concept: moved from v4.8.0 on 2026-12-21. No owner yet.
- [#2209](https://github.com/warewulf/warewulf/issues/2209) Allow multiple node interfaces on the same network to share one network object
- [#1760](https://github.com/warewulf/warewulf/issues/1760) add official support for a adding netdevs from a profile to dhcp config
- [#1282](https://github.com/warewulf/warewulf/issues/1282) Add an option to set bonding opts
- [#1264](https://github.com/warewulf/warewulf/issues/1264) Duplicate Node Mac Detection
- [#924](https://github.com/warewulf/warewulf/issues/924) add nodes to Warewulf by enumerating a switch: moved from v4.8.0

**[v5.0](Release-v5.0)**

- Nest IPv4 and IPv6 addresses in their own hierarchies. This came from the
  TSC "Path to v5" list (6 May 2026) and has no issue yet.
- Deprecate and remove the `network` value in `warewulf.conf`.
- [#2382](https://github.com/warewulf/warewulf/issues/2382) Switch from net.IP to netip.Addr

## Decisions

- **Keep `ipaddr6` alongside `ipaddr`** to support dual-stack and migration,
  rather than putting IPv6 addresses in `ipaddr` (TSC, 6 August 2025).

## Open questions

- **[#451](https://github.com/warewulf/warewulf/issues/451) needs an owner.** It is now on v4.9.0, and the other v4.9.0
  network work depends on it.
- **CIDR support ([#478](https://github.com/warewulf/warewulf/issues/478)) stays on v4.8.0, ahead of [#451](https://github.com/warewulf/warewulf/issues/451).** Can it be built
  without the network object?

## Related themes

- [Native network services](Theme-Native-network-services)
- [Network boot](Theme-Network-boot)
- [wwctl and node data](Theme-wwctl-and-node-data)
