# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.18] - 2026-12-16

### Fixed & Improved
- **Unified Active Main-Conversation Tasks**:
  - `#paneTasks` ("Active Tasks by Conversation") now displays active main-conversation turns (`kind='main_run'`) alongside background sub-agents, persistent terminals, and scheduled follow-ups — showing live stage, completed step counts, active commands, expandable step logs, and one-click Pause (both foreground and background chats), disappearing immediately once finished or paused.
- **True Real-Time, Flicker-Free Task Sync & Tab Counter**:
  - Added SSE-linked debounced refresh + 2s visible-tab live heartbeat, silent background detail refresh, keyed DOM reconciliation that preserves open `<details>` cards without collapsing, and a live `#tabBtnTasks` active count badge (`Tasks · N`).
- **CLI `/tasks` & `/subruns all` Parity**:
  - Added `/tasks` in terminal TUI and Web slash menu using the unified task backend, and fixed `/subruns all` across sessions.

## [1.0.17] - 2026-12-16

### Fixed & Improved
- **Universal Execution Integrity & Anti-Shortcut Safeguards**:
  - Rewrote `AGENT_PROMPT` around five high-signal behavioral principles (*Think Before Acting*, *Simple Implementation with Uncompromised Scope*, *Root-Cause Recovery*, *Surgical Changes*, *Goal-Driven Substantive Verification*) to stop agents from silently shrinking requirements after command errors.
  - Added runtime `turn_integrity` goal anchoring plus a bounded, zero-overhead-when-clean **Post-Failure Delivery Integrity Gate** across Desktop/Web (`Brain`) and CLI (`chat.py`), requiring genuine end-to-end deliverable verification whenever a turn retries after an effectful failure.
- **Transparent Error Badges & Angle-Bracket / CJK File Link Rendering**:
  - Collapsed turn execution traces now preserve amber `!` indicators and `N failed` counts when earlier steps errored, and CommonMark `[text](<local filename>)` links now render cleanly as clickable built-in preview chips.

## [1.0.16] - 2026-12-16

### Fixed & Improved
- **Active-Only Tasks Monitor & `BLOCKED` Zombie Fix**:
  - Restricted `#paneTasks` strictly to active tasks (`RUNNING` sub-agents, active terminals, and `PENDING` follow-ups) grouped by conversation, removing finished `BLOCKED` entries with non-cancelable Stop controls and retiring the redundant `History` sub-drawer.
- **Zero-Clutter Changes Panel Outside Git**:
  - Automatically excludes historical moved/deleted scratch scripts in non-Git workspaces from Changes and telemetry while preserving tracked file deletions in Git repositories.
- **Self-Cleaning `.cache/` Lifecycle & 1-Click Tree Cleanup**:
  - Hides empty `.cache/` folders from the workspace tree, instructs MentiLoop to remove disposable `.cache/` intermediates automatically after deliverable verification, and adds an inline 2-click `Clean` button whenever `.cache` contains files.
- **Dynamic Activity-Based Watchdogs**:
  - Sub-agents and running shell commands (`>= 30s`) now automatically extend their watchdogs on every active turn, model retry backoff, active cognition lease, or live stdout/stderr output (up to a 30-minute safety ceiling), while `remote_ssh` default command timeout rises to `300s`.

## [1.0.15] - 2026-12-16

### Fixed & Improved
- **Purified Changes Panel & Intuitive Per-File Undo**:
  - Excluded `.cache/` and temporary scratch scripts from workspace snapshots, attribution, and the Changes drawer so only real user project files appear — with clickable built-in file preview and direct per-file `Undo` controls replacing the raw `#snapshot_id` Time-Travel table.
- **Conversation-Grouped Interactive Task Monitor**:
  - Grouped background sub-agents, persistent terminals, and scheduled tasks by conversation (current conversation pinned first + one-click Switch), kept completed items collapsed under `History`, and made every task card clickable to inspect full reports/logs or stop active tasks directly (plus CLI `/subruns all`).

## [1.0.14] - 2026-12-15

### Fixed & Improved
- **Native Windows Explorer Reveal & `sandbox:` Preview Resolution**:
  - Fixed the Preview Pane **Open Folder** button silently failing on Windows by using Win32 Shell COM `SHOpenFolderAndSelectItems` (with `ShellExecuteW` `SW_SHOWNORMAL` fallback), exempting `explorer`/`wt` from silent background window suppression, and stripping `sandbox:` file link prefixes.
- **Clean Workspace Root via `.cache/{scripts,assets,previews,tmp}`**:
  - Standardized intermediate scripts, crops, slide previews, and temporary scratch data into `.cache/` subdirectories (keeping user deliverables clean at root) and moved `.cache` collapsed to the bottom of the Workspace File Tree with seamless built-in preview resolution.
- **Collapsed Multi-Step Execution Trace Across Desktop, Web & Mobile `/m`**:
  - Folded multi-step tool chains, terminal sessions, progress notifications, sub-agent polls, and reasoning blocks into one collapsed-by-default single-line execution summary capsule (`Executed N steps ...`) above the clean final Markdown answer, with persisted expand/collapse state across live updates, readable tail-preserving file paths, and enriched tool labels.

## [1.0.13] - 2026-12-15

### Fixed
- **Duplicate Optimistic User Bubble & Stuck Thinking Timer**:
  - Replaced length-based optimistic user eviction (`prevLen`) with `message_id` / `seq > prevMaxSeq` deduplication (`shouldClearOptimisticUser`) across Desktop, Web, and Mobile `/m`, propagated `idempotency_key` and backend `message_id`, and added the IME Enter guard on Mobile `/m`.

## [1.0.12] - 2026-12-15

### Fixed & Improved
- **Headless Background Office COM & GUI Automation**:
  - Updated execution context and agent guidance so Windows Office COM (`PowerPoint Presentations.Add(0)` / `Open(..., 0)` `WithWindow=0`, Word/Excel `Visible=$false` + `DisplayAlerts=0`) and headless browser/document automation run silently in the background without popping up windows or stealing focus.
- **Silent Child Windows & Cross-Platform Spawn Resolution**:
  - Attached `STARTF_USESHOWWINDOW` (`SW_HIDE=0`) in Windows silent subprocess spawning and enabled cross-platform `env['PATH']` resolution in `resolve_executable_for_spawn`.

## [1.0.11] - 2026-12-15

### Fixed
- **Sub-Agent Report Alignment & Windows Archive `O_BINARY` Fix**:
  - Rendered delegated `subrun-report:*` observations cleanly as collapsible `Sub-agent Report` assistant tool cards across Desktop, Web, Mobile `/m`, and CLI instead of leaking raw JSON as fake user bubbles.
  - Fixed a Windows text-mode `os.open` bug (`ARCHIVE_CORRUPT_OR_MISSING` on compressed `.apz` packs containing `0x1A`) that could silently stall `TOOL_BATCH` execution after context checkpointing, and eliminated orphaned `.live_streams` `.tmp` files.

## [1.0.10] - 2026-12-15

### Fixed
- **Paused vs. Thinking vs. Unresponsive Stop Button Fix Across Desktop, Web, Mobile & CLI**:
  - Clicking Stop (`■`) now pauses immediately with zero redundant `PAUSED` event spam, clears active `Thinking...` timers and live streams cleanly, restores the composer Send button, and turns the top status badge into a clickable `Paused · Click to resume` control.

## [1.0.9] - 2026-12-15

### Fixed & Added
- **1-Click Copyable Error Diagnostics (`Copy Error`)**:
  - Exposed scrubbed HTTP status, upstream error code/message, endpoint, model/profile, and retry status in Desktop/Web error banners, Mobile `/m` error banner, and CLI/TUI `/error copy`.
- **Bounded Retry Policy & Immediate 4xx Quota/Client Halting**:
  - Stopped infinite background retries: deterministic HTTP `3xx`/`4xx` errors (`402 Insufficient Balance`, `404 model_not_found`, `400`, `422`, etc.) now stop immediately with clear actionable messages, and genuine transient retries (`5xx`, `429`, `timeout`, `transport`) stop cleanly after a bounded 6-attempt ceiling.

## [1.0.8] - 2026-12-14

### Fixed
- **Desktop & Web Startup Auto-Rearm Parity**:
  - Exposed automatic recovery wakeup and turn-recovery diagnostics directly through the Desktop & Web control daemon RPC boundary so previously size-blocked runs auto-resume immediately on app launch.

## [1.0.7] - 2026-12-14

### Fixed & Improved
- **SSE Framing vs. Assembled Payload Size Accounting**:
  - Measured actual assembled assistant content, reasoning, and tool-call payload bytes instead of raw SSE JSON envelope bytes, eliminating false `response_too_large` aborts on long code generation turns while keeping an anti-DoS wire guard.
- **True Persistent Autonomous Self-Healing & KV-Cache-Safe Recovery Guidance**:
  - Added immediate in-request `stream=False` failover on corrupted SSE frames plus bounded cross-turn automatic recovery (`RETRY_MODEL_http`) for `response_too_large`, `invalid_response`, and malformed tool calls across Windows Desktop, CLI/TUI, and Web Workbench, injecting ephemeral `last_cognition_recovery` chunking facts without busting the prompt KV cache, and auto-waking stalled `BLOCKED_MODEL_response_too_large` runs on startup.
- **Cohesive Multi-Step Assistant Turn Grouping & Clean Copy UX**:
  - Merged consecutive assistant tool steps within a single user turn into one unified assistant turn block with a single bottom action bar, suppressed UI chrome (`✦` / `Copy` / `Regenerate` / `Branch` / `Rewind`) from text selection, updated incremental `after_seq` polling in-place, and upgraded the error banner to display live background auto-recovery progress.

## [1.0.6] - 2026-12-14

### Fixed & Improved
- **Cross-Platform Subprocess Output Decoding, Non-ASCII `.ps1` BOM & >64KB SSE UTF-8 Safety**:
  - Upgraded hybrid UTF-8 / UTF-16 / GB18030 subprocess decoding (`decode_command_bytes` + streaming tail assembly), added `PYTHONIOENCODING=utf-8` / `PYTHONUTF8=1` defaults for child commands and Windows PTY sessions, wrote UTF-8 BOM selectively for non-ASCII Windows PowerShell scripts (`.ps1`/`.psm1`/`.psd1`), and reassembled >64 KB single SSE lines prior to UTF-8 decoding.
- **Full Multi-API & Custom-API Visual Manager + REST/CLI CRUD**:
  - Redesigned the `Models & APIs` manager with a Configured APIs list (`Use`, `Test`, `Edit`, `Clone`, `Delete`), non-destructive `+ Add Custom API` & provider templates (`OpenAI`, `DeepSeek`, `Qwen`, `SiliconFlow`, `OpenRouter`, `Gemini`, `vLLM / SGLang`, `Ollama`), fetched `/models` picker chips, API key visibility toggle, custom context window size, dedicated `/api/desktop/models/*` REST endpoints with key-domain isolation, and CLI `/config list|add|set|use|remove`.

## [1.0.5] - 2026-12-14

### Added & Fixed
- **Surgical Diff-Preview Rewind, Transparent Zlib Snapshot Compression & 256 MB Rolling Quota (`mentiloop.time_travel`, `mentiloop.chat`, `mentiloop.adapters.desktop_ui_html`)**:
  - Added unified line-by-line red/green diff computation (`difflib.unified_diff`), `+added`/`-removed` counts, and conflict tags to `rewind_workspace(..., dry_run=True)` and `#rewindConfirmModal`, paired with per-file selection checkboxes (`files=[...]`) so users can inspect and selectively rewind only desired files.
  - Added automatic pre-rewind undo snapshots (`undo_action_id`) returned by `rewind_workspace` alongside a 1-click `[Undo Rewind]` recovery banner in Desktop UI and `/rewind <undo_action_id>` hint in Terminal TUI.
  - Enabled transparent `MLZ1\x00` `zlib` compression on new deduplicated snapshot blobs (full backwards compatibility with legacy raw blobs), automatic session snapshot reclamation on deletion (`purge_session_snapshots`), and a configurable `256 MB` rolling snapshot disk quota (`_enforce_snapshot_quota_tx`, overridable via `MENTILOOP_SNAPSHOT_QUOTA_MB`).
- **True In-Place Turn Regeneration & Variant Switcher (`mentiloop.time_travel`, `mentiloop.rpc_registry`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.web_console`, `mentiloop.chat`)**:
  - Replaced `ctxForkSession`-based regeneration with `ControlStore.regenerate_session_turn` (`POST /api/desktop/sessions/regenerate` and Terminal TUI `/regenerate` | `/regen`), regenerating answers strictly in-place inside the same conversation without creating duplicate fork entries in the sidebar.
  - Preserved prior answer snapshots on `TURN_REGENERATED` events so `_extract_conversation_items` exposes multi-version `variants` rendered with an interactive `‹ 1 / N ›` switcher pill on assistant turns.
- **Zero-Escape Built-In Multi-Format File Viewer & Linked Left-Sidebar File Tree (`mentiloop.file_preview`, `mentiloop.adapters.web_ui_assets`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`)**:
  - Automatically linkified Windows paths, POSIX paths, `file:///` links, Markdown file links, and workspace filenames in AI responses into clickable `.ap-file-chip` pills.
  - Clicking any file chip or tool file pill highlights and locates the file in the new left-sidebar `[Chats | Files]` workspace tree and opens it **100% inside MentiLoop's built-in Preview Browser Pane** without ever auto-launching external apps (explicit `[External App]` and `[Folder]` controls remain available in the preview toolbar).
  - Built a zero-dependency cross-platform preview engine (`mentiloop/file_preview.py`) supporting interactive 16:9 `.pptx` slide decks (shapes, typography, tables, embedded images), multi-sheet `.xlsx`/`.csv`/`.tsv` tables, `.docx` formatted documents, native PDF / image / audio / video streaming (`/api/desktop/file-raw`), live Markdown/HTML/SVG with Source toggle, line-numbered code (`:line` / `#Lline`), and `.zip` / binary fallbacks with strict credential-path protection.

## [1.0.4] - 2026-12-14

### Fixed
- **Instant Non-Streaming Failover & Autonomous Self-Healing for Empty / Mid-Stream Proxy Responses (`mentiloop.brain`, `mentiloop.response_protocol`, `mentiloop.model_router`, `mentiloop.model_config`, `mentiloop.brain_worker`, `mentiloop.chat`)**:
  - Upgraded `OpenAICompatibleProvider.decide` to switch immediately to `stream=False` (`force_non_stream = empty_stream_hits >= 1`) after `0.35s` on the very next attempt whenever an upstream load-balancing gateway (such as NewAPI / OneAPI / Responses-API proxies) aborts an active `HTTP 200 text/event-stream` channel with `completion_tokens: 0` (`empty_response`) or an inline SSE error envelope (`upstream_sse_error`), allowing upstream gateways to perform clean server-side channel failover without dropping user turns.
  - Raised built-in transport defaults to `timeout = 300.0s` and `max_retries = 5` (`6` total in-request attempts) and preserved `last_err_detail` across retry backoffs for accurate diagnostic telemetry.
  - Mapped residual `empty_response` and `upstream_sse_error` failures across both background `brain_worker` (Desktop GUI, Web Console, background daemon) and interactive Terminal TUI (`chat.py`) onto transient automatic backoff recovery (`RETRY_MODEL_http`) instead of permanently hard-blocking sessions on `BLOCKED_MODEL_invalid_response`.
- **Windows Subprocess `result.json` Settlement & Atomic File-Replace Race Fix (`mentiloop.runner`, `mentiloop.runtime`)**:
  - Fixed `_collect_windows` in `runner.py` so exited child processes whose stdout/stderr pipes have already closed settle directly to `SUCCEEDED` / `FAILED` without writing a transient `status: "UNKNOWN"` frame.
  - Hardened `atomic_json` and `Runtime.inspect` in `runtime.py` with per-PID/thread temporary filenames and bounded `PermissionError` backoff retries on `os.replace` and `read_text`, eliminating Windows NTFS file-lock races against `control_server`'s 30ms action poller.

## [1.0.3] - 2026-12-14

### Added & Fixed
- **Cross-Platform Multi-Terminal & TUI Zero-Interruption Session Switching (`mentiloop.management`, `mentiloop.control_server`, `mentiloop.control_client`, `mentiloop.chat`, `mentiloop.terminal_ui`)**:
  - Upgraded `ManagementProtocol` to PID-scoped multi-client attachment (`attach_foreground`, `unbind_run`, `attached_run_ids`) so multiple terminal windows, SSH tabs, or tmux panes on Linux, macOS, and Windows attach concurrently in the same workspace without `FOREGROUND_ALREADY_ATTACHED`, and exiting one terminal never interrupts any other terminal or background session.
  - Updated terminal TUI `/sessions`, `/switch`, `/new`, and added `/bg` (`Ctrl+B`) to unbind and hand off active sessions (`unbind_chat_run(..., handoff=True)`) instead of calling `end_chat_run`, allowing sessions to continue running in the parallel `BrainSupervisor` worker pool while switching conversations.
  - Added live background status indicators (`bg N running` / `bg N approval`) in the terminal TUI status bar and `[RUNNING]` / `[APPROVAL]` / `[ATTACHED]` badges in `/sessions`.
- **Zero-Flag Cross-Platform `mentiloop web` & Mobile `/m` Session Switching Parity (`mentiloop.cli`, `mentiloop.desktop_app`, `mentiloop.adapters.web_console`)**:
  - Enabled `mentiloop web` out-of-the-box without requiring `--db` or `--control-socket` on Linux, macOS, and Windows (auto-starting `ManagedControl` with 4 parallel background workers and live token streaming).
  - Preserved active background sessions on window close across Linux and macOS (`desktop_app.py`) and added `mobSwitchEpoch` view fencing + per-session `sendingMobileByRun` / `mobileOptimisticByRun` isolation to `/m`.

## [1.0.2] - 2026-12-14

### Added
- **True Multi-Session Parallel Execution & Independent Pop-Out Windows (`mentiloop.execution_policy`, `mentiloop.chat_lifecycle`, `mentiloop.desktop_app`, `mentiloop.adapters.desktop_ui_html`)**:
  - Scaled default background `brain_workers` pool to `4` parallel cognitive workers (configurable `1–16` in Settings -> `Permissions & Safety`) so multiple chat sessions and subagents think, stream tokens, and execute tools concurrently without queuing behind one another.
  - Added epoch-fenced (`viewSwitchEpoch`) lock-free session switching and per-session `sendingByRun` / `optimisticByRun` isolation: switching between chats never interrupts running tasks, never leaks optimistic messages across chats, and never snaps back on late in-flight responses.
  - Added live sidebar background activity indicators (pulsing blue for active background cognition/actions, pulsing amber for background approval requests, emerald green for newly completed background tasks) plus **Open in New Window (`Ctrl+Shift+N`)** to run multiple native windows side-by-side.
  - Updated `_has_busy_agent_run` window-close protection to inspect `is_busy` across all concurrent sessions, automatically minimizing to the Windows System Tray whenever any background chat is still working.

## [1.0.1] - 2026-12-14

### Fixed
- **OpenAI-Compatible / Responses-API Proxy Streaming Compatibility (`mentiloop.brain`, `mentiloop.model_router`)**:
  - Removed unconditional `stream_options: {"include_usage": true}` injection by default during `stream=True` requests so OneAPI / NewAPI / Responses-API translation gateways stream tokens immediately without stalling or returning empty `completion_tokens: 0` SSE streams.
  - Added protocol-driven empty-stream fallback (`force_non_stream=True` on final retry after repeated `empty_response` SSE frames) and raised default `max_retries` to `3`.
- **Desktop Background Worker Live Token Streaming & Accurate Thinking Indicator (`mentiloop.brain_worker`, `mentiloop.brain_supervisor`, `mentiloop.control_server`, `mentiloop.supervision_state`)**:
  - Wired `MENTILOOP_LIVE_STREAM_DIR` and `work['run_id']` from `control_server` / `BrainSupervisor` into `brain_worker` so Desktop GUI streams live assistant tokens and `<think>` reasoning deltas at `45ms` granularity.
  - Exposed live `cognition_active` lease status in `autonomy_health` so the Desktop `"Thinking..."` indicator tracks active cognition accurately across single and multi-step turns.
- **Self-Healing Error Card & In-Place Turn Retry (`mentiloop.adapters.desktop_api`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_ui_html`)**:
  - Matched `BLOCKED_MODEL_*`, `RETRY_MODEL_*`, `CONTEXT_BUDGET_BLOCKED`, and `BUDGET_EXHAUSTED` events in `_detect_unresolved_model_error` and added `POST /api/desktop/rearm` so clicking **Retry** wakes stalled turns in-place without duplicating user messages.

## [1.0.0] - 2026-12-14

### Added
- **Minimalist 3-Layer (L1/L2/L3) Bilingual Desktop Workbench (`mentiloop.adapters.desktop_ui_html`)**:
  - **6-Anchor Distraction-Free L1 Workspace**: Collapsible conversation sidebar (`Ctrl+B`), centered empty-state hero composer transitioning smoothly into a bottom-docked conversation composer, 4-pill glass composer footer (`+` / `Model` / `Mode` / `Context Ring`), hover-only message action bar (`Copy` / `Edit & Resend` / `Regenerate` / `Fork` / `Rewind`), and an on-demand 3-tab right Inspector Drawer (`Changes` / `Activity` / `Preview` + `More` overflow).
  - **Global Command Palette (`Ctrl+K`) & 100% Complete Bilingual Dictionary (`English` / `Chinese`)**: Zero static search clutter in the sidebar, instant fuzzy session & command jump, monochrome 1.5px vector iconography, and complete Dark/Light semantic theming.
  - **Multimodal Vision & Clipboard Screenshot Paste (`Ctrl+V`)**: Paste screenshots directly from the clipboard or drag-and-drop images, PDFs, and source files with live thumbnails, SHA-256 content-addressed staging (`POST /api/desktop/upload-attachment`), and automatic `supports_vision` profile detection.
  - **Live Reasoning (`<think>`) Stream & Flicker-Free Streaming Markdown (`apSplitStreamingFences`)**: Real-time streaming of reasoning tokens (`LiveStreamWriter.append_reasoning`) into collapsible thought cards, plus a stateful line-level code-fence parser supporting unclosed streaming blocks and nested 4-backtick fences without DOM layout jitter.
  - **Safe Time-Travel Rewind Preview (`dry_run`) & Inline Self-Healing Cards**: Conflict-checked file diff confirmation modal before rolling back workspace snapshots, inline bottom-anchored tool approval cards (`Allow Once` / `Switch to Auto` / `Deny`), and actionable inline API error cards (`401` / `429` / timeout / proxy) with 1-click `Open Model Settings` and `Retry`.
- **CLI <-> Desktop Session Unification & Multi-Project Context Pinning**:
  - Automatic discovery and seamless hydration of project-local `<workspace>/.mentiloop-chat` CLI sessions inside the Desktop sidebar, plus per-session workspace binding (`resolve_workspace_for_request`) eliminating cross-project `@`-file, `AGENTS.md`, and `RepoMap` drift.
- **Zero-Trust Loopback Architecture & Native Windows Shell Integration**:
  - Default `127.0.0.1` loopback binding (zero Windows Firewall prompt on startup, zero unintended LAN exposure) paired with an on-demand `0.0.0.0` ticket-enforced LAN Mobile Relay listener when `Mobile QR` is opened and 1-click `Revoke All` device session teardown.
  - Native Windows `Shell_NotifyIconW` System Tray minimize-to-tray when background tasks or daemon persistence are active, single-instance native window restore & focus (`POST /api/desktop/focus-window`), persistent window geometry (`window_bounds.json`), Windows `AppUserModelID` taskbar grouping, and optional `{app}\bin` user `PATH` registration in the `.exe` installer.

### Fixed
- **Windows Proxy, GBK Console Encoding & `.cmd` MCP Spawning**:
  - `mentiloop.brain` and `test_model_connection` now respect Windows system/environment HTTP(S) proxies and explicit per-profile `proxy_url` settings for cloud APIs while automatically bypassing proxies for `127.0.0.1` / `localhost` (`Ollama` / `vLLM`).
  - `decode_command_bytes` decodes UTF-8 first and falls back cleanly to lossless `gb18030` / system ANSI codepages on Windows, eliminating GBK (`CP936`) mojibake in `ping`, `ipconfig`, `dir`, and compiler outputs.
  - `resolve_executable_for_spawn` resolves Windows `.cmd` / `.bat` shims (`npx`, `npm`, `pnpm`, `uvx`) via `shutil.which` without `shell=True`, making Node/Python stdio MCP servers work out-of-the-box on Windows.
  - Fixed C# `MentiLoopLauncher` working directory (`%USERPROFILE%` instead of read-only `Program Files`) and added synchronous `--quit-running` process shutdown hooks in Inno Setup for lock-free in-place Windows `.exe` upgrades.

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
