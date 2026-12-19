# MarvinOS release versions

Published versions for people installing or updating MarvinOS.

## Current release

| Field | Value |
|---|---|
| **Product** | MarvinOS 0.1 |
| **Installer image** | `MarvinOS-0.1-trixie-amd64-20261219-151941.iso` |
| **SHA256** | `ed131644fe86a076789412793f80c2dadf87fe30b5a2f066d02fef4f806e2469` |
| **Download** | [Torrent, magnet, and GitHub parts](README.md#download-marvinos-01) · [ISO download guide](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md) · [GitHub stable](https://github.com/MarvinOS-online/MarvinOS-ISO/releases/tag/stable) |
| **Package on that installer** | `marvinos-desktop` `2026.12.19.0956` |
| **Current package updates** | `marvinos-desktop` `2026.12.19.1142` |
| **Update channel** | [MarvinOS apt repository](https://marvinos-online.github.io/MarvinOS-AIFS/) |

The installer image and the later package update are different builds. After first boot, update with:

```bash
sudo apt update
sudo apt upgrade
```

### Current package download

```text
https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/download/v2026.12.19.1142/marvinos-desktop_2026.12.19.1142_amd64.deb
```

Release page: [v2026.12.19.1142](https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/tag/v2026.12.19.1142)

## Earlier published packages

| Package | Release |
|---|---|
| `2026.12.18.1510` | [v2026.12.18.1510](https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/tag/v2026.12.18.1510) |
| `2026.12.12.1114` | [v2026.12.12.1114](https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/tag/v2026.12.12.1114) |
| `2026.12.08.1953` | [v2026.12.08.1953](https://github.com/MarvinOS-online/MarvinOS-AIFS/releases/tag/v2026.12.08.1953) |

## Updates and the installer

| Channel | Purpose |
|---|---|
| **Apt repository** | Day-to-day updates on an installed system |
| **Installer image** | First install or a full reinstall |

Package updates come from the AIFS apt repository, not from this umbrella repository.
