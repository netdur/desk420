# Desk420

A fast, native macOS desktop workspace for **Grok Build** (`grok`).

Built natively in [C+](https://cplus-lang.dev) on AppKit (`facet`) — **~5 MB binary, ~40 MB RAM, 0% idle CPU, zero Electron or web wrapper** — with parallel git worktrees, a real interactive zsh PTY, a Grok-driven isolated browser with a visual HUD & DOM element picker, per-turn speed telemetry, and a built-in Agent-Controlled Interface (ACI).

[![Watch Desk420 Demo on YouTube](https://img.youtube.com/vi/wiAHQ7R4fX0/maxresdefault.jpg)](https://youtu.be/wiAHQ7R4fX0)

> **Watch the live demo:** [Desk420 in action on YouTube](https://youtu.be/wiAHQ7R4fX0) — everyday Grok chat, live web building with the Browser Visual HUD & Changes diffstats, autonomous web automation (Wikipedia → SpaceX), and the Settings ACI reveal. Every click and prompt in the video was driven autonomously by an agent over Desk420's native 26-verb ACI.

## At a Glance

| | Desk420 |
| --- | --- |
| **Runtime** | Native macOS AppKit binary (`~5 MB`), Apple Silicon |
| **Agent transport** | Local `grok` CLI over stdio ACP (no tokens stored by Desk420) |
| **Parallelism** | Concurrent sessions + isolated git worktrees (`⌘⇧N`, `2× WT` compare) |
| **Browser loop** | Per-session isolated `WKWebView` + Shadow-DOM visual HUD + Pick Element + Error pill |
| **Terminal loop** | Real native zsh PTY with shell integration & 1-click `Fix (exit N)` |
| **Agent-native UI** | Built-in ACI MCP server (26 structured UI verbs over loopback HTTP with consent) |

## Install

Requires **macOS 13 (Ventura) or later** on Apple Silicon.

### Homebrew (recommended)

This repository works directly as a Homebrew tap and installs the `grok` CLI (`grok-build`) alongside Desk420:

```bash
brew tap netdur/desk420 https://github.com/netdur/desk420.git
brew trust netdur/desk420   # required on Homebrew 7+
brew install --cask netdur/desk420/desk420
```

To update later:

```bash
brew upgrade --cask desk420
```

### Direct Download

Download the latest `.dmg` from [GitHub Releases](https://github.com/netdur/desk420/releases/latest) and drag **Desk420.app** into Applications.

> **First launch note:** Desk420 is currently ad-hoc signed (not Apple-notarized). If macOS Gatekeeper blocks the first launch, run:
>
> ```bash
> xattr -dr com.apple.quarantine /Applications/Desk420.app
> ```

## What Desk420 Does

- **App Builder Mode (Local Native Lovable)** — Toggle **`Build App`** on Home (or run **New Web App** in `⌘K`) to scaffold a git-initialized Instant Web (HTML + Tailwind) or React + Vite starter with curated design guidelines (`AGENTS.md`), auto-start a managed local dev server on a free port, switch into wide live-preview layout with **`Desktop` / `Tablet (768px)` / `Mobile (390px)`** viewport toggles, capture Vite/TS build errors with a 1-click **`Fix build error`** button, and deploy live via **`Publish`** (Cloudflare Pages, Vercel, or Netlify CLI).
- **Parallel Git Worktrees & 2× Compare** — Spin up isolated git worktrees on dedicated branches (`⌘⇧N`) or toggle **`2× WT`** on Home to race the same prompt in two parallel worktrees simultaneously, inspect diffs side by side, and **Merge WT** back into your base branch (with automatic snapshot commit & conflict-safe abort) or **Drop WT** in one click.
- **Built-in Browser with Visual HUD, Element Picker & Error Capture** — Grok drives per-session isolated `WKWebView` tabs via the built-in `desk420-browser` loopback MCP server with live visual feedback (neon viewport glow, gliding Grok cursor, target spotlight, click ripples, scanline sweep, password redaction) and instant user **Take Over**:
  - **Pick Element** crosshair in the browser toolbar highlights any DOM node and drops its selector, dimensions, text, and HTML directly into your prompt.
  - **Live Error Badge (`N errors`)** captures uncaught exceptions, console errors, and failed `fetch`/`XHR` requests — one click sends the full trace to Grok.
  - **Opt-in persistent logins & history** when you want cookies and sessions preserved across restarts.
- **Interactive Native PTY Terminal → Grok Loop** — Switch between a real native zsh PTY (`Shell`) and Grok's live command output (`Agent log`), with automatic cwd sync, `^C`, `Clear`, shell exit-code detection with a 1-click **`Fix (exit N)`** button, and **Send output to Grok**.
- **Changes & Git Review Inspector** — Colorized staged/unstaged diffs, per-file **`+N -M`** diffstats, branch badge, per-file Stage / Unstage / Discard / Filter, 1-click **Ask Grok** per file, **Review (`/review`)**, instant suggested commit messages, Commit, Push, and GitHub PR compare links.
- **Per-Turn Speed & Blast-Radius Telemetry** — Every completed turn shows `TTFT · total time · tools · edits · model`, alongside live native memory footprint, Grok CLI version, plan tier, weekly usage, and context window meters.
- **Multi-Project Workspace & Command Palette** — Group conversations by project folder, pin active runs, bulk-delete or archive threads, jump with `⌘1`–`⌘5` (inspector) / `⌘K` (Spotlight-style Command Palette across actions, projects, and chats).
- **Inline Approvals & Per-Message Rewind** — Approve or deny tool calls inline or from Home (`⌘⇧Y` / `⌘⇧X`), switch between **Ask**, **Custom** (strict per-command flag allowlist & canonical project path confinement), and **Auto-approve**, and rewind any prompt with **Chat & files**, **Chat only**, or **Files only** (`⌘⇧Z`).
- **Smart Composer & Native Desktop Shell** — `@` file mentions, `/` slash commands, drag-and-drop & clipboard image paste (`⌘⇧V`), syntax-highlighted code blocks & GFM tables, Markdown export (`⌘⇧E`), floating **Quick Ask** HUD (`⌥Space`), menu-bar status item, native notifications, Dock badges, and Light / Dark / System themes.

## Agent-Controlled Interface (ACI)

While Desk420 runs, it exposes a native loopback MCP surface with **26 structured UI verbs** (`describe_ui`, `click`, `set_text`, `describe_tree`, `inspect`, `highlight`, `activity`, …) gated by configurable consent in **Settings → Agent Access (`⌘,`)**, including a one-click **Copy `curl`** button:

```bash
curl -s -X POST http://127.0.0.1:<9000 + pid % 1000>/ \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"describe_ui"}'
```

Any external agent — or Grok itself — can inspect and verify the live native macOS UI tree without fragile accessibility scripting or pixel clicking.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `⌥Space` | Toggle Quick Ask from any app |
| `⌘K` | Open Spotlight Command Palette |
| `⌘N` | New chat |
| `⌘⇧N` | New isolated Git Worktree run |
| `⌘O` | Add project folder |
| `⌘,` | Open Settings |
| `⌘1`–`⌘5` | Switch Inspector tab (Run / Files / Browser / Terminal / Changes) |
| `⌘⇧Y` / `⌘⇧X` | Approve / Deny pending tool call |
| `⌘⇧V` | Paste clipboard image as attachment |
| `⌘⇧E` | Export conversation as Markdown |
| `⌘/` | Slash commands |
| `⌘.` | Stop active run |
| `⌘⇧Z` | Rewind last turn |
| `⌥⌘S` / `⌥⌘I` | Toggle sidebar / right inspector |

## Deep Links (`desk420://`)

- `desk420://chat/<session-id>` — Open an existing conversation
- `desk420://new?cwd=<path>&prompt=<text>` — Start a new run with an optional folder and prefilled prompt (forces `Ask` approval mode with a visible source banner)
- `desk420://browser?url=<url>` — Open a URL in the built-in Browser tab

## Privacy & Security

- **Your Grok login stays in `grok`** — Desk420 talks to the local `grok` CLI over stdio and never reads `~/.grok/auth.json` or stores your tokens.
- **Per-session browser isolation** — By default each tab uses an isolated non-persistent `WKWebsiteDataStore` bound strictly to its conversation `session_id` (opt-in persistence available in toolbar & Settings).
- **Hardened local boundaries** — Strict flag allowlists in Custom approval mode, canonical directory confinement for `file://` URLs and worktree operations, and 192-bit CSPRNG Bearer tokens on the loopback browser MCP server.

See [SECURITY.md](SECURITY.md) for full details and vulnerability reporting.

## Contributing & Releases

- Building from source and contribution guidelines: [CONTRIBUTING.md](CONTRIBUTING.md)
- Release history: [CHANGELOG.md](CHANGELOG.md)
- License: MIT — see [LICENSE](LICENSE)
