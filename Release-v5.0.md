# v5.0

> [Milestone](https://github.com/warewulf/warewulf/milestone/21) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av5.0) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av5.0) · Due: not set · Last reviewed: 2026-12-21

The next major release. v5.0 is where Warewulf may break compatibility:
- Preview features become stable.
- Deprecated interfaces are removed.
- Configuration and APIs are cleaned up.

It has no date. Its scope comes from the TSC's "Path to Warewulf v5" lists.
The 6 May 2026 meeting split them into **pre**, things to land before v5, and
**cutover**, things that make v5 v5.

## Path to v5 (pre): land in v4.x first

| Item | Where it is |
|---|---|
| Split host overlays | ✅ [#2280](https://github.com/warewulf/warewulf/pull/2280) ([v4.8.0](Release-v4.8.0)) |
| Import images from SIF | ✅ [#2285](https://github.com/warewulf/warewulf/pull/2285) ([v4.8.0](Release-v4.8.0)); ORAS import still open in [#845](https://github.com/warewulf/warewulf/issues/845) |
| Secure system overlays | ✅ [#2289](https://github.com/warewulf/warewulf/pull/2289) ([v4.8.0](Release-v4.8.0)) |
| Better server and node security | ✅ [#2136](https://github.com/warewulf/warewulf/pull/2136) TPM; see [Security and secrets](Theme-Security-and-secrets) |
| Fix single-stage boot | No issue yet |
| cloud-init | [#617](https://github.com/warewulf/warewulf/issues/617) ([v4.9.0](Release-v4.9.0)) |
| Automatic overlay rebuilds | [#2104](https://github.com/warewulf/warewulf/issues/2104) (this milestone) |
| Better resource editing | [#1785](https://github.com/warewulf/warewulf/issues/1785) ([v4.9.0](Release-v4.9.0)), [#2106](https://github.com/warewulf/warewulf/issues/2106) (this milestone) |

## Path to v5 (cutover)

| Item | Issues |
|---|---|
| dnsmasq or internal DHCP | [#2151](https://github.com/warewulf/warewulf/issues/2151), moved to [v4.9.0](Release-v4.9.0) |
| Audit and finish the REST API | [#2150](https://github.com/warewulf/warewulf/issues/2150) finalize REST API, [#911](https://github.com/warewulf/warewulf/issues/911) Complete REST API feature coverage, [#2033](https://github.com/warewulf/warewulf/issues/2033) secure communication with warewulfd |
| Audit and update `wwctl` | See [wwctl and node data](Theme-wwctl-and-node-data) |
| Finalize two-stage boot | [#1896](https://github.com/warewulf/warewulf/issues/1896) finalize two-stage boot support (transition from tech preview), [#1756](https://github.com/warewulf/warewulf/issues/1756) support listing 2-stage boot initramfs, [#2315](https://github.com/warewulf/warewulf/issues/2315) Consider basing two-stage boot (wwinit) on dracut livenet |
| Finalize GRUB | [#1900](https://github.com/warewulf/warewulf/issues/1900) finalize grub support (transition from tech preview) |
| Finalize disk provisioning and provision-to-disk | [#1897](https://github.com/warewulf/warewulf/issues/1897) finalize disk-based image provisioning / booting (transition from tech preview), [#1898](https://github.com/warewulf/warewulf/issues/1898) finalize ignition / disk provisioning (transition from tech preview) |
| Finalize read-only images | [#1899](https://github.com/warewulf/warewulf/issues/1899) finalize read-only images (transition from tech preview) |
| Finalize secure boot | [#2152](https://github.com/warewulf/warewulf/issues/2152) finalize secure boot support |
| Image subscriptions and updates | [#920](https://github.com/warewulf/warewulf/issues/920) Container updates from an upstream subscription |
| Use `wwid` rather than `hwaddr` | [#258](https://github.com/warewulf/warewulf/issues/258) implicit use of `wwid` as hardware address (on [v4.8.0](Release-v4.8.0)) |
| Nest IPv4 and IPv6 addresses in their own hierarchies | No issue yet; related to [#2382](https://github.com/warewulf/warewulf/issues/2382) |

The "Path to v5" tab of the TSC journal adds configuration clean-ups. None of
these has an issue yet:
- Deprecate the `network` value in `warewulf.conf` for removal in v5.
- Replace `export options` in `warewulf.conf` with `options`, and export paths
  with `exports`.
- Show only set fields for profiles, as for nodes.
- Show negated list items more clearly in `list --all`.
- Rename `wwctl upgrade` to `updateconf` or `configure upgrade`.
- Add a `wwctl image init` command to manage the initrd.
- Catalog all preview features and plan how to finalize them. See
  [Finalizing preview features](Theme-Finalizing-preview-features).

`nodes.conf.d/`, where each file is a valid `nodes.conf` and the files are
combined, was discussed as a v5.0 target on 18 February 2026 and again on
17 June 2026. It has no issue yet.

## Removals

- [#1901](https://github.com/warewulf/warewulf/issues/1901) remove deprecated "container" command from command-line
- [#1902](https://github.com/warewulf/warewulf/issues/1902) remove deprecated "--wwinit" overlays option from wwctl commands
- [#1903](https://github.com/warewulf/warewulf/issues/1903) remove deprecated `--runtime` overlay option from wwctl commands
- [#1904](https://github.com/warewulf/warewulf/issues/1904) remove deprecated `--cvs` argument from `wwctl node import`
- [#1749](https://github.com/warewulf/warewulf/issues/1749) remove paths from warewulfconf that aren't actually being used
- [#1881](https://github.com/warewulf/warewulf/issues/1881) merge IPMI tags into node tags

## Security hardening

[#2329](https://github.com/warewulf/warewulf/issues/2329) Tracking: align Warewulf with NIST SP 800-223 and SP 800-234 tracks alignment with NIST SP 800-223 and SP 800-234. Its items:
- ✅ [#2317](https://github.com/warewulf/warewulf/issues/2317) Add a SECURITY.md and enable private vulnerability reporting: done by [#2413](https://github.com/warewulf/warewulf/pull/2413), ships in [v4.8.0](Release-v4.8.0)
- [#2318](https://github.com/warewulf/warewulf/issues/2318) Verify OCI image signatures and record the source digest on `wwctl image import`
- [#2320](https://github.com/warewulf/warewulf/issues/2320) Audit trail for administrative changes (wwctl and REST API)
- [#2322](https://github.com/warewulf/warewulf/issues/2322) Generate per-node SSH host keys (optionally signed by a cluster host CA)
- [#2325](https://github.com/warewulf/warewulf/issues/2325) Make shipped `warewulf.conf` defaults secure: `secure: true` and no `no_root_squash`
- [#2327](https://github.com/warewulf/warewulf/issues/2327) Sandbox warewulfd with systemd hardening and set HTTP server timeouts
- [#2328](https://github.com/warewulf/warewulf/issues/2328) Document a Warewulf security hardening guide mapped to NIST SP 800-223 / SP 800-234
- [#2169](https://github.com/warewulf/warewulf/issues/2169) Post-Quantum Cryptography (PQC) readiness assessment and checklist

Some of these could ship in a v4.x feature release, notably [#2327](https://github.com/warewulf/warewulf/issues/2327). [#2317](https://github.com/warewulf/warewulf/issues/2317) already
has, on `main` for v4.8.0.

## Code health

- **Test coverage:** [#912](https://github.com/warewulf/warewulf/issues/912), [#913](https://github.com/warewulf/warewulf/issues/913), [#914](https://github.com/warewulf/warewulf/issues/914), [#915](https://github.com/warewulf/warewulf/issues/915)
- **Error handling:** [#929](https://github.com/warewulf/warewulf/issues/929), [#1345](https://github.com/warewulf/warewulf/issues/1345)
- **Simplification:** [#1832](https://github.com/warewulf/warewulf/issues/1832), [#1457](https://github.com/warewulf/warewulf/issues/1457), [#2382](https://github.com/warewulf/warewulf/issues/2382)

## All open issues

**Features**

- [#833](https://github.com/warewulf/warewulf/issues/833) Add ability to have multiple stacking host-type overlays
- [#911](https://github.com/warewulf/warewulf/issues/911) Complete REST API feature coverage
- [#920](https://github.com/warewulf/warewulf/issues/920) Container updates from an upstream subscription
- [#979](https://github.com/warewulf/warewulf/issues/979) Add support for unified kernel images (UKI)
- [#1067](https://github.com/warewulf/warewulf/issues/1067) Advanced container handling
- [#1232](https://github.com/warewulf/warewulf/issues/1232) High Availability Management 
- [#1756](https://github.com/warewulf/warewulf/issues/1756) support listing 2-stage boot initramfs
- [#1896](https://github.com/warewulf/warewulf/issues/1896) finalize two-stage boot support (transition from tech preview)
- [#1897](https://github.com/warewulf/warewulf/issues/1897) finalize disk-based image provisioning / booting (transition from tech preview)
- [#1898](https://github.com/warewulf/warewulf/issues/1898) finalize ignition / disk provisioning (transition from tech preview)
- [#1899](https://github.com/warewulf/warewulf/issues/1899) finalize read-only images (transition from tech preview)
- [#1900](https://github.com/warewulf/warewulf/issues/1900) finalize grub support (transition from tech preview)
- [#1909](https://github.com/warewulf/warewulf/issues/1909) support scripted editing of overlays
- [#1960](https://github.com/warewulf/warewulf/issues/1960) Enhance Warewulf's console functionality with persistent logging capabilities similar to conman
- [#2033](https://github.com/warewulf/warewulf/issues/2033) secure communication with warewulfd
- [#2104](https://github.com/warewulf/warewulf/issues/2104) auto-build overlays based on hash / mtime of nodes.conf, warewulf.conf
- [#2106](https://github.com/warewulf/warewulf/issues/2106) update resources via YAML
- [#2150](https://github.com/warewulf/warewulf/issues/2150) finalize REST API
- [#2152](https://github.com/warewulf/warewulf/issues/2152) finalize secure boot support
- [#2315](https://github.com/warewulf/warewulf/issues/2315) Consider basing two-stage boot (wwinit) on dracut livenet
- [#2316](https://github.com/warewulf/warewulf/issues/2316) Consistent shared state for multiple Warewulf servers (raft/etcd)
- [#2318](https://github.com/warewulf/warewulf/issues/2318) Verify OCI image signatures and record the source digest on `wwctl image import`
- [#2319](https://github.com/warewulf/warewulf/issues/2319) Retain previous image builds and support rollback
- [#2320](https://github.com/warewulf/warewulf/issues/2320) Audit trail for administrative changes (wwctl and REST API)
- [#2321](https://github.com/warewulf/warewulf/issues/2321) Provide an overlay to forward node logs to a central collector
- [#2322](https://github.com/warewulf/warewulf/issues/2322) Generate per-node SSH host keys (optionally signed by a cluster host CA)

**Tasks**

- [#912](https://github.com/warewulf/warewulf/issues/912) full test coverage for wwctl
- [#913](https://github.com/warewulf/warewulf/issues/913) full test coverage for wwclient
- [#914](https://github.com/warewulf/warewulf/issues/914) full test coverage for the api
- [#915](https://github.com/warewulf/warewulf/issues/915) full test coverage for the entirety of the Warewulf library
- [#929](https://github.com/warewulf/warewulf/issues/929) Update error handling
- [#1342](https://github.com/warewulf/warewulf/issues/1342) improve "SUPERSEDED" message for overlays
- [#1345](https://github.com/warewulf/warewulf/issues/1345) replace most os.Exit with returning an error
- [#1457](https://github.com/warewulf/warewulf/issues/1457) review and minimize external dependency list
- [#1511](https://github.com/warewulf/warewulf/issues/1511) unify warewulfd and wwctl configure overlays with node overlays
- [#1749](https://github.com/warewulf/warewulf/issues/1749) remove paths from warewulfconf that aren't actually being used
- [#1832](https://github.com/warewulf/warewulf/issues/1832) remove global state from wwctl commands
- [#1881](https://github.com/warewulf/warewulf/issues/1881) merge IPMI tags into node tags
- [#1901](https://github.com/warewulf/warewulf/issues/1901) remove deprecated "container" command from command-line
- [#1902](https://github.com/warewulf/warewulf/issues/1902) remove deprecated "--wwinit" overlays option from wwctl commands
- [#1903](https://github.com/warewulf/warewulf/issues/1903) remove deprecated `--runtime` overlay option from wwctl commands
- [#1904](https://github.com/warewulf/warewulf/issues/1904) remove deprecated `--cvs` argument from `wwctl node import`
- [#2169](https://github.com/warewulf/warewulf/issues/2169) Post-Quantum Cryptography (PQC) readiness assessment and checklist
- [#2325](https://github.com/warewulf/warewulf/issues/2325) Make shipped `warewulf.conf` defaults secure: `secure: true` and no `no_root_squash`
- [#2327](https://github.com/warewulf/warewulf/issues/2327) Sandbox warewulfd with systemd hardening and set HTTP server timeouts
- [#2329](https://github.com/warewulf/warewulf/issues/2329) Tracking: align Warewulf with NIST SP 800-223 and SP 800-234
- [#2382](https://github.com/warewulf/warewulf/issues/2382) Switch from net.IP to netip.Addr

**Documentation**

- [#2328](https://github.com/warewulf/warewulf/issues/2328) Document a Warewulf security hardening guide mapped to NIST SP 800-223 / SP 800-234

**Pull requests without a linked issue in this milestone**

- 🔄 [#1320](https://github.com/warewulf/warewulf/pull/1320) Alternative URL /container-by-name/NAME for containers (draft)

## Open questions

- **[MAINTAINING.md](https://github.com/warewulf/warewulf/blob/main/MAINTAINING.md)
  says "All releases occur within major version 4".** It needs updating to
  describe how and when v5 happens.
- **Is v5.0 the release after v4.9.0, or later?** No date is set.
- **Many items here are not breaking changes** and could ship in a v4.x feature
  release instead. Examples: [#2104](https://github.com/warewulf/warewulf/issues/2104) (automatic overlay rebuilds), [#2106](https://github.com/warewulf/warewulf/issues/2106), [#1960](https://github.com/warewulf/warewulf/issues/1960),
  [#2319](https://github.com/warewulf/warewulf/issues/2319), [#2321](https://github.com/warewulf/warewulf/issues/2321). Which of them really need v5?
