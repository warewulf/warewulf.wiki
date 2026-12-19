# Future

> [Milestone](https://github.com/warewulf/warewulf/milestone/9) · [Open issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+is%3Aissue+milestone%3A__future__) · [Open PRs](https://github.com/warewulf/warewulf/pulls?q=is%3Aopen+is%3Apr+milestone%3A__future__) · Due: not set · Last reviewed: 2026-12-19

The `__future__` milestone holds requests that are valid but not scheduled for
any release. An issue here is not rejected. It means no one has committed to
it yet, and it isn't needed for a planned release.

## How an item moves into a release

1. Someone volunteers to implement it, or a stakeholder raises it as a
   priority at a TSC meeting.
2. The TSC chair moves it to a release milestone:
   - **A feature release** if it adds a feature or changes behaviour.
   - **A patch release** if it is a fix that doesn't change behaviour.
3. A pull request can speed this up. A PR that closes a `__future__` issue gets
   a milestone when it is ready for review.

## Notable requests

These come up often, or would close a visible gap:

- **IPv6:**
  - [#910](https://github.com/warewulf/warewulf/issues/910) support for IPv6-only environments: much of this landed in v4.8.0. Review what is left.
  - [#976](https://github.com/warewulf/warewulf/issues/976) improve ability to disable ipv6
- **Networking:**
  - [#2041](https://github.com/warewulf/warewulf/issues/2041) Support Auto Incrementing IP on Multiple Interfaces
  - [#2053](https://github.com/warewulf/warewulf/issues/2053) Adding a secondary IP address to the same network interface
  - Bonding options: [#2047](https://github.com/warewulf/warewulf/issues/2047), [#2048](https://github.com/warewulf/warewulf/issues/2048)
- **Security:**
  - [#1988](https://github.com/warewulf/warewulf/issues/1988) Add roles or basic RBAC to the Warewulf REST API
  - [#1864](https://github.com/warewulf/warewulf/issues/1864) Run `govulncheck` on ci
  - [#1878](https://github.com/warewulf/warewulf/issues/1878) Ignition: encryption w/ option random key
- **Operations:**
  - [#1882](https://github.com/warewulf/warewulf/issues/1882) Built-in Prometheus Exporter
  - [#1928](https://github.com/warewulf/warewulf/issues/1928) One-time boot parameter
  - [#1330](https://github.com/warewulf/warewulf/issues/1330) automate the discovery and import of cluster nodes
- **Overlays:**
  - [#790](https://github.com/warewulf/warewulf/issues/790) Improve overlay file creation and changes
  - [#1907](https://github.com/warewulf/warewulf/issues/1907) Remove or make optional the force to use Warewulf generated SSH keys to all hosts
  - [#2020](https://github.com/warewulf/warewulf/issues/2020) Support for jinja2 templating
- **High availability:**
  - [#1352](https://github.com/warewulf/warewulf/issues/1352) Support read-only Warewulf masters for HA and multiple site support
  - See also [#1232](https://github.com/warewulf/warewulf/issues/1232) and [#2316](https://github.com/warewulf/warewulf/issues/2316) on [v5.0](Release-v5.0).

## All open issues

**Features**

- [#153](https://github.com/warewulf/warewulf/issues/153) Validation: Add support for image validation
- [#154](https://github.com/warewulf/warewulf/issues/154) Faster provisioning on large system
- [#175](https://github.com/warewulf/warewulf/issues/175) wwctl not executable by users if nodes.conf is secure
- [#181](https://github.com/warewulf/warewulf/issues/181) warewulf.conf: ipaddr cannot be FQDN
- [#488](https://github.com/warewulf/warewulf/issues/488) wwctl overlay command to show overlay path
- [#491](https://github.com/warewulf/warewulf/issues/491) container import should accept "-" to import a tar from stdin
- [#607](https://github.com/warewulf/warewulf/issues/607) Allow locally overriding built-in WW commands
- [#618](https://github.com/warewulf/warewulf/issues/618) add lxc support to warewulf container import
- [#790](https://github.com/warewulf/warewulf/issues/790) Improve overlay file creation and changes
- [#835](https://github.com/warewulf/warewulf/issues/835) Restore Warewulf3 "lookup" capability
- [#910](https://github.com/warewulf/warewulf/issues/910) support for IPv6-only environments
- [#976](https://github.com/warewulf/warewulf/issues/976) improve ability to disable ipv6
- [#986](https://github.com/warewulf/warewulf/issues/986) add the ability to ssh against a profile
- [#1137](https://github.com/warewulf/warewulf/issues/1137) deploy Warewulf in Kubernetes
- [#1151](https://github.com/warewulf/warewulf/issues/1151) global variable storage
- [#1208](https://github.com/warewulf/warewulf/issues/1208) Warewulf rpm install fails if `/var/lib/warewulf/*` is read-only
- [#1325](https://github.com/warewulf/warewulf/issues/1325) overlay that handles BIOS, EFI, and/or firmware upgrades
- [#1326](https://github.com/warewulf/warewulf/issues/1326) overlay that provisions hardware raid
- [#1327](https://github.com/warewulf/warewulf/issues/1327) overlay that provisions software raid
- [#1328](https://github.com/warewulf/warewulf/issues/1328) integration with clustershell and/or pdsh
- [#1330](https://github.com/warewulf/warewulf/issues/1330) automate the discovery and import of cluster nodes
- [#1331](https://github.com/warewulf/warewulf/issues/1331) separate Warewulf functionality into discrete plugins
- [#1338](https://github.com/warewulf/warewulf/issues/1338) ipxe, grub, and dracut should suggest building overlays
- [#1352](https://github.com/warewulf/warewulf/issues/1352) Support read-only Warewulf masters for HA and multiple site support
- [#1491](https://github.com/warewulf/warewulf/issues/1491) add wwctl container build --keep-uncompressed[=true\|false]
- [#1501](https://github.com/warewulf/warewulf/issues/1501) build /root/ ssh key during wwctl configure ssh
- [#1578](https://github.com/warewulf/warewulf/issues/1578) add a /version path to warewulfd
- [#1640](https://github.com/warewulf/warewulf/issues/1640) wwctl container syncuser clashes with local v IPA accounts
- [#1715](https://github.com/warewulf/warewulf/issues/1715) additional debug logging for warewulfd when unable to find a kernel
- [#1726](https://github.com/warewulf/warewulf/issues/1726) Add an option to rebuild overlays targeted for the runtime image
- [#1759](https://github.com/warewulf/warewulf/issues/1759) merge ipxe local boot template to a menu entry in the default template
- [#1814](https://github.com/warewulf/warewulf/issues/1814) postscripts overlay
- [#1878](https://github.com/warewulf/warewulf/issues/1878) Ignition: encryption w/ option random key
- [#1882](https://github.com/warewulf/warewulf/issues/1882) Built-in Prometheus Exporter
- [#1895](https://github.com/warewulf/warewulf/issues/1895) Ignition disk and fs info to be consistent in profile and node commands
- [#1907](https://github.com/warewulf/warewulf/issues/1907) Remove or make optional the force to use Warewulf generated SSH keys to all hosts
- [#1924](https://github.com/warewulf/warewulf/issues/1924) Support list negation for arbitrary resources
- [#1928](https://github.com/warewulf/warewulf/issues/1928) One-time boot parameter
- [#1988](https://github.com/warewulf/warewulf/issues/1988) Add roles or basic RBAC to the Warewulf REST API
- [#2012](https://github.com/warewulf/warewulf/issues/2012) Add copy option to overlay\|profile\|node commands
- [#2015](https://github.com/warewulf/warewulf/issues/2015) export/import profiles from yaml file
- [#2020](https://github.com/warewulf/warewulf/issues/2020) Support for jinja2 templating
- [#2041](https://github.com/warewulf/warewulf/issues/2041) Support Auto Incrementing IP on Multiple Interfaces
- [#2047](https://github.com/warewulf/warewulf/issues/2047) Add lacp_rate to NetworkManager overlay
- [#2048](https://github.com/warewulf/warewulf/issues/2048) Add more bonding options to netplan overlay
- [#2053](https://github.com/warewulf/warewulf/issues/2053) Adding a secondary IP address to the same network interface
- [#2065](https://github.com/warewulf/warewulf/issues/2065) "wwctl image" tagging support and/or architecture listing
- [#2103](https://github.com/warewulf/warewulf/issues/2103) insert the version / build date of the image into the image during build

**Tasks**

- [#1864](https://github.com/warewulf/warewulf/issues/1864) Run `govulncheck` on ci

**Documentation**

- [#1289](https://github.com/warewulf/warewulf/issues/1289) add "go doc" to warewulf docs
- [#1798](https://github.com/warewulf/warewulf/issues/1798) dark mode for userdocs
