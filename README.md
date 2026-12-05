# Hostino MCP

Connect your AI assistant to your [Hostino](https://www.hostino.ai) account. Claude, Claude Code, ChatGPT, Cursor, VS Code, Codex, Gemini CLI and any other MCP client can then manage your hosting, domains, DNS, SSL, WordPress, Node.js deploys, GPU servers, invoices and support tickets when you ask in plain words.

```
https://mcp.hostino.ai/mcp
```

- **Hosted and remote:** nothing to install. It uses Streamable HTTP.
- **Browser sign-in (OAuth 2.1 + PKCE):** no API key in a config file or a chat.
- **97 tools in 13 areas:** see [TOOLS.md](TOOLS.md).
- **You stay in control:**
  - every permission is shown on a consent page;
  - purchases and payments need your own confirmation;
  - connected apps can be revoked any time.

> Status: **public preview**. Tools are added often; this repository follows what is live.

Listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.Hostino-ai/hostino) as `io.github.Hostino-ai/hostino`.

[فارسی](README.fa.md) · [Website](https://www.hostino.ai/mcp) · [Docs](https://docs.hostino.ai/en/ai-mcp/) · [Tools](TOOLS.md) · [Permissions](docs/permissions.md)

## Connect

The first time you use it, your browser opens: sign in with your Hostino account and approve the permissions.

### Claude Code

```bash
claude mcp add --transport http --scope user hostino https://mcp.hostino.ai/mcp
```

Then type `/mcp` → `hostino` → **Authenticate**.

### Codex

```bash
codex mcp add hostino --url https://mcp.hostino.ai/mcp
codex mcp login hostino
```

### Gemini CLI

```bash
gemini mcp add --transport http -s user hostino https://mcp.hostino.ai/mcp
```

Then run `/mcp auth hostino` inside Gemini CLI.

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=hostino&config=eyJ1cmwiOiJodHRwczovL21jcC5ob3N0aW5vLmFpL21jcCJ9) (one click), or add this to `~/.cursor/mcp.json` and click **Connect** in Settings → MCP:

```json
{
  "mcpServers": {
    "hostino": { "url": "https://mcp.hostino.ai/mcp" }
  }
}
```

### VS Code (Copilot agent mode)

[Add to VS Code](https://vscode.dev/redirect/mcp/install?name=hostino&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.hostino.ai%2Fmcp%22%7D), or create `.vscode/mcp.json`:

```json
{
  "servers": {
    "hostino": { "type": "http", "url": "https://mcp.hostino.ai/mcp" }
  }
}
```

### Windsurf / Antigravity

```json
{
  "mcpServers": {
    "hostino": { "serverUrl": "https://mcp.hostino.ai/mcp" }
  }
}
```

### Claude (web, desktop, mobile)

1. Go to **Customize → Connectors → + Add → Add custom connector**.
2. Use the name `hostino` and the URL `https://mcp.hostino.ai/mcp`.
3. Click **Connect** and sign in.

### ChatGPT

1. Go to [chatgpt.com/plugins](https://chatgpt.com/plugins) and click **+ → Add custom MCP server**.
2. Enter the URL with **OAuth** authentication.

Available on the plans where ChatGPT supports custom MCP servers.

### Any other client

Add `https://mcp.hostino.ai/mcp` as a remote **Streamable HTTP** server with OAuth. Clients that only support local (stdio) servers can use a bridge:

```json
{
  "mcpServers": {
    "hostino": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.hostino.ai/mcp"] }
  }
}
```

More clients (Cline, OpenCode, Qwen Code, Kimi Code, DeepSeek and GLM through Claude Code, and others) are covered in the [docs](https://docs.hostino.ai/en/ai-mcp/).

## What you can ask

- "When do my domains renew?"
- "Deploy this Next.js project to my Node.js hosting."
- "Update my WordPress site and tell me the result."
- "Set up Google Workspace email on example.com; show me the changes first."
- "Is my site reachable from Iran and Germany? How fast is it on mobile?"
- "Which GPUs are free right now, and what do they cost per hour?"

More in [examples/prompts.md](examples/prompts.md).

## Load only some tools

Some clients work better with fewer tools. Add the areas you need to the URL:

```
https://mcp.hostino.ai/mcp/deploy,dns,ssl
```

Areas:
- `account`
- `billing`
- `orders`
- `deploy`
- `hosting`
- `domains`
- `dns`
- `ssl`
- `wordpress`
- `seo`
- `gpu`
- `apps`
- `support`

`account` is always included.

## Security

- **Access is scoped:** every tool works only on the account you signed in with, and only with the permissions you approved ([permissions](docs/permissions.md)).
- **Purchases and payments are never automatic:** you type a confirmation phrase that contains the exact amount, or approve on a Hostino page. There are also caps on amount and orders per day.
- **Unknown apps are flagged:** apps that are not verified show a warning on the sign-in page, together with their real redirect address. They can never pay or open cPanel.
- **Revoking is immediate:** see and revoke connected apps and API tokens in the Hostino panel (**API / MCP**) or at [auth.hostino.ai/app](https://auth.hostino.ai/app).
- **Reporting a vulnerability:** see [SECURITY.md](https://github.com/Hostino-ai/.github/blob/main/SECURITY.md). Please do not open a public issue.

## REST API

The same features are available as a REST API with personal access tokens: [Hostino-ai/hostino-api](https://github.com/Hostino-ai/hostino-api).

## Feedback

Found a bug, or missing a tool? [Open an issue](https://github.com/Hostino-ai/hostino-mcp/issues/new/choose). For anything about your own account, open a ticket in the [Hostino panel](https://panel.hostino.ai/?view=support).

## License

The documentation and examples in this repository are under the [MIT License](LICENSE). The hosted service is covered by Hostino's terms of service.
