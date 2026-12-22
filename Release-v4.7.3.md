# v4.7.3

> [Milestone](https://github.com/warewulf/warewulf/milestone/30) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.7.3) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.7.3) · Due: 2026-12-16 · Last reviewed: 2026-12-21

A bug-fix release on the v4.7.x line. Its main purpose is to fix a regression
that v4.7.1 introduced in provisioned file systems ([#2333](https://github.com/warewulf/warewulf/issues/2333)), along with a few
fixes for boot and for templates producing broken output. It has since grown
into a broader patch release, with fixes for boot, overlays, `wwclient` and the
documentation.

## Status

- **Past due.** The milestone was due 2026-12-16, and v4.7.3 is not yet
  released. 38 of its 40 issues and PRs are closed. Every fix is now on
  `v4.7.x`.
- **Waiting on:**
  - 🔄 [#2442](https://github.com/warewulf/warewulf/pull/2442) v4.7.3 release (draft): the changelog, release notes, and a note on
    advisory GHSA-p2xf-r6jw-65ph for sites still on v4.7.1 or earlier.
  - [#2438](https://github.com/warewulf/warewulf/issues/2438) Behavior-change audit for v4.7.3: decide whether any of the
    changes below need adjusting before release.
- **On `v4.7.x`:**
  - ✅ [#2391](https://github.com/warewulf/warewulf/pull/2391) Backport v4.7.3 fixes: the first batch, with [#2370](https://github.com/warewulf/warewulf/pull/2370) ([#1962](https://github.com/warewulf/warewulf/issues/1962)),
    [#2359](https://github.com/warewulf/warewulf/pull/2359) ([#2228](https://github.com/warewulf/warewulf/issues/2228)), [#2342](https://github.com/warewulf/warewulf/pull/2342) ([#2326](https://github.com/warewulf/warewulf/issues/2326)), [#2371](https://github.com/warewulf/warewulf/pull/2371) ([#2357](https://github.com/warewulf/warewulf/issues/2357)) and
    [#2365](https://github.com/warewulf/warewulf/pull/2365) ([#1336](https://github.com/warewulf/warewulf/issues/1336)).
  - ✅ [#2406](https://github.com/warewulf/warewulf/pull/2406) v4.7.x: boot aarch64 nodes through shim and GRUB ([#2306](https://github.com/warewulf/warewulf/issues/2306)).
  - ✅ [#2435](https://github.com/warewulf/warewulf/pull/2435) Backport more v4.7.3 fixes: the second batch, with every fix
    merged on `main` listed below.
- **When backporting, edit `CHANGELOG.md` on `v4.7.x` directly.**
  Cherry-picking from `main` also pulls in `main`'s Unreleased section.

## Merged on `main` for this release

These are on `main`, and reached `v4.7.x` with ✅ [#2435](https://github.com/warewulf/warewulf/pull/2435).

**Boot**

- ✅ [#2372](https://github.com/warewulf/warewulf/pull/2372) Install GRUB under the filename shim expects on aarch64 ([#2306](https://github.com/warewulf/warewulf/issues/2306)):
  on `v4.7.x` already, through [#2406](https://github.com/warewulf/warewulf/pull/2406)
- ✅ [#2408](https://github.com/warewulf/warewulf/pull/2408) Restore the legacy dracut root argument for initramfs ([#2099](https://github.com/warewulf/warewulf/issues/2099))
- ✅ [#2429](https://github.com/warewulf/warewulf/pull/2429) Unmount wwinit's extra file systems before switch_root ([#2333](https://github.com/warewulf/warewulf/issues/2333))

**Overlays and provisioning**

- ✅ [#2394](https://github.com/warewulf/warewulf/pull/2394) fix(ignition): report partition parse errors and read StartMiB ([#2022](https://github.com/warewulf/warewulf/issues/2022))
- ✅ [#2441](https://github.com/warewulf/warewulf/pull/2441) Warn about start_mib in wwctl upgrade nodes ([#2022](https://github.com/warewulf/warewulf/issues/2022))
- ✅ [#2407](https://github.com/warewulf/warewulf/pull/2407) Render unset IPMI addresses as empty strings in wwinit: the IPMI
  part of [#1530](https://github.com/warewulf/warewulf/issues/1530), which stays open on [v4.7.4](Release-v4.7.4)
- ✅ [#2430](https://github.com/warewulf/warewulf/pull/2430) Skip missing SSH host keys in the ssh.host_keys overlay ([#1978](https://github.com/warewulf/warewulf/issues/1978))
- ✅ [#2431](https://github.com/warewulf/warewulf/pull/2431) Skip bond devices in the udev and systemd netname overlays ([#2049](https://github.com/warewulf/warewulf/issues/2049))
- ✅ [#2415](https://github.com/warewulf/warewulf/pull/2415) Replace overlay and image files atomically when building them

**`wwclient`, `wwctl` and the server**

- ✅ [#2416](https://github.com/warewulf/warewulf/pull/2416) Confine /files/ to the files directory, including through symlinks
- ✅ [#2420](https://github.com/warewulf/warewulf/pull/2420) Keep setuid and setgid bits when wwclient copies files into place
- ✅ [#2411](https://github.com/warewulf/warewulf/pull/2411) Preserve underlying errors across Warewulf: only its `wwctl overlay
  edit` fix is part of v4.7.3
- ✅ [#2421](https://github.com/warewulf/warewulf/pull/2421) Write nodes.conf atomically: part of [#2324](https://github.com/warewulf/warewulf/issues/2324), which stays open on
  [v4.8.0](Release-v4.8.0)

**Documentation**

- ✅ [#2417](https://github.com/warewulf/warewulf/pull/2417) Document what TLS protects in provisioning
- ✅ [#2418](https://github.com/warewulf/warewulf/pull/2418) Document wwclient's test mode and its limits

## Open issues and PRs

- [#2438](https://github.com/warewulf/warewulf/issues/2438) Behavior-change audit for v4.7.3
- 🔄 [#2442](https://github.com/warewulf/warewulf/pull/2442) v4.7.3 release (draft)

## Decisions

- [#2242](https://github.com/warewulf/warewulf/issues/2242) (`--kernelargs` split on commas) and its PR [#2245](https://github.com/warewulf/warewulf/pull/2245) moved to
  [v4.8.0](Release-v4.8.0). The fix changes how a documented command parses
  its input, which is a behaviour change.
- [#2022](https://github.com/warewulf/warewulf/issues/2022) is limited here to making the parse error visible and fixing
  `StartMiB`. Validating values when they are set is [#2386](https://github.com/warewulf/warewulf/issues/2386), in v4.8.0.
- [#2394](https://github.com/warewulf/warewulf/pull/2394) ([#2022](https://github.com/warewulf/warewulf/issues/2022)), [#2359](https://github.com/warewulf/warewulf/pull/2359) ([#2228](https://github.com/warewulf/warewulf/issues/2228)) and [#2049](https://github.com/warewulf/warewulf/issues/2049) ([#2431](https://github.com/warewulf/warewulf/pull/2431)) were
  brought into v4.7.3. [#2049](https://github.com/warewulf/warewulf/issues/2049) came from [v4.7.4](Release-v4.7.4).
- [#1530](https://github.com/warewulf/warewulf/issues/1530) and [#2308](https://github.com/warewulf/warewulf/issues/2308) moved to [v4.7.4](Release-v4.7.4).
- [#2337](https://github.com/warewulf/warewulf/pull/2337) ([#2089](https://github.com/warewulf/warewulf/issues/2089)) moved to [v4.8.0](Release-v4.8.0): stopping boot when a
  `wwinit.d` script fails is a behaviour change, not a patch fix ([#2438](https://github.com/warewulf/warewulf/issues/2438)).
- From [#2411](https://github.com/warewulf/warewulf/pull/2411), only the `wwctl overlay edit` fix is backported. The change to
  error wrapping across Warewulf ([#2314](https://github.com/warewulf/warewulf/issues/2314)) ships in
  [v4.8.0](Release-v4.8.0).

## Open questions

- [#2438](https://github.com/warewulf/warewulf/issues/2438): [#2394](https://github.com/warewulf/warewulf/pull/2394) now honours `start_mib` in disk layouts. ✅ [#2441](https://github.com/warewulf/warewulf/pull/2441)
  makes `wwctl upgrade nodes` warn about it, and the release notes in
  [#2442](https://github.com/warewulf/warewulf/pull/2442) lead with an upgrade note. Is that enough to close the audit?
- When does v4.7.3 ship, now that it is past its due date?

## Related themes

- [Network boot](Theme-Network-boot)
- [Overlays and templates](Theme-Overlays-and-templates)
