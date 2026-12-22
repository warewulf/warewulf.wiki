# Warewulf development wiki

This wiki holds planning notes for Warewulf development. It covers what each
upcoming release is for, and how larger themes of work roll out across
releases. For user documentation, see <https://warewulf.org/docs/>.

## How the roadmap works

- **GitHub milestones are the formal roadmap**
  ([MAINTAINING.md](https://github.com/warewulf/warewulf/blob/main/MAINTAINING.md)).
  The TSC chair keeps milestones up to date at the direction of the Technical
  Steering Committee, which meets twice a month.
- **These pages add the narrative:** goals, headline changes, decisions and
  open questions. For live status, follow the milestone links at the top of
  each release page.
  - ✅ marks work that has been merged.
  - 🔄 marks work with an open pull request.
- **Release cadence:**
  - Feature releases (`v4.MINOR.0`) come about every six months. They take
    new features and behaviour changes.
  - Patch releases (`v4.MINOR.PATCH`) come about every two months. They take
    only fixes that don't change behaviour.
  - A patch line ends when the next feature release ships.

## Releases

| Release | Due | Focus |
|---|---|---|
| [v4.7.3](Release-v4.7.3) | 2026-12-16 (past due) | Bug fixes, including a regression from v4.7.1; all fixes on `v4.7.x`, waiting on the release PR and the behaviour-change audit |
| [v4.7.4](Release-v4.7.4) | 2027-02-16 | Last v4.7.x release: networking, boot and overlay fixes |
| [v4.8.0](Release-v4.8.0) | 2027-02-26 | Security (TPM, secure overlays, secrets), host overlay split, SIF images, HTTP boot |
| [v4.8.1](Release-v4.8.1) | 2027-04-30 | Bug fixes |
| [v4.8.2](Release-v4.8.2) | 2027-06-30 | Last v4.8.x release |
| [v4.9.0](Release-v4.9.0) | 2027-08-31 | Internal DHCP and TFTP, network model, CLI list editing, cloud-init; scope moved from v4.8.0 |
| [v5.0](Release-v5.0) | not set | Finalize preview features, remove deprecated interfaces |
| [Future](Future) | | Deferred: valid, but not scheduled |

## Themes

Each theme spans several releases.

| Theme | Releases | Summary |
|---|---|---|
| [Security and secrets](Theme-Security-and-secrets) | v4.7.4 → v5.0 | TPM attestation, secure overlays, encrypted secrets in `nodes.conf` |
| [Native network services](Theme-Native-network-services) | v4.8 → v4.9 → v5.0 | Serve DHCP and TFTP from Warewulf instead of dhcpd, tftpd and dnsmasq |
| [Network model](Theme-Network-model) | v4.7.4 → v5.0 | First-class networks, CIDR notation, consistent IPv4 and IPv6 |
| [Network boot](Theme-Network-boot) | v4.7.3 → v5.0 | iPXE, GRUB and UEFI HTTP boot across architectures and address families |
| [Overlays and templates](Theme-Overlays-and-templates) | v4.7.4 → v5.0 | Overlay structure, safer file handling, one template engine |
| [Distribution and platform support](Theme-Distribution-and-platform-support) | v4.8 → v4.9 | Enterprise Linux, SUSE, Debian/Ubuntu; x86_64 and aarch64 |
| [wwctl and node data](Theme-wwctl-and-node-data) | v4.8 → v5.0 | CLI consistency, editing lists, `nodes.conf` structure |
| [Finalizing preview features](Theme-Finalizing-preview-features) | v4.8 → v5.0 | Moving preview features to stable for v5 |

## Past releases

- [v4.6.0 release planning](v4.6.0-release-planning)
