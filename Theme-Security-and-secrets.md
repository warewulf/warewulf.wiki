# Theme: Security and secrets

> Last reviewed: 2026-12-21 · [Open security issues](https://github.com/warewulf/warewulf/issues?q=is%3Aopen+label%3Asecurity)

## Goal

**Nodes and the server should be able to trust each other, and secrets should
not leak.**
- A node proves its identity before it receives anything sensitive.
- Overlays that carry secrets are protected in transit.
- Secrets live in one place, `nodes.conf`, where they can be encrypted at rest.
- Credentials never appear on command lines, in logs or in world-readable
  files.

**Non-goals:** a general secrets manager, and RBAC for `wwctl`. RBAC for the
REST API is a separate future request, [#1988](https://github.com/warewulf/warewulf/issues/1988).

## Rollout

**[v4.7.4](Release-v4.7.4): fix unsafe file handling**

- [#2385](https://github.com/warewulf/warewulf/issues/2385) Node overlay build writes through a symlink left by an earlier overlay, with 🔄 [#2393](https://github.com/warewulf/warewulf/pull/2393)
- [#2040](https://github.com/warewulf/warewulf/issues/2040) API returns a 500 internal server error for dangling symlinks

**[v4.8.0](Release-v4.8.0): attestation, secure overlays, secrets in `nodes.conf`**

- ✅ [#2136](https://github.com/warewulf/warewulf/pull/2136) TPM based security: openSUSE's v4.8.0 priority.
- ✅ [#2289](https://github.com/warewulf/warewulf/pull/2289) Secure system overlays: CIQ's v4.8.0 priority.
- [#2378](https://github.com/warewulf/warewulf/issues/2378) vault: encrypt secrets in overlay templates, with 🔄 [#2379](https://github.com/warewulf/warewulf/pull/2379) wwctl: add vault encryption for overlay templates
- [#2389](https://github.com/warewulf/warewulf/issues/2389) Store SSH host keys in nodes.conf (resources) instead of /etc/warewulf/keys
  - By default, keys are generated in the `default` profile. `--profile` and
    `--node` (mutually exclusive) target somewhere else.
- [#2324](https://github.com/warewulf/warewulf/issues/2324) nodes.conf is rewritten in place (non-atomically) and can be created world-readable:
  ✅ [#2421](https://github.com/warewulf/warewulf/pull/2421) made the write atomic, and new files 0600 (also in [v4.7.3](Release-v4.7.3)). Still
  open: keeping a backup, locking ([#437](https://github.com/warewulf/warewulf/issues/437)), the Makefile's install mode, and `warewulf.conf`.
- [#437](https://github.com/warewulf/warewulf/issues/437) file locking on nodes.conf 
- [#2323](https://github.com/warewulf/warewulf/issues/2323) IPMI password is passed through `sh -c`, exposed on the command line, and logged at debug
- [#1963](https://github.com/warewulf/warewulf/issues/1963) ipmi password output should be obfuscated

**[v5.0](Release-v5.0): hardening and NIST alignment**

- [#2329](https://github.com/warewulf/warewulf/issues/2329) Tracking: align Warewulf with NIST SP 800-223 and SP 800-234: the tracking issue.
- [#2322](https://github.com/warewulf/warewulf/issues/2322) Generate per-node SSH host keys (optionally signed by a cluster host CA): builds on [#2389](https://github.com/warewulf/warewulf/issues/2389).
- [#2325](https://github.com/warewulf/warewulf/issues/2325) Make shipped `warewulf.conf` defaults secure: `secure: true` and no `no_root_squash`: changes shipped defaults, so it needs a major release.
- Items that could move into a v4.x feature release:
  - ✅ [#2317](https://github.com/warewulf/warewulf/issues/2317) Add a SECURITY.md and enable private vulnerability reporting: done by [#2413](https://github.com/warewulf/warewulf/pull/2413), on `main` for v4.8.0
  - [#2318](https://github.com/warewulf/warewulf/issues/2318) Verify OCI image signatures and record the source digest on `wwctl image import`
  - [#2320](https://github.com/warewulf/warewulf/issues/2320) Audit trail for administrative changes (wwctl and REST API)
  - [#2327](https://github.com/warewulf/warewulf/issues/2327) Sandbox warewulfd with systemd hardening and set HTTP server timeouts
  - [#2328](https://github.com/warewulf/warewulf/issues/2328) Document a Warewulf security hardening guide mapped to NIST SP 800-223 / SP 800-234
- [#2033](https://github.com/warewulf/warewulf/issues/2033) secure communication with warewulfd
- [#2152](https://github.com/warewulf/warewulf/issues/2152) finalize secure boot support

## Decisions

- **`SECURITY.md` and private vulnerability reporting** ([#2317](https://github.com/warewulf/warewulf/issues/2317)) were done
  now rather than waiting for v5.0: ✅ [#2413](https://github.com/warewulf/warewulf/pull/2413).
- **Vault encryption is retargeted.** It started as encrypting secrets inside
  overlay templates ([#2378](https://github.com/warewulf/warewulf/issues/2378) / [#2379](https://github.com/warewulf/warewulf/pull/2379)). The direction now is to encrypt secrets
  stored in `nodes.conf`, so templates read secrets from node data rather than
  carrying them (December 2026).
- **SSH host keys move from `/etc/warewulf/keys` into `nodes.conf`
  resources** ([#2389](https://github.com/warewulf/warewulf/issues/2389)). This makes them part of node data that can be
  encrypted and backed up with the rest of the configuration.

## Open questions

- Does secure-by-default ([#2325](https://github.com/warewulf/warewulf/issues/2325)) have to wait for v5? It could be announced
  as a deprecation in v4.9.0.

## Related themes

- [Overlays and templates](Theme-Overlays-and-templates)
- [Network boot](Theme-Network-boot): secure boot.
- [Finalizing preview features](Theme-Finalizing-preview-features)
