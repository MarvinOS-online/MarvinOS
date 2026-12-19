# MarvinOS

Product umbrella for the **MarvinOS** local-AI operating environment.

This repository does **not** build the desktop stack or the installer ISO. It is the map: which sibling repo owns what, how versions pin together, and where apt updates and ISO downloads come from.

## Repositories

| Repo | Role | Clone / browse |
|---|---|---|
| **This umbrella** | Product README, release pin matrix, shared contracts | [MarvinOS-online/MarvinOS](https://github.com/MarvinOS-online/MarvinOS) |
| **AIFS** | Desktop apps (Files/Chat), native stack, `marvinos-desktop` `.deb`, **apt-on-Pages** | [MarvinOS-online/MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS) |
| **ISO** | Debian Trixie live-build + Calamares; stages/pins the AIFS `.deb` + offline plant | [MarvinOS-online/MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO) |

Future focused apps or components become **peer repos** under `MarvinOS-online/`, linked from this README—not stuffed into AIFS or the ISO tree.

## Local sibling layout (developers / agents)

```text
playland/
  MarvinOS-umbrella/     # this repo (optional local name)
  fitlab-core-main/      # checkout of MarvinOS-AIFS
  MarvinOS/              # checkout of MarvinOS-ISO
```

ISO `config.env` expects AIFS at `../fitlab-core-main` by default.

## Current published train

Pins below follow AIFS `origin/main` and ISO `origin/main`. Detail lives in [RELEASES.md](RELEASES.md).

| Channel | Current published value |
|---|---|
| **ISO image** | MarvinOS 0.1 `MarvinOS-0.1-trixie-amd64-20261219-151941.iso` |
| **ISO download** | [ISO DOWNLOAD.md](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md) · [GitHub stable](https://github.com/MarvinOS-online/MarvinOS-ISO/releases/tag/stable) |
| **Package baked into that ISO** | `marvinos-desktop` `2026.12.19.0956` |
| **ISO GitHub fallback pin** | `MARVINOS_AIFS_RELEASE_TAG=v2026.12.18.1510` in ISO `config.env` |
| **Latest AIFS Release / Pages apt** | `marvinos-desktop` `2026.12.19.1142` (`v2026.12.19.1142`) |
| **Apt** | `https://marvinos-online.github.io/MarvinOS-AIFS/` |

The ISO bake, the ISO GitHub fallback pin, and day-2 apt are separate channels. After first boot, installed hosts upgrade from AIFS Pages apt.

## How updates work

```text
AIFS Release (.deb attached)
    → GitHub Pages apt tree (stable/main)
    → installed hosts: apt upgrade

ISO first install
    → published MarvinOS 0.1 image (torrent or GitHub split parts)
    → Calamares + baked marvinos-desktop + offline plant
```

- **Ongoing upgrades** on installed machines: apt from  
  `https://marvinos-online.github.io/MarvinOS-AIFS/`  
  (keyring + `marvinos-aifs.list` ship in the `.deb`). Pages keeps the newest `.deb` of each package name found on any AIFS GitHub Release.
- **First install / reimage**: download the published ISO. Canonical steps, SHA256, torrent, and GitHub parts: ISO [`docs/DOWNLOAD.md`](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md). Offline blobs are **not** in git (~17 GB); stage with `MARVINOS_OFFLINE_FORCE=1 ./scripts/stage-offline-bundle.sh`.
- **ISO rebuild pin**: ISO `prepare-installer.sh` prefers the newest sibling `../fitlab-core-main/dist/*.deb`, then `vendor/marvinos-desktop.deb`, then the GitHub Release tag in `config.env`.

## Install and use

Followable ISO docs:

- [Download the ISO](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md)
- [Install MarvinOS](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/Install-MarvinOS.md)
- [Join a MarvinOS fleet](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/Join-MarvinOS-Fleet.md)
- [MarvinOS User Guide](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/MarvinOS-User-Guide.md)

AIFS install (package-only, apt, or Release `.deb`): [MarvinOS-AIFS readme](https://github.com/MarvinOS-online/MarvinOS-AIFS/blob/main/readme.MD). Web Console is `https://<host>:8444/`; port `8443` is the peer gateway.

## Ownership (do not cross-edit silently)

| Change | Owning repo | Required follow-up |
|---|---|---|
| Stack, desktop apps, setup scripts, offline **consume** paths | **AIFS** | Ship new `.deb` + GitHub Release (apt Pages refreshes). If offline layout / setup exit codes / license paths change → **bump ISO pin** in `config.env` + [RELEASES.md](RELEASES.md). |
| Calamares, live-build, auto-setup, offline **staging** | **ISO** | Pin AIFS tag; restage plant when contract changes. Do not edit AIFS sources unless asked. |
| Product map, pin matrix, contracts index | **Umbrella** | Update when a release train ships or a new sibling repo appears. |

## Docs for agents

- Umbrella: [AGENTS.md](AGENTS.md)
- AIFS: `AGENTS.md` in MarvinOS-AIFS
- ISO: `AGENTS.md` in MarvinOS-ISO
- Offline consume contract (canonical): AIFS `native/bin/offline-bundle-paths.sh`  
  Summary: [contracts/OFFLINE_LAYOUT.md](contracts/OFFLINE_LAYOUT.md)
