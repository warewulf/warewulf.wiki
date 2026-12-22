# Theme: Network boot

> Last reviewed: 2026-12-21 · [Open bootloader issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Abootloader)

## Goal

Nodes boot reliably on every supported combination of:
- **Firmware:** legacy BIOS and UEFI.
- **Architecture:** x86_64 and aarch64.
- **Address family:** IPv4 and IPv6.
- **Bootloader:** iPXE, GRUB and UEFI HTTP boot.

Boot failures are visible instead of silent.

**Non-goals:** booting from local disk without Warewulf involvement. That is
covered by provision-to-disk; see
[Finalizing preview features](Theme-Finalizing-preview-features).

## Rollout

**[v4.7.3](Release-v4.7.3)**

- [#2306](https://github.com/warewulf/warewulf/issues/2306) GRUB bootloader support broken on aarch64, with ✅ [#2372](https://github.com/warewulf/warewulf/pull/2372) Install GRUB under the filename shim expects on aarch64
- [#2099](https://github.com/warewulf/warewulf/issues/2099) default root:wwinit=initramfs breaks compatibility with earlier warewulf-dracut packages, with ✅ [#2408](https://github.com/warewulf/warewulf/pull/2408) Restore the legacy dracut root argument for initramfs
- [#2333](https://github.com/warewulf/warewulf/issues/2333) can't format block devices for file systems provisioned by Warewulf, with ✅ [#2429](https://github.com/warewulf/warewulf/pull/2429) Unmount wwinit's extra file systems before switch_root

**[v4.7.4](Release-v4.7.4)**

- [#1913](https://github.com/warewulf/warewulf/issues/1913) -o mpol=interleave option in dracut fails on some architectures.
- [#2225](https://github.com/warewulf/warewulf/issues/2225) Initramfs selection can pair a variant-kernel initramfs (+debug) with a non-variant kernel
- [#1991](https://github.com/warewulf/warewulf/issues/1991) Permissions on warewulf tftp folder blocking pxe booting
- [#1290](https://github.com/warewulf/warewulf/issues/1290) `wwctl configure tftp` does not build host overlay

**[v4.8.0](Release-v4.8.0)**

- [#2089](https://github.com/warewulf/warewulf/issues/2089) cause dracut boot to fail if ignition fails, with ✅ [#2337](https://github.com/warewulf/warewulf/pull/2337) dracut boot should fail if ignition fails, deferred from v4.7.3
- **UEFI HTTP boot over IPv6 and on aarch64, chain-loading iPXE** ([#2310](https://github.com/warewulf/warewulf/issues/2310)):
  - ✅ [#2348](https://github.com/warewulf/warewulf/pull/2348) feat(warewulfd): serve iPXE binaries over HTTP from /efiboot/
  - ✅ [#2349](https://github.com/warewulf/warewulf/pull/2349) feat(overlay): add warewulf:http boot to choose the UEFI HTTP boot target
  - 🔄 [#2350](https://github.com/warewulf/warewulf/pull/2350) feat(dnsmasq): UEFI HTTP boot over IPv6 with http boot: ipxe
  - Merged: ✅ [#2347](https://github.com/warewulf/warewulf/pull/2347) fix(overlay): hand UEFI HTTP boot URI to HTTP clients of every arch
- Merged:
  - ✅ [#2233](https://github.com/warewulf/warewulf/pull/2233) Fix two-stage dracut boot on IPv6-only fabrics
  - ✅ [#2365](https://github.com/warewulf/warewulf/pull/2365) dnsmasq: support legacy BIOS PXE boot
- [#1747](https://github.com/warewulf/warewulf/issues/1747) grub boot is broken when an asset key is specified
- 🔄 [#2236](https://github.com/warewulf/warewulf/pull/2236) Propagate wwinit.d script failures instead of discarding them
- 🔄 [#2374](https://github.com/warewulf/warewulf/pull/2374) Wait for the initial runtime overlay before notifying systemd
- [#1666](https://github.com/warewulf/warewulf/issues/1666) initramdisk download by dracut stage fails with significant change (~10% nodes)
- [#1668](https://github.com/warewulf/warewulf/issues/1668) reboot after failed dracut boot attempt
- **Fixing single-stage boot:** a CIQ priority with no issue yet.

**[v4.9.0](Release-v4.9.0)**

- [#1333](https://github.com/warewulf/warewulf/issues/1333) refactor grub.cfg to be more like default.ipxe
- [#1857](https://github.com/warewulf/warewulf/issues/1857) Remove `quiet` from default kernel args
- [#2035](https://github.com/warewulf/warewulf/issues/2035) improved dracut error logging
- [#2084](https://github.com/warewulf/warewulf/issues/2084) Follow the recommended dracut module ordering for out-of-tree modules

**[v5.0](Release-v5.0)**

- [#1900](https://github.com/warewulf/warewulf/issues/1900) finalize grub support (transition from tech preview)
- [#1896](https://github.com/warewulf/warewulf/issues/1896) finalize two-stage boot support (transition from tech preview)
- [#2152](https://github.com/warewulf/warewulf/issues/2152) finalize secure boot support
- [#979](https://github.com/warewulf/warewulf/issues/979) Add support for unified kernel images (UKI)

## Open questions

- **What is broken in single-stage boot?** Someone needs to file the issue so
  it can be scheduled.
- **wwinit.d failures:** [#2337](https://github.com/warewulf/warewulf/pull/2337) makes every failed wwinit.d script stop
  the boot, not only ignition. It was deferred from v4.7.3 ([#2438](https://github.com/warewulf/warewulf/issues/2438)) and ships
  in v4.8.0. Whether to narrow it to ignition, and how it relates to
  [#2236](https://github.com/warewulf/warewulf/pull/2236), the broader rework still open on v4.8.0, is for v4.8.0.

## Related themes

- [Native network services](Theme-Native-network-services): internal TFTP.
- [Finalizing preview features](Theme-Finalizing-preview-features)
- [Security and secrets](Theme-Security-and-secrets): secure boot.
