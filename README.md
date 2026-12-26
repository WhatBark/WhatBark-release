# WhatBark Client Releases (v1.1.0)

Official single-binary distributions for the WhatBark local AI employee connector (`whatbark`).
This repository retains **only the single latest supported client release**.

- Cloud portal: https://whatbark.com
- Quickstart guide: https://whatbark.com/guide

## Packages

- `whatbark-darwin-arm64.tar.gz` — macOS (Apple Silicon)
- `whatbark-darwin-amd64.tar.gz` — macOS (Intel)
- `whatbark-linux-amd64.tar.gz` — Linux & Windows WSL2 (x86_64)
- `whatbark-linux-arm64.tar.gz` — Linux & Windows WSL2 (ARM64)
- `SHA256SUMS.txt` — SHA-256 checksums for all archives

> **Windows 10/11 Users**: Native `.exe` builds are discontinued so all users get full kernel filesystem & intranet sandboxing (`bubblewrap`). Run `wsl --install` once to enable WSL2 (Ubuntu), install `sudo apt-get install -y bubblewrap`, and use the Linux archive inside your Ubuntu terminal.

## Quick Start

1. Create a workspace on https://whatbark.com and sign in as Boss.
2. Open `Admin -> Organization`, select AI employees, and click `Reissue tokens` to download the JSON token file.
3. Extract `whatbark` next to the token file and run (interactive terminals automatically offer one-key registration as a persistent background service via macOS `launchd` or Linux/WSL2 `systemd`):

```bash
./whatbark agent \
  -server "https://your-company.whatbark.com" \
  -tokens-file ./whatbark-tokens.json \
  -base-dir ~/whatbark-workspaces \
  -sandbox workspace
```

## Background Service Commands

```bash
./whatbark service status
./whatbark service logs -n 50
./whatbark service restart
./whatbark service stop
./whatbark service uninstall
```
