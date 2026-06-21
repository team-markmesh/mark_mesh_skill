# MarkMesh MCP — manage trademarks from your AI assistant

Connect Claude (Desktop or Code) — or any [Model Context
Protocol](https://modelcontextprotocol.io) client — to your **MarkMesh**
trademark portfolio. Ask about your marks, filings and renewal deadlines in
plain language, run cross-office trademark searches, and import filings from
national offices, all scoped to your organisation.

> Built for trademark lawyers, agencies and IP teams who already use MarkMesh
> and want their portfolio one question away inside their assistant.

## Quickstart

1. **Get an API key** — in MarkMesh, go to *Developers → API keys* and create
   one (`mm_test_…` to experiment, `mm_live_…` for your real portfolio).
2. **Add the connector** — point your client at
   `https://<your-markmesh-host>/api/v1/mcp` with header
   `Authorization: Bearer <your-key>`. Full steps in **[SETUP.md](SETUP.md)**.
3. **Ask** — restart your client and try *"What trademark renewals are coming
   up?"* or *"Search EUIPO and DPMA for ACME."*

## What you can ask

| You say | It uses |
|---|---|
| "List my trademarks for client Acme." | `list_trademarks`, `list_clients` |
| "What's expiring in the next 90 days?" | `list_filings` (deadline fields) |
| "Is ACME already registered in the EU?" | `list_trademarks` + `search_office` |
| "Search USPTO and EUIPO for 'orbital'." | `search_office` |
| "Import EU trademark 018xxxxxx for Acme." | `import_filing_from_office` |
| "Refresh the status of that filing." | `refresh_filing_from_office` |

## Capabilities & limits

- **Read** your trademarks, filings (with renewal/expiry deadlines), clients
  and organisations.
- **Search** national/regional offices (USPTO, EUIPO, DPMA, and more) for
  marks — without saving anything.
- **Import** a filing from an office into your portfolio, and **refresh** an
  existing filing's office-sourced data.
- **Scoped & safe**: every request is limited to your organisation, charged to
  your API key's rate limit, and gated by the same permissions as the MarkMesh
  app. There are **no delete/overwrite tools** over MCP — destructive edits stay
  in the web app.
- **Sandbox**: a `mm_test_*` key works against isolated sandbox data with
  office calls routed to test endpoints — ideal for trying things safely.

## Docs

- **[SETUP.md](SETUP.md)** — get a key and wire up Claude Desktop / Claude Code.
- **[SKILL.md](SKILL.md)** — the agent skill (drop into a Claude Code skills
  dir, or use as guidance for any MCP client).
- **[reference/tools.md](reference/tools.md)** — full tool + argument reference.

## Support

Questions or a key that won't connect → your MarkMesh administrator, or the
*Developers* section of the app. Found a bug in this skill/doc → open an issue
on this repo.

---

MIT licensed. © MarkMesh LTD.
