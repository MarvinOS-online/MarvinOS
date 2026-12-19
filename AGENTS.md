# Notes for coding agents (MarvinOS product umbrella)

This repo is **docs-only**: product map, [RELEASES.md](RELEASES.md) pin matrix, and contract indexes. It does not build `.deb`s or ISOs.

## Coordinator (this umbrella agent)

One agent in this repo coordinates the MarvinOS sibling checkouts. GitHub stays three remotes: [MarvinOS](https://github.com/MarvinOS-online/MarvinOS), [MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS), [MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO). Histories stay separate.

Rules for the coordinator:

1. **Published source of truth** is pushed `origin/main` on each remote. Unpublished local commits and uncommitted lab files are out of scope until they land on `main`.
2. **This tree is writable.** Edit umbrella docs, contracts, and agent notes here.
3. **Sibling trees are notes-only.** In AIFS (`../fitlab-core-main`) and ISO (`../MarvinOS`), the only file the coordinator may change is that repo’s working-tree `AGENTS.md`. Leave notes there for the owning agent. Do not edit AIFS/ISO sources, packaging, pins, installer files, or rebuild their artifacts.
4. **Sibling agents may leave notes** in this umbrella `AGENTS.md`.
5. **Leave notes in the current working tree**, not by checking out or rewriting `origin/main` copies.
6. **[RELEASES.md](RELEASES.md) changes only after AIFS and ISO are both pushed to `main`.** Until then, leave the pin matrix as it is.
7. **New sibling repos** are added only when the user says so. Then link them from [README.md](README.md) and extend this coordinator list.

## Which repo do I edit?

| Task | Repo |
|---|---|
| Files/Chat, File API, indexer, RAG, peer gateway, `marvinos-setup`, offline **consume** | [MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS) (local: `../fitlab-core-main`) |
| Calamares, live-build, auto-setup, e2e QMP, offline **staging** | [MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO) (local: `../MarvinOS`) |
| Pin matrix, “start here” README, new sibling repo links | **this umbrella** |
| Cross-repo coordination notes | Umbrella coordinator writes sibling `AGENTS.md` notes only |

## Ownership rules

1. **AIFS ships the `.deb`.** ISO agents must **not** edit AIFS sources or rebuild/replace the `.deb` unless the user asks.
2. **ISO pins and stages.** After an AIFS contract change (offline layout, setup exit codes, license paths), bump `MARVINOS_AIFS_RELEASE_TAG` in ISO `config.env` **and** update [RELEASES.md](RELEASES.md) in this umbrella.
3. **Neither side silently assumes the other** without documenting consume/stage paths.
4. **Apt stays on AIFS Pages** — never relocate the updater to the umbrella or ISO repo.

## Before cutting an ISO

1. Read [RELEASES.md](RELEASES.md) current pin. Keep ISO bake, ISO `config.env` fallback, and Pages apt as separate fields when they differ.
2. Confirm the AIFS package the ISO will bake is identified. ISO `prepare-installer.sh` prefers newest sibling `../fitlab-core-main/dist/*.deb`, then `vendor/marvinos-desktop.deb`, then the GitHub Release tag in `config.env`.
3. Restage offline plant if schema changed (`MARVINOS_OFFLINE_FORCE=1`). `nvidia/debs/` must satisfy the `nvidia-open` closure in [contracts/OFFLINE_LAYOUT.md](contracts/OFFLINE_LAYOUT.md).
4. Assert guest `OLLAMA_LLAMA_SERVER=yes` / `test -x /usr/local/lib/ollama/llama-server` when schema is `ollama-full-runtime-1`.

## Deferred product work

Snapshots (Files app + `/boot` archive): plan in AIFS `docs/plans/snapshot-implementation.md` — **do not implement** until scheduled.

## Published train (2026-12-19)

AIFS `origin/main` and ISO `origin/main` are both pushed. Umbrella pins now follow those remotes:

- Published ISO: MarvinOS 0.1 `MarvinOS-0.1-trixie-amd64-20261219-151941.iso` ([DOWNLOAD.md](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md), GitHub `stable`).
- Package baked into that ISO: `marvinos-desktop` `2026.12.19.0956` (ISO `docs/DOWNLOAD.md` / `e2e-verify-guest.sh`). That build is not an AIFS GitHub Release.
- ISO `config.env` GitHub fallback: `v2026.12.18.1510`.
- Latest AIFS Release and Pages apt: `marvinos-desktop` `2026.12.19.1142` (`v2026.12.19.1142`).

Installed hosts upgrade from AIFS Pages apt (`https://marvinos-online.github.io/MarvinOS-AIFS/`), not from this umbrella repo.

Apt publishes the newest `.deb` of every package attached to any AIFS GitHub Release. When more MarvinOS Debian packages exist, list them in [RELEASES.md](RELEASES.md) **and** attach each `.deb` to an AIFS Release so Pages can offer them for `apt upgrade`. Umbrella docs alone do not put a package into the apt pool.

AIFS `origin/main` Web Console is port **8444**; port **8443** is the peer gateway.
