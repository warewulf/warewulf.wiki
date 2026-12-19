# v4.9.0

> [Milestone](https://github.com/warewulf/warewulf/milestone/34) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.9.0) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.9.0) · Due: 2027-08-31 · Last reviewed: 2026-12-19

The feature release after v4.8.0, about six months later. It has two main
threads:
- **Warewulf serves DHCP and TFTP itself.** This removes the dependency on
  dhcpd, tftpd and dnsmasq, and the need for a DHCP address pool.
- **A richer network model.** Networks become objects that interfaces share,
  so the DHCP service has the information it needs.

It also takes `wwctl` and overlay usability work that was deferred from
v4.8.0.

## Headline features

**Native network services** (see [Native network services](Theme-Native-network-services))

- [#2151](https://github.com/warewulf/warewulf/issues/2151) internal DHCP service
- [#2388](https://github.com/warewulf/warewulf/issues/2388) internal TFTP service

**Network model** (see [Network model](Theme-Network-model))

- [#2209](https://github.com/warewulf/warewulf/issues/2209) Allow multiple node interfaces on the same network to share one network object
- [#1760](https://github.com/warewulf/warewulf/issues/1760) add official support for a adding netdevs from a profile to dhcp config
- [#1282](https://github.com/warewulf/warewulf/issues/1282) Add an option to set bonding opts
- [#1815](https://github.com/warewulf/warewulf/issues/1815) generate a warning when node IPs overlap the DHCP range
- [#1264](https://github.com/warewulf/warewulf/issues/1264) Duplicate Node Mac Detection
- **Depends on [#451](https://github.com/warewulf/warewulf/issues/451) add first-class "network" concept.** That is planned for v4.8.0 but has no owner. If it
  slips, it becomes the first item here.

**Overlays and templates** (see [Overlays and templates](Theme-Overlays-and-templates))

- [#2381](https://github.com/warewulf/warewulf/issues/2381) Expose server configuration to templates as .Config and deprecate copied fields (🔄 PR [#2403](https://github.com/warewulf/warewulf/pull/2403))
- [#2105](https://github.com/warewulf/warewulf/issues/2105) refactor templating so that everything uses the same functions
- [#505](https://github.com/warewulf/warewulf/issues/505) Need a template function that includes another template and evaluates its content
- [#1784](https://github.com/warewulf/warewulf/issues/1784) show shadowed overlays in wwctl overlay list
- [#1607](https://github.com/warewulf/warewulf/issues/1607) Add flags for `wwctl overlay list` to allow selecting site overlays or distribution overlays
- [#526](https://github.com/warewulf/warewulf/issues/526) create .wwbackup files for regular files
- [#482](https://github.com/warewulf/warewulf/issues/482) wwctl overlay import --recursive

**`wwctl` list editing and output** (see [wwctl and node data](Theme-wwctl-and-node-data))

- [#2101](https://github.com/warewulf/warewulf/issues/2101) support adding items to lists, not just setting the list
- [#1971](https://github.com/warewulf/warewulf/issues/1971) overlay add / remove from nodes, profiles
- [#1972](https://github.com/warewulf/warewulf/issues/1972) profile add/remove from nodes, profiles
- [#1785](https://github.com/warewulf/warewulf/issues/1785) supply resources in wwctl &lt;node\|profile&gt; &lt;add\|set&gt; --resource
- [#1494](https://github.com/warewulf/warewulf/issues/1494) add wwctl &lt;node\|profile&gt; list --fields
- [#1608](https://github.com/warewulf/warewulf/issues/1608) Make `wwctl [node\|profile\|image\|overlay] list` more script friendly.
- [#1403](https://github.com/warewulf/warewulf/issues/1403) Add option to export with profiles resolved

**IPMI**

- [#656](https://github.com/warewulf/warewulf/issues/656) Add ipmitool privilege level support
- [#962](https://github.com/warewulf/warewulf/issues/962) Add sol deactivate option to the wwctl node console command
- Done early: [#824](https://github.com/warewulf/warewulf/issues/824) (IPMI LAN channel and user slot) was fixed on `main` by ✅ [#2401](https://github.com/warewulf/warewulf/pull/2401), and ships in [v4.8.0](Release-v4.8.0).

**Images and boot**

- [#1948](https://github.com/warewulf/warewulf/issues/1948) explicite `machineid` in `nodes.conf`: follows machine-id handling in v4.8.0 ([#2234](https://github.com/warewulf/warewulf/issues/2234)).
- [#1857](https://github.com/warewulf/warewulf/issues/1857) Remove `quiet` from default kernel args
- [#2035](https://github.com/warewulf/warewulf/issues/2035) improved dracut error logging
- [#2084](https://github.com/warewulf/warewulf/issues/2084) Follow the recommended dracut module ordering for out-of-tree modules
- [#1333](https://github.com/warewulf/warewulf/issues/1333) refactor grub.cfg to be more like default.ipxe

**Project**

- [#1100](https://github.com/warewulf/warewulf/issues/1100) arm builds during tagged releases

## All open issues

**Features**

- [#482](https://github.com/warewulf/warewulf/issues/482) wwctl overlay import --recursive
- [#505](https://github.com/warewulf/warewulf/issues/505) Need a template function that includes another template and evaluates its content
- [#526](https://github.com/warewulf/warewulf/issues/526) create .wwbackup files for regular files
- [#656](https://github.com/warewulf/warewulf/issues/656) Add ipmitool privilege level support
- [#962](https://github.com/warewulf/warewulf/issues/962) Add sol deactivate option to the wwctl node console command
- [#1264](https://github.com/warewulf/warewulf/issues/1264) Duplicate Node Mac Detection
- [#1282](https://github.com/warewulf/warewulf/issues/1282) Add an option to set bonding opts
- [#1403](https://github.com/warewulf/warewulf/issues/1403) Add option to export with profiles resolved
- [#1494](https://github.com/warewulf/warewulf/issues/1494) add wwctl &lt;node\|profile&gt; list --fields
- [#1607](https://github.com/warewulf/warewulf/issues/1607) Add flags for `wwctl overlay list` to allow selecting site overlays or distribution overlays
- [#1608](https://github.com/warewulf/warewulf/issues/1608) Make `wwctl [node\|profile\|image\|overlay] list` more script friendly.
- [#1760](https://github.com/warewulf/warewulf/issues/1760) add official support for a adding netdevs from a profile to dhcp config
- [#1784](https://github.com/warewulf/warewulf/issues/1784) show shadowed overlays in wwctl overlay list
- [#1785](https://github.com/warewulf/warewulf/issues/1785) supply resources in wwctl &lt;node\|profile&gt; &lt;add\|set&gt; --resource
- [#1815](https://github.com/warewulf/warewulf/issues/1815) generate a warning when node IPs overlap the DHCP range
- [#1857](https://github.com/warewulf/warewulf/issues/1857) Remove `quiet` from default kernel args
- [#1948](https://github.com/warewulf/warewulf/issues/1948) explicite `machineid` in `nodes.conf`
- [#1971](https://github.com/warewulf/warewulf/issues/1971) overlay add / remove from nodes, profiles
- [#1972](https://github.com/warewulf/warewulf/issues/1972) profile add/remove from nodes, profiles
- [#2035](https://github.com/warewulf/warewulf/issues/2035) improved dracut error logging
- [#2101](https://github.com/warewulf/warewulf/issues/2101) support adding items to lists, not just setting the list
- [#2151](https://github.com/warewulf/warewulf/issues/2151) internal DHCP service
- [#2209](https://github.com/warewulf/warewulf/issues/2209) Allow multiple node interfaces on the same network to share one network object
- [#2381](https://github.com/warewulf/warewulf/issues/2381) Expose server configuration to templates as .Config and deprecate copied fields (🔄 PR [#2403](https://github.com/warewulf/warewulf/pull/2403))
- [#2388](https://github.com/warewulf/warewulf/issues/2388) internal TFTP service

**Tasks**

- [#1100](https://github.com/warewulf/warewulf/issues/1100) arm builds during tagged releases
- [#1333](https://github.com/warewulf/warewulf/issues/1333) refactor grub.cfg to be more like default.ipxe
- [#2084](https://github.com/warewulf/warewulf/issues/2084) Follow the recommended dracut module ordering for out-of-tree modules
- [#2105](https://github.com/warewulf/warewulf/issues/2105) refactor templating so that everything uses the same functions

## Decisions

- **Internal DHCP and TFTP moved here from v5.0** (December 2026).
  - The TSC's "Path to v5" listed "dnsmasq or internal DHCP" as a v5 cutover
    item.
  - Building it as a v4.x feature lets sites adopt it before v5 removes
    anything.
- **v4.9.0 takes the features held back from v4.8.0,** so v4.8.0 can stay
  close to its date.

## Open questions

- Does v4.9.0 deprecate dhcpd, tftpd and dnsmasq support, with removal in v5.0?
- Is [#451](https://github.com/warewulf/warewulf/issues/451) a prerequisite for [#2151](https://github.com/warewulf/warewulf/issues/2151), or can internal DHCP ship on the current
  network fields?

## Related releases

- Bug fixes for v4.8.x land in [v4.8.1](Release-v4.8.1) and
  [v4.8.2](Release-v4.8.2) before this release.
