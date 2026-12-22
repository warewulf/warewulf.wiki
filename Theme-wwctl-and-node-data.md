# Theme: wwctl and node data

> Last reviewed: 2026-12-21 · [Open node issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Anode)

## Goal

`wwctl` should be consistent, scriptable and safe:
- Commands follow the same patterns across nodes, profiles, images and
  overlays.
- Lists can be edited incrementally, not only replaced.
- Output can be selected and parsed.
- Invalid values are rejected when they are set.

`nodes.conf` should be written safely, and should be able to grow without
becoming unmanageable.

## Rollout

**[v4.7.4](Release-v4.7.4)**

- [#2021](https://github.com/warewulf/warewulf/issues/2021) ERROR: failed to reload warewulfd: fork/exec /usr/sbin/service: no such file or directory
- [#2274](https://github.com/warewulf/warewulf/issues/2274) wwctl upgrade config removes fields from warewulf.conf
- [#2449](https://github.com/warewulf/warewulf/issues/2449) Discovery stays blocked in memory after a failed save of nodes.conf
- [#1786](https://github.com/warewulf/warewulf/issues/1786) wwctl node list shows &lt;nil&gt; rather than -- for empty ip address: fixed on `main` by ✅ [#2398](https://github.com/warewulf/warewulf/pull/2398), to backport

**[v4.8.0](Release-v4.8.0)**

- Merged:
  - ✅ [#2204](https://github.com/warewulf/warewulf/pull/2204) Adds nodegroups for targeting sets of nodes in wwctl
  - ✅ [#2369](https://github.com/warewulf/warewulf/pull/2369) Label field sources in the detailed node list
  - ✅ [#2377](https://github.com/warewulf/warewulf/pull/2377) wwctl: print short usage for argument and flag errors
  - ✅ [#2208](https://github.com/warewulf/warewulf/pull/2208) Display changes in confirmation prompt when doing "wwctl [node/profile] set"
- 🔄 [#2283](https://github.com/warewulf/warewulf/pull/2283) Merge power into one command, make power subcommand of wwctl node: closes [#560](https://github.com/warewulf/warewulf/issues/560) and [#2093](https://github.com/warewulf/warewulf/issues/2093).
- 🔄 [#2245](https://github.com/warewulf/warewulf/pull/2245) Use StringArray for KernelArgs: closes [#2242](https://github.com/warewulf/warewulf/issues/2242), and so [#1147](https://github.com/warewulf/warewulf/issues/1147).
- 🔄 [#2215](https://github.com/warewulf/warewulf/pull/2215) replace yaml.v3 with goccy yaml: closes [#2179](https://github.com/warewulf/warewulf/issues/2179).
- 🔄 [#2113](https://github.com/warewulf/warewulf/pull/2113) added formated output for node list
- [#2386](https://github.com/warewulf/warewulf/issues/2386) Validate numeric node fields (--partsize, etc.) when they are set, with 🔄 [#2409](https://github.com/warewulf/warewulf/pull/2409)
- [#1755](https://github.com/warewulf/warewulf/issues/1755) check that profiles, overlays, and images exist before setting them
- [#2334](https://github.com/warewulf/warewulf/issues/2334) Support viewing effective profiles configured for a node
- [#737](https://github.com/warewulf/warewulf/issues/737) node list, etc --all argument is unintuitive
- [#738](https://github.com/warewulf/warewulf/issues/738) All entities should be able to be copied
- [#1576](https://github.com/warewulf/warewulf/issues/1576) better bool names
- [#437](https://github.com/warewulf/warewulf/issues/437) file locking on nodes.conf 
- [#258](https://github.com/warewulf/warewulf/issues/258) implicit use of `wwid` as hardware address
- [#1714](https://github.com/warewulf/warewulf/issues/1714) wwctl version to output current paths
- [#2069](https://github.com/warewulf/warewulf/issues/2069) additional options for log verbosity

**[v4.8.1](Release-v4.8.1)**

- [#1337](https://github.com/warewulf/warewulf/issues/1337) wwctl &lt;node\|profile&gt; set should not allow a container that does not exist: fixed on `main` by ✅ [#2402](https://github.com/warewulf/warewulf/pull/2402), ships in v4.8.0
- [#1885](https://github.com/warewulf/warewulf/issues/1885) Normalize `Hwaddr` field to lowercase to avoid case-sensitive udev issues
- [#1646](https://github.com/warewulf/warewulf/issues/1646) add more verbose logging to wwctl upgrade
- [#2038](https://github.com/warewulf/warewulf/issues/2038) WARN logs during wwctl upgrade should go to stderr

**[v4.9.0](Release-v4.9.0): list editing and output**

- [#2101](https://github.com/warewulf/warewulf/issues/2101) support adding items to lists, not just setting the list
- [#1971](https://github.com/warewulf/warewulf/issues/1971) overlay add / remove from nodes, profiles
- [#1972](https://github.com/warewulf/warewulf/issues/1972) profile add/remove from nodes, profiles
- [#1785](https://github.com/warewulf/warewulf/issues/1785) supply resources in wwctl &lt;node\|profile&gt; &lt;add\|set&gt; --resource
- [#1494](https://github.com/warewulf/warewulf/issues/1494) add wwctl &lt;node\|profile&gt; list --fields
- [#1608](https://github.com/warewulf/warewulf/issues/1608) Make `wwctl [node\|profile\|image\|overlay] list` more script friendly.
- [#1403](https://github.com/warewulf/warewulf/issues/1403) Add option to export with profiles resolved
- [#1479](https://github.com/warewulf/warewulf/issues/1479) ignore unrecognized sections in `nodes.conf`, but preserve them intact when updating the file: moved from v4.8.0
- [#2427](https://github.com/warewulf/warewulf/issues/2427) Proposal: align `wwctl` output and help with a written CLI guideline

**[v5.0](Release-v5.0)**

- [#2106](https://github.com/warewulf/warewulf/issues/2106) update resources via YAML
- [#1881](https://github.com/warewulf/warewulf/issues/1881) merge IPMI tags into node tags
- [#1832](https://github.com/warewulf/warewulf/issues/1832) remove global state from wwctl commands
- [#1901](https://github.com/warewulf/warewulf/issues/1901) remove deprecated "container" command from command-line
- [#1904](https://github.com/warewulf/warewulf/issues/1904) remove deprecated `--cvs` argument from `wwctl node import`
- Without issues yet (TSC "Path to v5"):
  - Rename `wwctl upgrade`.
  - Show only set fields for profiles.
  - Show negated list items more clearly.
  - `nodes.conf.d/`, where each file is a valid `nodes.conf` and the files are
    combined (TSC, 18 February and 17 June 2026).

## Decisions

- **`power` becomes a single subcommand of `wwctl node`** ([#2283](https://github.com/warewulf/warewulf/pull/2283)), replacing
  the separate power commands.
- **`nodes.conf.d/` is a v5.0 target.** It helps packaging, for example
  shipping profiles with overlays. How `wwctl set` updates a node defined in a
  drop-in file is unresolved.

## Open questions

- **Who files issues for the "Path to v5" `wwctl` items?** They need issues
  before they can be scheduled.
- **Does [#2101](https://github.com/warewulf/warewulf/issues/2101) (adding to lists) make [#1971](https://github.com/warewulf/warewulf/issues/1971) and [#1972](https://github.com/warewulf/warewulf/issues/1972) unnecessary,** or are
  they its first uses?

## Related themes

- [Overlays and templates](Theme-Overlays-and-templates)
- [Network model](Theme-Network-model)
