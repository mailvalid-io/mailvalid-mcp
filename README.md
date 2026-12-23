# mailvalid-mcp

MailValid runs a hosted MCP server at **`https://mailvalid.io/mcp`** (Streamable HTTP transport). Most current MCP clients can connect to it directly — you don't need to install or run anything from this repo in that case.

This repo exists for two reasons:
1. **Documentation** for connecting each major client.
2. **A stdio launcher** (`@mailvalid/mcp`) for clients that only support local stdio servers.

## Tools available on the server

Per [mailvalid.io/docs](https://mailvalid.io/docs):

| Tool | Cost |
|---|---|
| `verify_email` | 1 credit (`unknown` results are free) |
| `submit_bulk_verification` | reserves N credits; unused credits are released |
| `get_bulk_job` | free |
| `list_bulk_jobs` | free |
| `cancel_bulk_job` | free |
| `get_credit_balance` | free — a good first call to check your connection |

Every tool needs your API key. Billing is identical to the REST API, and credits never expire.

Get an API key at [mailvalid.io/register](https://mailvalid.io/register) — 100 free credits, no card.

## Connect directly (recommended)

**Claude Code**

```bash
claude mcp add --transport http mailvalid https://mailvalid.io/mcp --header "X-API-Key: mv_live_your_key_here"
```

**Cursor / VS Code / Windsurf**

See [mailvalid.io/docs/mcp](https://mailvalid.io/docs/mcp) for the exact config file for each client. In general, add an MCP server entry pointing at the URL with your API key as a header:

```json
{
  "mcpServers": {
    "mailvalid": {
      "url": "https://mailvalid.io/mcp",
      "headers": {
        "X-API-Key": "mv_live_your_key_here"
      }
    }
  }
}
```

## Connect via this launcher (Claude Desktop and other stdio-only clients)

```bash
npm install -g @mailvalid/mcp
```

```json
{
  "mcpServers": {
    "mailvalid": {
      "command": "mailvalid-mcp",
      "env": {
        "MAILVALID_API_KEY": "mv_live_your_key_here"
      }
    }
  }
}
```

The launcher bridges stdio to the remote Streamable HTTP endpoint — it does not implement verification logic itself, so tool behavior always matches the hosted server.

## Local development

```bash
npm install
npm run build
MAILVALID_API_KEY=mv_live_your_key node dist/index.js
```

### Tests

```bash
npm test            # offline: runs the launcher against an in-process stub MCP server
npm run test:live   # hits the hosted server and spends credits
```

`npm run test:live` needs `MAILVALID_API_KEY` set; without it those tests skip.

## License

MIT


## MailValid on Glama

[![MailValid Email Verification MCP connector](https://glama.ai/mcp/connectors/io.mailvalid/email-verifier/badges/score.svg)](https://glama.ai/mcp/connectors/io.mailvalid/email-verifier)

The hosted MailValid server is listed on Glama as an MCP connector: [glama.ai/mcp/connectors/io.mailvalid/email-verifier](https://glama.ai/mcp/connectors/io.mailvalid/email-verifier). There you can browse its tools and check its quality score before you connect.
