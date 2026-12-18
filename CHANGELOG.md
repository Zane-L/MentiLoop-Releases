# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.30] - 2026-12-18

### Fixed & Improved
- **Mobile `/m` Sync Fix & 4G Weak-Network Hardening (`mentiloop.adapters.web_console`, `mentiloop.public_tunnel`)**:
  - Fixed `renderChat(items, forceScroll = false)` parameter omission that caused Mobile `/m` to throw on sync and lock `#statusBadge` on `Reconnecting`.
  - Added `mobEs.onerror` automatic SSE reconnect, `12s` `AbortController` timeouts, separated HTTP status diagnostics (`Tunnel Offline` / `Auth Expired` / `Reconnecting`), adaptive `3s`/`12s` fallback polling, `X-Accel-Buffering: no`, faster SSH keepalives, and supervised `PublicTunnelManager` auto-reconnect after mid-session drops.

## [1.0.29] - 2026-12-18

### Fixed & Improved
- **Streamed Output Preservation & Refined Delivery Self-Audit (`mentiloop.chat_lifecycle`, `mentiloop.adapters.web_console`, `mentiloop.chat`)**:
  - Preserved streamed assistant prose on `audit-draft:*` turns across Desktop/Web/Mobile/CLI instead of clearing it during `Delivery Self-Audit`, and gated `post_failure_recovery_audit` on actual file modifications, write-tool usage, or significant payload shrink (`> 25%`) rather than benign read-only fallbacks.
- **Sticky Auto-Follow Scroll During Live Streaming (`mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Replaced brittle bottom pixel thresholds with an explicit `deskAutoFollow`/`mobAutoFollow` state machine + `overflow-anchor: none` so scrolling up at any time while streaming stays locked at the reader's position instead of jumping back to the bottom.

## [1.0.28] - 2026-12-17

### Fixed & Improved
- **Fast-Command Grace Window for Reactive Background Detachment (`mentiloop.background_journal`)**:
  - Added a `1.0s` grace window before pending mid-run messages automatically detach running commands into background, keeping fast commands synchronous while preserving instant non-blocking background detachment for long-running jobs.

## [1.0.27] - 2026-12-17

### Fixed & Improved
- **OS-Level Desktop Single-Instance Startup Lock (`mentiloop.desktop_app`)**:
  - Added an OS-backed exclusive startup lock (`desktop_gui.lock`) before launching background services so repeated launches during cold start wait and focus the primary window instead of opening duplicate desktop instances.
- **Non-Blocking Background Command Execution & Step-Boundary Natural Interaction (Schema v59)**:
  - Long-running `run_command` processes can now hand off gracefully to `detached_actions` (`RUNNING_IN_BACKGROUND`) when `wait_seconds` elapses or a mid-run user message (`delivery_mode='step'`) arrives, allowing live progress Q&A in the same conversation window without interrupting background execution and waking the agent automatically when the command completes.

## [1.0.26] - 2026-12-17

### Fixed & Improved
- **Sleek Docked Queued-Messages Tray & Icon-Only Steer Controls (`mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Aligned the queued-messages tray cleanly with the top edge of the composer card as a compact, centered single-row docked drawer without a verbose header.
  - Replaced verbose text buttons on queued rows and inline steer controls with minimalist SVG icon buttons (clock/index lead, lightning steer-now icon, close-`x` cancel icon) and hover tooltips across Desktop, Web, and Mobile `/m`.

## [1.0.25] - 2026-12-17

### Fixed & Improved
- **Tiered Mid-Run Message Delivery (`queue` vs `steer`) Across Desktop, Web, Mobile `/m`, and CLI (`mentiloop.migrations.v58`, `mentiloop.message_queue`, `mentiloop.cognition_domain`, `mentiloop.background_journal`, `mentiloop.control`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`, `mentiloop.chat`)**:
  - Upgraded `control.db` to Schema v58 adding `delivery_mode` (`queue` vs `steer`) to `user_messages`. Sending a message while the agent is actively executing now defaults to **Queue (`queue`)**, holding follow-ups FIFO until the active turn completes without preempting ongoing steps.
  - Added explicit **Live Steer (`steer`)** controls (`Steer Now` / `Alt+Enter` on Desktop & Web, `Steer` on Mobile `/m`, `/queue` & `/steer` in CLI) plus a queued-messages bar above the composer with 1-click promote and cancel actions.
- **Non-Destructive Partial Assistant Output Preservation on Steer Preemption (`mentiloop.live_stream`, `mentiloop.control_server`, `mentiloop.brain_worker`, `mentiloop.cognition_domain`)**:
  - Preserved already-streamed partial assistant prose into `model_messages` (`record_partial_assistant_output`) before releasing live stream state whenever a mid-run live steer interrupts generation.
- **Mainland China-First Web Search Cascading (`mentiloop.web_tools`, `mentiloop.tool_catalog`, `mentiloop.tools`, `mentiloop.agent_prompt`)**:
  - Defaulted `web_search` to `region="cn"` with `cn.bing.com` (`zh-CN`), Baidu HTML, and 360 Search HTML cascading and domestic source prioritization while retaining optional `region="global"` and `web.toml` overrides.

## [1.0.24] - 2026-12-17

### Fixed & Improved
- **Multi-Provider 4G/5G Public Tunnel Failover & Permanent Named Tunnel Support (`mentiloop.public_tunnel`, `mentiloop.mobile_state`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.mobile_bridge`, `mentiloop.chat`)**:
  - Upgraded `PublicTunnelManager` into an open-set cascading provider controller (`cloudflare_quick`, OS-native `localhost.run` SSH reverse HTTPS with CloudEvents JSON parsing + live domain rotation tracking, `cloudflare_named` permanent token tunnels, and `custom_cmd` `{port}` commands) with automatic 300s rate-limit cooldown failover when Cloudflare `api.trycloudflare.com` returns HTTP `429` or EOF.
  - Added provider switching (`POST /api/mobile/tunnel` with `provider` & `force_restart`), accurate `is_ephemeral` tracking in `GET /api/mobile/reentry`, Desktop QR modal `[Switch Provider]` & `[Fixed Tunnel Settings]` controls, redacted Settings Center fields for `tunnel_provider` / `cloudflare_tunnel_token` / `custom_tunnel_command`, and TUI `/mobile public [ssh|cloudflare|auto]`.

## [1.0.23] - 2026-12-16

### Fixed & Improved
- **Persistent User-Intent Collapsible Folds & Inner Scroll Preservation (`mentiloop.adapters.web_ui_assets`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Unified `apBindPersistentDetails`, `apUpdateStreamingMarkdown`, `apSnapshotInnerScroll` / `apRestoreInnerScroll`, and content-anchored keys (`call_id` / session-stable `foldKey`) across all 4 collapsible UI widgets (`.ap-exec-fold`, `.ap-tool-group`, `.ap-tool-card`, `.ap-think-block`), preserving manual expand/collapse state across SSE streaming, read-group formation (`1 -> 2+` items), active phase splits, and turn refreshes without resetting inner scroll positions.
- **Mobile `/m` Zero-Rescan Device Re-entry, Bilingual UI & Auto-Resume LAN Relay (`mentiloop.adapters.web_console`, `mentiloop.desktop_app`)**:
  - Added revocable 30-day device re-entry keys (`mobile_devices.json`, `GET /api/mobile/reentry`, `GET /m?k=...`, and dynamic `GET /manifest.webmanifest?k=...`), eliminating `401` failures on WeChat -> System Browser handoff and iOS Home Screen WebApp containers, localized Mobile `/m` into bilingual ZH/EN, and auto-started LAN relay port `18765` on desktop startup when active paired mobile devices exist.

## [1.0.22] - 2026-12-16

### Fixed & Improved
- **Stream Transport Protocol Fidelity (`mentiloop.brain`)**:
  - Removed the legacy `force_non_stream` / `empty_stream_hits` retry downgrade inside `OpenAICompatibleProvider.decide()` so requests configured with `stream = true` strictly preserve SSE streaming across every retry attempt instead of mutating to `stream: false` and triggering stream-only gateway rejections or proxy idle timeouts.
  - Restricted `stream_options` omission (`_omit_stream_options`) exclusively to HTTP `400` compatibility errors while preserving `stream: true` and resetting partial `LiveStreamWriter` buffers (`_reset_partial_stream()`) cleanly on both retryable failures and terminal aborts.
- **Weak-Network SSE Tool-Call Truncation Guard (`mentiloop.response_protocol`)**:
  - Updated `parse_sse_stream()` so proxies that emit a synthetic `data: [DONE]` without an upstream `finish_reason` while streaming incomplete tool names or truncated JSON tool-call arguments raise `http.client.IncompleteRead(b'sse_tool_call_truncated')`, ensuring bounded retry recovery on a fresh SSE connection without persisting malformed tool calls into `control.db`.
- **RFC 8089 Leading-Slash Windows Path Normalization & Mobile File Opening (`mentiloop.file_preview`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.web_ui_assets`, `mentiloop.adapters.web_console`)**:
  - Added `normalize_local_file_reference` so URI/Markdown paths like `/C:/Users/...`, `///C:/...`, `vscode://file/...`, MSYS `/c/...`, and WSL `/mnt/c/...` resolve cleanly across built-in preview, Reveal in Explorer, and External App launch (with workspace basename fallback), and wired `window.openFileInBuiltInViewer` into Mobile `/m` to stream `/api/desktop/file-raw` directly instead of hitting 404.
- **Multi-NIC Discovery Filtering Proxy TUN Adapters & One-Click 4G/5G Public HTTPS Tunnel (`mentiloop.mobile_state`, `mentiloop.public_tunnel`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.mobile_bridge`, `mentiloop.chat`)**:
  - Replaced single-socket default-route probing in `detect_lan_ip()` with cross-platform `enumerate_lan_interfaces()` parsing `ipconfig` / `ip addr` / `ifconfig`, automatically excluding Clash/Mihomo/Sing-box TUN & Fake-IP interfaces (`198.18.0.0/15`, `/30`+ point-to-point TUN subnets like `28.0.0.1/30`, Wintun, WSL, Docker, VMware) while ranking real Wi-Fi/Ethernet LAN interfaces as switchable QR tabs.
  - Added pure-stdlib `PublicTunnelManager` (`mentiloop.public_tunnel`), loopback-only `POST /api/mobile/tunnel`, hardened `_is_strict_loopback` & HTTPS `Secure` cookies when proxied, Desktop QR modal `[Enable 4G/5G Public Access]` live toggle/poller, and TUI `/mobile public` command for zero-config 4G/5G mobile access.

## [1.0.21] - 2026-12-16

### Fixed & Improved
- **Standard Keyed DOM Reconciler & Chronological Typed Content Blocks (`mentiloop.adapters.web_ui_assets`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Replaced manual per-key DOM patching with a shared textbook `apReconcileKeyedChildren` list reconciler across Desktop, Web Workbench, and Mobile `/m` (guaranteeing 1:1 DOM bijection, in-place `replaceChild` on updated signatures, duplicate/trailing node cleanup, and preserved open-fold and scroll state), completely eliminating duplicate user/assistant turn cloning during live refreshes.
  - Standardized `apRenderTurnExecutionTrace` on strictly chronological typed blocks (`Plan Steps`, 1-line `Thinking`, `Text`, `Progress` Live Focus, and grouped `Tool Group` capsules) without ad-hoc path-guessing hacks, deferred finished-turn `.hover-actions` bars until `!turnLive`, mounted active SSE streaming tails and `.thinking-row` inside `.turn-ai.is-live > .ai-body`, anchored incremental `afterSeq` polling on the last committed human turn, defined `apMakeCopyAction` for Mobile `/m`, and prioritized natural-language command goals in 1-line summaries.
- **Separated UI & LLM Projections (`mentiloop.background_journal`, `mentiloop.rpc_registry`, `mentiloop.adapters.web_console`)**:
  - Added `tail_ui_message_records` (and registered it in `CONTROL_RPC_METHODS`) so UI polling surfaces in-flight `ACTIVE` tool batches immediately as `status='running'` without altering strict closed-pair `tail_closed_message_records` LLM wire projections; raised conversation extraction windows (`400` default, `600` desktop fetch, `1500` server max) with orphan-fragment trimming and filtered strict-schema zero sentinels from expanded non-argv tool previews.
- **Vendor-Neutral Standard Document Libraries & ISO/IEC 29500 OOXML Audit (`mentiloop.chat_lifecycle`, `mentiloop.agent_prompt`, `mentiloop.document_reader`, `pyproject.toml`, `packaging/windows/build_windows_installer.ps1`)**:
  - Removed vendor-specific office COM recipes from `AGENT_PROMPT` and `execution_context`, exposed `python_executable` cleanly across platforms, added `[project.optional-dependencies].office` (`python-pptx`, `python-docx`, `openpyxl`, `pillow`) bundled directly into the Windows standalone installer runtime, and added non-throwing ISO/IEC 29500 OOXML package integrity audits (`OOXML_PACKAGE_WARNING`) to `document_reader.extract_document_text`.

## [1.0.20] - 2026-12-16

### Fixed & Improved
- **Open-Set Tool Schema Normalization & System-Wide De-Whitelisting (`mentiloop.tool_catalog`, `mentiloop.readonly_fastpath`, `mentiloop.brain`, `mentiloop.response_protocol`, `mentiloop.model_router`, `mentiloop.browser_cdp`, `mentiloop.config`, `mentiloop.attachments`, `mentiloop.adapters.desktop_api`, `mentiloop.file_preview`)**:
  - Replaced closed schema and fast-path parameter whitelists with open-set optional-parameter normalization (`normalize_schema_arguments`, `opt_text`, `_clean_optional_fastpath_args`), treating empty sentinels (`0`, `""`, `None`, `[]`) as omitted, resolving strict-gateway parameter collisions (e.g. `read_file` `tail_lines=1` alongside `offset`/`limit` or `action_output` `tail_bytes=1`), lifting the `tail_lines <= 2000` ceiling, allowing Unicode labels in `start_arena`/`propose_skill`, making `edit_file`/`multi_edit_file` idempotent when `old == new`, and keeping all 64 compact tool schemas under `34 KB`.
  - Generalized `brain.py` (`reasoning_effort`), `response_protocol.py` (open `finish_reason` fallback + `len(choices) >= 1`), `model_router.py` (open TOML keys & open-set role fallback with `default_profile`), `browser_cdp.py`, and `config.py` (open TOML keys & Windows-safe `getattr(os, 'O_NONBLOCK', 0)`).
  - Expanded attachment & explorer ingestion (`attachments.py`, `desktop_api.py`, `file_preview.py`) to accept Office OOXML documents (`.pptx`, `.docx`, `.xlsx`) and UTF-8 text/code files via filename-aware MIME detection, and replaced closed dotfile whitelists with internal-cache exclusions.
- **Windows Pure-GBK vs. Hybrid UTF-8+GBK Subprocess Decoding Guard (`mentiloop._platform`)**:
  - Tightened `_try_decode_hybrid_line` inside `decode_command_bytes` to require strict fallback-encoding boundary validity on non-UTF-8 spans and at least two consecutive UTF-8 CJK characters (`len >= 6`) whenever an entire line already decodes cleanly as GB18030/GBK, eliminating false mojibake splits on pure GBK Windows subprocess output while preserving true hybrid UTF-8+GBK line decoding.
- **Multi-Round Objective Delivery Integrity State Machine & Anti-Surrender Prompt Contract (`mentiloop.chat_lifecycle`, `mentiloop.agent_prompt`)**:
  - Replaced one-shot failure tracking with objective per-segment failure telemetry in `turn_integrity_snapshot` and bounded multi-round delivery audits (`MAX_DELIVERY_AUDITS_PER_TURN = 3`) in `evaluate_delivery_integrity_gate` covering both unrecovered trailing failures (`unrecovered_failure_surrender_audit`) and post-failure recoveries (`post_failure_recovery_audit`), while tightening `agent_prompt.py` Principles 3 & 5 against premature apology/surrender on fixable local failures and encouraging direct `read_file` verification of Office/PDF/image deliverables.
- **Antigravity-Style Interleaved Milestone Timeline & Zero-Scroll-Jump Keyed DOM Reconciliation (`mentiloop.adapters.web_ui_assets`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`, `mentiloop.terminal_ui`)**:
  - Surfaced intermediate assistant prose, `report_progress` status notes, `start_task`/`update_plan`/`update_step` checklists, and deliverable `.ap-file-chip` pills directly on the main timeline interleaved with per-phase collapsible `.ap-exec-fold` capsules, keeping error tool rows collapsed by default with humanized command goal previews, removing the `.ap-exec-fold-body` nested scroll trap, upgrading `#chatTimeline` and `#chatStream` to keyed in-place DOM reconciliation with sticky-bottom scroll preservation, and bounding CLI `tool_event` single-line previews.

## [1.0.19] - 2026-12-16

### Added & Improved
- **Zero-Config Native Web Search & Page Fetch (`mentiloop.web_tools`, `mentiloop.tool_catalog`, `mentiloop.tools`)**:
  - Added pure-stdlib `web_search` (`Bing RSS` + `Bing HTML` + `DuckDuckGo` cascade, plus optional `~/.config/mentiloop/web.toml` provider overrides and proxy support) and `web_fetch` (clean HTML-to-Markdown boilerplate stripping, JSON pretty-printing, PDF text extraction, and `offset`/`max_chars` paging) as `SHARED_READ` core tools, skipping CAPTCHA/anti-bot challenges cleanly without bypassing controls.
- **Cross-Platform `browser_run` with Windows Loopback WebSocket CDP & Auto-Discovery (`mentiloop.browser_cdp`, `mentiloop.model_config`)**:
  - Added stdlib RFC 6455 `_CdpWebSocketClient` (`--remote-debugging-port=0` + `<user_data_dir>/DevToolsActivePort`) on Windows so `browser_run` works natively across Windows, macOS, and Linux while preserving POSIX `--remote-debugging-pipe` on Linux/macOS and keeping unconfigured `test_453` behavior unchanged.
  - Added `detect_system_browser_executable()` and `ensure_default_browser_config()` invoked during default user config initialization so installed Chrome/Edge/Chromium binaries work out-of-the-box.
- **Local Date, Time & Timezone in `execution_context` (`mentiloop.chat_lifecycle`)**:
  - Exposed `current_date`, `current_datetime`, `weekday`, and `timezone` directly in `execution_context` for accurate temporal grounding.
- **Active Visual Self-Inspection & Open-Set Vision Support (`mentiloop.document_reader`, `mentiloop.attachments`, `mentiloop.background_journal`, `mentiloop.tool_messages`, `mentiloop.model_config`)**:
  - Enabled `read_file` on `.png`/`.jpg`/`.webp`/`.gif` images to stage content-addressed `AttachmentRef`s and emit batch-end derived `obs:visual:` multimodal observations (also delivering `browser_run` screenshots directly as `image_url` pixels for main sessions and review sub-agents), and generalized `infer_vision_support` to open-set frontier model families (including `gpt-6-*`).
- **Direct Office/PDF Reading & Regex Code Search (`mentiloop.document_reader`, `mentiloop.readonly_fastpath`, `mentiloop.monorepo_search`)**:
  - Extended `read_file` with numbered, paged extraction for `.pdf` (pure-stdlib FlateDecode + `ToUnicode` CMap `BT..ET` parser), `.pptx`, `.docx`, and `.xlsx` (plus inline PDF text fallback when `supports_pdf=false`), while preserving `TOOL_NOT_UTF8_TEXT` on unknown binaries, and added optional `regex: bool = False` to `search_files`.

## [1.0.18] - 2026-12-16

### Fixed & Improved
- **Unified Active Main-Conversation Task Tracking (`mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`)**:
  - Extended `get_tasks_and_subagents` with `_collect_main_run_active_item` and `_extract_recent_turn_steps` so active main-conversation turns (`kind='main_run'`) appear pinned inside each conversation's task group alongside sub-agents, persistent terminals, and scheduled follow-ups whenever the conversation is actively thinking, executing commands, awaiting approval, or recovering from transient model errors — while excluding idle, paused, and child-subrun-only main sessions.
  - Extended `get_task_detail` and `perform_task_action` so clicking any active `main_run` card reveals its directive, live stage, completed step count, active/pending command, and recent tool steps, with one-click in-place Pause across both foreground and background conversations.
- **Zero-Flicker Real-Time Task Sync & Live Tab Badge (`mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_ui_assets`)**:
  - Upgraded `#paneTasks` with keyed in-place DOM reconciliation (`wbBuildTaskCard`, `wbPatchTaskCard`, `_wbCreateOrPatchTaskGroup`) so expanded `<details>` cards and loaded detail logs remain open and update silently without flickering, paired with SSE-debounced refreshes, a 2-second visible-tab live heartbeat, and a synchronized `#tabBtnTasks` active count badge (`Tasks · N`).
- **Cross-Platform CLI `/tasks` & `/subruns all` Parity (`mentiloop.chat`, `mentiloop.terminal_ui`)**:
  - Added `/tasks [all]` across CLI/TUI (`mentiloop/terminal_ui.py`, `mentiloop/chat.py`) and the Web slash menu (`AP_SLASH_COMMANDS`) backed by the shared `DesktopWorkbenchController` task view, and fixed `/subruns all` handling of `list_sessions()` dict payloads.

## [1.0.17] - 2026-12-16

### Fixed & Improved
- **Karpathy-Inspired High-Signal `AGENT_PROMPT` & Anti-Downgrade Rules (`mentiloop.agent_prompt`, `mentiloop.context_checkpoint`)**:
  - Replaced loose introductory hints with five crisp, domain-agnostic execution principles (*Think Before Acting*, *Simple Implementation, Uncompromised Scope*, *Root-Cause Recovery, Zero Silent Downgrade*, *Surgical Changes & Workspace Hygiene*, *Goal-Driven Substantive Verification*) encouraging `.cache/scripts/` + surgical `edit_file` over brittle one-line shell hacks and forbidding degraded shortcuts after errors.
  - Added `'hook:'`, `'foreground-hook:'`, and `'control:'` to `_DERIVED_USER_PREFIXES` so runtime control observations are never misidentified as human prompts.
- **Objective `turn_integrity` Anchor & One-Shot Post-Failure Delivery Integrity Gate (`mentiloop.chat_lifecycle`, `mentiloop.agent_context`, `mentiloop.cognition_domain`, `mentiloop.chat`, `mentiloop.rpc_registry`, `mentiloop.adapters.web_console`)**:
  - Exposed live `turn_integrity` facts (`active_user_request`, `effectful_failed_steps`, `effectful_succeeded_after_failure`, `payload_shrink_pct`) and enforced a bounded one-shot `evaluate_delivery_integrity_gate` when an agent recovers from an effectful failure and attempts its first `REPLY` (both background `Brain` and foreground CLI `chat.py`), surfacing concrete failure-vs-recovery metrics and folding intercepted `audit-draft:*` responses cleanly into tool traces.
- **Transparent Execution Failure Count & CommonMark `<...>` / CJK File Links (`mentiloop.adapters.web_ui_assets`)**:
  - Surfaced failed step counts (`failed N`) and amber `!` badges directly on collapsed execution trace pills whenever `nErr > 0`, and upgraded `apAppendInline` to render CommonMark `[label](<local path>)` and non-ASCII relative file links as interactive built-in preview chips.

## [1.0.16] - 2026-12-16

### Fixed & Improved
- **Active-Only Conversation-Grouped Tasks & Fixed `BLOCKED` Subrun State (`mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`)**:
  - Updated `_normalize_task_items` and `get_tasks_and_subagents` so `#paneTasks` displays strictly active tasks (`RUNNING` subruns, live terminals, and `PENDING` follow-ups) grouped by conversation (`is_current` pinned first), eliminating finished `BLOCKED` timeout zombies with broken Stop buttons as well as the redundant `History` sub-drawer and filter toggle.
- **Purified Changes Panel Outside Git (`mentiloop.adapters.desktop_api`)**:
  - Updated `_is_git_repo_dir`, `_filter_real_snapshot_points`, and `_filter_real_workspace_changes` so missing historical files in non-Git workspaces (e.g., temporary helper scripts previously moved into `.cache/scripts/`) no longer linger as fake deletions in Changes or telemetry, while real tracked deletions in Git repos remain visible.
- **Self-Cleaning `.cache/` Lifecycle & 1-Click Cache Clean (`mentiloop.file_preview`, `mentiloop.agent_prompt`, `mentiloop.chat_lifecycle`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`)**:
  - Hid empty `.cache/` folders from `build_workspace_tree`, updated `AGENT_PROMPT` and `execution_context` (`workspace_hygiene`) to clean disposable `.cache/` scratch files immediately after deliverable verification, and added `POST /api/desktop/clean-cache` plus an inline 2-click `Clean` action on non-empty `.cache` rows in the file tree.
- **Dynamic Activity/Progress Watchdogs (`mentiloop.subruns`, `mentiloop.tool_catalog`, `mentiloop.runner`, `mentiloop.remote_ssh`)**:
  - Replaced rigid fixed subrun/command deadlines for normal workloads (`>= 30s`) with progress-aware sliding watchdogs (`record_subrun_turn`, `RETRY_MODEL_*` / `WAIT_SCHEDULED` backoff recovery, live `active_brain` grace capped at 1800s, and live stdout/stderr streaming extension via `_slide_command_deadline`), guided models to omit `timeout_seconds` by default on `spawn_subrun`, and raised `remote_ssh.DEFAULT_COMMAND_TIMEOUT` to `300.0s`.

## [1.0.15] - 2026-12-16

### Fixed & Improved
- **Purified Changes Panel & Streamlined Per-File Undo (`mentiloop._platform`, `mentiloop.time_travel`, `mentiloop.file_attribution`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`)**:
  - Excluded internal cache/scratch paths (`.cache/*`, `.mentiloop-chat/*`, `__pycache__/*`, `.pytest_cache/*`, `.mypy_cache/*`, `.ruff_cache/*`) from pre-image snapshots (`_capture_preimage_snapshot_tx`) and file attribution (`_prepare_file_attribution`).
  - Filtered gone temporary scratch files (newly created and subsequently moved/deleted) out of `get_changes_and_rewind` and `get_telemetry` (`changed_files_count`), leaving only genuine user workspace file changes with clickable built-in preview links and intuitive `Undo` / `Locate` actions.
  - Removed the raw `#snapshot_id` Time-Travel snapshot dump from `#paneChanges` and gated message-level `Undo Edits` strictly on real user file changes.
- **Conversation-Grouped Interactive Task Monitor (`mentiloop.adapters.desktop_api`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.chat`)**:
  - Upgraded `GET /api/desktop/tasks` to group sub-agents, persistent terminals, and scheduled follow-ups by conversation with the current session pinned first (`Current`), one-click `Switch`, `All Chats` / `Active Only` filter toggle, and completed history tucked inside a collapsed `History (N)` drawer.
  - Added `GET /api/desktop/task-detail` and `POST /api/desktop/task-action` so clicking any task card reveals full sub-agent goals/outcome reports/transcript tails or live terminal output, with inline Copy, Refresh, and Stop Subagent / Close Terminal / Cancel Task controls; aligned CLI `/subruns all` across sessions.

## [1.0.14] - 2026-12-15

### Fixed & Improved
- **Native Windows File Manager Reveal & `sandbox:` Preview Resolution (`mentiloop._platform`, `mentiloop.adapters.desktop_api`, `mentiloop.file_preview`, `mentiloop.adapters.web_ui_assets`)**:
  - Replaced `subprocess.Popen(['explorer.exe', ...])` (which `enable_windows_silent_subprocesses()` had unintentionally suppressed with `SW_HIDE=0` and `CREATE_NO_WINDOW`) with native Win32 Shell COM `SHOpenFolderAndSelectItems` (falling back cleanly to `ShellExecuteW(..., '/select,"..."', None, 1)` and `os.startfile`) and exempted `explorer`/`wt` from silent subprocess flags so clicking **Open Folder** in the Built-in Preview Pane reliably opens Explorer highlighting the target file on Windows.
  - Stripped `sandbox:` URI prefixes in `_strip_line_anchor`, `apAppendInline` links, and backtick file chips.
- **Categorized `.cache/` Workspace Hygiene (`mentiloop.chat_lifecycle`, `mentiloop.agent_prompt`, `mentiloop.file_preview`, `mentiloop.adapters.desktop_ui_html`)**:
  - Documented `<workspace>/.cache/{scripts,assets,previews,tmp}` in `execution_context` (`scratch_cache_dir`, `workspace_hygiene`) and `AGENT_PROMPT` so intermediate scripts, crops, slide previews, and temporary files stay off the workspace root.
  - Updated `build_workspace_tree` and `renderWorkspaceFileTree` to place `.cache` cleanly collapsed and subtly muted at the very bottom of `[Sessions | Files]`, and updated `_search_workspace_by_basename` to search real workspace files first with `.cache/` fallback so clicking cached file chips still opens them in the Built-in Preview Pane.
- **Turn-Level Collapsed Multi-Step Execution Trace & Enriched Tool Labels (`mentiloop.adapters.web_ui_assets`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Added `apRenderTurnExecutionTrace` across Desktop (`MentiLoop.exe`), Web (`mentiloop web`), and Mobile PWA (`/m`), automatically folding intermediate multi-step tool calls, terminal interactions, progress updates, sub-agent polls, and `<think>` blocks into one collapsed-by-default single-line summary capsule (`Executed N steps ...` / `Details`) while keeping user expand/collapse toggles persistent across live refreshes and rendering the final Markdown answer cleanly underneath.
  - Expanded `_TOOL_DISPLAY_META` (`report_progress`, `wait`, `query_subruns`, `read_subrun_history`, `peek_terminal`, `checkpoint_context`, etc.), extracted human-readable progress/wait summaries in `_summarize_tool_args`, coalesced consecutive terminal interactions, and added middle-path shortening (`_shorten_middle_path`) so filenames remain legible.

## [1.0.13] - 2026-12-15

### Fixed
- **Sliding-Window Phantom Duplicate User Bubble & Stuck Thinking Timer (`mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_ui_html`)**:
  - Replaced naive `lastServerItems.length > curOpt.prevLen` optimistic bubble eviction with identity- and sequence-aware `shouldClearOptimisticUser` across Desktop, Web, and Mobile `/m`, preventing duplicate pending user bubbles and stuck `Thinking...` indicators when incremental fetches or 120-row sliding windows evict older messages.
  - Attached backend `message_id` (`source_key == 'user:<id>'`) onto settled user items in `_parse_single_message_dict`, forwarded client `idempotency_key` on `POST /api/runs/<run_id>/message`, handled async non-steering control commands (`settledNonMessage`), and added the `e.isComposing || e.keyCode === 229` IME Enter guard to Mobile `#chatInput`.

## [1.0.12] - 2026-12-15

### Fixed & Improved
- **Headless Background Office COM & GUI Automation (`mentiloop.agent_prompt`, `mentiloop.chat_lifecycle`)**:
  - Updated `AGENT_PROMPT` and `ControlStore.execution_context` (`gui_automation` field) so background document, Office COM, and browser tasks run headlessly without opening visible desktop windows or stealing user focus unless explicitly requested (e.g., Windows PowerPoint COM `Presentations.Add(0)` / `Presentations.Open(..., 0)` with `WithWindow=0`, and Word/Excel COM `Visible=$false` + `DisplayAlerts=0`).
- **Windows Silent Subprocess Flags & Cross-OS `PATH` Spawn Resolution (`mentiloop._platform`)**:
  - Updated `enable_windows_silent_subprocesses` to attach a hidden `STARTUPINFO` (`STARTF_USESHOWWINDOW` + `SW_HIDE=0`) alongside `CREATE_NO_WINDOW` when callers omit explicit console/window flags.
  - Updated `resolve_executable_for_spawn` to resolve executables against custom `env['PATH']` across Windows, Linux, and macOS while retaining unknown-command passthrough.

## [1.0.11] - 2026-12-15

### Fixed
- **Eliminated Synthetic Sub-Agent / Internal Observation User Bubble Leakage (`mentiloop.adapters.web_console`, `mentiloop.terminal_ui`, `mentiloop.time_travel`)**:
  - Updated `_parse_single_message_dict`, `_summarize_messages_list`, and `_extract_conversation_items` so `subrun-report:*` / `'Sub-executor report (...)'` renders cleanly as a structured assistant `subrun_report` tool card (`🤖 Sub-agent Report`) instead of masquerading as a fake human user message bubble underneath the assistant reply.
  - Filtered synthetic `role='user'` records by both `source_key` prefix (`followup:`, `hook:`, `foreground-observation:`, `obs:`, `compaction:`, `recovery:`, `control:`, `autonomy:`, `subrun-brief:`) and message content prefixes, and aligned `TerminalUI.redraw` and `ControlStore.regenerate_turn_in_place` (`_is_real_user`).
- **Fixed Windows Cold-Archive `O_BINARY` Corruption / `TOOL_BATCH` Freeze & Live Stream `.tmp` Leak (`mentiloop.storage_lifecycle`, `mentiloop.control_server`, `mentiloop.live_stream`)**:
  - Added `getattr(os, 'O_BINARY', 0)` to `_read_chunk_exact` and binary `os.open` call sites (`monorepo_search`, `memory_anchors`, `attachments`, `control_server`, `brain_worker`, `live_stream`, `web_console`) so reading compressed `.apz` archive packs containing `0x1A` (`Ctrl-Z`) or `\r\n` bytes no longer raises `ARCHIVE_CORRUPT_OR_MISSING` on Windows.
  - Guarded `ControlProtocol` `op == 'submit'` so genuine `commit_cognition` `ValueError` rejections settle active tickets once (`BLOCKED_MODEL_invalid_decision`) instead of looping indefinitely.
  - Added immediate `.tmp` cleanup on failed `os.replace` plus stale `.*.tmp` pruning in `LiveStreamWriter`.

## [1.0.10] - 2026-12-15

### Fixed
- **Paused vs. Thinking vs. Stop Button State Consistency (`mentiloop.adapters.event_bridge`, `mentiloop.chat`, `mentiloop.desktop_app`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Made `EventBridge._set_paused_safe` and CLI `/pause` / `/resume` idempotent so repeated stop/pause clicks never emit duplicate `PAUSED` events or advance run version unnecessarily.
  - Gated `isBusyRun`, sidebar busy dots, background completion tracking, Desktop `#primarySendStopBtn`, Mobile `/m` `#sendBtn`, and `desktop_app._has_busy_agent_run` strictly on `ACTIVE` run status (`!isPaused`), preventing `PAUSED` sessions with stale `RETRY_MODEL_*` reasons from showing perpetual `Thinking...` indicators or keeping the Stop button locked.
  - Added immediate optimistic pause transitions on Stop click, SSE `PAUSED`/`BLOCKED_*` stream clearing, one-click badge resume (`onRunStatusBadgeClick` / `onMobStatusBadgeClick`), auto-resume before Retry/Send, and expanded `_detect_unresolved_model_error` scan depth (`limit=80`) with `Paused by user` diagnostics.

## [1.0.9] - 2026-12-15

### Fixed & Added
- **1-Click Copyable Error Diagnostics Across All Surfaces (`mentiloop.errors`, `mentiloop.brain`, `mentiloop.runtime_view`, `mentiloop.chat`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`)**:
  - Safely extracted HTTP status code, standard RFC reason phrase, scrubbed endpoint/model identity, and sanitized upstream JSON error metadata (`upstream_code`, `upstream_type`, `upstream_message`) into `ProviderError.diagnostic` and persisted event payloads without leaking API keys or unparsed response secrets.
  - Added a `Copy Error` button plus technical detail strip directly inside the Desktop/Web `#errorHealCard` and Mobile `/m` `#mobErrorBanner`, and added `/error` & `/error copy` CLI/TUI commands via `format_diagnostic_report`.
- **Bounded Non-Infinite Retry Policy & Immediate 4xx Client/Quota Halting (`mentiloop.errors`, `mentiloop.supervision_state`, `mentiloop.brain_worker`, `mentiloop.chat`)**:
  - Added `is_non_retryable_http_detail` and `is_retryable_provider_failure` so deterministic HTTP `3xx`/`4xx` errors (`402 Insufficient Balance`, `404 model_not_found`, `400`, `413`, `422`, `307`, etc.) halt immediately on `BLOCKED_MODEL_http` with zero background retry loops and clear UI explanations.
  - Capped transient cross-turn retries at `_MAX_TRANSIENT_RETRY_STREAK = 6` (configurable via `MENTILOOP_MAX_AUTO_RETRIES`) and `auto_recover:*` recovery turns at `_MAX_AUTO_RECOVER_STREAK = 4`, escalating cleanly to `BLOCKED_MODEL_*` (`max_retries_exhausted=True`) so persistent tasks never retry forever.

## [1.0.8] - 2026-12-14

### Fixed
- **ManagedControl RPC Exposure for Startup Auto-Rearm & Recovery Facts (`mentiloop.rpc_registry`)**:
  - Added `auto_rearm_recoverable_blocked_runs` and `last_cognition_recovery` to `CONTROL_RPC_METHODS` so `ManagedControl` RPC clients used by `MentiLoop.exe`, `mentiloop desktop`, `mentiloop web`, and terminal CLI expose full automatic wakeup and recovery telemetry cleanly on startup.

## [1.0.7] - 2026-12-14

### Fixed & Improved
- **SSE Framing vs. Assembled Payload Size Accounting (`mentiloop.response_protocol`)**:
  - Updated `parse_sse_stream` (`_merge_sse_event`) to measure `assembled_bytes` (actual UTF-8 byte length of streamed `content`, `refusal`, `reasoning_content`, and `tool_calls` fields) against `max_bytes` instead of counting discarded SSE JSON framing wrappers, eliminating false `response_too_large` mid-stream aborts on long code/script outputs while retaining an anti-DoS wire guard (`max_wire_bytes`).
- **True Persistent Autonomous Self-Healing & KV-Cache-Safe Turn Recovery (`mentiloop.errors`, `mentiloop.brain`, `mentiloop.supervision_state`, `mentiloop.agent_context`, `mentiloop.brain_worker`, `mentiloop.chat`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_api`)**:
  - Added immediate in-request `force_non_stream=True` failover for mid-stream `invalid_response` (`invalid_response_json`, `invalid_response_envelope`, `invalid_choices`, `missing_tool_call`, `invalid_utf8`) alongside expanded retryable HTTP status handling (`408`, `409`, `425`, `499`, `500..599`).
  - Added `classify_persistent_provider_error` and bounded cross-turn autonomous self-healing (`_MAX_AUTO_RECOVER_STREAK = 8`) across background workers and CLI/TUI so `response_too_large`, `invalid_response`, and native-mode `invalid_decision` failures schedule automatic `RETRY_MODEL_http` wakeups instead of halting on `BLOCKED_MODEL_*`.
  - Injected compact objective `last_cognition_recovery` guidance into the ephemeral tail `facts` envelope on recovery turns (zero mutation to cached `model_messages` KV-cache prefix) so the model splits oversized file writes into smaller modular steps, and auto-rearmed stalled `BLOCKED_MODEL_response_too_large` runs on Web/Desktop server startup.
- **Cohesive Multi-Step Assistant Turn Grouping & Live Tool Updates (`mentiloop.adapters.desktop_ui_html`, `mentiloop.adapters.web_console`, `mentiloop.adapters.web_ui_assets`)**:
  - Grouped consecutive tool/reasoning/prose assistant steps within the same user turn into a single `.turn-ai` visual block with one top spark marker and one bottom action bar (`Copy` / `Regenerate` / `Branch` / `Rewind Files`), added `user-select: none` on UI action chrome for clean text selection, fixed incremental `/api/mobile/context?after_seq=...` updates to refresh tool statuses in-place (`incBySeq`), and rendered live auto-recovery attempt/countdown status in `renderErrorHealCard`.

## [1.0.6] - 2026-12-14

### Fixed & Improved
- **Cross-Platform Subprocess Output Decoding, Non-ASCII `.ps1` BOM & >64KB SSE UTF-8 Safety (`mentiloop._platform`, `mentiloop.result_pages`, `mentiloop.runner`, `mentiloop.interactive_terminal`, `mentiloop.tools`, `mentiloop.readonly_fastpath`, `mentiloop.hooks`, `mentiloop.remote_ssh`, `mentiloop.browser_cdp`, `mentiloop.response_protocol`)**:
  - Upgraded `decode_command_bytes` to detect UTF-8/UTF-16 BOMs, BOM-less Windows UTF-16LE, pure ANSI/GB18030 lines without triggering false 2-byte UTF-8 sequences (such as GBK `0xCE 0xBB` turning into Greek `λ`), and hybrid mixed UTF-8 + GB18030 lines, plus `split_incomplete_multibyte_tail` for streaming Windows PTY chunks (`interactive_terminal._serve_windows`).
  - Routed `result_pages.populate_bounded_streams` / `decode_utf8_window`, `hooks`, `remote_ssh`, `browser_cdp`, and `readonly_fastpath._format_read_line` through `decode_command_bytes`.
  - Automatically injected `PYTHONIOENCODING=utf-8` and `PYTHONUTF8=1` into child subprocess environments in `runner.py` and `interactive_terminal.py`, and wrote UTF-8 BOM selectively when persisting non-ASCII Windows PowerShell scripts (`.ps1`/`.psm1`/`.psd1`) so `powershell.exe` 5.1 executes UTF-8 Chinese scripts cleanly without breaking pure-ASCII `.ps1` files.
  - Reassembled >64 KB single SSE lines inside `parse_sse_stream` prior to UTF-8 decoding to eliminate multi-byte codepoint boundary splits.
- **Full Multi-API & Custom-API Visual Manager + REST/CLI CRUD (`mentiloop.model_router`, `mentiloop.model_config`, `mentiloop.adapters.desktop_api`, `mentiloop.adapters.web_console`, `mentiloop.adapters.desktop_ui_html`, `mentiloop.chat`)**:
  - Added open `label` and `provider_type` profile metadata and unified profile CRUD helpers (`list_model_profiles_detail`, `upsert_model_profile`, `activate_model_profile`, `delete_model_profile`).
  - Added dedicated loopback REST endpoints: `GET /api/desktop/models`, `POST /api/desktop/models/save`, `POST /api/desktop/models/activate`, and `POST /api/desktop/models/delete`, with same-host-only clone key inheritance and domain-mismatch protection inside `test_model_connection`.
  - Redesigned the `Models & APIs` workbench into a clear Configured APIs list (`Use`, `Test`, `Edit`, `Clone`, `Delete`), non-destructive `+ New API` template strip (including `+ Custom API`, `SiliconFlow`, `vLLM / SGLang`, `OpenAI`, `DeepSeek`, `Qwen`, `OpenRouter`, `Gemini`, `Ollama`), fetched `/models` dropdown + quick chips, password show/hide toggle, and custom context window size input.
  - Upgraded Terminal TUI `/config` with `/config list`, `/config add <name> <base_url> <model> [api_key]`, `/config set`, `/config use <name>`, and `/config remove <name>` while preserving all existing `/config` shortcuts.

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
