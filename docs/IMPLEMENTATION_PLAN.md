# mcptunnel roadmap

2026-12-27 · Baseline `bc7d35f` · 0.4.2 source, same Rust code as v0.4.0

**One stdio command → one authenticated URL → one successful tool call.** Keep localhost as the default. Add temporary HTTPS with `--public`.

**P0–P2 completed in 0.5.1.** The [client results](CLIENT_COMPATIBILITY.md) now record one verified public HTTPS client and one localhost client. The 2,880 generated combinations and their checker are gone.

## Completed in source

1. [State loss](../src/upstream/retained.rs) now returns application code `1001` with a reason and a reset command. The previous `-32030` was inside [MCP’s reserved range](https://modelcontextprotocol.io/specification/2026-07-28/basic#error-codes). Failed calls are never replayed.
2. Removed the hosted stub, managed hostnames, inherited authentication and skipped discovery. Registration saves the server definitions before reporting ready. The [read-only example](../README.md#run) shows the same two allowed tools in the CLI count and MCP discovery. See [migration guidance](USER_GUIDE.md#upgrading-from-04x).
3. Claude Code 2.1.358 used Basic over Quick with MCP `2026-07-28`, listed a disposable directory and read the exact unseen file contents. Claude.ai web stopped after `initialize` on that same URL. Revisit the web connector when [new evidence](https://github.com/anthropics/claude-ai-mcp/issues/1214) gives a reproducible fix.

## Scope against [MCP 2026-07-28](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning)

| Decision | Reason |
|---|---|
| Keep [stateless HTTP and discovery](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) alongside [stdio negotiation](../src/upstream/child.rs) and 2025 compatibility. | The gateway already supports per-request metadata and `server/discover`. Codex used `2025-06-18`. A [2025 study](https://arxiv.org/abs/2509.25292) also found mixed transports. Retire compatibility based on actual client traffic. |
| Keep [browser process reuse](releases/v0.4.0.md) opt-in. | [Users need continuity](https://www.reddit.com/r/mcp/comments/1xngywi/i_built_mcptunnel_stdio_mcp_servers_over_http/). The same credentials on one mount can share a browser across conversations. [Application state requires explicit identifiers](https://modelcontextprotocol.io/specification/2026-07-28/basic). Never treat a process as a conversation. |
| Keep Quick JSON-only and request-scoped progress on capable hosts. | [Streamable HTTP allows JSON](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http). [Quick has no SSE](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/#limitations). |
| Keep Basic and [external OAuth](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), tool filtering, origin checks and process isolation. | Preserve access controls at discovery and execution. Stable domains already have an [independent hosting path](USER_GUIDE.md#independent-hosting). Drop managed domains, accounts, billing and built-in token issuance from the plan. |

Skip [deprecated Roots, Sampling, MCP Logging and HTTP+SSE, and removed event replay](https://modelcontextprotocol.io/specification/2026-07-28/changelog). Keep existing resource, prompt and completion forwarding. Revisit interactive input, Tasks, Apps, subscriptions or catalog refresh only when a real workflow is blocked. Neither [draft changes](https://modelcontextprotocol.io/specification/draft/changelog) nor [historical full-suite failures](ENGINEERING_REPORT.md#historical-022-verification) justify implementing every feature.

[October modernization plan](https://github.com/mcptunnel/mcptunnel/blob/bc7d35f93cbfe8915946b7de7f994e5cdaa0d3d8/docs/IMPLEMENTATION_PLAN.md) · [Release evidence](releases/v0.4.0.md)
