# Notes for coding agents (MarvinOS product umbrella)

This repo is **docs-only**: product map, [RELEASES.md](RELEASES.md) pin matrix, and contract indexes. It does not build `.deb`s or ISOs.

## Which repo do I edit?

| Task | Repo |
|---|---|
| Files/Chat, File API, indexer, RAG, peer gateway, `marvinos-setup`, offline **consume** | [MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS) (local: `../fitlab-core-main`) |
| Calamares, live-build, auto-setup, e2e QMP, offline **staging** | [MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO) (local: `../MarvinOS`) |
| Pin matrix, “start here” README, new sibling repo links | **this umbrella** |

## Ownership rules

1. **AIFS ships the `.deb`.** ISO agents must **not** edit AIFS sources or rebuild/replace the `.deb` unless the user asks.
2. **ISO pins and stages.** After an AIFS contract change (offline layout, setup exit codes, license paths), bump `MARVINOS_AIFS_RELEASE_TAG` in ISO `config.env` **and** update [RELEASES.md](RELEASES.md) in this umbrella.
3. **Neither side silently assumes the other** without documenting consume/stage paths.
4. **Apt stays on AIFS Pages** — never relocate the updater to the umbrella or ISO repo.

## Before cutting an ISO

1. Read [RELEASES.md](RELEASES.md) current pin.
2. Confirm AIFS Release asset exists for that tag (or local `fitlab-core-main/dist/` matches).
3. Restage offline plant if schema changed (`MARVINOS_OFFLINE_FORCE=1`).
4. Assert guest `OLLAMA_LLAMA_SERVER=yes` / `test -x /usr/local/lib/ollama/llama-server` when schema is `ollama-full-runtime-1`.

## Deferred product work

Snapshots (Files app + `/boot` archive): plan in AIFS `docs/plans/snapshot-implementation.md` — **do not implement** until scheduled.
