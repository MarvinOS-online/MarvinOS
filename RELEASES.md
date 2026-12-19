# MarvinOS release pin matrix

Single source of truth for **which published ISO image ships which AIFS `.deb`**, which GitHub fallback tag ISO `config.env` uses, and which AIFS Release Pages apt currently serves.

Update this file whenever:

1. AIFS ships a `.deb` that changes setup contracts (exit codes, offline layout, licenses), or
2. ISO cuts a known-good build that should be the default pin, or
3. AIFS publishes a newer Release that Pages apt now serves.

Source of truth for the values below: AIFS `origin/main`, ISO `origin/main`, AIFS GitHub Releases, ISO GitHub `stable`, and Pages apt.

## Current pin

| Field | Value |
|---|---|
| **Product train** | MarvinOS 0.1 / 2026.12.19 |
| **Published ISO** | `MarvinOS-0.1-trixie-amd64-20261219-151941.iso` |
| **ISO SHA256** | `ed131644fe86a076789412793f80c2dadf87fe30b5a2f066d02fef4f806e2469` |
| **ISO download** | [ISO DOWNLOAD.md](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md) · [GitHub stable](https://github.com/MarvinOS-online/MarvinOS-ISO/releases/tag/stable) |
| **AIFS package baked into that ISO** | `marvinos-desktop` `2026.12.19.0956` |
| **ISO `MARVINOS_AIFS_RELEASE_TAG`** | `v2026.12.18.1510` (GitHub fallback when sibling `dist/` is absent) |
| **Latest AIFS Release** | `marvinos-desktop_2026.12.19.1142` / `v2026.12.19.1142` |
| **Apt packages** | `marvinos-desktop` `2026.12.19.1142` (attach every future `.deb` to an AIFS Release) |
| **Offline schema** | `ollama-full-runtime-1` + `nvidia-open` closure (see below) |
| **Apt suite** | Pages `stable` / `main` — [MarvinOS-AIFS apt](https://marvinos-online.github.io/MarvinOS-AIFS/) |

These three AIFS versions are intentionally distinct:

- **ISO bake `2026.12.19.0956`** is what ISO `docs/DOWNLOAD.md` and `e2e-verify-guest.sh` record for the published 0.1 image. That build is not an AIFS GitHub Release.
- **ISO `config.env` pin `v2026.12.18.1510`** is the GitHub fallback for a rebuild that cannot see sibling `dist/`. `prepare-installer.sh` still prefers the newest local `../fitlab-core-main/dist/*.deb`.
- **AIFS Release / Pages apt `2026.12.19.1142`** is the current day-2 upgrade package.

### Latest AIFS Release URL

```text
https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/download/v2026.12.19.1142/marvinos-desktop_2026.12.19.1142_amd64.deb
```

### ISO GitHub fallback Deb URL

```text
https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/download/v2026.12.18.1510/marvinos-desktop_2026.12.18.1510_amd64.deb
```

### Offline schema `ollama-full-runtime-1`

ISO offline plant **must** provide a full Ollama runtime, not a bare binary:

- Preferred: `ollama/ollama-linux-amd64.tar.zst` (or `.tgz` / `.tar.gz`), **or**
- Unpacked: `ollama/bin/ollama` **and** `ollama/lib/ollama/llama-server` (+ CUDA libs under that tree)

Bare `ollama/bin/ollama` alone → setup may exit 0 while embeddings/generate HTTP 500 (`llama-server binary not found`). Guest health: `test -x /usr/local/lib/ollama/llama-server`.

`nvidia/debs/` must contain the `nvidia-open` closure AIFS now treats as usable offline: `nvidia-open_*.deb`, `nvidia-kernel-open-dkms_*.deb`, `firmware-nvidia-gsp_*.deb` or `nvidia-firmware_*.deb`, `nvidia-installer-cleanup_*.deb` or `nvidia-kernel-support_*.deb`, `libcuda1_*.deb` or `libnvidia-compute-*.deb`, and `libxnvctrl0_*.deb`.

Canonical consume paths: AIFS `native/bin/offline-bundle-paths.sh`.  
Staging: ISO `scripts/stage-offline-bundle.sh` (`MARVINOS_OFFLINE_FORCE=1` to restage).

## History

| Product / note | AIFS deb | ISO pin / build | Offline schema |
|---|---|---|---|
| 2026.12.19 — MarvinOS 0.1 ISO; apt 1142 | ISO bake `2026.12.19.0956`; apt `2026.12.19.1142` | ISO `20261219-151941`; `config.env` fallback `v2026.12.18.1510` | `ollama-full-runtime-1` + nvidia-open closure |
| 2026.12.18 — Chat/search UX + sound effects | `2026.12.18.1510` | `v2026.12.18.1510` (config.env) | `ollama-full-runtime-1` |
| 2026.12.17 — Ollama full runtime required | `2026.12.17.1528` | `v2026.12.17.1528` (config.env) | `ollama-full-runtime-1` |
| 2026.12.13 — host-IP / soft LUKS / pip offline | `2026.12.12.2044`+ | pin ≥ 2044 | pre-`ollama-full-runtime-1` (bin-only plant risk) |
| 2026.12.12 — offline Tasks A–E + licenses | `2026.12.12.1728` | pin ≥ 1728 | nvidia/debs + soft Pages apt |

## Apt vs ISO

| Channel | Purpose |
|---|---|
| **GitHub Pages apt** on AIFS | Day-2 `apt upgrade` of every `.deb` published from AIFS Releases; currently `marvinos-desktop` `2026.12.19.1142` |
| **ISO pin / bake** | Reproducible first-boot image; does **not** replace Pages for upgrades |

Do **not** move apt hosting to this umbrella repo.
