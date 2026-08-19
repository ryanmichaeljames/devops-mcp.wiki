## The request path

```mermaid
sequenceDiagram
    participant C as MCP client
    participant S as devops-mcp
    participant E as Entra ID
    participant A as Azure DevOps REST API
    C->>S: tool call over stdio (JSON args)
    S->>S: Pydantic validation + org/project resolution
    S->>S: token cache lookup (per scope)
    S-->>E: acquire token (cache miss only)
    S->>A: HTTPS request, Bearer token
    A-->>S: JSON (retry on 429 / gateway 5xx)
    S->>S: project, redact, size-check
    S-->>C: JSON string on stdout
```

The server is a subprocess of your client. **stdout carries the MCP protocol and nothing else**; all logging goes to stderr, which is why the code never calls `print()`. Redirecting stdout to a log file breaks the transport.

Validation happens before anything leaves the machine. Each tool's arguments are parsed into a Pydantic model with `extra="forbid"`, then the organization and project are resolved — per-call argument first, then the environment default, then an error naming what is missing. A malformed call therefore fails without a token ever being minted, and surfaces as an MCP tool error rather than the JSON error contract below.

Tokens are cached per scope inside the server process and reused until five minutes before expiry. A cache miss runs the blocking credential call on a worker thread under a per-scope lock, so ten concurrent tool calls on a cold cache produce one sign-in, not ten. That wait is capped by `AZDO_AUTH_TIMEOUT_SECONDS`.

All HTTP goes through one shared `httpx.AsyncClient` — 20 connections, 10 kept alive, 10 s connect, 30 s read, 60 s write.

## What tools return

Every tool returns a **string containing JSON** — never Markdown, never a raised exception. Two media tools are the exception, below.

**List shape**

```json
{ "projects": [ ], "count": 25, "has_more": false }
```

The collection key names the thing being listed (`projects`, `pipelines`, `runs`, `work_items`, `pullRequests`, `queries`, `alerts`, `variable_groups`, …). `count` is how many are in this response, and `has_more` — present on most list tools — says whether the source had more to give.

**Single shape** — the Azure DevOps object, largely as the API returned it. `devops_get_pull_request` returns the platform's pull request object; `devops_get_work_item` returns `id`, `rev`, `fields` and `url`. Where a tool projects instead (timelines, service connections, variable groups) it does so to drop noise or withhold secrets, and the page for that domain says so.

**Error shape**

```json
{ "error": true, "message": "Project 'YourProject' not found in organization 'your-org'." }
```

`error` is always the boolean `true`, with the actionable text in `message`.

| Condition | Message |
|---|---|
| Invalid input or a broken business rule | The rule's own text, e.g. `No Azure DevOps organization provided. Supply 'organization' on the tool input, or set AZDO_ORGANIZATION as a default.` |
| Azure DevOps returned an error status | `Azure DevOps returned HTTP <code>: <message>`, prefixed with the platform's `typeKey` when it sends one |
| Azure DevOps returned 401, 403 or 404 on a domain with a known cause | A rewritten message naming the permission, role or scope to check — attachments, saved queries, service connections, variable groups and work item delete all do this |
| Response over 5 MB | `Response exceeded 5,000,000 bytes. Narrow your query, use paging (top / continuation_token), or use start_line/end_line to fetch a portion of log content.` |
| Anything unhandled | `Unexpected error: <ExceptionType>: <detail>`, with the full traceback logged to stderr |

No exception escapes a tool, so the client never sees a transport-level failure for a call that reached Azure DevOps.

**Media tools** — `devops_get_work_item_attachment` and `devops_get_repository_image` return a *list* instead of a string: element 0 is the JSON metadata string, and any later element is an image block the client can display. Errors come back in the same list shape with a single JSON element, so the return type never changes. An image over 3,750,000 raw bytes is not inlined; the metadata says so and points at the URL to download it with an authenticated client, because base64 expansion would otherwise breach the 5 MB ceiling.

## Pagination

Three different mechanisms, depending on what the underlying API offers.

**Continuation tokens.** Projects, pipelines, branches, commits and repository items page through the `x-ms-continuationtoken` header. The server follows it in a loop until it has collected `top` records, so `top` is a *total*, not a page size, and one tool call can be several HTTP round-trips. `has_more` is exact: it means a token was still outstanding when `top` was reached.

**`$top` / `$skip`.** Pull requests, teams and similar take an offset and a count straight through to Azure DevOps. Advance by raising `skip`.

**Client-side slicing.** `devops_list_service_connections` has no server-side pagination at all — the API returns the project's connections in one response and `top` trims them locally, with `has_more` set when there were more than `top`.

Two domains hand the token back to you rather than looping: `devops_list_variable_groups` and `devops_list_advanced_security_alerts` return `continuation_token` in the response, which you pass into the next call. Discarding it would leave no way to reach page two.

Query and WIQL tools have their own bounds. `devops_query_work_items` fetches full details in batches of 200 ids, as the batch endpoint requires. `devops_run_query` caps a saved query's results at 20,000 rows and reports `possibly_truncated` when it hits that ceiling.

## Response size

| Size | Behaviour |
|---|---|
| Over 1 MB | Logged as a warning to stderr; response returned normally |
| Over 5 MB | Response replaced with an error |

```json
{
  "error": true,
  "message": "Response exceeded 5,000,000 bytes. Narrow your query, use paging (top / continuation_token), or use start_line/end_line to fetch a portion of log content."
}
```

Several tools bound their own output before the cap can fire, and using those levers is always cheaper than tripping it: `devops_get_run_log_content` returns 500 lines by default with `tail` and `start_line`/`end_line` windowing, `devops_search_run_log` returns only matching lines, `devops_get_run_timeline` filters to failing records, and `devops_query_work_items` takes an explicit `fields` list.

## Retry and throttling

Up to **3 attempts** per request.

| Condition | Retried for | Wait |
|---|---|---|
| HTTP 429 (throttling) | All methods | `Retry-After` seconds, capped at 30 s; otherwise 1 s then 2 s |
| HTTP 502 / 503 / 504 | GET, PUT, DELETE only | `Retry-After` if sent, capped at 30 s; otherwise 1 s then 2 s |
| Connection error or timeout | All methods | 1 s then 2 s, then the exception is re-raised |

Any other status is returned to the caller immediately, and the tool's own error handling takes over.

**POST and PATCH are never retried on 5xx.** A gateway error can arrive *after* Azure DevOps committed the write, so a retry could create a second pull request or re-apply a patch. The 5xx is returned instead — an upload that fails this way says so explicitly, because an unreferenced attachment may already exist whose id was never returned. 429 is different: it is a rejection *before* processing, so nothing was committed and retrying every method is safe.

Azure DevOps also throttles *before* it starts returning 429, by answering normally with a `Retry-After` header and `X-RateLimit-Remaining: 0`. The server honours those signals on non-retryable responses too, including 2xx: it logs a warning and sleeps for the requested time before returning, rather than hammering the API until it hard-blocks.

## Quirks worth knowing

| Behaviour | Why it bites |
|---|---|
| The Git Items route returns item *metadata* unless `$format=octetStream` is sent | HTTP 200 with plausible JSON where a file should be — a silent failure, not an error. The file tools send the parameter and ship a test asserting it reaches the wire, so a response full of `objectId` and `gitObjectType` means something else built the request. |
| A work item large-text field converts to markdown one way | `devops_create_work_item`, `devops_update_work_item` and the comment tools save large-text fields as markdown by default. Azure DevOps cannot convert such a field back to HTML, so updating an HTML description with the default format permanently switches it. Pass `format="html"` to opt out. |
| A saved query's path must keep its `/` separators | `Shared Queries/Team/All Bugs` percent-encoded as `%2F` returns **404 for a query that plainly exists**, and the failure reads as "missing query" rather than "bad encoding". |
| A soft-deleted saved query is addressable only by its GUID | `include_deleted=true` on a *path* still answers 404. Recovery is: read the **parent folder** with `depth=1, include_deleted=true`, take the child's GUID, then undelete at that GUID. |
| Azure DevOps lets you rename a **root** query folder | The rename succeeds with HTTP 200 and then no path begins with `Shared Queries` or `My Queries` any more, so every path-addressed call fails and only GUIDs resolve. Nothing server-side refuses it, so `devops_update_query` does. Deleting a root is the mirror image — the service refuses that itself, with `TF237023: You cannot delete root folders.` at HTTP **400**. |
| A duplicate saved-query name is `TF237018` at HTTP **400**, never 409 | Match the code, not the status. |
| A failed optimistic-concurrency check answers HTTP **412** with `VS403351 TestPatchOperationFailedException` | Not the 400 you would expect. It means the work item changed under you — re-read it and retry. |
| `$expand` on saved queries is not monotonic | `none` and `minimal` are each other's non-subsets: `minimal` alone carries `wiql`, `none` alone carries the author, dates and links. Ask for `wiql` when you want the text *and* the metadata. |
| A `tree` or `oneHop` WIQL result omits `workItems` entirely | It returns `workItemRelations` instead, so a naive reader reports zero rows for a query that returned hundreds. The result type is chosen by the query's `MODE` clause, not by the caller. |
| Advanced Security lives on a different host | Those three tools call `advsec.dev.azure.com`, not `dev.azure.com`. A network policy that allows one and not the other breaks exactly that domain. |
| A pipeline `run_id` and a build `buildId` are the same number | That is what lets you take a run id from the Pipelines tools and hand it to the Build-based log and timeline tools. |

Next: [[Troubleshooting]].
