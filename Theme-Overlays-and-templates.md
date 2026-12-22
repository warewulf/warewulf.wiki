# Theme: Overlays and templates

> Last reviewed: 2026-12-21 · [Open overlay issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Aoverlay)

## Goal

Overlays should be easy to create, compose and inspect. Building them should
be safe and predictable, and they should stay current without manual rebuilds.
The server and node overlays should use one template engine with one set of
functions.

**Non-goals:** a second template language. Jinja2 ([#2020](https://github.com/warewulf/warewulf/issues/2020)) is a future
request.

## Rollout

**[v4.7.4](Release-v4.7.4): safe file handling**

- [#2385](https://github.com/warewulf/warewulf/issues/2385) Node overlay build writes through a symlink left by an earlier overlay, with 🔄 [#2393](https://github.com/warewulf/warewulf/pull/2393)
- [#2116](https://github.com/warewulf/warewulf/issues/2116) can't create overlay if target is softlink
- [#1416](https://github.com/warewulf/warewulf/issues/1416) `wwctl overlay edit` command creates new files with 0600 permissions instead of defaults: fixed on `main` by ✅ [#2410](https://github.com/warewulf/warewulf/pull/2410), to backport
- [#567](https://github.com/warewulf/warewulf/issues/567) missing newline appending to authorized_keys
- [#1417](https://github.com/warewulf/warewulf/issues/1417) `wwctl overlay import` removes group and other write permissions, with 🔄 [#2433](https://github.com/warewulf/warewulf/pull/2433): moved from v4.8.1
- [#2422](https://github.com/warewulf/warewulf/issues/2422) and [#2424](https://github.com/warewulf/warewulf/issues/2424): the mkfs/mkswap and Ignition overlays mishandle blank disks and
  mount options, with 🔄 [#2425](https://github.com/warewulf/warewulf/pull/2425)

**[v4.8.0](Release-v4.8.0): structure and management**

- Merged:
  - ✅ [#2280](https://github.com/warewulf/warewulf/pull/2280) Separate host overlay services: a CIQ priority.
  - ✅ [#2253](https://github.com/warewulf/warewulf/pull/2253) Improvement of warewulf overlay creation and management: a community priority.
  - ✅ [#2368](https://github.com/warewulf/warewulf/pull/2368) Render overlay templates using their literal filenames
  - ✅ [#2293](https://github.com/warewulf/warewulf/pull/2293) return structured response from /api/overlays/{name}/file?render={node}
- [#1713](https://github.com/warewulf/warewulf/issues/1713) configurable host overlay: closed on 2026-12-21, done by ✅ [#2280](https://github.com/warewulf/warewulf/pull/2280).
- 🔄 [#2132](https://github.com/warewulf/warewulf/pull/2132) New systemd.service overlay: a CIQ priority. It closes [#1134](https://github.com/warewulf/warewulf/issues/1134).
- 🔄 [#2373](https://github.com/warewulf/warewulf/pull/2373) Fix/2312 shared template rendering: closes [#2312](https://github.com/warewulf/warewulf/issues/2312).
- 🔄 [#2161](https://github.com/warewulf/warewulf/pull/2161) RenderResult and RenderPass template functions
- [#525](https://github.com/warewulf/warewulf/issues/525) overlays don't replace symlink at target
- [#1662](https://github.com/warewulf/warewulf/issues/1662) wwctl upgrade should check for existing host, debug, wwinit, etc
- [#1375](https://github.com/warewulf/warewulf/issues/1375) refactor fstab in overlays to use systemd mount targets
- [#1225](https://github.com/warewulf/warewulf/issues/1225) show nodes using each overlay

**[v4.8.1](Release-v4.8.1) and [v4.8.2](Release-v4.8.2): fixes that don't change behaviour**

- [#1035](https://github.com/warewulf/warewulf/issues/1035) Importing files into overlay should not change the overlay if the import fails
- [#1600](https://github.com/warewulf/warewulf/issues/1600) building overlays during boot can cause boot failures

**[v4.9.0](Release-v4.9.0): one template engine, better listing**

- [#2105](https://github.com/warewulf/warewulf/issues/2105) refactor templating so that everything uses the same functions
- [#2381](https://github.com/warewulf/warewulf/issues/2381) Expose server configuration to templates as .Config and deprecate copied fields
- [#505](https://github.com/warewulf/warewulf/issues/505) Need a template function that includes another template and evaluates its content
- [#1784](https://github.com/warewulf/warewulf/issues/1784) show shadowed overlays in wwctl overlay list
- [#1607](https://github.com/warewulf/warewulf/issues/1607) Add flags for `wwctl overlay list` to allow selecting site overlays or distribution overlays
- [#1971](https://github.com/warewulf/warewulf/issues/1971) overlay add / remove from nodes, profiles
- [#526](https://github.com/warewulf/warewulf/issues/526) create .wwbackup files for regular files
- [#482](https://github.com/warewulf/warewulf/issues/482) wwctl overlay import --recursive
- [#617](https://github.com/warewulf/warewulf/issues/617) cloud-init overlay: moved from v4.8.0
- [#2281](https://github.com/warewulf/warewulf/issues/2281) Optional manifest.yaml to define overlay file modes and ownership, with [#1079](https://github.com/warewulf/warewulf/issues/1079): moved from v4.8.0

**[v5.0](Release-v5.0)**

- [#2104](https://github.com/warewulf/warewulf/issues/2104) auto-build overlays based on hash / mtime of nodes.conf, warewulf.conf: a CIQ v4.8.0 priority. See the open questions.
- [#833](https://github.com/warewulf/warewulf/issues/833) Add ability to have multiple stacking host-type overlays
- [#1909](https://github.com/warewulf/warewulf/issues/1909) support scripted editing of overlays
- [#1511](https://github.com/warewulf/warewulf/issues/1511) unify warewulfd and wwctl configure overlays with node overlays
- [#1342](https://github.com/warewulf/warewulf/issues/1342) improve "SUPERSEDED" message for overlays
- Removals of deprecated options: [#1902](https://github.com/warewulf/warewulf/issues/1902), [#1903](https://github.com/warewulf/warewulf/issues/1903)

## Decisions

- **The host overlay is split into per-service overlays** ([#2280](https://github.com/warewulf/warewulf/pull/2280)). Sites
  choose which services each server runs. This was a "Path to v5 (pre)" item
  (TSC, 6 May 2026).
- **A generic `systemd.service` overlay** ([#2132](https://github.com/warewulf/warewulf/pull/2132)) answers requests from
  February 2026 to enable, disable and define units from node and profile
  data.

## Open questions

- **[#2104](https://github.com/warewulf/warewulf/issues/2104) (automatic overlay rebuilds)** is on v5.0, but CIQ lists it as a
  v4.8.0 priority. It is not a breaking change. Should it move to v4.8.0 or
  v4.9.0?

## Related themes

- [Security and secrets](Theme-Security-and-secrets)
- [wwctl and node data](Theme-wwctl-and-node-data)
