# Client compatibility

## Observed connections

Each row records one real client flow. Gateway fixtures and [conformance checks](CONFORMANCE_RESULTS.json) have separate results.

| Date and client | mcptunnel and connection | MCP | Result |
|---|---|---|---|
| 2026-12-27 · Claude Code 2.1.358 | 0.5.1 · Quick HTTPS · Basic | `2026-07-28` | **Passed**. Stateless discovery, list directory and read file. |
| 2026-12-27 · Claude.ai web custom connector | 0.5.1 · same Quick HTTPS URL · Basic | `2025-11-25` | **Stopped after initialization**. HTTP 200 with session ID. No subsequent notification or tool request arrived. [Similar reports](https://github.com/anthropics/claude-ai-mcp/issues/1214). |
| 2026-10-22 · [Codex CLI 0.146.0](CODEX_E2E_RESULTS.json) | 0.3.5 · localhost HTTP · Basic | `2025-06-18` | **Passed**. Initialization, tool discovery, file read and session deletion. |

Claude Code ran on the Mac hosting the test folder, with built-in tools disabled and only the public URL configured. Traffic crossed Cloudflare's edge. A loopback observer recorded method, revision and status. The upstream was `@modelcontextprotocol/server-filesystem@2026.8.31`.

- `server/discover`, `tools/list` and both `tools/call` requests returned HTTP 200 without a session ID.
- Claude Code saw only `list_directory` and `read_text_file` and called them in order. The returned filename and random 128-bit value matched the only file. The prompt supplied just the directory path and instructions.
- The temporary connector, credentials, mount, daemon, tunnel and folder were removed. The reason Claude.ai stopped remains unknown.

## Copy/paste connection configurations

Create a mount with the [read-only example](../README.md#run). Use localhost for local clients or add `--public` for temporary HTTPS. Replace the example URL with the full printed URL including its path. The header value starts with `Basic` followed by a space and omits the `Authorization:` label. Only the flows above have client evidence.

### Codex

Add to your user or trusted project `config.toml`. Supply `MCPTUNNEL_AUTHORIZATION` in the environment of the Codex process with the full Basic header value. The client supports `env_http_headers`; this keeps credentials out of the file. [Configuration reference](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).

```toml
[mcp_servers.demo]
url = "https://RANDOM.trycloudflare.com/filesystem"
env_http_headers = { Authorization = "MCPTUNNEL_AUTHORIZATION" }
```

For an external OAuth mount, omit the fixed header and use the client's documented MCP login. Its authorization server must support the client's registration flow and issue tokens for the current mount URL.

### Claude Code

For a temporary connection, put this JSON in a private file outside the repository and start `claude --strict-mcp-config --mcp-config /path/to/private.json`. Replace both placeholders. Remove the file when finished. For recurring use, see [environment variables in project configuration](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcpjson).

```json
{
  "mcpServers": {
    "demo": {
      "type": "http",
      "url": "https://RANDOM.trycloudflare.com/public-files",
      "headers": { "Authorization": "Basic BASE64_CREDENTIALS" }
    }
  }
}
```

Ask Claude to use only `demo` to list the **absolute path on the server** and read the listed text file. Use `mcptunnel logs <mount>` to see the requests.

### Cursor

Save in `.cursor/mcp.json`. Set the environment variable before starting Cursor. For external OAuth, omit the Basic header and follow the client's OAuth setup. [Remote configuration](https://cursor.com/docs/mcp).

```json
{
  "mcpServers": {
    "demo": {
      "url": "https://RANDOM.trycloudflare.com/filesystem",
      "headers": { "Authorization": "${env:MCPTUNNEL_AUTHORIZATION}" }
    }
  }
}
```

### VS Code / GitHub Copilot

Save in `.vscode/mcp.json`. The input asks privately for the full header value. For external OAuth, omit the fixed header/input and use the client's authentication prompt. [HTTP and input configuration](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

```json
{
  "servers": {
    "demo": {
      "type": "http",
      "url": "https://RANDOM.trycloudflare.com/filesystem",
      "headers": { "Authorization": "${input:mcptunnelAuthorization}" }
    }
  },
  "inputs": [
    {
      "id": "mcptunnelAuthorization",
      "type": "promptString",
      "description": "mcptunnel full Basic Authorization value",
      "password": true
    }
  ]
}
```

### OpenAI API

For the current **Agents API**, configure the nested HTTP transport in the MCP tool at session creation. Use `headers.Authorization` for Basic. For OAuth use `authorization: "Bearer ACCESS_TOKEN"` instead; use one Authorization source. Anonymous mounts omit both. [API transport reference](https://developers.openai.com/api/docs/guides/agents-api/tools/mcp).

```json
{
  "type": "mcp",
  "server_label": "demo",
  "transport": {
    "type": "http",
    "server_url": "https://RANDOM.trycloudflare.com/filesystem",
    "headers": { "Authorization": "Basic BASE64_CREDENTIALS" }
  },
  "required": true
}
```

This is an Agents API fragment; do not assume identical fields in other API surfaces. API invocation, billing and token acquisition were NOT TESTED.

### ChatGPT

Use the custom MCP connection flow with the full HTTPS URL. Select external OAuth for a private mount or no authentication only for an explicitly public mount. Basic configuration is NOT TESTED; do not put credentials in the URL or change the mount to public implicitly. [Connection reference](https://developers.openai.com/api/docs/guides/custom-mcp-server), [auth reference](https://developers.openai.com/plugins/build/auth).

### Claude.ai web

In [custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), enter the full HTTPS URL. For Basic, choose **API key → Authorization (no prefix)** and supply the full `Basic …` value. This reached initialization in our test. For a verified Quick connection use Claude Code above. Keep authentication enabled.

## Limits

Quick returns JSON. Independent hosting supports request-scoped progress over SSE. See [transport limits](USER_GUIDE.md#protocol-and-limits), [browser process continuity](releases/v0.4.0.md) and [historical protocol results](ENGINEERING_REPORT.md#historical-022-verification). External OAuth sign-in, an independent public reverse proxy and live client reconnection after URL rotation remain unverified.
