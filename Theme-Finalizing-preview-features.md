# Theme: Finalizing preview features

> Last reviewed: 2026-12-19 · [Feature status in the docs](https://github.com/warewulf/warewulf/blob/main/userdocs/getting-started/feature-status.rst)

## Goal

Every feature the documentation marks as **preview** is either finalized
(stable, supported and documented) or explicitly dropped before
[v5.0](Release-v5.0). The TSC "Path to v5" list asks to "catalog all
Warewulf preview features in the userdocs and develop a plan to finalize
them".

## Current status

This is from `userdocs/getting-started/feature-status.rst` on `main`.

| Feature | Status | Finalization issue | Notes |
|---|---|---|---|
| Two-stage boot | Preview | [#1896](https://github.com/warewulf/warewulf/issues/1896) | [#1756](https://github.com/warewulf/warewulf/issues/1756), [#2315](https://github.com/warewulf/warewulf/issues/2315) (base on dracut livenet) |
| GRUB | Preview | [#1900](https://github.com/warewulf/warewulf/issues/1900) | Bugs: [#2306](https://github.com/warewulf/warewulf/issues/2306) (fixed in [v4.7.3](Release-v4.7.3)), [#1747](https://github.com/warewulf/warewulf/issues/1747) ([v4.8.0](Release-v4.8.0)); refactor [#1333](https://github.com/warewulf/warewulf/issues/1333) ([v4.9.0](Release-v4.9.0)) |
| Read-only images | Preview | [#1899](https://github.com/warewulf/warewulf/issues/1899) | |
| Disk provisioning (ignition) | Preview | [#1898](https://github.com/warewulf/warewulf/issues/1898) | |
| Provision to disk | Preview | [#1897](https://github.com/warewulf/warewulf/issues/1897) | |
| Secure Boot | Preview | [#2152](https://github.com/warewulf/warewulf/issues/2152) | |
| TPM attestation | Preview | None yet | ✅ [#2136](https://github.com/warewulf/warewulf/pull/2136) merged for [v4.8.0](Release-v4.8.0) |
| dnsmasq | Preview | None | Will be superseded by internal DHCP and TFTP; see [Native network services](Theme-Native-network-services) |
| Resources | Incomplete | [#2106](https://github.com/warewulf/warewulf/issues/2106), [#1785](https://github.com/warewulf/warewulf/issues/1785) | Resources editing was a "Path to v5 (pre)" item |
| REST API | Not listed | [#2150](https://github.com/warewulf/warewulf/issues/2150), [#911](https://github.com/warewulf/warewulf/issues/911) | "Audit and finish REST API" is a v5 cutover item |

## What "finalized" means

A feature is finalized when it has:
1. Documentation in the user guide, not only a preview note.
2. Test coverage for its main paths.
3. No open bugs that block common use.
4. A commitment that its configuration interface won't change without a
   deprecation period.

## Open questions

- **Should TPM attestation get a finalization issue now,** so it is planned
  rather than discovered later?
- **Should dnsmasq ever leave preview,** given that internal DHCP is planned
  for v4.9.0?
- **Should the REST API be listed** in feature-status.rst?

## Related themes

- [Network boot](Theme-Network-boot)
- [Security and secrets](Theme-Security-and-secrets)
- [wwctl and node data](Theme-wwctl-and-node-data)
