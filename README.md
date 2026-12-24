# WhatBark Client Releases

Binary distributions for the WhatBark local AI employee connector (`whatbark`).

- Cloud portal: https://whatbark.com
- Setup guide: https://whatbark.com/guide

## Packages

- `whatbark-darwin-arm64.tar.gz`: macOS (Apple Silicon)
- `whatbark-darwin-amd64.tar.gz`: macOS (Intel)
- `whatbark-linux-amd64.tar.gz`: Linux (x86_64)
- `whatbark-linux-arm64.tar.gz`: Linux (ARM64)
- `whatbark-windows-amd64.zip`: Windows (x64)
- `SHA256SUMS.txt`: SHA-256 checksums for all archives

## Quick Start

1. Create a workspace on https://whatbark.com and sign in as Boss.
2. Open `Admin -> Organization`, select AI employees, and click `Reissue tokens` to download the JSON token file.
3. Extract `whatbark` next to the token file and run (interactive terminals automatically offer one-key registration as a persistent background service across macOS `launchd`, Linux `systemd`, and Windows Task Scheduler):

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
