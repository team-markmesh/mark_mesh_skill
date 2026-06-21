# Tool reference

All tools are scoped to the API key's organisation and run under the same
policies + rate limits as the MarkMesh REST API. Read tools share a common
parameter set; office tools are listed individually.

## Read tools

`list_trademarks`, `list_filings`, `list_clients`, `list_organisations`.

Shared parameters (all optional):

| Param | Type | Notes |
|---|---|---|
| `filter` | object | Field filters, e.g. `{"name": "Acme"}` or `{"id": "<uuid>"}`. Use to fetch a single record by id. |
| `sort` | string | e.g. `"-inserted_at"` (descending). |
| `limit` | integer | Page size. |
| `offset` | integer | Skip N records (pagination). |

Notable fields by resource:

- **`list_trademarks`** → `id`, `name`, `client_id`, `organization_id`,
  `inserted_at`.
- **`list_filings`** → `id`, `trademark_id`, `office_id`, `status`,
  `application_number`, `registration_number`, `filing_date`,
  `registration_date`, `publication_date`, **`expiry_date`**,
  **`renewal_date`**, **`renewal_status`**, `sync_status`, `last_synced_at`.
  Deadlines live here — there is no separate deadlines tool.
- **`list_clients`** → `id`, `name`, `type`, `status`, `contact_email`.
- **`list_organisations`** → `id`, `name`, `is_sandbox`. Returns the key's own
  org (and managed orgs for partner/agency keys).

> **Argument shape:** `search_office`, `import_filing_from_office` and
> `refresh_filing_from_office` are generic actions, so their arguments are
> nested under an `input` object — e.g.
> `{"name":"search_office","arguments":{"input":{"query":"acme"}}}`. The tool's
> JSON schema declares this (`required: ["input"]`), so MCP clients (Claude)
> build the call correctly on their own; only hand-written requests need to add
> the wrapper. The read tools (`list_*`) take their params flat.

## `search_office`

Cross-office trademark search. **Read-only** — nothing is persisted.

| Param | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | The mark text. Min 2 characters. |
| `offices` | array of string | no | ISO codes, e.g. `["EU","DE","US"]`. Empty/omitted → a small default set (rate-limit protection). |
| `limit` | integer | no | Per-office page size (default 25, max 100). |

Returns a list of result objects: `office`, `mark_text`, `mark_type`,
`application_number`, `registration_number`, `publication_number`, `status`,
`owner_name`, `representative_name`, `filing_date`, `registration_date`,
`publication_date`, `expiry_date`, `nice_classes`, `vienna_classes`.

> Some offices may time out while others succeed — treat results as a merged
> best-effort set, not a guarantee of completeness.

## `import_filing_from_office`

Pull a filing from an office and **save it** to the portfolio. Returns the
imported filing record.

| Param | Type | Required | Notes |
|---|---|---|---|
| `office` | string | yes | Office code, e.g. `"EU"`, `"DE"`, `"US"`. |
| `number` | string | yes | Application or registration number. |
| `trademark_id` | uuid | one-of | Attach the filing to this existing trademark. |
| `name` | string | one-of | With `client_id`: create a new trademark first. |
| `client_id` | uuid | with `name` | The client the new trademark belongs to. |

Provide **either** `trademark_id` **or** (`name` + `client_id`) — not both.
The new trademark (if any) and filing are created in the key's organisation.

## `refresh_filing_from_office`

Re-sync a filing's office-sourced fields (status, dates, mark metadata).

| Param | Type | Required | Notes |
|---|---|---|---|
| `id` | uuid | yes | The filing to refresh. |

**Asynchronous**: returns immediately with `sync_status: pending` and updates
the record in the background. Re-fetch the filing (via `list_filings` filtered
by id) shortly after to read the refreshed data. Customer-managed fields
(`internal_reference`, `notes`) are never overwritten by a refresh.

## Errors you may see

| Symptom | Meaning |
|---|---|
| 401 | Missing/invalid key, or the `Authorization` header didn't reach the server. |
| 403 / subscription | The org has no active subscription (the whole API surface is gated). |
| 429 | Rate limit hit — back off; the limit is per key (live ~300/min, test ~60/min). |
| Empty list | No matching records in your org (not an error). |
| "Tool not found" | The tool isn't exposed by this server version. |
