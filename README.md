# MarvinOS

MarvinOS is a complete Linux desktop with a private AI assistant built in. It installs from one image, works offline, and keeps your files, search, and answers on machines you control.

A clean install gives you GNOME, ready to use, with the Debian, Flatpak, and Snap software catalogs available. After setup, **MarvinOS Chat** and **MarvinOS Files** can search your documents and answer questions from them.

**Marvin** stands for **Machine-Assisted Response, Virtual Intelligence Neural-Network**.

## Requirements

These are the minimums for a **standalone** MarvinOS computer: the machine that runs the models, the file index, Chat, and Files on its own.

| | Minimum |
|---|---|
| **Graphics** | NVIDIA GPU with **at least 12 GB** of video memory |
| **Display** | **1080p** |
| **Processor** | **6 cores / 12 threads** |
| **Memory** | **16 GB RAM** |
| **Installer** | MarvinOS 0.1 ISO, 64-bit (amd64) |

A computer without that NVIDIA GPU can still install MarvinOS as a **thin client**. It joins a standalone machine on your local network and uses that machine’s models.

## Download MarvinOS 0.1

**Image:** `MarvinOS-0.1-trixie-amd64-20261219-151941.iso`  
**SHA256:** `ed131644fe86a076789412793f80c2dadf87fe30b5a2f066d02fef4f806e2469`

| Download | Link |
|---|---|
| **Torrent file** | [MarvinOS-0.1-trixie-amd64-20261219-151941.iso.torrent](https://github.com/MarvinOS-online/MarvinOS-ISO/raw/main/docs/torrents/MarvinOS-0.1-trixie-amd64-20261219-151941.iso.torrent) |
| **Magnet link** | [Open the MarvinOS ISO magnet](https://marvinos-online.github.io/MarvinOS-ISO/open-iso-magnet.html) |
| **Magnet URI** | [magnet:?xt=urn:btih:2a3905a45695cac2dffb11938ca11c1d1e0ae118&dn=MarvinOS-0.1-trixie-amd64-20261219-151941.iso&tr=udp%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce&tr=udp%3A%2F%2Fopen.tracker.cl%3A1337%2Fannounce&tr=udp%3A%2F%2Ftracker.openbittorrent.com%3A6969%2Fannounce](magnet:?xt=urn:btih:2a3905a45695cac2dffb11938ca11c1d1e0ae118&dn=MarvinOS-0.1-trixie-amd64-20261219-151941.iso&tr=udp%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce&tr=udp%3A%2F%2Fopen.tracker.cl%3A1337%2Fannounce&tr=udp%3A%2F%2Ftracker.openbittorrent.com%3A6969%2Fannounce) |
| **ISO parts** | [GitHub stable release](https://github.com/MarvinOS-online/MarvinOS-ISO/releases/tag/stable) · [direct part files](https://github.com/MarvinOS-online/MarvinOS-ISO/releases/download/stable/) |
| **Join the parts (Linux / macOS)** | [assemble-marvinos-iso.sh](https://github.com/MarvinOS-online/MarvinOS-ISO/raw/main/iso-parts/assemble-marvinos-iso.sh) |
| **Join the parts (Windows)** | [assemble-marvinos-iso.ps1](https://github.com/MarvinOS-online/MarvinOS-ISO/raw/main/iso-parts/assemble-marvinos-iso.ps1) |
| **Full download notes** | [ISO download guide](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md) |

The ISO is about 19 GB. GitHub stores it as ten parts plus a checksum file. Download every `MarvinOS-latest.iso.part*` file and the matching assemble script into one folder, then run:

```bash
chmod +x assemble-marvinos-iso.sh
./assemble-marvinos-iso.sh
```

```powershell
powershell -ExecutionPolicy Bypass -File .\assemble-marvinos-iso.ps1
```

The GitHub checksum file names the rebuilt image `MarvinOS-latest.iso`. That file is the same image as `MarvinOS-0.1-trixie-amd64-20261219-151941.iso`. After a torrent download, check the image with:

```bash
echo 'ed131644fe86a076789412793f80c2dadf87fe30b5a2f066d02fef4f806e2469  MarvinOS-0.1-trixie-amd64-20261219-151941.iso' | sha256sum -c
```

Then follow [Install MarvinOS](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/Install-MarvinOS.md). Leave the USB or DVD inserted until setup finishes. The first boots install drivers and models from that media.

## Why MarvinOS

Most Linux installs give you a desktop and then leave the rest to you: firmware, extra app stores, disk encryption, NVIDIA drivers, and any AI tools. MarvinOS includes those pieces from the start.

### Private by design

MarvinOS is built to run in your home or lab.

- The installer image carries the drivers, models, voices, and AI stack, so a first install can finish offline.
- Chat, Files, search, and answers run on your computer and on MarvinOS machines you pair with it.
- Your files stay on your machines. Indexing and answers use no cloud AI service.
- Disk encryption is on by default. The desktop apps and Web Console stay on your local network unless you choose otherwise.

Keep MarvinOS on your own network. It is meant for home and lab use.

### Ask questions. Get answers from your files.

Open **MarvinOS Chat** and ask MarvinOS about itself:

- “How do I unlock this computer?”
- “Where is the Web Console?”
- “How do I join another MarvinOS machine?”

After the help files are indexed, Chat answers from the guide stored on disk.

Ask about your own work the same way. Chat searches the files you are allowed to read, gathers the facts that matter, and writes one answer. If the answer lives in more than one document, Chat combines those pieces for you.

**MarvinOS Files** uses the same index when you want the matching files themselves: search, duplicates, drive health, and indexing status in one place.

You can also speak a question, hear the answer read aloud, or use a wake word.

### Software, ready on day one

A full desktop install includes:

- The **Debian** software library, including firmware, available through `apt` and GNOME Software
- The **Flatpak** library through Flathub
- The **Snap** library

GNOME Software is the app store for those three catalogs. Chromium is included.

### GNOME, already comfortable

The desktop is GNOME, with the extras people usually add by hand:

- GNOME Tweaks, extensions, Extension Manager, and Dash to Dock
- Everyday accessories for files, archives, disks, logs, and screenshots
- A dark theme, MarvinOS wallpaper, and a finished first login
- Encrypted Btrfs as the default system disk

You can also install a headless system with remote login and no graphical desktop.

### What the AI stack can do

The MarvinOS AI stack is called **AIFS**. It runs as local system services. Models, indexes, and settings live under `/opt/MarvinOS_Data`.

On a standalone machine, AIFS can:

- Run language models locally with Ollama, using the NVIDIA GPU when the driver is ready
- Index files under `/home` that your account can read
- Search by file name, by words in the file, and by meaning
- Answer in Chat from those files, including follow-up questions and spoken replies
- Manage the same index in Files, including duplicates, failed files, drive health, and **Check file system health**
- Turn speech into text and read answers aloud
- Listen for a wake word
- Offer the same tools in a browser at `https://<this-computer>:8444/`
- Let a thin client join a fleet and search across paired MarvinOS machines

Technical notes: the Web Console uses port **8444**. Port **8443** is the peer gateway for fleet join. Full walkthroughs are in the [User Guide](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/MarvinOS-User-Guide.md) and the [AIFS readme](https://github.com/MarvinOS-online/MarvinOS-AIFS/blob/main/readme.MD).

## Install and everyday use

- [Download the ISO](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/DOWNLOAD.md)
- [Install MarvinOS](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/Install-MarvinOS.md)
- [Join a MarvinOS fleet](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/Join-MarvinOS-Fleet.md)
- [MarvinOS User Guide](https://github.com/MarvinOS-online/MarvinOS-ISO/blob/main/docs/user/MarvinOS-User-Guide.md)

After the first install, updates arrive as ordinary system updates from the MarvinOS apt repository:

```bash
sudo apt update
sudo apt upgrade
```

Apt source: [https://marvinos-online.github.io/MarvinOS-AIFS/](https://marvinos-online.github.io/MarvinOS-AIFS/)

## For developers

This GitHub repository is the product map. It records which sibling repo owns each part of MarvinOS, how versions pin together, and where downloads come from. It does not build the desktop package or the installer ISO.

### Repositories

| Repo | Role | Clone / browse |
|---|---|---|
| **This umbrella** | Product README, release pin matrix, shared contracts | [MarvinOS-online/MarvinOS](https://github.com/MarvinOS-online/MarvinOS) |
| **AIFS** | Desktop apps (Files/Chat), native stack, `marvinos-desktop` `.deb`, apt-on-Pages | [MarvinOS-online/MarvinOS-AIFS](https://github.com/MarvinOS-online/MarvinOS-AIFS) |
| **ISO** | Debian Trixie live-build + Calamares; stages the AIFS `.deb` and offline plant | [MarvinOS-online/MarvinOS-ISO](https://github.com/MarvinOS-online/MarvinOS-ISO) |

Future focused apps or components become peer repos under `MarvinOS-online/`, linked from this README.

### Local sibling layout

```text
playland/
  MarvinOS-umbrella/     # this repo (optional local name)
  fitlab-core-main/      # checkout of MarvinOS-AIFS
  MarvinOS/              # checkout of MarvinOS-ISO
```

ISO `config.env` expects AIFS at `../fitlab-core-main` by default.

### Current published train

Pins below follow AIFS `origin/main` and ISO `origin/main`. Detail lives in [RELEASES.md](RELEASES.md).

| Channel | Current published value |
|---|---|
| **ISO image** | MarvinOS 0.1 `MarvinOS-0.1-trixie-amd64-20261219-151941.iso` |
| **ISO download** | [Download MarvinOS 0.1](#download-marvinos-01) |
| **Package baked into that ISO** | `marvinos-desktop` `2026.12.19.0956` |
| **ISO GitHub fallback pin** | `MARVINOS_AIFS_RELEASE_TAG=v2026.12.18.1510` in ISO `config.env` |
| **Latest AIFS Release / Pages apt** | `marvinos-desktop` `2026.12.19.1142` (`v2026.12.19.1142`) |
| **Apt** | `https://marvinos-online.github.io/MarvinOS-AIFS/` |

The ISO bake, the ISO GitHub fallback pin, and day-2 apt are separate channels. After first boot, installed hosts upgrade from AIFS Pages apt.

### How updates work

```text
AIFS Release (.deb attached)
    → GitHub Pages apt tree (stable/main)
    → installed hosts: apt upgrade

ISO first install
    → published MarvinOS 0.1 image (torrent or GitHub split parts)
    → Calamares + baked marvinos-desktop + offline plant
```

- **Ongoing upgrades:** apt from `https://marvinos-online.github.io/MarvinOS-AIFS/`. The `.deb` ships the keyring and `marvinos-aifs.list`. Pages keeps the newest `.deb` of each package name found on any AIFS GitHub Release.
- **First install / reimage:** download the published ISO. Offline blobs are gitignored (~17 GB); stage with `MARVINOS_OFFLINE_FORCE=1 ./scripts/stage-offline-bundle.sh`.
- **ISO rebuild pin:** ISO `prepare-installer.sh` prefers the newest sibling `../fitlab-core-main/dist/*.deb`, then `vendor/marvinos-desktop.deb`, then the GitHub Release tag in `config.env`.

Package-only AIFS install: [MarvinOS-AIFS readme](https://github.com/MarvinOS-online/MarvinOS-AIFS/blob/main/readme.MD).

### Ownership

| Change | Owning repo | Required follow-up |
|---|---|---|
| Stack, desktop apps, setup scripts, offline consume paths | **AIFS** | Ship a new `.deb` and GitHub Release so apt Pages refreshes. If offline layout, setup exit codes, or license paths change, bump the ISO pin in `config.env` and [RELEASES.md](RELEASES.md). |
| Calamares, live-build, auto-setup, offline staging | **ISO** | Pin the AIFS tag and restage the plant when the contract changes. Edit AIFS sources only when asked. |
| Product map, pin matrix, contracts index | **Umbrella** | Update when a release train ships or a new sibling repo appears. |

### Docs for agents

- Umbrella: [AGENTS.md](AGENTS.md)
- AIFS: `AGENTS.md` in MarvinOS-AIFS
- ISO: `AGENTS.md` in MarvinOS-ISO
- Offline consume contract: AIFS `native/bin/offline-bundle-paths.sh`  
  Summary: [contracts/OFFLINE_LAYOUT.md](contracts/OFFLINE_LAYOUT.md)
