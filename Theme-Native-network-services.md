# Theme: Native network services

> Last reviewed: 2026-12-21 · [Open network issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Anetwork)

## Goal

**Warewulf serves DHCP and TFTP to nodes itself,** instead of generating
configuration for ISC dhcpd, tftpd or dnsmasq. Because Warewulf already knows
every node's addresses, its DHCP service can answer from `nodes.conf` with
**no dynamic address pool.**

This removes:
- An external dependency whose configuration can drift from `nodes.conf`.
- A class of bugs in the generated configuration templates.
- The need to restart separate services after changes.

**Non-goals:** a general-purpose DHCP or DNS server for non-Warewulf hosts.

## History

- **16 July 2025 (TSC):** support from the TSC to switch to dnsmasq by
  default, and "eventually, also just move TFTP to it".
- **6 August 2025 (TSC):** ISC DHCP is end-of-life, and the TSC discussed
  supporting everything in dnsmasq.
- **20 August 2025 (TSC):** ISC-DHCP deprecation and Rocky Linux 10 support.
  EL10 does not ship ISC dhcpd, so dnsmasq is the default there.
- **6 May 2026 (TSC):** "dnsmasq or internal DHCP" listed as a
  [v5.0](Release-v5.0) cutover item.
- **December 2026:** the direction is internal DHCP and TFTP, scheduled for
  [v4.9.0](Release-v4.9.0).

## Rollout

**[v4.7.4](Release-v4.7.4) and [v4.8.0](Release-v4.8.0): keep the external services working**

dhcpd and dnsmasq remain the supported options, and their templates keep
getting fixes:
- [#2114](https://github.com/warewulf/warewulf/issues/2114) dhcpd: multiple networks template compilation error: fixed on `main` by ✅ [#2387](https://github.com/warewulf/warewulf/pull/2387), to backport for v4.7.4
- [#1991](https://github.com/warewulf/warewulf/issues/1991) Permissions on warewulf tftp folder blocking pxe booting
- ✅ [#2365](https://github.com/warewulf/warewulf/pull/2365) dnsmasq: support legacy BIOS PXE boot
- ✅ [#2227](https://github.com/warewulf/warewulf/pull/2227) Fix dnsmasq configuration for IPv6-only servers
- ✅ [#2359](https://github.com/warewulf/warewulf/pull/2359) fix(dnsmasq): name the IPv6 interface instead of interface=*
- [#2229](https://github.com/warewulf/warewulf/issues/2229) dnsmasq: make IPv6 Router Advertisements (enable-ra) optional for servers on a network with an upstream RA source, with ✅ [#2345](https://github.com/warewulf/warewulf/pull/2345) dnsmasq: add dhcp:ra setting

**[v4.8.2](Release-v4.8.2)**

- [#1611](https://github.com/warewulf/warewulf/issues/1611) configure tftpd root from warewulf.conf:tftproot

**[v4.9.0](Release-v4.9.0): internal services**

- [#2151](https://github.com/warewulf/warewulf/issues/2151) internal DHCP service
- [#2388](https://github.com/warewulf/warewulf/issues/2388) internal TFTP service
- [#1815](https://github.com/warewulf/warewulf/issues/1815) generate a warning when node IPs overlap the DHCP range: may become moot without a pool.
- [#1760](https://github.com/warewulf/warewulf/issues/1760) add official support for a adding netdevs from a profile to dhcp config
- [#936](https://github.com/warewulf/warewulf/issues/936) rebase on dnsmasq: moved from v4.8.0. See the open questions.

**[v5.0](Release-v5.0)**

- Possibly remove support for the external services, after a deprecation
  period.

## Decisions

- **The long-term fix for DHCP pool problems is in-Warewulf DHCP with no
  address pool,** not dnsmasq (December 2026). This supersedes "dnsmasq by
  default" as the end state. dnsmasq stays supported until then.

## Open questions

- **[#936](https://github.com/warewulf/warewulf/issues/936) (rebase on dnsmasq):** now on v4.9.0 with [#2151](https://github.com/warewulf/warewulf/issues/2151). Close it in
  favour of [#2151](https://github.com/warewulf/warewulf/issues/2151), or keep it until internal DHCP ships?
- **Discovery:** how are unknown nodes handled without a pool? For example,
  for `wwctl node` discovery workflows.
- **Deprecation:** when are dhcpd and tftpd support deprecated? v4.9.0 with
  removal in v5.0 would follow the usual pattern.

## Related themes

- [Network model](Theme-Network-model): [#451](https://github.com/warewulf/warewulf/issues/451) gives DHCP the network objects it
  needs.
- [Network boot](Theme-Network-boot)
