# Changelog

All notable changes to Desk420 are documented in this file.

## [0.1.7] - 2026-12-07

### Added
- **App Builder Mode (Local Native Lovable)**:
  - **`Build App`** toggle on Home and **`New Web App (Builder Mode)`** in Command Palette scaffold a git-initialized Instant Web (Tailwind + live reload) or React + Vite project in `~/Desk420Apps/` with curated `AGENTS.md` design rules and Auto-approve enabled for the fresh sandbox.
  - **Managed auto dev-server supervisor** (`src/engine/dev_server.cplus`) detects `package.json` (`bun`/`npm run dev`, auto-installing dependencies on first run) or static `index.html`, allocates a free localhost port, waits for TCP readiness before opening the live URL in the Browser pane, and surfaces bundler/TS failures via a 1-click **`Fix build error`** button.
  - **Preview-first Builder layout & viewport switcher**: wide live-preview split toggle (`Builder Mode`) plus **`Desktop` / `Tablet (768px)` / `Mobile (390px)`** viewport controls directly in the Browser toolbar.
  - **Inline live progress & file-edit pills**: Lovable-style spinning status bar right above the composer (`Thinking…`, `Editing index.html…`, `Capturing screenshot…`, plus `N steps · Details`) and compact inline `✓ Edited <file>` pills in the chat transcript so non-technical users can see live progress without switching to the Run tab.
  - **Computed-style Pick Element**: `ELEMENT_PICKER_JS` now captures rendered font size, color, background, padding, and border radius alongside selector and HTML.
  - **One-click `Publish`**: builds and deploys via `wrangler` (Cloudflare Pages), `vercel`, or `netlify` CLI off-main, copying the live HTTPS URL to the clipboard.

### Fixed
- **Browser screenshot timeouts on image-heavy pages**: replaced the O(N²) `stdlib/base64` encoding running on the main UI thread with a linear O(N) chunked base64 encoder running off-main in the MCP worker thread, preventing multi-megabyte Retina PNG snapshots from stalling the UI and timing out.
- **Agent `browser_resize` viewport clobbering**: prevented `_sync_view()` from resetting custom agent viewport dimensions back to Desktop (`100%`) before `browser_screenshot` or `browser_eval`, and triggered immediate `web:stage` relayout on resize.
- **Blank initial `WKWebView` preview**: ensured newly mounted browser views initialize with `100% × 100%` dimensions in `web:stage` and wait for the dev-server port to accept connections before loading.
- **Clear API error & 402 balance notices**: unwrapped nested JSON-RPC `error.data.message` in the ACP wire decoder instead of displaying generic `"Internal error"`, and routed `402 Payment Required` / usage balance exhausted errors to the `Usage quota reached` notice card.

## [0.1.6] - 2026-12-06

### Added
- **Browser DOM Element Picker & 1-Click Error Capture**:
  - Crosshair **Pick Element** button in the built-in Browser toolbar highlights any DOM node with a neon Shadow-DOM overlay and sends its CSS selector, tag, dimensions, text, and HTML directly into the chat composer.
  - Live red **`N errors`** pill automatically counts uncaught runtime exceptions, `console.error` logs, and failed `fetch`/`XHR` requests — one click drops the full error report into the composer for Grok to fix.
- **Complete Git Worktree Lifecycle & 2× Parallel Compare**:
  - One-click **Merge WT** button in the Changes toolbar commits any uncommitted worktree snapshot, merges the worktree branch into the base repository (aborting cleanly on conflicts), and removes the temporary worktree & branch.
  - **`2× WT` Parallel Compare** toggle on Home (and `Compare 2× Worktrees` in the Command Palette) creates two isolated worktrees and launches the same prompt in parallel (`[A]` and `[B]`) so you can compare implementations side by side and merge the winner.
- **Native PTY Terminal → Grok Loop**:
  - Shell integration hooks `on_command_end` on the embedded zsh PTY to surface a **`Fix (exit N)`** button whenever a command fails, plus an **Ask Grok** button to send recent terminal output straight to the composer.
- **Changes Tab Review & Diffstat Upgrades**:
  - Per-file and total **`+N -M`** diffstat counters via `git diff --numstat` (plus line counts for untracked files).
  - One-click **Ask Grok** per changed file, toolbar **Review** (`/review`) button, and instant **Suggest Commit Message** generator.
- **Per-Turn Speed Telemetry & Native Footprint Readout**:
  - Completed assistant turns display a compact monospace telemetry footer (`TTFT · total time · tools · edits · model`).
  - Home Engine panel displays live native process memory footprint (`MB · Native`) and active MCP transport summary.
- **ACI Quick-Copy in Settings**:
  - Settings → **Agent Access (ACI)** now displays the live loopback ACI endpoint (`http://127.0.0.1:<port>/`) with a 1-click **Copy `curl`** button.

## [0.1.5] - 2026-12-05

### Added
- **In-page Browser Visual HUD**: Shadow-DOM visual feedback overlay while Grok drives the built-in browser (viewport glow, gliding Grok cursor, target spotlight, click ripple, scanline sweep, frosted status pill, password redaction, and screenshot hide/flash) plus live native banner updates.
- **Opt-in persistent built-in browser logins & history**: Toolbar toggle, collapsible history drawer (`~/.desk420/browser_history.json`), shared persistent `WKWebsiteDataStore` option, and Settings + Clear data controls.
- **Top-left New Chat (`⌘N`) button** beside Toggle Sidebar so new runs can be started with the sidebar collapsed.

### Fixed
- Settings layout overflows, Changes tab non-git gating and toolbar sizing, Sidebar Search/Select toggle & shortcut label, Terminal toolbar shrinking, Quick Ask active-project context, and accessibility labels.
- C+ v0.1.0 borrow-checker compatibility, module-level static UI jobs, and Mutex/consent drop guards.

## [0.1.4] - 2026-11-29

### Security
- **Custom approval mode hardening**: Replaced flag deny-lists with strict per-command flag allowlists and canonical project-directory path confinement for `Read`, `Search`, and read-only shell commands (blocking `tree -o`, `rg --hostname-bin`/`-z`, abbreviated `git` flags like `--outp=`, symlinks escaping the project, and out-of-project reads).
- **Per-conversation browser isolation**: Bound `desk420-browser` MCP grants to conversation `session_id` and per-conversation browser tabs; concurrent chats can no longer read or drive each other's or user-opened pages.
- **Browser MCP server hardening**: Validated `Origin` and `Authorization` headers before reading request bodies, added bounded concurrent connection workers so stalled local clients cannot block other chats, and reused/revoked session tokens cleanly instead of FIFO-evicting active sessions.
- **Worktree removal guard**: Replaced substring path matching with canonical direct-child verification under the Desk420 worktrees root before `git worktree remove --force`.
- **External deep-link warning**: `desk420://new` links now force `Ask` approval mode and display a dismissible UI banner identifying externally supplied folders and prompts before sending.

### Fixed
- **Git single-file actions**: Passed `--literal-pathspecs` and resolved the repository root via `git rev-parse --show-toplevel` so filenames with glob characters (e.g. `note[1].txt`) and opened project subfolders always target only the selected file.
- **Per-tab `WKWebView` state preservation**: Each open browser tab now owns its own non-persistent `WKWebView`, preserving form inputs, JavaScript state, and Back/Forward history across tab switches.
- **Updater thread safety**: Eliminated off-main static writes in update checks and ensured `_CHECKING` never sticks when no main hop is installed.
- **CI test coverage**: Added a macOS CI workflow running format checks, type-checking, unit tests, and cask syntax checks on pushes to `main` and pull requests.

## [0.1.3] - 2026-11-26

### Added
- **Interactive native zsh PTY Terminal** with `Shell` / `Agent log` toggle, `^C`, `Clear`, cwd sync, and Open in Terminal.app.
- **Adaptive syntax highlighting**, Markdown conversation export (`⌘⇧E`), and clipboard image paste (`⌘⇧V`).
- **Upgraded Files & Changes tabs**: syntax-highlighted in-app file preview, Open in Editor, Reveal in Finder, git branch badge, per-file Stage/Unstage/Discard/Filter, Push, and GitHub PR compare link.
- **Isolated Git Worktrees (`⌘⇧N`)** on dedicated branches with cleanup.
- **Spotlight-style Command Palette (`⌘K`)**, `⌘1`–`⌘5` inspector shortcuts, `⌘⇧Y`/`⌘⇧X` tool approval shortcuts, Settings UI for Preferred Editor / Custom allowlist / `AGENTS.md` / GitHub Releases updater / debug diagnostics export, and persistent UI state (`~/.desk420/ui_state.json`).

## [0.1.2] - 2026-11-26

### Security
- Security hardening and per-session isolation improvements.

## [0.1.1] - 2026-11-26

### Added
- **Single & bulk conversation/project deletion** with hover delete icons, multi-select mode, and confirmation sheets.
- **GFM Markdown table rendering** in the chat transcript with column alignment, inline formatting, and wrapped height measurement.
- **Direct `http://`/`https://` navigation** in the isolated built-in browser.

### Fixed
- 100% idle CPU layout loop in `HomeView`, hover state after sheet dismissal, and multi-line user prompt clipping.

## [0.1.0] - 2026-11-25

Initial public release of Desk420, a native macOS desktop client for Grok written in C+ on `facet`.
