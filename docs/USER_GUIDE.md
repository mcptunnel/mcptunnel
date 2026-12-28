# User guide

Start with the [README quick start](../README.md#quick-start). This guide covers installation, endpoint behavior, access controls and operational limits.

[Installation](#installation) · [Ports and paths](#ports-and-paths) · [Clients](#connecting-clients) · [Access controls](#restrict-inspect-stop) · [OAuth](#external-oauth) · [Hosting](#independent-hosting) · [Protocol](#protocol-and-limits) · [Troubleshooting](#troubleshooting)

## Installation

Download a ready-to-run binary from [GitHub Releases](https://github.com/mcptunnel/mcptunnel/releases/latest). **No Rust, Cargo, or repository clone required.** The installer also installs Cloudflare's official `cloudflared` binary if missing. Downloads are checked against SHA-256 digests before installation.

**Windows — PowerShell**

```powershell
irm https://github.com/mcptunnel/mcptunnel/releases/latest/download/install.ps1 | iex
mcptunnel --version
```

**macOS / Linux**

```sh
curl -fsSL https://github.com/mcptunnel/mcptunnel/releases/latest/download/install.sh | sh
```

Open a new terminal, then run `mcptunnel --version`. To keep using the current terminal, run the activation command printed by the installer instead.

Windows installs into `%LOCALAPPDATA%\mcptunnel\bin` and adds it to your user PATH. macOS/Linux installs into `~/.local/bin` and automatically registers it in your zsh, bash or fish startup files. Existing PATH entries and shell settings are preserved; reinstalling does not duplicate them. Neither installer needs administrator access.

You can also [download the archive for your OS and CPU](https://github.com/mcptunnel/mcptunnel/releases/latest), check `SHA256SUMS`, extract it, and put the executable on PATH manually.

### Platform requirements

| Platform | Artifact target | Runtime requirements |
|---|---|---|
| Windows x64 | `x86_64-pc-windows-msvc` | 64-bit Windows; also runs under Windows ARM64 emulation |
| macOS Intel | `x86_64-apple-darwin` | macOS 15+ |
| macOS Apple Silicon | `aarch64-apple-darwin` | macOS 14+ |
| Linux x64 | `x86_64-unknown-linux-gnu` | glibc 2.35+, OpenSSL 3; Ubuntu 22.04+ |
| Linux ARM64 | `aarch64-unknown-linux-gnu` | glibc 2.39+, OpenSSL 3; Ubuntu 24.04+ |

Archives are not code-signed or Apple-notarized. Follow your operating system's normal approval procedure for downloaded executables. Alpine/musl and native Windows ARM64 builds are unavailable. MCP servers need their own runtime; the README quick start and Filesystem examples below use Node.js 22+.

## Ports and paths

| Option | Default | Behavior |
|---|---|---|
| `--public` | Off | Opens Cloudflare Quick HTTPS for this server; the local URL also remains available |
| `--port <port>` | `8000` | Same port shares one listener; another port creates another listener |
| `--path <path>` | `/<server-name>` | Exact MCP endpoint, such as `/team/files`; no extra `/mcp` suffix |

Paths are inferred from common package/executable names: Filesystem → `/filesystem`, `uvx mcp-server-git` → `/git`, `npx @playwright/mcp` → `/playwright`. An inferred collision becomes `/filesystem-2`, `/filesystem-3`, and so on. An explicitly duplicated path on the same port is an error. The same path on different ports is allowed. An occupied port produces an error with a `--port` hint. A custom `daemon.bind` changes the default port for that daemon.

Local and public servers may share a port. Only `--public` servers enter its Cloudflare ingress; local routes, inspection and OAuth metadata are excluded. Public servers on the same port share one temporary origin; different ports use separate origins. The last public server's removal stops its tunnel, and the last server's removal closes its listener. Ports, paths and visibility survive daemon restart; Quick origins can change. Existing pre-0.3 mounts retain their old port and `/slug/mcp` path.

The first `npx` run downloads the requested MCP server. On a slow connection, cache the README example first with `npm exec --yes --package=@modelcontextprotocol/server-filesystem@2026.8.31 -- node --version`, then repeat the command. All Filesystem examples pin the version used in recorded verification. npm deprecates that date-based version in favor of its new semantic versioning; upgrading the example requires a fresh check. Sequential Thinking 2.0.0 requires Node 24+, and its in-memory history is incompatible with modern per-request process isolation. The mount captures the creating CLI's working directory; `--cwd` overrides it. Windows `npx` launchers are resolved automatically.

## Connecting clients

Clients running on your machine can use localhost. Remote services need `--public` or your own HTTPS infrastructure. Use a client supporting HTTP Authorization headers for Basic. ChatGPT Basic support is unverified; use its documented external OAuth or an explicitly anonymous mount. [Client configurations and evidence](CLIENT_COMPATIBILITY.md).

Set the client's Streamable HTTP URL to the complete printed MCP URL and its `Authorization` header value to `Basic <authorization>` (without the `Authorization:` label). Each mount has separate credentials. Save the value privately: it is shown only when the mount is created, not by inspection. JSON creation output also contains credentials. Angle brackets in examples are placeholders.

Public mode prints the provider's announced URL; DNS can take a moment to become ready. If provisioning fails, registration fails and is rolled back. Only explicitly public mounts are exposed through Cloudflare; Basic authentication is still required unless you explicitly select anonymous authentication.

## Restrict, inspect, stop

For a read-only Filesystem endpoint, create a directory you intend to share and allow only the two intended tools:

```sh
mkdir shared
mcptunnel --slug readonly --path /readonly --allow-tool read_text_file --allow-tool list_directory -- npx -y @modelcontextprotocol/server-filesystem@2026.8.31 ./shared
mcptunnel list
mcptunnel inspect readonly
mcptunnel doctor readonly --json
mcptunnel logs readonly
mcptunnel stop readonly
mcptunnel daemon stop --force
```

Use the mount name printed by creation or `list` for management commands. `run` accepts the same options as the bare form. Deny rules override allow rules. `--hide-resources` and `--hide-prompts` block discovery and invocation; completion requests honor these policies too. Request log entries show the method, status and a supported MCP revision or `unknown`. Keep credentials private.

An anonymous public endpoint requires both choices explicitly:

```sh
mcptunnel --public --path /anonymous-files --auth public --allow-tool read_text_file --allow-tool list_directory -- npx -y @modelcontextprotocol/server-filesystem@2026.8.31 ./shared
```

`--public` selects exposure; `--auth public` selects no authentication. Anyone who obtains this URL can invoke its allowed operations.

## External OAuth

The insecure built-in authorization server has been removed. Existing built-in OAuth and inherit-auth mounts fail closed. Recreate them with Basic, explicit public mode, or an external issuer:

```sh
mcptunnel --public --path /private --auth oauth --oidc-issuer https://issuer.example --scope read --allow-tool read_text_file --allow-tool list_directory -- npx -y @modelcontextprotocol/server-filesystem@2026.8.31 "$PWD/shared"
```

Configure your authorization server to issue **RS256 JWT access tokens** whose audience is the exact current full MCP URL. Issuer, subject, audience, expiration, not-before and scopes are validated. Discovery/JWKS uses HTTPS, bounded documents and issuer-scoped cached keys. Tokens never enter stdio parameters or environment variables.

Protected-resource metadata is available at `/.well-known/oauth-protected-resource<path>`; for `/team/files`, use `/.well-known/oauth-protected-resource/team/files`. Your external authorization server owns PKCE, CIMD/registration, consent and refresh tokens. Signing/registration persistence is its responsibility. Tokens for a former Quick URL are rejected after a URL change. Opaque tokens, introspection, other signing algorithms, and an embedded login service are not implemented. Local JWT/HTTP checks pass; the external OAuth login flow remains unverified.

## Independent hosting

For your own reverse proxy/domain, use a configuration file:

```toml
[daemon]
bind = "127.0.0.1:8000"
[tunnel]
default_mode = "local"
external_origin = "https://mcp.your-domain.example"
```

Point `MCPTUNNEL_CONFIG` at this file, restart the daemon, and create local mounts on that port. Route your HTTPS origin to the loopback bind, preserving Host/auth/MCP headers and disabling proxy buffering for SSE. Recreate mounts when changing their exposure. `MCPTUNNEL_STATE_DIR` optionally isolates state; otherwise `doctor` reports platform paths. Invalid configuration fails closed.

A Quick URL is temporary. After a reconnect, copy the new URL and obtain a fresh OAuth token for that exact resource if needed.

### Upgrading from 0.4.x

Stop obsolete mounts using the previous binary before upgrading. Remove `--tunnel managed`, `--hostname` and `--auth inherit` from commands. Use local or Quick with Basic or external OAuth. Unsupported saved authentication or routing settings stop startup instead of changing exposure. Keep the default localhost mode for a stable reverse proxy.

Remove `--probe lazy`, `--probe off` and their `defaults.probe_mode` equivalents. Recreate mounts without saved definitions. Registration now completes discovery and saves definitions before reporting ready. `list` counts allowed tools from that snapshot. Restart the daemon after upgrading when you are ready to lose any live process state.

Cloudflare documents Quick Tunnels as development-only and without SSE. URLs change on restart/reconnect, clients need the replacement URL, and there is no uptime guarantee. The official Filesystem MCP example passed actual public Quick HTTPS checks with Basic auth, discovery, read/list and write denial on Windows. A newly announced URL can briefly precede DNS readiness. [Provider documentation](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/).

## Protocol and limits

| Connection | Implemented behavior |
|---|---|
| 2026-07-28 | Per-request version/client capabilities metadata, `server/discover`, no mandatory initialize or protocol session ID |
| 2025-11-25 / 2025-06-18 / 2025-03-26 | Initialize, returned session ID, mount/principal binding, session cleanup |
| Modern HTTP to legacy stdio | SDK discovery/initialization negotiation; typed request adaptation; preserved schemas, content, structured content, pagination, errors and relevant metadata |
| Quick Tunnel | Synchronous JSON only; progress suppressed; temporary random origin |
| Independently hosted local mode | JSON and request-scoped progress SSE; proxy must support streaming |

By default, modern operations spawn a separate stdio process per request. Opt-in `--keep-alive` in 0.4.0 or newer changes this lifetime for authenticated mounts, as described below. Legacy sessions reuse one process each. Default modern requests do not preserve upstream in-memory state across calls: conversation history, counters and cached session data restart each time. This isolates principals but makes stateful tools such as Sequential Thinking unsuitable for modern clients that expect continuity. Disk-backed data can persist, as in the read-only Filesystem quick start. Legacy initialized sessions preserve one child's in-memory state only until that session expires, is deleted, crashes or the daemon stops. Each modern operation also pays process startup cost. Upstream processes run with the operator's permissions; the gateway is not an OS sandbox. Process groups/jobs terminate descendants during cleanup.

### Keep upstream state

Install 0.4.0 or newer. Add `--keep-alive` before `--` when creating a Basic- or external-OAuth-authenticated mount. Old mounts and omitted configuration remain `request` lifetime; legacy initialized sessions are unaffected.

```sh
mcptunnel --keep-alive --path /browser -- npx -y @playwright/mcp@0.0.84 --browser chrome --headless --isolated
mcptunnel inspect <mount> --json
mcptunnel reset <mount> --json
```

The existing client URL and Authorization configuration are sufficient. Modern requests remain independent HTTP exchanges: no new initialize handshake, `Mcp-Session-Id`, modern DELETE or automatic downgrade is introduced.

| Boundary | Behavior |
|---|---|
| Workspace | Immutable mount ID. Create a separate mount/path for independent workflows. |
| Basic | All holders of the mount credentials share one retained context, including different clients. |
| OAuth | Exact validated issuer + subject + canonical granted scope set. Token refresh with the same identity/scopes retains state; different scopes do not inherit it. Auth and per-tool scopes are checked for every call. |
| Anonymous auth | Retention is rejected. `--public` is a separate tunnel option and works with authenticated retention. |
| Concurrency | One forwarded operation per context; a concurrent request receives HTTP 429. Other contexts can run independently. |
| Resource bound | Retained contexts and legacy sessions share the configured per-mount limit (default 8) and global limit (256). Lost contexts occupy a slot until reset. |
| Idle/hard lifetime | Existing `defaults.session_idle_ttl` (15m) and `session_hard_ttl` (12h) apply. Active calls are protected from idle expiry, but not the hard deadline. |
| State loss | Expiry, crash, malformed/disconnected transport or uncertain cancellation/timeout closes the owned process. JSON-RPC error `1001` (formerly `-32030`, now reserved for MCP) includes a sanitized reason and reset command. No tool call is replayed. Ordinary tool/MCP errors retain the process. |
| Reset | Local permission-restricted admin IPC only. Clears every retained owner on the named mount, keeping its URL, credentials and legacy sessions. The next valid operation starts fresh. |
| Daemon restart | Restored retained mounts report `daemon_restarted` and require `mcptunnel reset <mount>` once. Old browser state cannot be recovered. |
| Diagnostics | `inspect`/`doctor` expose counts, generation and sanitized status/loss reason. Doctor does not start a second copy of a retained server or reset it. |

Retained state stays only in daemon memory. Separate upstream processes do not isolate filesystem data or browser profiles that the upstream deliberately shares. Use the browser server's isolated profile/context option (`--isolated` in the example) and separate mounts where needed; mcptunnel remains outside the role of an OS sandbox.

The CLI preflights daemon capability `modern_upstream_retention_v1` before creating a retained mount or resetting one. An older daemon is rejected with an explicit update/restart instruction; the CLI never automatically restarts an existing daemon. Creation also echoes `upstream_lifetime: retained`. Missing DB/JSON/IPC fields default to `request`; unknown stored lifetime values fail closed.

One local wire check of the actual browser server is recorded in [0.4.0 release notes](releases/v0.4.0.md). It is not account-backed AI-client, external OAuth, public Quick Tunnel, cross-platform or full optional-conformance evidence.

Limits: 1 MiB HTTP body, 10-second body timeout, 4 MiB stdio message, 15-second startup, 60-second request, 64 global requests, default 8 requests per mount/session, default 8 sessions per mount, and 256 sessions globally. Discovery is bounded to 4,096 entries, 64 pages and 16 MiB per catalog. Request timeout and SSE disconnect cancellation are verified. Reinitialize a legacy session after its upstream crashes.

Tasks, subscriptions/replay, interactive MRTR, sampling/elicitation callbacks, logging, and MCP Apps are unsupported. They are not advertised. GET subscription streams return 405. No deprecated HTTP+SSE transport is added. Independent request-scoped progress does not imply subscription or interactive support.

The gateway passes the explicitly selected supported conformance subset. **Full conformance does not pass:** current scored checks are 93 pass/10 fail, previous stable checks 53 pass/8 fail. Remaining failures concern interactive MRTR and unimplemented logging/callback/subscription scenarios. [Exact results and reproducible commands](ENGINEERING_REPORT.md) are retained; this is not full protocol certification.

## Troubleshooting

| Symptom | Action |
|---|---|
| 400 / -32020 | Match protocol/method/name/annotated parameter headers to the body; current requests require per-request `_meta` |
| 400 / -32022 | Select one of the four supported revisions; keep the negotiated legacy session version |
| 401 | Supply the creation Basic header or a valid resource-bound external JWT; do not use credential URLs |
| 403 | Check Host/Origin and required OAuth scopes |
| JSON-RPC -32010 | The mount policy denies this operation; check allow/deny and resource/prompt settings |
| 404 | Use the full mount URL; reinitialize an expired legacy session; check unsupported method names |
| 405 / 406 / 415 | GET subscriptions are unsupported; POST accepts JSON plus SSE in Accept and requires application/json Content-Type |
| 429 | Reduce active requests/sessions or review configured limits |
| 503 after upgrading | Run `mcptunnel doctor <mount>`. Recreate mounts that lack saved definitions. |
| Port occupied / path duplicated | Choose `--port` / `--path`; explicit conflicts never silently change your endpoint |
| Missing provider URL | Run doctor/tunnel status; install cloudflared and check network access |
| Upstream failure | Verify executable path, cwd/env and clean JSON-RPC stdout; run `doctor` |
| OAuth reconnect fails | Authorize for the replacement Quick resource URL; verify AS PKCE/CIMD/registration configuration |

## Verification and contributing

Building from source is for contributors (Rust 1.88.0 pinned by `rust-toolchain.toml`, Node 22+):

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets
cargo build --release
cargo build --example fake_cloudflared
node scripts/smoke-routing.mjs
```

Tests include real HTTP/stdio processes, Windows IPC, process-tree cleanup, and the real 60-second timeout. Version 0.3.1 passed Linux/macOS/Windows CI: 66 Rust tests per platform, shared/multiple listener and public isolation checks, and 50 supported conformance scenarios. All five native targets passed real installation and Filesystem MCP checks; Unix targets also verified automatic persistent PATH in native shells. [Current verification and candidate checksums](INSTALLER_PATH_RESULTS.json) and [earlier routing/public Quick verification](LOCAL_ROUTING_RESULTS.json) are recorded. Each tagged release must repeat these checks and pass actual binary-installation and official Filesystem MCP checks on all five release targets before publication. See [observed client connections](CLIENT_COMPATIBILITY.md) for separate client results.

Maintainers: see [release procedure and installer options](RELEASING.md).

See [research](RESEARCH.md), [protocol/security audit](PROTOCOL_AUDIT.md), [client compatibility](CLIENT_COMPATIBILITY.md), and [engineering report](ENGINEERING_REPORT.md). Licensed under [MIT](../LICENSE).
