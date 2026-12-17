# MarvinOS release pin matrix

Single source of truth for **which ISO release train pins which AIFS `.deb`**, and which offline plant expectations apply.

Update this file whenever:

1. AIFS ships a `.deb` that changes setup contracts (exit codes, offline layout, licenses), or
2. ISO cuts a known-good build that should be the default pin.

## Current pin

| Field | Value |
|---|---|
| **Product train** | 2026.12.17 |
| **AIFS package** | `marvinos-desktop_2026.12.17.1528` |
| **AIFS Release tag** | `v2026.12.17.1528` |
| **ISO `MARVINOS_AIFS_RELEASE_TAG`** | `v2026.12.17.1528` |
| **Offline schema** | `ollama-full-runtime-1` (see below) |
| **Apt suite** | Pages `stable` / `main` — [MarvinOS-AIFS apt](https://marvinos-online.github.io/MarvinOS-AIFS/) |

### Deb URL

```text
https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/download/v2026.12.17.1528/marvinos-desktop_2026.12.17.1528_amd64.deb
```

### Offline schema `ollama-full-runtime-1`

ISO offline plant **must** provide a full Ollama runtime, not a bare binary:

- Preferred: `ollama/ollama-linux-amd64.tar.zst` (or `.tgz` / `.tar.gz`), **or**
- Unpacked: `ollama/bin/ollama` **and** `ollama/lib/ollama/llama-server` (+ CUDA libs under that tree)

Bare `ollama/bin/ollama` alone → setup may exit 0 while embeddings/generate HTTP 500 (`llama-server binary not found`). Guest health: `test -x /usr/local/lib/ollama/llama-server`.

Canonical consume paths: AIFS `native/bin/offline-bundle-paths.sh`.  
Staging: ISO `scripts/stage-offline-bundle.sh` (`MARVINOS_OFFLINE_FORCE=1` to restage).

## History

| Product / note | AIFS deb | ISO pin / build | Offline schema |
|---|---|---|---|
| 2026.12.17 — Ollama full runtime required | `2026.12.17.1528` | `v2026.12.17.1528` (config.env) | `ollama-full-runtime-1` |
| 2026.12.13 — host-IP / soft LUKS / pip offline | `2026.12.12.2044`+ | pin ≥ 2044 | pre-`ollama-full-runtime-1` (bin-only plant risk) |
| 2026.12.12 — offline Tasks A–E + licenses | `2026.12.12.1728` | pin ≥ 1728 | nvidia/debs + soft Pages apt |

## Apt vs ISO

| Channel | Purpose |
|---|---|
| **GitHub Pages apt** on AIFS | Day-2 `apt upgrade marvinos-desktop` on installed hosts |
| **ISO pin** | Reproducible first-boot image; does **not** replace Pages for upgrades |

Do **not** move apt hosting to this umbrella repo.
