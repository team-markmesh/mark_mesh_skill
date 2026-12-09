# Tool reference

All keyed tools are scoped to the API key's organisation and run under the
same policies + rate limits as the MarkMesh REST API. Read tools share a
common parameter set; office tools are listed individually.

## Which tools, on which plan

| Tool | Without a key | Free | Professional |
|---|---|---|---|
| `search_trademarks` | yes | yes | yes |
| `list_trademarks`, `list_filings`, `list_clients`, `list_organisations` | — | yes | yes |
| `search_trademark_offices`, `search_trademark_conflicts` | — | index only | index + offices asked live |
| `import_filing_from_office` | — | when the index holds the filing | also from the office |
| `refresh_filing_from_office` | — | — | yes |
| `list_watches`, `update_watch_recipient`, `watch_changes_since` | — | yes | yes |
| `create_watch` | — | — | yes |

Free is 1,000 requests a month; Professional is $199 a month for 100,000.
A call that needs Professional returns an error naming the plan.

The former names `search_office` and `search_conflicts` are still accepted
by the server, but are not listed; use the names above.

## `search_trademarks`

The one tool available without a key. Searches the MarkMesh index for a
mark by name and returns up to 10 matches: mark text, status, register
(`jurisdiction`), Nice classes and dates, plus `total` and `office_counts`
across every match. No owner data. Without a key, calls are limited per
visitor (about 10 a minute, 100 a day).

| Param | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | The mark name to search for. |

## Read tools

`list_trademarks`, `list_filings`, `list_clients`, `list_organisations`.

Shared parameters (all optional):

| Param | Type | Notes |
|---|---|---|
| `filter` | object | Field filters, e.g. `{"name": "Acme"}` or `{"id": "<uuid>"}`. Use to fetch a single record by id. |
| `sort` | string | e.g. `"-filing_date"` (descending). |
| `limit` | integer | Page size. |
| `offset` | integer | Skip N records (pagination). |

Notable fields by resource:

- **`list_trademarks`** → `id`, `name`, `status` (`active` | `closed`),
  `client_id`, `trademark_group_id`, `provenance`.
- **`list_filings`** → `id`, `status`, `mark_text`, `application_number`,
  `registration_number`, `filing_date`, `registration_date`,
  `publication_date`, **`expiry_date`**, **`renewal_date`**,
  **`renewal_status`**, `owner_name`, `provenance` (which office, and
  `fetched_at` for when it was last reconciled). Deadlines live here —
  there is no separate deadlines tool.
- **`list_clients`** → `id`, `name`, `type`, `status`, `contact_email`.
- **`list_organisations`** → `id`, `name`, `is_sandbox`. Returns the key's own
  org (and managed orgs for partner/agency keys).

## Argument shape: flat or wrapped in `input`

Some tools take their arguments **flat**; others need them nested under an
`input` object. Getting it wrong returns `"<field>: is required"`, which
looks like you omitted the field rather than misplaced it.

MCP clients (including Claude) read the tool's JSON schema and build the
call correctly on their own. **This table is for hand-written requests**,
and for debugging when a call comes back demanding a field you did pass.

| Tool | Shape |
|---|---|
| `list_trademarks`, `list_filings`, `list_clients`, `list_organisations`, `list_watches` | **flat** — `filter`, `sort`, `limit`, `offset` |
| `refresh_filing_from_office` | **flat** — `id` |
| `update_watch_recipient` | **flat** — `id` plus the fields to change |
| `search_trademarks` | **`input`** |
| `search_trademark_offices` | **`input`** |
| `search_trademark_conflicts` | **`input`** |
| `import_filing_from_office` | **`input`** |
| `create_watch` | **`input`** |
| `watch_changes_since` | **`input`** |

The rule underneath it: a tool needs `input` when its action declares
**arguments** (as opposed to plain attributes or an identity). That covers
every generic action, and it also covers `watch_changes_since`, which is a
read action whose `since` is an argument.

```json
// flat
{"name": "list_filings", "arguments": {"filter": {"status": "registered"}}}

// wrapped
{"name": "watch_changes_since", "arguments": {"input": {"since": "2026-08-01T00:00:00Z"}}}
```

Verified against the live server on 2026-08-03. An earlier version of this
note listed `refresh_filing_from_office` as needing `input` (it does not)
and omitted `search_conflicts` (now `search_trademark_conflicts`),
`create_watch` and `watch_changes_since`
(which do).

## What every record carries

Before the individual tools: every record returned by any tool carries a
`provenance` object.

| Field | Meaning |
|---|---|
| `office` / `jurisdiction` | Which register the record came from. |
| `served_from` | `local` = served from MarkMesh's own corpus (fast, no dependency on the office being reachable). `external` = fetched from that office during this call. `customer_record` = you authored it; no office attested to it. |
| `fetched_at` | When that data was captured. Use it to say how fresh an answer is. |
| `citation.kind` | `office_record` → deep link to THIS record, safe to cite. `office_portal` → the office publishes no per-record page, the link is only its search form, **do not cite it as a specific mark**. `unavailable` → no public URL held. |
| `citation.url` | The URL, or `null`. |

Cross-office calls additionally return an `offices` map with `attempted`,
`succeeded`, `failed`, `timed_out` and `not_asked_live`. **An office that did
not answer is not an office that found nothing** — both produce an empty
list, and only this map distinguishes them. `not_asked_live` lists offices a
paid plan would have asked live; on Free the index answered for them alone,
so say the answer is index-only.

## `search_trademark_offices`

Cross-office trademark search. **Read-only** — nothing is persisted. The
office fan-out is one call, not one call per office.

| Param | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | The mark text. Min 2 characters. |
| `offices` | array of string | no | Country or region codes in any case (`["EU","de","JP"]`) or office names (`"EUIPO"`, `"DPMA"`). Omitted → EU, DE and US. An unknown value is refused with an error naming it. |
| `nice_classes` | array of integer | no | Scope to Nice classes 1-45. |
| `limit` | integer | no | Per-office page size (default 25, max 100). |

> **Changed:** this used to return a bare list. It now returns an object:
> `results` (the list, each entry carrying `provenance`), `served_from` (the
> tier that answered most of the call), and `offices` (the health map above).

Each result: `office`, `mark_text`, `mark_type`, `application_number`,
`registration_number`, `publication_number`, `status`, `owner_name`,
`representative_name`, `filing_date`, `registration_date`, `publication_date`,
`expiry_date`, `nice_classes`, `vienna_classes`, `provenance`.

**On `nice_classes`:** it scopes MarkMesh's own corpus. Marks whose classes we
don't hold are still returned rather than silently dropped, because for
clearance a missing conflict is worse than an extra candidate. Offices queried
live can't be class-filtered, so a `served_from: external` result may carry
other classes. Read `nice_classes` on each result.

## `search_trademark_conflicts`

Conflict research for clearance. **Returns no verdict and no combined score.**

| Param | Type | Required | Notes |
|---|---|---|---|
| `names` | array of string | yes | Shortlist of candidate names, **max 5 per call**. Each min 2 characters. |
| `nice_classes` | array of integer | no | The classes you intend to trade in. |
| `offices` | array of string | no | As for `search_trademark_offices`; omitted → EU, DE and US. |
| `limit` | integer | no | Per name and office (default 25, max 100). |

Returns `candidates_by_name` (keyed by each name you passed), `names`,
`nice_classes`, `offices` (health map, merged across the whole call), and a
`disclaimer`.

Each candidate carries the overlap signals **separately**:

| Field | Meaning |
|---|---|
| `text_similarity` | 0.0-1.0, Jaro distance on mark text. **No phonetics, no transliteration, no figurative similarity.** A low score means "not textually close", not "no conflict". |
| `shared_nice_classes` | The classes that actually intersect (the list, not a count). |
| `same_jurisdiction` | Whether it sits in a territory you asked about. |
| `provenance` | As above. |

There is deliberately no `conflict_score`, no `risk`, and no
`clear`/`available` field, and you should not compute one. A single number
gets read as a risk percentage and acted on, which is a legal opinion. Whether
a mark is available to use depends on how goods and services are worded,
whether marks are genuinely in use, and how a registry has treated similar
marks. None of that is in this API.

## Watch tools

Monitoring. `create_watch` and `update_watch_recipient` write; the others
read. **There is no delete tool** — a watch can be started and re-targeted but
not removed over MCP.

### `list_watches`

Active watches for the key's organisation. Supports the shared read params.
Each row carries the watched `filing`, including its `provenance`.

### `create_watch`

Needs Professional.

| Param | Type | Required | Notes |
|---|---|---|---|
| `filing_id` | uuid | yes | The filing to watch. Must be in your organisation. |
| `recipient_mode` | string | yes | `all_members` or `specific_user`. |
| `recipient_user_id` | uuid | with `specific_user` | Must be a member of the same organisation. |

There is no way to notify an address your organisation doesn't own.

### `update_watch_recipient`

Same recipient rules; targets an existing watch by id.

### `watch_changes_since`

The polling primitive. An agent polls; it doesn't own an inbox.

| Param | Type | Required | Notes |
|---|---|---|---|
| `since` | timestamp | yes | Pass the time of your last poll. |

Returns only the watches whose filing recorded events **after** `since`, each
loaded with just those new events (not the filing's whole history). An empty
result means nothing changed, **not** that the watch is broken.

Stamp your next `since` *before* issuing the call, not after, or events
recorded while the request is in flight are skipped.

## `import_filing_from_office`

Pull a filing from an office and **save it** to the portfolio. Returns the
imported filing record.

| Param | Type | Required | Notes |
|---|---|---|---|
| `office` | string | yes | The office name, e.g. `"EUIPO"`, `"DPMA"`, `"USPTO"` (any case). |
| `number` | string | yes | Application or registration number. |
| `trademark_id` | uuid | one-of | Attach the filing to this existing trademark. |
| `name` | string | one-of | With `client_id`: create a new trademark first. |
| `client_id` | uuid | with `name` | The client the new trademark belongs to. |

Provide **either** `trademark_id` **or** (`name` + `client_id`) — not both.
The new trademark (if any) and filing are created in the key's organisation.
On Free this works when the MarkMesh index holds the filing; fetching it
from the office needs Professional.

## `refresh_filing_from_office`

Re-sync a filing's office-sourced fields (status, dates, mark metadata).
Needs Professional.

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
| 401 | A key was sent but is invalid, expired or revoked (a wrong key never falls back to the keyless search). |
| 402 `quota_exhausted` | The organisation's monthly request quota is used up and no top-up could be bought. Upgrade or enable top-ups under billing. |
| 402 `paid_plan_required` / an error naming the Professional plan | The call needs Professional (live office lookup, import from the office, refresh, watch). |
| 403 | The key is valid but not allowed this action. |
| 429 | Rate limit hit — back off and honour `Retry-After`. The limit is per organisation, shared by all its keys (live ~300/min, sandbox ~60/min); without a key, per visitor. |
| Empty list | No matching records in your org (not an error). |
| "Tool not found" | The tool isn't exposed by this server version. |
