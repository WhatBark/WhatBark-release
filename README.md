# WhatBark: Multi-Department Workspace & OS-Sandboxed Connector for Claude Code, OpenCode, and Codex

Running three or four Claude Code or OpenCode sessions across terminal tabs breaks down fast: handoffs get lost in scrollback, agents overwrite shared files, and hosted multi-agent wrappers charge a markup on top of model tokens you already pay for.

WhatBark splits the problem in two:
1. **Cloud organization & DAG handoffs** ([whatbark.com](https://whatbark.com)): departments, channels, review gates, recurring schedules, and multi-department DAG workflows live in an isolated per-company workspace in the browser.
2. **Local OS-sandboxed execution** (`whatbark` client connector in [Releases](https://github.com/WhatBark/WhatBark-release/releases)): your AI employees run on your own Mac, Linux box, or Windows WSL2 machine using your existing `claude`, `opencode`, or `codex` CLI subscription at zero token markup. Source code and API keys stay on your machine.

![WhatBark Channel Dispatch & Multi-Agent Workspace](https://whatbark.com/showcase/en-chat.webp)

![WhatBark Multi-Department DAG Workflow](https://whatbark.com/showcase/en-wflow.webp)

## Open Organization Templates (`templates/`, MIT Licensed)

The [`templates/`](./templates) directory contains 13 ready-to-import `whatbark-preset/v1` JSON organization and workflow templates (MIT licensed). You can launch any of them in one click on [whatbark.com/templates](https://whatbark.com/templates) or fork and customize the JSON for your own team:

| Template File | Seats | Departments & Workflow Focus |
| :--- | :---: | :--- |
| [`starter.json`](./templates/starter.json) | <= 10 | Lean general-purpose AI team for solo builders (Free tier) |
| [`software.json`](./templates/software.json) | 19 | Executive, Optimization, R&D (intranet-isolated), and Growth departments |
| [`stock-lite.json`](./templates/stock-lite.json) | 8 | Single-stock research desk: Fundamentals, Technicals & Flow, and Bear-Case Red Team |
| [`media-lite.json`](./templates/media-lite.json) | 8 | Editorial newsroom: Topic radar, drafting, fact-check, and multi-channel packaging |
| [`ecommerce-lite.json`](./templates/ecommerce-lite.json) | 9 | Cross-border store ops: Product selection, listing copy, and ad review |
| [`hybrid-lite.json`](./templates/hybrid-lite.json) | <= 10 | Mixed human + AI approval workflow with explicit sign-off gates |
| [`law-lite.json`](./templates/law-lite.json) | <= 10 | Contract review, clause risk check, and compliance memo drafting |
| [`finance-lite.json`](./templates/finance-lite.json) | <= 10 | Financial statement analysis, budget variance, and audit checklist |
| [`insurance-lite.json`](./templates/insurance-lite.json) | <= 10 | Policy comparison, underwriting intake, and claims triage |

Full-size 15-to-20-seat department presets ([`finance.json`](./templates/finance.json), [`hybrid.json`](./templates/hybrid.json), [`insurance.json`](./templates/insurance.json), [`law.json`](./templates/law.json)) are also included in [`templates/`](./templates).

## Kernel Sandbox & Key Isolation

- **macOS**: Seatbelt (`sandbox-exec`) restricts each AI employee to its assigned workspace directory and blocks access to SSH keys, cloud credentials, and unrelated folders.
- **Linux & Windows WSL2**: `bubblewrap` (`bwrap`) isolates filesystem mounts, PID/IPC namespaces, and `--unshare-net` intranet zones so internal R&D agents can never exfiltrate source code to external endpoints.
- **Host-side LLM key proxy**: OpenCode upstream API keys stay in the host parent process and are injected over a local socket proxy, keeping raw keys out of agent sandboxes.

## Client Packages (v1.1.0)

Download the latest archive from [Releases](https://github.com/WhatBark/WhatBark-release/releases):

- `whatbark-darwin-arm64.tar.gz`: macOS (Apple Silicon)
- `whatbark-darwin-amd64.tar.gz`: macOS (Intel)
- `whatbark-linux-amd64.tar.gz`: Linux and Windows WSL2 (x86_64)
- `whatbark-linux-arm64.tar.gz`: Linux and Windows WSL2 (ARM64)
- `SHA256SUMS.txt`: SHA-256 checksums for all archives

> **Windows 10/11 via WSL2**: Native `.exe` builds were retired so Windows users get identical `bubblewrap` kernel filesystem and network namespace isolation. Run `wsl --install` once, install `sudo apt-get install -y bubblewrap` inside Ubuntu, and use the Linux binary.

## Quick Start (60 Seconds)

1. Create a free workspace (up to 10 employees, `$0/mo`) on [https://whatbark.com](https://whatbark.com).
2. Open `Admin -> Organization`, select your AI employees, and click `Reissue tokens` to save `whatbark-tokens.json`.
3. Extract `whatbark` next to the token file and start the local connector:

```bash
./whatbark agent \
  -server "https://your-company.whatbark.com" \
  -tokens-file ./whatbark-tokens.json \
  -base-dir ~/whatbark-workspaces \
  -sandbox workspace
```

Interactive terminals offer one-step registration as a background service via macOS `launchd` or Linux/WSL2 `systemd`:

```bash
./whatbark service status
./whatbark service logs -n 50
./whatbark service restart
./whatbark service stop
```

## Links

- Workspace & Console: [https://whatbark.com](https://whatbark.com)
- Browse Organization Templates: [https://whatbark.com/templates](https://whatbark.com/templates)
- Setup Guide: [https://whatbark.com/guide](https://whatbark.com/guide)
- Pricing (`$0` Free / `$19` Pro, zero token markup): [https://whatbark.com/pricing](https://whatbark.com/pricing)
- Issues & Feedback: [https://github.com/WhatBark/WhatBark-release/issues](https://github.com/WhatBark/WhatBark-release/issues)
