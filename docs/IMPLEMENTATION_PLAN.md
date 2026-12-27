# mcptunnel roadmap

Proposed 2026-12-27 · Baseline `bc7d35f` · 0.4.2 source, same Rust code as v0.4.0

**One stdio command → one authenticated URL → one successful tool call.** Keep localhost as the default. Add temporary HTTPS with `--public`.

The [2,880-row matrix](CLIENT_COMPATIBILITY.md) has three real-client passes, all from [one localhost Codex CLI run](CODEX_E2E_RESULTS.json). Our next target is **one named remote client reading a file through Quick**, up from zero recorded. Stop there.

## Ship in this order

### 1. Fix one protocol violation

[State loss](../src/upstream/retained.rs) returns `-32030` inside [MCP’s reserved range](https://modelcontextprotocol.io/specification/2026-07-28/basic#error-codes). Move it to an application code such as `1001` and document the change. The existing crash check should receive the new code, `data.reason` and a reset command. Never replay the failed tool call.

Reproduced on installed v0.4.0 with Basic and `--keep-alive`. A 2026-07-28 HTTP client discovered the [2025-11-25 stdio fixture](../tests/fixtures/legacy.cjs), listed two allowed tools and got counter value 1 without a session header. Calling the fixture’s `crash` tool returned `-32030`.

### 2. Cut the CLI down to working choices

- Remove the [hosted-service stub](../src/tunnel/managed.rs), `--tunnel managed`, `--hostname` and `--auth inherit`. Reject obsolete configurations explicitly. Never silently switch exposure or authentication.
- Retire `--probe lazy` and `--probe off` with migration guidance. [Both report ready without probing](../src/daemon/admin_api.rs). [Discovery and annotated header validation](../src/gateway/bridge.rs) depend on saved definitions. Probe at registration and mark ready only after saving.
- Apply the existing tool policy to the CLI count. On a fresh [read-only example](../README.md#run), `list` should report two tools and `tools/list` should expose exactly `list_directory` and `read_text_file`.

### 3. Prove the remote path once

Use a disposable folder, a file containing an unseen random value, and `--public` with Basic. In [Claude custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), select API key → Authorization (no prefix) and paste the full `Basic …` value. This configuration is documented. The connection remains unverified.

Pass when Claude lists the folder and reads back the exact value. Record the actual revision and result, remove the connector and mount, and retain no secrets. Replace the generated matrix and its row-count check with one row per observed client flow. Keep protocol test results separate.

## Scope against [MCP 2026-07-28](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning)

| Decision | Reason |
|---|---|
| Keep [stateless HTTP and discovery](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) alongside [stdio negotiation](../src/upstream/child.rs) and 2025 compatibility. | The gateway already supports per-request metadata and `server/discover`. Codex used `2025-06-18`. A [2025 study](https://arxiv.org/abs/2509.25292) also found mixed transports. Retire compatibility based on actual client traffic. |
| Keep [browser process reuse](releases/v0.4.0.md) opt-in. | [Users need continuity](https://www.reddit.com/r/mcp/comments/1xngywi/i_built_mcptunnel_stdio_mcp_servers_over_http/). The same credentials on one mount can share a browser across conversations. [Application state requires explicit identifiers](https://modelcontextprotocol.io/specification/2026-07-28/basic). Never treat a process as a conversation. |
| Keep Quick JSON-only and request-scoped progress on capable hosts. | [Streamable HTTP allows JSON](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http). [Quick has no SSE](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/#limitations). |
| Keep Basic and [external OAuth](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), tool filtering, origin checks and process isolation. | Preserve access controls at discovery and execution. Stable domains already have an [independent hosting path](USER_GUIDE.md#independent-hosting). Drop managed domains, accounts, billing and built-in token issuance from the plan. |

Skip [deprecated Roots, Sampling, MCP Logging and HTTP+SSE, and removed event replay](https://modelcontextprotocol.io/specification/2026-07-28/changelog). Keep existing resource, prompt and completion forwarding. Revisit interactive input, Tasks, Apps, subscriptions or catalog refresh only when a real workflow is blocked. Neither [draft changes](https://modelcontextprotocol.io/specification/draft/changelog) nor [historical full-suite failures](ENGINEERING_REPORT.md#historical-022-verification) justify implementing every feature.

[October modernization plan](https://github.com/mcptunnel/mcptunnel/blob/bc7d35f93cbfe8915946b7de7f994e5cdaa0d3d8/docs/IMPLEMENTATION_PLAN.md) · [Release evidence](releases/v0.4.0.md)
