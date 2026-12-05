# v4.7.3

> [Milestone](https://github.com/warewulf/warewulf/milestone/30) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.7.3) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.7.3) · Due: 2026-12-16 · Last reviewed: 2026-12-04

A bug-fix release on the v4.7.x line. Its main purpose is to fix a regression
that v4.7.1 introduced in provisioned file systems ([#2333](https://github.com/warewulf/warewulf/issues/2333)), along with a few
fixes for boot and for templates producing broken output.

## Status

- **At the TSC meeting on 2 December 2026,** v4.7.3 was "3/10 issues done",
  and the TSC recommended a delay.
- **Fixes already merged on `main` still need backporting** to the `v4.7.x`
  branch before release:
  - [#1962](https://github.com/warewulf/warewulf/issues/1962) syncuser doesn't distinguish users from groups
  - [#2228](https://github.com/warewulf/warewulf/issues/2228) interface=* in ww4-listen.conf.ww binds all interfaces and may conflict with other DNS services
  - [#2326](https://github.com/warewulf/warewulf/issues/2326) firewalld `warewulf` service does not open the TLS port (9874)
  - [#2357](https://github.com/warewulf/warewulf/issues/2357) initramfs kernel version parsing/matching breaks on version-like suffix
  - [#1336](https://github.com/warewulf/warewulf/issues/1336) dnsmasq template does not support BIOS / legacy boot
- **When backporting, edit `CHANGELOG.md` on `v4.7.x` directly.**
  Cherry-picking from `main` also pulls in `main`'s Unreleased section.

## Issues

**Bugs**

- [#1530](https://github.com/warewulf/warewulf/issues/1530) remove &lt;nil&gt; values from templates
- [#1978](https://github.com/warewulf/warewulf/issues/1978) missing ssh key types breaks sshd on some hosts
- [#2022](https://github.com/warewulf/warewulf/issues/2022) partsize doesn't check valid value
- [#2089](https://github.com/warewulf/warewulf/issues/2089) cause dracut boot to fail if ignition fails (🔄 PR [#2337](https://github.com/warewulf/warewulf/pull/2337))
- [#2099](https://github.com/warewulf/warewulf/issues/2099) default root:wwinit=initramfs breaks compatibility with earlier warewulf-dracut packages
- [#2306](https://github.com/warewulf/warewulf/issues/2306) GRUB bootloader support broken on aarch64 (🔄 PR [#2372](https://github.com/warewulf/warewulf/pull/2372))
- [#2308](https://github.com/warewulf/warewulf/issues/2308) wwctl image import fails with "lclearxattrs: remove xattr: invalid argument" when wwchrootdir is on certain NFSv4 servers
- [#2333](https://github.com/warewulf/warewulf/issues/2333) can't format block devices for file systems provisioned by Warewulf

**Pull requests without a linked issue in this milestone**

- 🔄 [#2336](https://github.com/warewulf/warewulf/pull/2336) Tools.mk: fetch the golangci-lint installer from the pinned tag and verify it

## Decisions

- [#2242](https://github.com/warewulf/warewulf/issues/2242) (`--kernelargs` split on commas) and its PR [#2245](https://github.com/warewulf/warewulf/pull/2245) moved to
  [v4.8.0](Release-v4.8.0). The fix changes how a documented command parses
  its input, which is a behaviour change.
- [#2022](https://github.com/warewulf/warewulf/issues/2022) is limited here to making the parse error visible and fixing
  `StartMiB`. Validating values when they are set is [#2386](https://github.com/warewulf/warewulf/issues/2386), in v4.8.0.

## Open questions

- [#2089](https://github.com/warewulf/warewulf/issues/2089): PR [#2337](https://github.com/warewulf/warewulf/pull/2337) makes *every* wwinit.d script failure fatal, not only
  ignition. Should that be scoped down before a patch release, or called out in
  the CHANGELOG?
- Should v4.7.3 keep its 2026-12-16 date for whatever is merged by then, with
  the rest moving to [v4.7.4](Release-v4.7.4)?

## Related themes

- [Network boot](Theme-Network-boot)
- [Overlays and templates](Theme-Overlays-and-templates)
