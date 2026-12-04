# Installing PlugKit (instructions for AI agents)

PlugKit is a **remote** MCP server. There is nothing to clone, build or run:
do not look for a `package.json`, a Dockerfile or a `npx` command in this
repository. It only holds documentation.

- Server URL: `https://api.plugkit.co/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 (PKCE, dynamic client registration). No client id or secret
  to configure. An API key sent as `Authorization: Bearer sk_...` also works.

## Cline

Add this entry to `cline_mcp_settings.json` (VS Code: MCP Servers → Configure;
CLI: `~/.cline/data/settings/cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "plugkit": {
      "type": "streamableHttp",
      "url": "https://api.plugkit.co/mcp"
    }
  }
}
```

Or, with the Cline CLI:

```bash
cline mcp add plugkit https://api.plugkit.co/mcp --transport http --yes
```

Then ask the user to authorize the server (Cline's MCP menu → **Authorize
OAuth**). A PlugKit sign-in page opens in their browser; they choose read-only
or full access and approve. Never ask the user to paste an API key into the
chat.

If the user prefers an API key (created at https://plugkit.co/dashboard), add
it as a header instead of using OAuth:

```json
{
  "mcpServers": {
    "plugkit": {
      "type": "streamableHttp",
      "url": "https://api.plugkit.co/mcp",
      "headers": { "Authorization": "Bearer ${PLUGKIT_API_KEY}" }
    }
  }
}
```

## Check that it works

Call the `whoami` tool. It returns the user's profiles and connected social
accounts. If it fails with 401, the authorization step was not completed.

## Requirements

A PlugKit account (https://plugkit.co, paid plans with a 7-day free trial) with
at least one connected social account.

Other clients: https://docs.plugkit.co/mcp/clients
