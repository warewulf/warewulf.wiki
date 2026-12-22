# Theme: Distribution and platform support

> Last reviewed: 2026-12-21 · [Open build issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Abuild)

## Goal

Warewulf installs from native packages and works out of the box on:
- **Distributions:** Enterprise Linux (8, 9, 10), SUSE (Leap and Tumbleweed),
  and Debian and Ubuntu.
- **Architectures:** x86_64 and aarch64, for both servers and nodes.

Community node images
([warewulf-node-images](https://github.com/warewulf/warewulf-node-images))
track the same distributions.

## Rollout

**[v4.7.4](Release-v4.7.4)**

- [#1809](https://github.com/warewulf/warewulf/issues/1809) missing ipxe in debian quickstart (when built from source on debian 12 x86_64)
- [#2088](https://github.com/warewulf/warewulf/issues/2088) Update EL install from source docs to fix warewulf.conf path and python3-devel dependency
- [#1920](https://github.com/warewulf/warewulf/issues/1920) `make install` generated `wwclient` looks for `/usr/local/etc` prefix config in nodes; overlay has `/etc`: fixed on `main` by ✅ [#2444](https://github.com/warewulf/warewulf/pull/2444), to backport
- LEAP 15 remains a build target on v4.7.x only (TSC, 4 November 2026).

**[v4.8.0](Release-v4.8.0)**

- Merged:
  - ✅ [#2380](https://github.com/warewulf/warewulf/pull/2380) Update golang to 1.26.10 and LEAP to 16
  - ✅ [#2205](https://github.com/warewulf/warewulf/pull/2205) build: default source-install PREFIX to /opt/warewulf
  - ✅ [#2287](https://github.com/warewulf/warewulf/pull/2287) Fix chrony overlay on Debian and Ubuntu
- [#867](https://github.com/warewulf/warewulf/issues/867) Debian and Ubuntu support, with 🔄 [#2202](https://github.com/warewulf/warewulf/pull/2202) Add DEB packaging for Ubuntu
  - The Debian packaging work, with testing by the community, was reported
    working in November 2025.
  - Open items from the TSC: dnsmasq and systemd-resolved conflicts, and a
    packaged install should not use `/usr/local`.
- [#1248](https://github.com/warewulf/warewulf/issues/1248) 75-vnfs_fixes doesn't work on leap
- [#1046](https://github.com/warewulf/warewulf/issues/1046) There should be no firewalld warewulf service after uninstall
- [#250](https://github.com/warewulf/warewulf/issues/250) Support NFSv4 configuration: closed on 2026-12-21. Exports are configured in
  `warewulf.conf` and mounts in `nodes.conf`.

**[v4.9.0](Release-v4.9.0)**

- [#1100](https://github.com/warewulf/warewulf/issues/1100) arm builds during tagged releases
- [#2084](https://github.com/warewulf/warewulf/issues/2084) Follow the recommended dracut module ordering for out-of-tree modules
- 🔄 [#1919](https://github.com/warewulf/warewulf/pull/1919) add nfs-ganesha support: moved from v4.8.0

## Decisions

- **`main` targets LEAP 16;** LEAP 15 stays on v4.7.x (TSC, 4 November 2026).
- **Source installs default to the `/opt/warewulf` prefix** ([#2205](https://github.com/warewulf/warewulf/pull/2205)).
- **The minimum Go version follows the policy updated in [#2307](https://github.com/warewulf/warewulf/pull/2307).**

## Open questions

- **Will Debian and Ubuntu packages be published by the project,** and from
  which release?
- **Are aarch64 release builds ([#1100](https://github.com/warewulf/warewulf/issues/1100)) needed before v4.9.0?** Many sites now
  run mixed-architecture clusters; `wwctl check` now reports wwclient/kernel
  architecture mismatches ([#2309](https://github.com/warewulf/warewulf/issues/2309), ✅ [#2344](https://github.com/warewulf/warewulf/pull/2344)).

## Related themes

- [Network boot](Theme-Network-boot): aarch64 boot.
- [Native network services](Theme-Native-network-services): EL10 and dnsmasq.
