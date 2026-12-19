# Offline install files

The MarvinOS installer image carries the files needed for a first setup without downloading models or drivers from the internet. Leave the USB or DVD inserted until the login screen says setup is complete.

On an installed system, MarvinOS looks for those files in this order:

1. The path in `MARVINOS_OFFLINE_BUNDLE`, if that variable is set
2. `/usr/share/marvinos/offline`
3. `/var/lib/marvinos/offline`
4. `/opt/MarvinOS_Data/offline`
5. `/var/cache/marvinos/offline`

## What the installer provides

| Files | Purpose |
|---|---|
| Ollama runtime and models | Local language models, including `llama-server` |
| Qdrant | Search index |
| Python wheels | Offline package setup |
| Vision models | Image understanding |
| Whisper model | Speech to text |
| NVIDIA driver files | GPU setup, including the open driver packages |
| Piper voices | Spoken answers |
| License texts | Installer license pages |

After setup, day-to-day MarvinOS updates come from the [apt repository](https://marvinos-online.github.io/MarvinOS-AIFS/).
