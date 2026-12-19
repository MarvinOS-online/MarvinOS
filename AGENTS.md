# Notes for coding agents (MarvinOS product umbrella)

This repo is **docs-only**: product overview, [RELEASES.md](RELEASES.md) versions, and setup contracts. It does not build packages or installer images.

## Coordinator

One agent in this repo coordinates the three MarvinOS GitHub remotes. Histories stay separate.

| Repo | GitHub |
|---|---|
| Umbrella | [MarvinOS-online/MarvinOS](https://github.com/MarvinOS-online/MarvinOS) |
| AIFS | [MarvinOS-online/MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS) |
| ISO | [MarvinOS-online/MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO) |

Rules for the coordinator:

1. **Published source of truth** is pushed `main` on each remote. Unpublished local work is out of scope until it lands on `main`.
2. **This tree is writable.** Edit umbrella docs, contracts, and agent notes here.
3. **Sibling trees are notes-only.** In MarvinOS-AIFS and MarvinOS-ISO, the only file the coordinator may change is that repo’s working-tree `AGENTS.md`.
4. **Sibling agents may leave notes** in this umbrella `AGENTS.md`.
5. **Leave notes in the current working tree**, not by rewriting published `main` copies of sibling files.
6. **[RELEASES.md](RELEASES.md) changes only after AIFS and ISO are both pushed to `main`.**
7. **New sibling repos** are added only when the project owner says so. Then link them from [README.md](README.md).

Public umbrella docs must describe only what someone needs to download, install, update, or join MarvinOS. Do not publish local host names, private IPs, lab checkout paths, or build-machine locations.

## Which repo owns a change

| Task | Repo |
|---|---|
| Files/Chat, File API, indexer, RAG, peer gateway, `marvinos-setup`, offline **consume** | [MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS) |
| Calamares, live-build, auto-setup, offline **staging** | [MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO) |
| Product README, version list, setup contracts | **this umbrella** |

## Ownership rules

1. **AIFS ships the `.deb`.** ISO agents must **not** edit AIFS sources or rebuild/replace the `.deb` unless asked.
2. **ISO pins and stages.** After an AIFS contract change (offline layout, setup exit codes, license paths), bump `MARVINOS_AIFS_RELEASE_TAG` in ISO `config.env` **and** update [RELEASES.md](RELEASES.md).
3. **Neither side silently assumes the other** without documenting consume/stage paths.
4. **Apt stays on AIFS Pages:** `https://marvinos-online.github.io/MarvinOS-AIFS/`

## Before cutting an ISO

1. Read [RELEASES.md](RELEASES.md) current versions.
2. Confirm the AIFS package the ISO will bake is published, or is the intended GitHub Release tag.
3. Restage the offline plant if the consume contract changed.
4. On a finished full install, `llama-server` must be present and embeddings must succeed.

## Deferred product work

Snapshots (Files app + `/boot` archive): plan in MarvinOS-AIFS `docs/plans/snapshot-implementation.md` — **do not implement** until scheduled.

## Published versions (2026-12-19)

- Installer: MarvinOS 0.1 `MarvinOS-0.1-trixie-amd64-20261219-151941.iso`
- Package on that installer: `marvinos-desktop` `2026.12.19.0956`
- Current package updates: `marvinos-desktop` `2026.12.19.1142`
- Apt: `https://marvinos-online.github.io/MarvinOS-AIFS/`
- Web Console: port **8444**. Peer gateway: port **8443**.
