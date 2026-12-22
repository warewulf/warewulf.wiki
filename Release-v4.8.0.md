# v4.8.0

> [Milestone](https://github.com/warewulf/warewulf/milestone/8) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3Av4.8.0) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3Av4.8.0) · Due: 2027-02-26 · Last reviewed: 2026-12-21

The next feature release. v4.8.0 is about **security and structure**:
- Nodes can prove their identity with a TPM.
- System overlays can be protected in transit.
- Secrets move into `nodes.conf`, where they can be encrypted.
- The host overlay splits into per-service overlays.
- Images can be imported directly from a local SIF file.
- UEFI HTTP boot works over IPv6 and on aarch64.

Once v4.8.0 ships, v4.7.x releases end. Patch-safe fixes continue in
[v4.8.1](Release-v4.8.1) and [v4.8.2](Release-v4.8.2).

## Already merged on `main`

Some of these smaller fixes were also backported to v4.7.x. Everything merged
on `main` ships in v4.8.0, including fixes for issues that sit on later
milestones: [#824](https://github.com/warewulf/warewulf/issues/824) (v4.9.0), [#1337](https://github.com/warewulf/warewulf/issues/1337) (v4.8.1), [#1920](https://github.com/warewulf/warewulf/issues/1920) (v4.7.4) and [#2317](https://github.com/warewulf/warewulf/issues/2317) (v5.0).

**Security**

- ✅ [#2136](https://github.com/warewulf/warewulf/pull/2136) TPM based security: TPM-based node attestation.
- ✅ [#2191](https://github.com/warewulf/warewulf/pull/2191) Remove DSA from default SSH key types
- ✅ [#2289](https://github.com/warewulf/warewulf/pull/2289) Secure system overlays
- ✅ [#2413](https://github.com/warewulf/warewulf/pull/2413) Security policy: adds `SECURITY.md` and private vulnerability reporting ([#2317](https://github.com/warewulf/warewulf/issues/2317)).

**Overlays and templates**

- ✅ [#2280](https://github.com/warewulf/warewulf/pull/2280) Separate host overlay services: splits the host overlay into per-service overlays.
- ✅ [#2253](https://github.com/warewulf/warewulf/pull/2253) Improvement of warewulf overlay creation and management
- ✅ [#2368](https://github.com/warewulf/warewulf/pull/2368) Render overlay templates using their literal filenames
- ✅ [#2293](https://github.com/warewulf/warewulf/pull/2293) return structured response from /api/overlays/{name}/file?render={node}
- ✅ [#2404](https://github.com/warewulf/warewulf/pull/2404) wwctl overlay import --parents: create new parent directories 0755
- ✅ [#2410](https://github.com/warewulf/warewulf/pull/2410) wwctl overlay edit: create new files with default permissions ([#1416](https://github.com/warewulf/warewulf/issues/1416))
- ✅ [#2401](https://github.com/warewulf/warewulf/pull/2401) Make the wwinit IPMI LAN channel and user slot configurable ([#824](https://github.com/warewulf/warewulf/issues/824))

**Images and provisioning**

- ✅ [#2285](https://github.com/warewulf/warewulf/pull/2285) SIF image support
- ✅ [#2149](https://github.com/warewulf/warewulf/pull/2149) Mount volumes before provisioning
- ✅ [#2206](https://github.com/warewulf/warewulf/pull/2206) Add --renumber-inodes to cpio image builds to prevent hardlink corruption

**Nodes and `wwctl`**

- ✅ [#2204](https://github.com/warewulf/warewulf/pull/2204) Adds nodegroups for targeting sets of nodes in wwctl
- ✅ [#2369](https://github.com/warewulf/warewulf/pull/2369) Label field sources in the detailed node list
- ✅ [#2377](https://github.com/warewulf/warewulf/pull/2377) wwctl: print short usage for argument and flag errors
- ✅ [#2402](https://github.com/warewulf/warewulf/pull/2402) fix(wwctl): reject nonexistent images in node and profile set ([#1337](https://github.com/warewulf/warewulf/issues/1337))
- ✅ [#2398](https://github.com/warewulf/warewulf/pull/2398) Warewulf node list empty ip ([#1786](https://github.com/warewulf/warewulf/issues/1786))
- ✅ [#2344](https://github.com/warewulf/warewulf/pull/2344) Report wwclient/kernel architecture mismatch in wwctl check ([#2309](https://github.com/warewulf/warewulf/issues/2309))
- ✅ [#2411](https://github.com/warewulf/warewulf/pull/2411) Preserve underlying errors across Warewulf ([#2314](https://github.com/warewulf/warewulf/issues/2314))
- ✅ [#2421](https://github.com/warewulf/warewulf/pull/2421) Write nodes.conf atomically: part of [#2324](https://github.com/warewulf/warewulf/issues/2324), and also in [v4.7.3](Release-v4.7.3)

**IPv6 and boot**

- ✅ [#2227](https://github.com/warewulf/warewulf/pull/2227) Fix dnsmasq configuration for IPv6-only servers
- ✅ [#2233](https://github.com/warewulf/warewulf/pull/2233) Fix two-stage dracut boot on IPv6-only fabrics
- ✅ [#2214](https://github.com/warewulf/warewulf/pull/2214) wwctl node status: fall back to ipaddr6 on IPv6-only servers
- ✅ [#2217](https://github.com/warewulf/warewulf/pull/2217) Support ipv6 method via ipv6_method tag in NetworkManager overlay
- ✅ [#2230](https://github.com/warewulf/warewulf/pull/2230) Fix ipv6_method tag being ignored when a static IPv6 address is set
- ✅ [#2347](https://github.com/warewulf/warewulf/pull/2347) fix(overlay): hand UEFI HTTP boot URI to HTTP clients of every arch
- ✅ [#2358](https://github.com/warewulf/warewulf/pull/2358) fix(ipxe): configure static IPv6 in the dracut_static entry
- ✅ [#2359](https://github.com/warewulf/warewulf/pull/2359) fix(dnsmasq): name the IPv6 interface instead of interface=*
- ✅ [#2365](https://github.com/warewulf/warewulf/pull/2365) dnsmasq: support legacy BIOS PXE boot
- ✅ [#2345](https://github.com/warewulf/warewulf/pull/2345) dnsmasq: add dhcp:ra setting ([#2229](https://github.com/warewulf/warewulf/issues/2229))
- ✅ [#2348](https://github.com/warewulf/warewulf/pull/2348) feat(warewulfd): serve iPXE binaries over HTTP from /efiboot/ (part of [#2310](https://github.com/warewulf/warewulf/issues/2310))
- ✅ [#2337](https://github.com/warewulf/warewulf/pull/2337) dracut boot should fail if ignition fails ([#2089](https://github.com/warewulf/warewulf/issues/2089)): deferred from v4.7.3
- ✅ [#2349](https://github.com/warewulf/warewulf/pull/2349) feat(overlay): add warewulf:http boot to choose the UEFI HTTP boot target (part of [#2310](https://github.com/warewulf/warewulf/issues/2310))

**Build and platform**

- ✅ [#2205](https://github.com/warewulf/warewulf/pull/2205) build: default source-install PREFIX to /opt/warewulf
- ✅ [#2405](https://github.com/warewulf/warewulf/pull/2405) update go attestation
- ✅ Dependency updates: [#2335](https://github.com/warewulf/warewulf/pull/2335) (sif), [#2354](https://github.com/warewulf/warewulf/pull/2354) (golang.org/x/term), [#2356](https://github.com/warewulf/warewulf/pull/2356) (go.podman.io/storage)
- ✅ [#2380](https://github.com/warewulf/warewulf/pull/2380) Update golang to 1.26.10 and LEAP to 16
- ✅ [#2294](https://github.com/warewulf/warewulf/pull/2294) Add AGENTS.md, and the contributor docs it points to
- ✅ [#2444](https://github.com/warewulf/warewulf/pull/2444) Default wwclient's WAREWULFCONF to the node's warewulf.conf ([#1920](https://github.com/warewulf/warewulf/issues/1920), on [v4.7.4](Release-v4.7.4))

## In flight

These pull requests are open on this milestone, grouped by what they deliver.

**Security and secrets** (see [Security and secrets](Theme-Security-and-secrets))

- 🔄 [#2379](https://github.com/warewulf/warewulf/pull/2379) wwctl: add vault encryption for overlay templates: being retargeted from overlay templates to encrypting secrets in
  `nodes.conf` ([#2378](https://github.com/warewulf/warewulf/issues/2378)).

**Boot** (see [Network boot](Theme-Network-boot))

- UEFI HTTP boot over IPv6 and on aarch64 ([#2310](https://github.com/warewulf/warewulf/issues/2310)):
  - ✅ [#2348](https://github.com/warewulf/warewulf/pull/2348) feat(warewulfd): serve iPXE binaries over HTTP from /efiboot/
  - ✅ [#2349](https://github.com/warewulf/warewulf/pull/2349) feat(overlay): add warewulf:http boot to choose the UEFI HTTP boot target
  - 🔄 [#2350](https://github.com/warewulf/warewulf/pull/2350) feat(dnsmasq): UEFI HTTP boot over IPv6 with http boot: ipxe
- 🔄 [#2236](https://github.com/warewulf/warewulf/pull/2236) Propagate wwinit.d script failures instead of discarding them: the general fix. [#2337](https://github.com/warewulf/warewulf/pull/2337) is merged on `main` for
  v4.8.0, and already makes every wwinit.d failure stop the boot.
- 🔄 [#2374](https://github.com/warewulf/warewulf/pull/2374) Wait for the initial runtime overlay before notifying systemd

**Overlays and templates** (see [Overlays and templates](Theme-Overlays-and-templates))

- 🔄 [#2132](https://github.com/warewulf/warewulf/pull/2132) New systemd.service overlay
- 🔄 [#2373](https://github.com/warewulf/warewulf/pull/2373) Fix/2312 shared template rendering
- 🔄 [#2161](https://github.com/warewulf/warewulf/pull/2161) RenderResult and RenderPass template functions
- 🔄 [#2240](https://github.com/warewulf/warewulf/pull/2240) Add support to customize hostname's network suffixes in /etc/hosts

**`wwctl` and node data** (see [wwctl and node data](Theme-wwctl-and-node-data))

- 🔄 [#2283](https://github.com/warewulf/warewulf/pull/2283) Merge power into one command, make power subcommand of wwctl node: closes [#560](https://github.com/warewulf/warewulf/issues/560) and [#2093](https://github.com/warewulf/warewulf/issues/2093).
- 🔄 [#2245](https://github.com/warewulf/warewulf/pull/2245) Use StringArray for KernelArgs: closes [#2242](https://github.com/warewulf/warewulf/issues/2242), so tag values with commas work ([#1147](https://github.com/warewulf/warewulf/issues/1147)).
- 🔄 [#2215](https://github.com/warewulf/warewulf/pull/2215) replace yaml.v3 with goccy yaml: closes [#2179](https://github.com/warewulf/warewulf/issues/2179).
- 🔄 [#2113](https://github.com/warewulf/warewulf/pull/2113) added formated output for node list
- 🔄 [#2409](https://github.com/warewulf/warewulf/pull/2409) Fix/2386 validate numeric fields: closes [#2386](https://github.com/warewulf/warewulf/issues/2386).

**Networking** (see [Network model](Theme-Network-model))

- 🔄 [#2246](https://github.com/warewulf/warewulf/pull/2246) added CIDR template functions: closes [#2243](https://github.com/warewulf/warewulf/issues/2243).
- 🔄 [#2414](https://github.com/warewulf/warewulf/pull/2414) NetworkManager overlay: write connection files as .nmconnection: closes [#1871](https://github.com/warewulf/warewulf/issues/1871).

**Images and nodes**

- 🔄 [#2235](https://github.com/warewulf/warewulf/pull/2235) added machine-id: closes [#2234](https://github.com/warewulf/warewulf/issues/2234), with docs in [#1340](https://github.com/warewulf/warewulf/issues/1340).
- 🔄 [#2043](https://github.com/warewulf/warewulf/pull/2043) Add xattr saving and restoration to images: closes [#730](https://github.com/warewulf/warewulf/issues/730), which moved to
  [v4.9.0](Release-v4.9.0) on 2026-12-21. The PR is still on this milestone.
- 🔄 [#2419](https://github.com/warewulf/warewulf/pull/2419) Extract the runtime overlay in wwclient through an os.Root (draft)

**Distribution** (see [Distribution and platform support](Theme-Distribution-and-platform-support))

- 🔄 [#2202](https://github.com/warewulf/warewulf/pull/2202) Add DEB packaging for Ubuntu: the first step towards [#867](https://github.com/warewulf/warewulf/issues/867).

**Project and tooling**

- 🔄 [#2428](https://github.com/warewulf/warewulf/pull/2428) Move PR reviewer checklist to actions
- 🔄 [#2439](https://github.com/warewulf/warewulf/pull/2439) Replace golang.org/x/exp/maps with the standard library
- 🔄 [#2443](https://github.com/warewulf/warewulf/pull/2443) tools: fix the deadcode check and update it for Go 1.27
- [#2436](https://github.com/warewulf/warewulf/issues/2436) Record changelog entries as per-change fragments, and [#2437](https://github.com/warewulf/warewulf/issues/2437) Open backport PRs
  automatically from a label: issues, no PRs yet.

## Planned, not yet started

- **Secrets and `nodes.conf` safety:**
  - [#2389](https://github.com/warewulf/warewulf/issues/2389) Store SSH host keys in nodes.conf (resources) instead of /etc/warewulf/keys
  - [#2324](https://github.com/warewulf/warewulf/issues/2324) nodes.conf is rewritten in place (non-atomically) and can be created world-readable:
    ✅ [#2421](https://github.com/warewulf/warewulf/pull/2421) made the write atomic, and new files 0600. Still open: keeping a backup,
    locking ([#437](https://github.com/warewulf/warewulf/issues/437)), the Makefile's install mode, and writing `warewulf.conf` atomically.
  - [#437](https://github.com/warewulf/warewulf/issues/437) file locking on nodes.conf : ships with [#2324](https://github.com/warewulf/warewulf/issues/2324).
  - [#2323](https://github.com/warewulf/warewulf/issues/2323) IPMI password is passed through `sh -c`, exposed on the command line, and logged at debug
  - [#1963](https://github.com/warewulf/warewulf/issues/1963) ipmi password output should be obfuscated
- **Network model:**
  - [#478](https://github.com/warewulf/warewulf/issues/478) support CIDR syntax as an alternative to netmask: an OpenHPC priority.
  - [#451](https://github.com/warewulf/warewulf/issues/451) add first-class "network" concept moved to [v4.9.0](Release-v4.9.0) on 2026-12-21.
- **Overlays:**
  - [#525](https://github.com/warewulf/warewulf/issues/525) overlays don't replace symlink at target

## All open issues and PRs

**Bugs**

- [#525](https://github.com/warewulf/warewulf/issues/525) overlays don't replace symlink at target
- [#547](https://github.com/warewulf/warewulf/issues/547) panic during container import when disk full
- [#552](https://github.com/warewulf/warewulf/issues/552) ssh_setup.sh has user accounts hard-coded as starting at UID=500
- [#1046](https://github.com/warewulf/warewulf/issues/1046) There should be no firewalld warewulf service after uninstall
- [#1248](https://github.com/warewulf/warewulf/issues/1248) 75-vnfs_fixes doesn't work on leap
- [#1586](https://github.com/warewulf/warewulf/issues/1586) Symlinks should be preserved with wwctl import
- [#1666](https://github.com/warewulf/warewulf/issues/1666) initramdisk download by dracut stage fails with significant change (~10% nodes)
- [#1747](https://github.com/warewulf/warewulf/issues/1747) grub boot is broken when an asset key is specified
- [#1755](https://github.com/warewulf/warewulf/issues/1755) check that profiles, overlays, and images exist before setting them
- [#1859](https://github.com/warewulf/warewulf/issues/1859) NetworkManger-wait-online.service does not wait until the node is fully online.
- [#1871](https://github.com/warewulf/warewulf/issues/1871) NetworkManager overlay should create files named .nmconnection (🔄 PR [#2414](https://github.com/warewulf/warewulf/pull/2414))
- [#1937](https://github.com/warewulf/warewulf/issues/1937) Make the DHCP lease time configurable: the 120s lease renews mid-download and fails two-stage boot of large images
- [#2050](https://github.com/warewulf/warewulf/issues/2050) Installing nvidia-driver:latest-dkms results in nm-wait-online-initrd.service timing out
- [#2098](https://github.com/warewulf/warewulf/issues/2098) an improper root setting did not generate an error
- [#2158](https://github.com/warewulf/warewulf/issues/2158) Infiniband non-deterministic MAC address handling - 2 (systemd.netname)
- [#2242](https://github.com/warewulf/warewulf/issues/2242) Adding kernel args with commas cause it to separate in different args (🔄 PR [#2245](https://github.com/warewulf/warewulf/pull/2245))
- [#2323](https://github.com/warewulf/warewulf/issues/2323) IPMI password is passed through `sh -c`, exposed on the command line, and logged at debug
- [#2324](https://github.com/warewulf/warewulf/issues/2324) nodes.conf is rewritten in place (non-atomically) and can be created world-readable (partly fixed by ✅ [#2421](https://github.com/warewulf/warewulf/pull/2421))
- [#2343](https://github.com/warewulf/warewulf/issues/2343) wwclient reports READY to systemd even when the initial runtime overlay fails to apply (🔄 PR [#2374](https://github.com/warewulf/warewulf/pull/2374))
- [#2386](https://github.com/warewulf/warewulf/issues/2386) Validate numeric node fields (--partsize, etc.) when they are set (🔄 PR [#2409](https://github.com/warewulf/warewulf/pull/2409))

**Features**

- [#437](https://github.com/warewulf/warewulf/issues/437) file locking on nodes.conf 
- [#478](https://github.com/warewulf/warewulf/issues/478) support CIDR syntax as an alternative to netmask
- [#560](https://github.com/warewulf/warewulf/issues/560) power should be a subcommand of wwctl node (🔄 PR [#2283](https://github.com/warewulf/warewulf/pull/2283))
- [#737](https://github.com/warewulf/warewulf/issues/737) node list, etc --all argument is unintuitive
- [#738](https://github.com/warewulf/warewulf/issues/738) All entities should be able to be copied
- [#845](https://github.com/warewulf/warewulf/issues/845) Support importing a SIF directly into Warewulf (local files done by ✅ [#2285](https://github.com/warewulf/warewulf/pull/2285); ORAS remains)
- [#867](https://github.com/warewulf/warewulf/issues/867) Debian and Ubuntu support
- [#1147](https://github.com/warewulf/warewulf/issues/1147) Support = and , in tag values in wwctl &lt;node\|profile&gt; set --tagadd
- [#1225](https://github.com/warewulf/warewulf/issues/1225) show nodes using each overlay
- [#1375](https://github.com/warewulf/warewulf/issues/1375) refactor fstab in overlays to use systemd mount targets
- [#1576](https://github.com/warewulf/warewulf/issues/1576) better bool names
- [#1662](https://github.com/warewulf/warewulf/issues/1662) wwctl upgrade should check for existing host, debug, wwinit, etc
- [#1668](https://github.com/warewulf/warewulf/issues/1668) reboot after failed dracut boot attempt
- [#1714](https://github.com/warewulf/warewulf/issues/1714) wwctl version to output current paths
- [#1959](https://github.com/warewulf/warewulf/issues/1959) Proposal for adding wwctl node identify to Warewulf using IPMI
- [#1963](https://github.com/warewulf/warewulf/issues/1963) ipmi password output should be obfuscated
- [#2069](https://github.com/warewulf/warewulf/issues/2069) additional options for log verbosity
- [#2111](https://github.com/warewulf/warewulf/issues/2111) Add catchall pattern for hostlist
- [#2234](https://github.com/warewulf/warewulf/issues/2234) Handling /etc/machine-id (🔄 PR [#2235](https://github.com/warewulf/warewulf/pull/2235))
- [#2243](https://github.com/warewulf/warewulf/issues/2243) Add NetworkCIDR(6) as a field in NetDev overlay templates (🔄 PR [#2246](https://github.com/warewulf/warewulf/pull/2246))
- [#2310](https://github.com/warewulf/warewulf/issues/2310) Support UEFI HTTP boot over IPv6 and on aarch64, including chain-loading iPXE over HTTP
- [#2334](https://github.com/warewulf/warewulf/issues/2334) Support viewing effective profiles configured for a node
- [#2378](https://github.com/warewulf/warewulf/issues/2378) vault: encrypt secrets in overlay templates (🔄 PR [#2379](https://github.com/warewulf/warewulf/pull/2379))
- [#2389](https://github.com/warewulf/warewulf/issues/2389) Store SSH host keys in nodes.conf (resources) instead of /etc/warewulf/keys

**Tasks**

- [#258](https://github.com/warewulf/warewulf/issues/258) implicit use of `wwid` as hardware address
- [#1203](https://github.com/warewulf/warewulf/issues/1203) audit all Warewulf logs for consistency and typos
- [#2092](https://github.com/warewulf/warewulf/issues/2092) move CopyShimGrub to configure
- [#2093](https://github.com/warewulf/warewulf/issues/2093) simplify wwctl power to one command (🔄 PR [#2283](https://github.com/warewulf/warewulf/pull/2283))
- [#2179](https://github.com/warewulf/warewulf/issues/2179) Replace the current yaml.v3 package with a maintained option (🔄 PR [#2215](https://github.com/warewulf/warewulf/pull/2215))
- [#2312](https://github.com/warewulf/warewulf/issues/2312) merge template formatting between overlay and server (🔄 PR [#2373](https://github.com/warewulf/warewulf/pull/2373))
- [#2436](https://github.com/warewulf/warewulf/issues/2436) Record changelog entries as per-change fragments
- [#2437](https://github.com/warewulf/warewulf/issues/2437) Open backport PRs automatically from a label

**Documentation**

- [#1134](https://github.com/warewulf/warewulf/issues/1134) Documentation for using systemd path units with Warewulf runtime overlays (🔄 draft PR [#2132](https://github.com/warewulf/warewulf/pull/2132))
- [#1340](https://github.com/warewulf/warewulf/issues/1340) document using systemd-machine-id-setup to support FIPS, HMAC

**Pull requests without a linked issue in this milestone**

- 🔄 [#2043](https://github.com/warewulf/warewulf/pull/2043) Add xattr saving and restoration to images: closes [#730](https://github.com/warewulf/warewulf/issues/730), now on [v4.9.0](Release-v4.9.0)
- 🔄 [#2113](https://github.com/warewulf/warewulf/pull/2113) added formated output for node list (draft)
- 🔄 [#2161](https://github.com/warewulf/warewulf/pull/2161) RenderResult and RenderPass template functions (draft)
- 🔄 [#2202](https://github.com/warewulf/warewulf/pull/2202) Add DEB packaging for Ubuntu (draft)
- 🔄 [#2236](https://github.com/warewulf/warewulf/pull/2236) Propagate wwinit.d script failures instead of discarding them
- 🔄 [#2240](https://github.com/warewulf/warewulf/pull/2240) Add support to customize hostname's network suffixes in /etc/hosts
- 🔄 [#2350](https://github.com/warewulf/warewulf/pull/2350) feat(dnsmasq): UEFI HTTP boot over IPv6 with http boot: ipxe
- 🔄 [#2419](https://github.com/warewulf/warewulf/pull/2419) Extract the runtime overlay in wwclient through an os.Root (draft)
- 🔄 [#2428](https://github.com/warewulf/warewulf/pull/2428) Move PR reviewer checklist to actions
- 🔄 [#2439](https://github.com/warewulf/warewulf/pull/2439) Replace golang.org/x/exp/maps with the standard library
- 🔄 [#2443](https://github.com/warewulf/warewulf/pull/2443) tools: fix the deadcode check and update it for Go 1.27

## Stakeholder priorities

The TSC has kept a standing "v4.8.0 status" list since October 2026, recording
what each stakeholder needs from the release.

| Stakeholder | Priority | Status |
|---|---|---|
| CIQ | Split host overlays | ✅ [#2280](https://github.com/warewulf/warewulf/pull/2280) |
| CIQ | SIF image import | ✅ [#2285](https://github.com/warewulf/warewulf/pull/2285) (local files; ORAS import is still open in [#845](https://github.com/warewulf/warewulf/issues/845)) |
| CIQ | Secure system overlays | ✅ [#2289](https://github.com/warewulf/warewulf/pull/2289) |
| CIQ | Fix single-stage boot | No issue yet |
| CIQ | Automatic overlay rebuilds | [#2104](https://github.com/warewulf/warewulf/issues/2104), currently on [v5.0](Release-v5.0) |
| CIQ | Generic `systemd.service` overlay | 🔄 [#2132](https://github.com/warewulf/warewulf/pull/2132) |
| openSUSE | TPM-based security | ✅ [#2136](https://github.com/warewulf/warewulf/pull/2136) |
| OpenHPC | CIDR notation throughout | [#478](https://github.com/warewulf/warewulf/issues/478), 🔄 [#2246](https://github.com/warewulf/warewulf/pull/2246) |
| Community | Overlay creation and management | ✅ [#2253](https://github.com/warewulf/warewulf/pull/2253) |
| Community | Maintained YAML library | 🔄 [#2215](https://github.com/warewulf/warewulf/pull/2215) (approved) |

## Decisions

- **Release date:** moved to 2027-02-26 from the original 2026 date.
- **v4.7.x support:** ends when v4.8.0 ships. [v4.7.4](Release-v4.7.4) is the
  last v4.7.x release.
- **New features need a strong argument.** The few added during triage:
  - [#1147](https://github.com/warewulf/warewulf/issues/1147) and [#1963](https://github.com/warewulf/warewulf/issues/1963): small, and fix user-visible problems.
  - [#2378](https://github.com/warewulf/warewulf/issues/2378) / [#2379](https://github.com/warewulf/warewulf/pull/2379) and [#2389](https://github.com/warewulf/warewulf/issues/2389): secrets handling that belongs with the
    `nodes.conf` safety work.
- **Scope reduced (2026-12-21):** [#187](https://github.com/warewulf/warewulf/issues/187), [#349](https://github.com/warewulf/warewulf/issues/349), [#451](https://github.com/warewulf/warewulf/issues/451), [#617](https://github.com/warewulf/warewulf/issues/617), [#730](https://github.com/warewulf/warewulf/issues/730), [#924](https://github.com/warewulf/warewulf/issues/924), [#936](https://github.com/warewulf/warewulf/issues/936),
  [#974](https://github.com/warewulf/warewulf/issues/974), [#1079](https://github.com/warewulf/warewulf/issues/1079), [#1479](https://github.com/warewulf/warewulf/issues/1479), [#2226](https://github.com/warewulf/warewulf/issues/2226) and [#2281](https://github.com/warewulf/warewulf/issues/2281), and the PRs [#1919](https://github.com/warewulf/warewulf/pull/1919) and [#1939](https://github.com/warewulf/warewulf/pull/1939), moved to
  [v4.9.0](Release-v4.9.0).
- **Closed:** [#1713](https://github.com/warewulf/warewulf/issues/1713) (configurable host overlay) as done by ✅ [#2280](https://github.com/warewulf/warewulf/pull/2280), and [#250](https://github.com/warewulf/warewulf/issues/250)
  (NFSv4) because exports are in `warewulf.conf` and mounts in `nodes.conf`.
  [#845](https://github.com/warewulf/warewulf/issues/845) stays open for importing SIF from ORAS.
- **LEAP 15** remains a build target on v4.7.x only (TSC, 4 November 2026).
  `main` builds for LEAP 16 ([#2380](https://github.com/warewulf/warewulf/pull/2380)).

## Open questions

- **Scope.** After 14 items moved to [v4.9.0](Release-v4.9.0), this milestone
  has 54 open issues and 22 open PRs, about ten weeks before its due date.
  Is that the committed scope? When is the feature freeze, and when is `rc1`?
- **Automatic overlay rebuilds** ([#2104](https://github.com/warewulf/warewulf/issues/2104)) is a CIQ v4.8.0 priority, but it is
  on [v5.0](Release-v5.0). Should it move here?
- **Single-stage boot** is a CIQ priority with no issue. What is broken, and
  who files it?
