# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0] - 2026-12-12

### Added
- Full-featured Desktop Workbench UI (`mentiloop.adapters.desktop_ui_html` + `mentiloop.adapters.desktop_api`) aligned with Google Antigravity 2.0, Claude Desktop, and ChatGPT Desktop:
  - **Complete Conversation Lifecycle CRUD**: Inline `•••` & right-click context menu for **Pin to Top**, **Rename**, **Fork / Branch**, **Export Markdown / JSON**, **Archive & Restore**, and **Delete Conversation**.
  - **Two-Column 6-Category Settings Center (`Ctrl+,`)**: General & Bilingual UI (`English` / `Chinese` + Dark/Light themes + Background Daemon persistence), Multi-Profile Model Manager with live **`Test Connection`**, Agent Permissions & Safety Hard-Brakes, 2-Tier Persistent Memory CRUD & Project `AGENTS.md` editor, Visual + JSON **MCP Server & Skills Hub**, and Mobile/DingTalk Cross-Device Relay + Windows Shortcuts (`Ctrl+N`, `Ctrl+K`, `Ctrl+B`, `Ctrl+Shift+B`, `Shift+Tab`).
  - **Rich Multi-Modal Composer & Live Telemetry Bar**: `+ Attach` native file picker & drag-and-drop, `@` workspace file mention autocomplete, inline Model Profile & Freedom Mode pills, Side Q&A (`/btw`) toggle, and live `ctx [used / window]` + `KV-Cache %` + 1-click `Compact` bar.
  - **5-Tab Auxiliary Workbench Pane**: **Changes & Rewind** (visual file changes + 1-click Time-Travel pre-action snapshot rollback), **Tasks & Agents** (Subagents, Follow-ups, Persistent Terminals), **Artifacts Canvas** (live sandboxed HTML/SVG preview & code viewer), **50k-File AST RepoMap**, and **Live Trace**.

## [0.3.0] - 2026-12-12

### Added
- Standalone Windows Desktop GUI Installer (`MentiLoop-Setup-0.3.0-x64.exe`) with zero Python installation required, powered by the compiled Cython binary runtime, embedded Python 3.12, native Edge WebView2 windowing, and a windowless Win32 GUI launcher.
- Native `mentiloop desktop` / `mentiloop-desktop` Desktop GUI application launcher (`mentiloop.desktop_app`) with single-instance detection, Windows HiDPI scaling, Explorer `"Open in MentiLoop"` context-menu folder handoff, and silent background subprocess execution (`MENTILOOP_NO_CONSOLE_WINDOW`).
- Visual **Model & API Settings** modal (`API Settings` button + automatic first-launch onboarding) with 1-click presets for OpenAI, DeepSeek, Qwen, and local Ollama plus live hot-reload.
- Visual **Workspace Folder Picker** (`Open Folder` button) backed by native OS folder selection dialogs and live SSE token streaming across switched workspaces.

## [0.2.1] - 2026-12-11

### Added
- Zero-friction first-run onboarding: `mentiloop` now auto-creates a minimal 3-field `~/.config/mentiloop/model.toml` (`base_url`, `model`, `api_key`) with built-in production transport defaults (`timeout = 180s`, `max_retries = 2`, `context_window = 256000`) and opens the interactive chat terminal immediately even before an API key is configured.
- Live `/config` slash command (`/config`, `/config <url> <model> <key>`, `/config url`, `/config model`, `/config key`) and automatic hot-reload whenever `model.toml` is edited externally.

### Fixed
- Deferred alternate-screen activation until `TerminalUI` initializes so startup diagnostics are never erased by alternate-screen teardown, and added native Windows `notepad` `/settings` default plus non-console terminal fallback.
- Streamlined `mentiloop configure` to prompt only for `base_url`, `model`, and hidden `API key`.
- Fixed Windows Winsock socket duplication (`socket.dup()`) in `mentiloop.model_transport` for cancellable model API requests.

## [0.2.0] - 2026-12-11

### Added
- Full native cross-platform runtime support across Linux (`manylinux x86_64`), macOS (`arm64`), and Windows (`win_amd64`) via `mentiloop._platform` (Win32 `LockFileEx` shared/exclusive locks, kernel boot-time anti-PID-reuse identity, loopback+HMAC local IPC, and persistent Windows terminal sessions).
- `mentiloop._entry` subprocess dispatcher enabling all internal daemon, control server, watchdog, worker, and terminal subprocesses to execute seamlessly inside compiled Cython binary wheels.
- Real end-to-end `ManagedControl` + `Runtime` + `tools.py` binary wheel verification across Ubuntu, macOS, and Windows in CI.

### Fixed
- Fixed macOS `AF_UNIX` peer credential verification (`LOCAL_PEERCRED` / `LOCAL_PEERPID`), `sysctl kern.boottime` process identity, and `runner` non-`waitid` reaping.

## [0.1.0] - 2026-12-10

### Added
- Durable SQLite control plane with lease/version fencing (`ControlStore`, `ManagedControl`), crash recovery, and persistent sessions.
- SOTA two-stage context compaction & KV-cache preservation engine (`mentiloop.context_compaction`).
- Large-repository intelligence (`RepoIndex`, `RepoMap`, dependency graph & symbol search) for 50k+ file codebases.
- Minimalist terminal TUI with two-line status bar, collapsible mode selector dropdown, and live progress telemetry.
- Cross-device Web Workbench & Mobile H5 Relay with multi-route QR onboarding, HttpOnly cookie auth, and real-time SSE streaming.
- International open-source governance: Apache-2.0 license, `NOTICE`, 100% REUSE SPDX headers, `CITATION.cff`, and automated CI compliance tests.
