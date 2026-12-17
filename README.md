# MarvinOS

Product umbrella for the **MarvinOS** local-AI operating environment.

This repository does **not** build the desktop stack or the installer ISO. It is the map: which sibling repo owns what, how versions pin together, and where apt updates come from.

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

## How updates work

```text
AIFS Release (.deb)
    → GitHub Pages apt tree (stable/main)
    → installed hosts: apt upgrade marvinos-desktop

AIFS Release (.deb) + offline plant contract
    → ISO prepare-installer pins tag
    → live ISO / Calamares first install
```

- **Ongoing upgrades** on installed machines: apt from  
  `https://marvinos-online.github.io/MarvinOS-AIFS/`  
  (keyring + `marvinos-aifs.list` ship in the `.deb`).
- **First install / reimage**: ISO pins a known-good AIFS Release tag (see [RELEASES.md](RELEASES.md)). Offline blobs are **not** in git (~17 GB); stage with `MARVINOS_OFFLINE_FORCE=1 ./scripts/stage-offline-bundle.sh`.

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
