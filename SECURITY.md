# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via [GitHub Security Advisories](https://github.com/netdur/desk420/security/advisories/new) on `netdur/desk420`. Please include:

- A clear description of the issue and its impact
- Reproduction steps or a minimal proof of concept
- Any affected macOS / `grok` CLI / Desk420 version details

## Desk420 Security Model

Desk420 enforces several local security boundaries by design:

- **No credential file access**: Desk420 never opens `~/.grok/auth.json` or logs OAuth/bearer tokens. Authentication and billing queries go strictly through the `grok` CLI over ACP stdio.
- **Per-tab isolated built-in browser**: Each open browser tab owns a dedicated `WKWebView` backed by its own non-persistent `WKWebsiteDataStore` so tabs never share Safari cookies, logins, or browsing history, and switching tabs preserves in-memory page state and navigation history.
- **Per-session authenticated loopback browser MCP**: `desk420-browser` binds strictly to `127.0.0.1` on a PID-derived loopback port (`42100 + pid % 8000`, probing sequentially if busy) and mints a separate cryptographically random 192-bit Bearer token per conversation, verified with constant-time comparison (`crypto::bytes_equal`) before reading request bodies. Each token is bound to both its originating conversation's project directory and its conversation-owned browser tabs — concurrent conversations cannot inspect or drive each other's pages or user-opened tabs, and tokens are reused across reloads and revoked when a conversation is deleted. If cryptographic randomness fails, the server refuses to start rather than falling back to a guessable token.
- **Canonical scheme & `file://` confinement**: Browser MCP calls, post-navigation tool reads/evaluations, and `desk420://browser` deep links allow standard `http://` and `https://` URLs inside the isolated non-persistent browser, block dangerous schemes (`javascript:`, `data:`, etc.), and confine `file://` URLs strictly to the conversation's canonical project directory (resolving symlinks and checking exact directory boundaries).
- **Per-conversation approval isolation & strict read-only Custom allowlist**: Tool approval modes (`Ask`, `Auto-approve`, `Custom`) are tracked per conversation rather than globally. `Custom` mode uses strict per-command flag allowlists (never flag deny-lists), rejects shell metacharacters, and confines `Read`, `Search`, and file-reading shell commands canonically to the conversation's project directory; out-of-project reads, file edits, and all other tools/commands require user confirmation.
- **External deep links (`desk420://new`)**: Deep links never auto-send prompts, always force `Ask` approval mode, and display a visible banner in the composer marking the folder and prompt as externally supplied so the user can review them before starting a run.
- **External ACI consent gate (default: Ask)**: External agents connecting to Desk420's local Agent-Controlled Interface MCP server are gated behind an explicit user consent prompt by default (**Settings → Grok → Agent Access**), and can be disabled completely (`Off`) or opened only when explicitly chosen. Note that ACI consent is keyed on the client's self-declared name; another local process running under the same macOS user account could reuse an already-allowed client name, so set **Agent Access** to `Off` if you do not use local ACI automation.
