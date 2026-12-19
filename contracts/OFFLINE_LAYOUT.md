# Offline plant layout (contract index)

**Canonical consume implementation:**  
[MarvinOS-AIFS `native/bin/offline-bundle-paths.sh`](https://github.com/MarvinOS-online/MarvinOS-AIFS/blob/main/native/bin/offline-bundle-paths.sh)

**Canonical staging implementation:**  
[MarvinOS-ISO `scripts/stage-offline-bundle.sh`](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/scripts/stage-offline-bundle.sh)

ISO agents stage; AIFS agents consume. Both must match. Schema bumps are recorded in [../RELEASES.md](../RELEASES.md).

## Search roots (consume order)

1. `$MARVINOS_OFFLINE_BUNDLE`
2. `/usr/share/marvinos/offline`
3. `/var/lib/marvinos/offline`
4. `$MARVINOS_DATA_ROOT/offline` (default `/opt/MarvinOS_Data/offline`)
5. `/var/cache/marvinos/offline`

## Required layout (summary)

| Path | Requirement |
|---|---|
| `ollama/` | **Full runtime:** `ollama-linux-amd64.tar.zst` (preferred) **or** `bin/ollama` + `lib/ollama/llama-server`. Bare bin is invalid (schema `ollama-full-runtime-1`). Models under `ollama/models/`. |
| `qdrant/` | Binary or upstream tarball |
| `pip-wheels/` | Wheels (exact dirname; include setuptools/wheel/build for sdists) |
| `vision/` | YuNet / SFace / CLIP ONNX |
| `whisper/` | `models--Systran--faster-whisper-small/` HF cache tree |
| `nvidia/` | Proprietary `.run` for Maxwell/Pascal/Volta, plus `nvidia/debs/` |
| `nvidia/debs/` | Usable `nvidia-open` closure: `nvidia-open_*.deb`, `nvidia-kernel-open-dkms_*.deb`, `firmware-nvidia-gsp_*.deb` or `nvidia-firmware_*.deb`, `nvidia-installer-cleanup_*.deb` or `nvidia-kernel-support_*.deb`, `libcuda1_*.deb` or `libnvidia-compute-*.deb`, `libxnvctrl0_*.deb`. Optional `cuda-keyring_*.deb`. |
| `piper/` | Voices (also mirrored under DATA_ROOT) |
| `licenses/` | AGPL, AS-IS, NVIDIA Driver + CUDA/cuDNN EULAs, notices |

Also searched for nvidia debs: `/var/cache/marvinos/nvidia/debs/`.

## Git policy

Offline plant trees (`vendor/offline/`, `config/includes.binary/marvinos-offline/`) are **gitignored** in MarvinOS-ISO (~17 GB). Stage at build time; never commit blobs into the umbrella or ISO git history.

## Apt

Installed-host upgrades use AIFS GitHub Pages apt — not this contract and not the umbrella repo.
