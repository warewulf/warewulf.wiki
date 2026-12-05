# v4.7.4

> [Milestone](https://github.com/warewulf/warewulf/milestone/31) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.7.4) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.7.4) · Due: 2027-02-16 · Last reviewed: 2026-12-04

**This is the last planned v4.7.x release.** v4.7.x releases end once
[v4.8.0](Release-v4.8.0) ships. It collects the remaining fixes that are safe
for a patch release: networking templates, boot reliability, overlay file
handling, and a few server-side problems. Documentation fixes ride along.

## Headline fixes

**Boot**

- [#1913](https://github.com/warewulf/warewulf/issues/1913) -o mpol=interleave option in dracut fails on some architectures.
- [#2225](https://github.com/warewulf/warewulf/issues/2225) Initramfs selection can pair a variant-kernel initramfs (+debug) with a non-variant kernel
- [#1991](https://github.com/warewulf/warewulf/issues/1991) Permissions on warewulf tftp folder blocking pxe booting
- [#1290](https://github.com/warewulf/warewulf/issues/1290) `wwctl configure tftp` does not build host overlay: affects v4.7.x only. `main` already fixed it with the host overlay
  split.

**Networking templates**

- [#1281](https://github.com/warewulf/warewulf/issues/1281) Bonding interfaces setting incorrectly a netmask for slaves (affecting network scripts and network interfaces templates)
- [#2049](https://github.com/warewulf/warewulf/issues/2049) Udev adds bond rule if it has a MAC address defined that conflicts with slaves
- [#2251](https://github.com/warewulf/warewulf/issues/2251) NetworkManager overlay renders an invalid keyfile when ipaddr6 is set without prefixlen6
- [#2254](https://github.com/warewulf/warewulf/issues/2254) NetworkManager overlay never emits dns=/dns-search= under [ipv6], DNS1/DNSSEARCH tags silently dropped for IPv6-only netdevs

**Overlays and security**

- [#2385](https://github.com/warewulf/warewulf/issues/2385) Node overlay build writes through a symlink left by an earlier overlay
- [#2040](https://github.com/warewulf/warewulf/issues/2040) API returns a 500 internal server error for dangling symlinks
- [#2116](https://github.com/warewulf/warewulf/issues/2116) can't create overlay if target is softlink
- [#1416](https://github.com/warewulf/warewulf/issues/1416) `wwctl overlay edit` command creates new files with 0600 permissions instead of defaults
- [#567](https://github.com/warewulf/warewulf/issues/567) missing newline appending to authorized_keys

**Server and `wwctl`**

- [#2021](https://github.com/warewulf/warewulf/issues/2021) ERROR: failed to reload warewulfd: fork/exec /usr/sbin/service: no such file or directory, with [#1824](https://github.com/warewulf/warewulf/issues/1824)
- [#2274](https://github.com/warewulf/warewulf/issues/2274) wwctl upgrade config removes fields from warewulf.conf
- [#1786](https://github.com/warewulf/warewulf/issues/1786) wwctl node list shows &lt;nil&gt; rather than -- for empty ip address
- [#1920](https://github.com/warewulf/warewulf/issues/1920) `make install` generated `wwclient` looks for `/usr/local/etc` prefix config in nodes; overlay has `/etc`

**Documentation**

- [#1809](https://github.com/warewulf/warewulf/issues/1809) missing ipxe in debian quickstart (when built from source on debian 12 x86_64)
- [#2031](https://github.com/warewulf/warewulf/issues/2031) better documentation for ipmi "interface" setting
- [#2088](https://github.com/warewulf/warewulf/issues/2088) Update EL install from source docs to fix warewulf.conf path and python3-devel dependency
- [#2114](https://github.com/warewulf/warewulf/issues/2114) dhcpd: multiple networks template compilation error

## All open issues and PRs

**Bugs**

- [#567](https://github.com/warewulf/warewulf/issues/567) missing newline appending to authorized_keys
- [#1281](https://github.com/warewulf/warewulf/issues/1281) Bonding interfaces setting incorrectly a netmask for slaves (affecting network scripts and network interfaces templates)
- [#1290](https://github.com/warewulf/warewulf/issues/1290) `wwctl configure tftp` does not build host overlay
- [#1416](https://github.com/warewulf/warewulf/issues/1416) `wwctl overlay edit` command creates new files with 0600 permissions instead of defaults
- [#1786](https://github.com/warewulf/warewulf/issues/1786) wwctl node list shows &lt;nil&gt; rather than -- for empty ip address
- [#1913](https://github.com/warewulf/warewulf/issues/1913) -o mpol=interleave option in dracut fails on some architectures.
- [#1920](https://github.com/warewulf/warewulf/issues/1920) `make install` generated `wwclient` looks for `/usr/local/etc` prefix config in nodes; overlay has `/etc`
- [#1991](https://github.com/warewulf/warewulf/issues/1991) Permissions on warewulf tftp folder blocking pxe booting
- [#2021](https://github.com/warewulf/warewulf/issues/2021) ERROR: failed to reload warewulfd: fork/exec /usr/sbin/service: no such file or directory
- [#2040](https://github.com/warewulf/warewulf/issues/2040) API returns a 500 internal server error for dangling symlinks
- [#2049](https://github.com/warewulf/warewulf/issues/2049) Udev adds bond rule if it has a MAC address defined that conflicts with slaves
- [#2116](https://github.com/warewulf/warewulf/issues/2116) can't create overlay if target is softlink
- [#2225](https://github.com/warewulf/warewulf/issues/2225) Initramfs selection can pair a variant-kernel initramfs (+debug) with a non-variant kernel
- [#2251](https://github.com/warewulf/warewulf/issues/2251) NetworkManager overlay renders an invalid keyfile when ipaddr6 is set without prefixlen6
- [#2254](https://github.com/warewulf/warewulf/issues/2254) NetworkManager overlay never emits dns=/dns-search= under [ipv6], DNS1/DNSSEARCH tags silently dropped for IPv6-only netdevs (🔄 PR [#2390](https://github.com/warewulf/warewulf/pull/2390))
- [#2274](https://github.com/warewulf/warewulf/issues/2274) wwctl upgrade config removes fields from warewulf.conf
- [#2385](https://github.com/warewulf/warewulf/issues/2385) Node overlay build writes through a symlink left by an earlier overlay

**Tasks**

- [#1824](https://github.com/warewulf/warewulf/issues/1824) change warewulfd reload failure to warning

**Documentation**

- [#1809](https://github.com/warewulf/warewulf/issues/1809) missing ipxe in debian quickstart (when built from source on debian 12 x86_64)
- [#2031](https://github.com/warewulf/warewulf/issues/2031) better documentation for ipmi "interface" setting
- [#2088](https://github.com/warewulf/warewulf/issues/2088) Update EL install from source docs to fix warewulf.conf path and python3-devel dependency
- [#2114](https://github.com/warewulf/warewulf/issues/2114) dhcpd: multiple networks template compilation error (🔄 PR [#2387](https://github.com/warewulf/warewulf/pull/2387))

**Pull requests without a linked issue in this milestone**

- 🔄 [#2267](https://github.com/warewulf/warewulf/pull/2267) Allow version strings to capture more information

## Decisions

- **Scope:** only fixes that don't change behaviour.
  - Patch-safe bugs that didn't fit here moved to
    [v4.8.1](Release-v4.8.1) and [v4.8.2](Release-v4.8.2).
  - Bugs whose fix changes behaviour are on [v4.8.0](Release-v4.8.0).
- **LEAP 15** remains a build target on v4.7.x only (TSC, 4 November 2026).

## Related themes

- [Network model](Theme-Network-model)
- [Network boot](Theme-Network-boot)
- [Overlays and templates](Theme-Overlays-and-templates)
- [Security and secrets](Theme-Security-and-secrets)
