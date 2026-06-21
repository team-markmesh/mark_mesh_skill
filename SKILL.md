---
name: markmesh
description: Manage a trademark portfolio through MarkMesh's MCP server — list and search trademarks, filings and deadlines, run cross-office trademark searches, and import or refresh filings from national trademark offices. Use when a user asks about their trademarks, filings, renewal deadlines, clients, or wants to search/import a mark from an office (USPTO, EUIPO, DPMA, etc.).
license: MIT
metadata:
  author: MarkMesh LTD
  version: "1.0.0"
---

# MarkMesh — trademark portfolio over MCP

This skill drives the **MarkMesh MCP server**. MarkMesh is a multi-tenant
trademark-management platform; this server exposes a customer's portfolio
(trademarks, filings, deadlines, clients) plus live trademark-office
search/import as MCP tools, scoped to the API key's organisation.

If the MarkMesh MCP tools are **not** available in this session, the server
isn't configured — point the user to `SETUP.md` (get an API key from the
MarkMesh app, add the connector to Claude Desktop, restart). Don't invent a
local fallback; there is no local data.

## How auth & scoping work (read this first)

- Every tool runs as the **API key's organisation**. You only ever see that
  org's data — never assume you can reach another firm's or client's records.
- Two key types: **`mm_live_*`** → real production portfolio;
  **`mm_test_*`** → sandbox (isolated test data, office calls routed to
  sandbox endpoints). Tell the user which one is active if it matters.
- Calls count against the key's rate limit (live ~300/min, test ~60/min) —
  the same budget as the REST API. Don't poll in tight loops; batch your
  reasoning and make deliberate calls.
- Authorisation is enforced server-side by org policies. A tool returning an
  empty list usually means "nothing in your org matches", not an error.

## Tools

**Reads** (each supports `filter`, `sort`, `limit`, `offset` — so one tool
covers both "list everything" and "get one by id"):

- `list_trademarks` — trademarks in the org. Filter by `id`, `name`, etc.
- `list_filings` — filings, one row per trademark × office. Carries status,
  dates, and **deadline fields** (`expiry_date`, `renewal_date`,
  `renewal_status`). Filter by `trademark_id`, `office_id`, `status`.
- `list_clients` — the org's clients (the entities a trademark belongs to).
- `list_organisations` — the org(s) the key can see (its own; plus managed
  orgs for partner/agency keys).

**Office actions:**

- `search_office` — cross-office search for marks matching a term. Read-only;
  results are NOT saved. Args: `query` (required, ≥2 chars), `offices`
  (optional list of ISO codes like `["EU","DE"]` — defaults to a small set),
  `limit`. Use this to discover a mark before importing it.
- `import_filing_from_office` — pull a filing from an office by `office` +
  `number` and save it. Provide EITHER `trademark_id` (attach to an existing
  trademark) OR `name` + `client_id` (create a new trademark first). Returns
  the imported filing.
- `refresh_filing_from_office` — re-sync a filing's office-sourced fields.
  Asynchronous: it enqueues a sync and returns immediately with
  `sync_status: pending`. Re-fetch the filing a moment later to see updates.

## Common workflows

**"What's expiring soon?"** → `list_filings`, then reason over `expiry_date`
/ `renewal_date` / `renewal_status`. Deadlines live on the filing row; there
is no separate deadlines tool.

**"Do we already own MARK X?"** → `list_trademarks` (filter by name) and/or
`list_filings`. For marks NOT yet in the portfolio, `search_office`.

**"Add EU trademark 0181xxxxx for client Acme"** →
1. `list_clients` to resolve the client's `id` (or confirm it exists).
2. `import_filing_from_office` with `office: "EU"`, `number: "0181xxxxx"`,
   and either `trademark_id` or `name` + `client_id`.
3. Confirm the returned filing's status/dates back to the user.

**"Refresh the status of filing Y"** → `refresh_filing_from_office` with the
filing id, then `list_filings` (filter by that id) after a short pause to
read the updated fields.

## Conventions & guardrails

- **Confirm before importing.** `import_filing_from_office` writes to the
  portfolio. Echo what you're about to import (office, number, target
  trademark/client) and get a nod first, unless the user already said "do it".
- **Search before import.** If the user gives a fuzzy mark name rather than an
  exact application/registration number, `search_office` first, show the hits,
  let them pick.
- **Offices are identified by code** (e.g. `EU` = EUIPO, `DE` = DPMA,
  `US` = USPTO). If unsure which office a number belongs to, ask.
- **No destructive tools exist** in this server — you cannot delete or
  overwrite a trademark/filing via MCP. Direct the user to the MarkMesh web
  app for edits/deletions.
- **Don't fabricate ids.** Resolve `trademark_id` / `client_id` via a read
  tool; never guess a UUID.
- **Surface partial office failures.** `search_office` can return hits while
  some offices time out — say so rather than implying the result is complete.

See `reference/tools.md` for the full argument reference and `SETUP.md` for
connection setup.
