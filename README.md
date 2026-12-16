<div align="center">

# MentiLoop

**A Persistent, Cross-Device Autonomous Coding Agent with a Durable SQLite Control Plane, Two-Stage KV-Cache Compaction, and 50k-File Code Intelligence**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Windows Installer](https://img.shields.io/badge/Windows_Desktop-.exe_Installer-0078D4.svg)](https://github.com/Zane-L/MentiLoop-Releases/releases/latest)
[![PyPI](https://img.shields.io/badge/PyPI-pip_install_mentiloop-3776AB.svg)](https://pypi.org/project/mentiloop/)
[![UI](https://img.shields.io/badge/UI-Desktop_GUI_%2B_Terminal_%2B_Mobile_PWA-10b981.svg)](#cross-device-relay-terminal--web--mobile-pwa)

</div>

---

## Why MentiLoop?

Most CLI coding agents live inside a single ephemeral foreground process — close your laptop lid, drop an SSH connection, or walk away from your desk, and the session stalls.

**MentiLoop** decouples the **Brain (Agent loop)** from any single UI viewport using an **ACID SQLite Control Plane** with explicit lease fencing (`owner/epoch/version`), durable message queues, pre-action snapshots, and real-time multi-device streaming.

```mermaid
flowchart LR
    U1["Minimalist Terminal TUI"] <-->|"SSE / Unix Socket"| C["SQLite Control Plane (Leases & Durable Inbox)"]
    U2["Desktop Web Workbench"] <-->|"Live Stream + Approvals"| C
    U3["Mobile PWA / QR Relay (30-Day Session)"] <-->|"Auto-Follow Desktop Focus"| C
    C <--> B["Cognition & Brain Worker (Two-Stage Compaction)"]
    B <--> T["In-Process Fast Tools (<5ms) + 2GB mmap + 50k RepoMap"]
    B <--> S["Time-Travel Snapshots (/rewind /fork) & Sandboxed Exec"]
```

---

## Key Capabilities & Benchmarks

| Dimension | MentiLoop | Typical CLI Agents |
|---|---|---|
| **Session Continuity** | **Durable background daemon & inbox** — close terminal, task keeps running; auto-reattaches seamlessly | Dies or suspends on terminal/SSH exit |
| **Cross-Device Handoff** | **Terminal + Desktop Web + Mobile QR / PWA** (30-day persistent cookie, auto-follows active terminal) | Desktop terminal only |
| **KV-Cache & Compaction** | **Zero-touch `<75%`** + **Stage-1 Zero-LLM tool masking (`75%–85%`)** + **Stage-2 5-slot handoff `/compact` (`>=85%`)** | Frequent full-history re-summarization or naive sliding truncation |
| **Large Repo Performance** | **50,000-file AST RepoMap**, **2 GB streaming `mmap` atomic edits**, **`<5ms` in-process R/W fast path**, AST `impacted_tests` | Spawns slow subprocesses per read/search |
| **Safety & Time Travel** | **Pre-action `/rewind` snapshots**, **`/fork` branching**, **`/btw` cache-clean Q&A**, **`Plan / Balanced / Auto`** mode switcher | Coarse or all-or-nothing permissions |

---

## Signature Highlights

### 1. Minimalist Terminal Workbench
- Distraction-free alternate-screen UI with Markdown, syntax-highlighted code fences, and red/green diff rendering.
- **2-line status bar**:
  - Line 1: Compact working directory + live Git branch (`~/repo (main)`) + anomaly-only badges.
  - Line 2: Left-to-right status (`● ready | gpt-6-luna | ctx [5.3k/256k]`) + **collapsible clickable mode dropdown (`[Auto ▴]`)** in the bottom-right corner (`Plan` / `Balanced` / `Auto`, also cyclable via `Shift+Tab`).
- Clean copy-friendly assistant gutter (`✦ ` on first line + clean 4-space continuation — zero box/pipe clutter when copying snippets).

### 2. Cross-Device Relay (Terminal + Web + Mobile PWA)
Run `/mobile` or `/web` at any time:
- Opens a local Web Workbench with Markdown rendering, paired collapsible tool cards, slash command menu, and live token streaming (`50ms` named SSE without SQLite bloat).
- Generates an in-terminal **QR code** (public tunnel + LAN direct routes) that saves a **30-day persistent Mobile PWA session** with automatic desktop focus tracking — step away from your desk and keep approving actions or steering runs from your phone.

### 3. SOTA Two-Stage Context Compaction & KV-Cache Governance
Built to minimize cost, latency, and long-horizon amnesia:
- **Zero-Touch Append-Only (`< 75%` budget)**: Never mutates prefix history during normal turns, maximizing Prompt Prefix Cache hits (~5.3k lightweight core tool startup).
- **Stage 1 — Zero-LLM Observation Masking (`75%–85%`)**: Replaces bulky older `tool` outputs with compact retrievable stubs (`0` LLM cost) while keeping human directives, recent 4 observations, and required indexes verbatim.
- **Stage 2 — Tail-Preserving Structured Handoff (`>= 85%` or `/compact [focus]`)**: Locks tool-call group boundaries safely, preserves recent turns verbatim, and persists a 5-section structured checkpoint (`Goals & Constraints`, `Modified Files & Decisions`, `Verified Facts`, `Progress & Next Steps`, `Key References`) with automatic deterministic fallback if offline.
- **3-Layer Anti-Amnesia**: Pinned Human Directives + SQLite FTS5 long-term memory with code-hash staleness checks (`fresh` / `stale`) + durable task/commitment ledgers.

### 4. Built for Massive Codebases
- **In-Process Fast Paths (`<5ms`)**: Audited read/edit/search execution in-process without shell startup overhead.
- **Streaming `mmap` Editing**: Atomic spliced edits up to **2 GB** files with minimal RAM footprint.
- **Repo Intelligence**: 50,000-file symbol `RepoMap` (`/repomap`) and AST reverse-import test selection (`/impacted`).

### 5. Time Travel & Enterprise Guardrails
- `/rewind`: Instantly roll back workspace files to any pre-action snapshot (`action_file_snapshots`).
- `/fork [SEQ]`: Branch an independent experiment without polluting the main session.
- `/btw <question>`: Side-channel read-only Q&A against current context with **zero KV-cache disruption**.
- Freedom modes (**`Plan`** read-only / **`Balanced`** gated / **`Auto`** autonomous), cost & action hard brakes, and sandboxed isolation.

---

## Quick Start

### Option A: Windows Desktop App (`.exe` — No Python Required)

1. Download **`MentiLoop-Setup-1.0.21-x64.exe`** from [**GitHub Releases**](https://github.com/Zane-L/MentiLoop-Releases/releases/latest) and run the installer.
2. Double-click **MentiLoop** on your Desktop (or right-click any project folder in Windows Explorer and choose **Open in MentiLoop**).
3. On first launch, choose a 1-click preset (**OpenAI**, **DeepSeek**, **Qwen**, or **Local Ollama**) in the 30-second quick-setup card, paste your API key (or click **Start Immediately** for local Ollama), and start building in the **Minimalist 3-Layer Bilingual Workbench** (`Ctrl+K` command palette, `Ctrl+V` screenshot paste, live `<think>` reasoning stream, safe `/rewind` preview, and system-tray background execution)!

---

### Option B: Python CLI & Terminal TUI (`pip` — Windows, macOS, Linux)

#### 1. Install

```bash
pip install -U mentiloop
```

#### 2. Launch Interactive Terminal TUI (or Desktop GUI)

```bash
mentiloop           # Opens the minimalist Terminal TUI directly
mentiloop desktop   # Opens the Desktop GUI window
```

On first launch, MentiLoop automatically creates `~/.config/mentiloop/model.toml` with built-in transport defaults (`timeout = 300s`, `context_window = 256000`) and opens the chat terminal immediately. You only ever set **3 fields** — either by editing `~/.config/mentiloop/model.toml` directly (auto-reloaded live without restarting):

```toml
base_url = "https://api.openai.com/v1" # or DeepSeek / Qwen / Claude proxy / Ollama / vLLM
model = "gpt-4o"
api_key = "sk-..."
```

or right inside the MentiLoop chat terminal:

```text
/config https://api.openai.com/v1 gpt-4o sk-...
```

---

## Essential Slash Commands

| Command | Description |
|---|---|
| `/mobile` / `/qr` | Display QR code & 30-day persistent Mobile PWA relay link |
| `/web` | Open desktop Web Workbench in browser |
| `/compact [focus \| micro]` | Run Stage-2 structured context handoff or preview Stage-1 observation masking |
| `/mode [plan \| balanced \| autonomous]` | Switch freedom/approval mode (or click `[Auto ▴]` in bottom-right corner) |
| `/repomap [query]` | Inspect AST symbol map across large repositories |
| `/impacted <files...>` | Identify test files affected by your changes |
| `/rewind` / `/fork` / `/btw` | Snapshot rollback, session branching, or cache-clean side Q&A |
| `/health` / `/trace` | Inspect context pressure, KV-cache hit rate, and turn latency |

---

## License & Attribution

Licensed under the **Apache License, Version 2.0** — see [LICENSE](./LICENSE) and [NOTICE](./NOTICE).

All redistributions and derivative works must preserve the copyright notices and `NOTICE` attribution file in accordance with Section 4(d) of the Apache License 2.0.
