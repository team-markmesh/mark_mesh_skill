# Setup — connect Claude to your MarkMesh portfolio

This guide gets an AI agent (Claude Desktop, Claude Code, or any MCP client)
talking to your MarkMesh account. It is written so an **agent can follow it
end-to-end** on the user's behalf, pausing only for the two things the agent
can't do itself: clicking inside the MarkMesh web app to mint a key, and
restarting the desktop client.

## What you need

1. A MarkMesh account (the Free plan is enough to start). Without an
   account you can still connect: the endpoint answers keyless with the
   public trademark search only, rate-limited per IP.
2. The MCP endpoint: `https://markmesh.com/mcp`. (The old
   `/api/v1/mcp` path still works with a key, but use `/mcp`.)
3. An MCP-capable client (Claude Desktop ≥ current, or Claude Code).

## Step 1 — Mint an API key (user action)

The agent cannot create this; it must be done in the MarkMesh web app.

1. Sign in to MarkMesh.
2. Go to **API → Keys** (`/api/keys`).
3. **Create key**. Choose the environment:
   - **Live** (`mm_live_…`) — your real portfolio.
   - **Test** (`mm_test_…`) — sandbox data only; safe for experimenting.
4. Copy the key **now** — it is shown once. Treat it like a password.

> The key is org-scoped: it can only ever see the organisation it was created
> in (plus managed orgs, for partner/agency accounts).

## Step 2 — Add the connector

MarkMesh speaks **streamable-HTTP MCP** with a bearer token. Pick the path
that matches your client.

### Claude Desktop (recommended: `mcp-remote` bridge)

`mcp-remote` bridges the remote HTTP server into Claude Desktop and injects
the `Authorization` header. Edit `claude_desktop_config.json`
(Settings → Developer → Edit Config):

```jsonc
{
  "mcpServers": {
    "markmesh": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://markmesh.com/mcp",
        "--header", "Authorization: Bearer mm_live_REPLACE_ME"
      ]
    }
  }
}
```

Replace the host and key. Save, then **fully quit and reopen Claude Desktop**.

### Claude Desktop (native custom connector)

If your Claude Desktop build supports remote connectors with custom headers:
Settings → Connectors → **Add custom connector** → URL
`https://markmesh.com/mcp`, add header
`Authorization: Bearer mm_live_…`.

### Claude Code

```bash
claude mcp add markmesh --transport http \
  https://markmesh.com/mcp \
  --header "Authorization: Bearer mm_live_REPLACE_ME"
```

## Step 3 — Verify (agent can do this)

After the client restarts, the MarkMesh tools should be available. To confirm,
call `list_organisations` — it should return the org the key belongs to. If
you get an auth error:

- **401 unauthorised** — key missing/typo'd, or the `Authorization` header
  isn't reaching the server (check the `--header` arg / connector config).
- **402 / quota** — the organisation has used its monthly requests. Upgrade
  or turn on top-ups under **Plan and billing**.
- **429** — keyless use is rate-limited per IP; add a key.
- **Empty results everywhere** — likely a `mm_test_*` (sandbox) key against an
  empty sandbox, or a live key in a brand-new org. Confirm which environment
  the key is for.

Then try `list_trademarks` and you're live.

## Security notes

- The key carries the full read + safe-write surface of the MCP server for
  its org. Rotate it in **API → Keys** if exposed; revoking is
  immediate.
- There are **no destructive tools** over MCP (no delete/overwrite) — worst
  case a leaked key can read the org and import/refresh filings, not erase
  data. Still, treat it as a secret.
- Prefer a **test key** while wiring things up; switch to live once verified.

## What you can do once connected

See [`README.md`](README.md) for the capability tour and
[`SKILL.md`](SKILL.md) / [`reference/tools.md`](reference/tools.md) for the
full tool set.
