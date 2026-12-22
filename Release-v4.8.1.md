# v4.8.1

> [Milestone](https://github.com/warewulf/warewulf/milestone/32) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.8.1) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.8.1) · Due: 2027-04-30 · Last reviewed: 2026-12-21

The first patch release on the v4.8.x line. It carries fixes that don't change
behaviour, moved off [v4.8.0](Release-v4.8.0) to keep that release focused:
- Overlay import that fails partway.
- `wwctl upgrade` logging.
- Hardware addresses that differ only in case.

## Issues

**Bugs**

- [#1035](https://github.com/warewulf/warewulf/issues/1035) Importing files into overlay should not change the overlay if the import fails
- [#1885](https://github.com/warewulf/warewulf/issues/1885) Normalize `Hwaddr` field to lowercase to avoid case-sensitive udev issues
- [#2038](https://github.com/warewulf/warewulf/issues/2038) WARN logs during wwctl upgrade should go to stderr
- [#2075](https://github.com/warewulf/warewulf/issues/2075) info command form texinfo being used.

**Tasks**

- [#1646](https://github.com/warewulf/warewulf/issues/1646) add more verbose logging to wwctl upgrade

## Notes

- **Scope:** patch releases take only fixes that don't change behaviour.
- **Pulling fixes forward:** anything here that is fixed early can merge to
  `main` before v4.8.0 ships, and simply release with v4.8.0. [#1337](https://github.com/warewulf/warewulf/issues/1337) (`wwctl`
  accepting images that don't exist) was fixed this way, by [#2402](https://github.com/warewulf/warewulf/pull/2402).

- **Moved to [v4.7.4](Release-v4.7.4) on 2026-12-21:** [#1417](https://github.com/warewulf/warewulf/issues/1417) (`wwctl overlay import`
  drops permissions), with its PR 🔄 [#2433](https://github.com/warewulf/warewulf/pull/2433).

## Related themes

- [Overlays and templates](Theme-Overlays-and-templates)
- [wwctl and node data](Theme-wwctl-and-node-data)
