# v4.8.2

> [Milestone](https://github.com/warewulf/warewulf/milestone/33) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.8.2) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.8.2) · Due: 2027-06-30 · Last reviewed: 2026-12-21

**This is the last planned v4.8.x release.** v4.8.x releases end once
[v4.9.0](Release-v4.9.0) ships. It holds fixes that don't change behaviour:
- Image build and shell edge cases.
- Overlay builds during boot.
- Taking the tftpd root from `warewulf.conf`.

## Issues

**Bugs**

- [#666](https://github.com/warewulf/warewulf/issues/666) Improve error messaging surrounding container build failures with files &gt;=4GB
- [#1600](https://github.com/warewulf/warewulf/issues/1600) building overlays during boot can cause boot failures
- [#1611](https://github.com/warewulf/warewulf/issues/1611) configure tftpd root from warewulf.conf:tftproot
- [#1906](https://github.com/warewulf/warewulf/issues/1906) wwctl image shell give a WARN if /etc/resolv.conf is not present in the image and doesn't mount it

## Notes

- [#1611](https://github.com/warewulf/warewulf/issues/1611) (tftpd root from `warewulf.conf`) may become moot once the internal
  TFTP service ([#2388](https://github.com/warewulf/warewulf/issues/2388)) lands in v4.9.0. It is still worth fixing for v4.8.x
  users.
- [#1600](https://github.com/warewulf/warewulf/issues/1600) (overlay builds during boot) relates to automatic overlay rebuilds
  ([#2104](https://github.com/warewulf/warewulf/issues/2104)).
- **Moved to [v4.7.4](Release-v4.7.4) on 2026-12-21:** [#2039](https://github.com/warewulf/warewulf/issues/2039) (`wwctl image exec --bind`
  with subdirectories), with its draft PR 🔄 [#2395](https://github.com/warewulf/warewulf/pull/2395).

## Related themes

- [Native network services](Theme-Native-network-services)
- [Overlays and templates](Theme-Overlays-and-templates)
