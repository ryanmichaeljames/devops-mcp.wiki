# Queries tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

7 tools · module `devops_mcp/tools/queries.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_create_query

Write · non-idempotent

Save a new WIQL query under a folder in the query hierarchy.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| name | `str` | yes | — | Display name for the new query. (min_length=1, max_length=255) |
| wiql | `str` | yes | — | The WIQL text, e.g. "SELECT [System.Id], [System.Title] FROM WorkItems WHERE [System.WorkItemType] = 'Bug'". queryType, columns and sortColumns are derived server-side from this text — do not try to set them. (min_length=1, max_length=32000) |
| parent | `str` | no | `'Shared Queries'` | The folder to create in, by GUID or path (e.g. 'Shared Queries' or 'Shared Queries/Website team'). Defaults to 'Shared Queries' so the result is visible to the whole team — 'My Queries' is the private folder of the identity this server authenticates as, which may not be your own. (min_length=1) |
| validate_only | `bool` | no | `False` | Parse and validate the WIQL without creating anything. Use this to check a query before persisting it. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns a projected JSON object whose keys vary with the request — the shape is not statically derivable from the code.

---

### devops_create_query_folder

Write · non-idempotent

Create a folder in the saved-query hierarchy.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| name | `str` | yes | — | Display name for the new folder. (min_length=1, max_length=255) |
| parent | `str` | no | `'Shared Queries'` | The folder to create in, by GUID or path (e.g. 'Shared Queries' or 'Shared Queries/Website team'). Defaults to 'Shared Queries' so the result is visible to the whole team — 'My Queries' is the private folder of the identity this server authenticates as, which may not be your own. (min_length=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns a projected JSON object whose keys vary with the request — the shape is not statically derivable from the code.

---

### devops_delete_query

Delete · idempotent · destructive

Delete a saved query or folder. Deleting a FOLDER cascades to its contents.

**Note:** What is NOT restorable is the item's permissions — any permission change applied to the query or folder, and to every descendant of a deleted folder, is lost permanently even after a successful undelete. A ROOT folder ('Shared Queries', 'My Queries') cannot be deleted at all — verified live, Azure DevOps refuses it with 'TF237023: You cannot delete root folders.' at HTTP 400.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| query | `str` | yes | — | The query or folder, addressed either by GUID or by its path in the query hierarchy (e.g. 'Shared Queries/Website team/All Bugs'). A path must start with 'Shared Queries' or 'My Queries' — those are the only two roots. A SOFT-DELETED item can only be addressed by GUID: its path stops resolving the moment it is deleted, and include_deleted does not bring it back. Note 'My Queries' is per-identity: it resolves to the personal folder of whatever identity this server authenticates as, which may not be your own. (min_length=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"query": ..., "project": ..., "deleted": ..., "recoverable": ..., "note": ..., "query_id": ..., "path": ...}`.

---

### devops_get_query

Read · idempotent

Read one saved query or folder — including its WIQL — by GUID or by path.

**Note:** If 'is_invalid_syntax' comes back true the query is saved but broken (bad WIQL, or a deleted area/iteration path): it reads fine and fails only when run. Query delete is soft, so a 404 may mean "recently deleted" — but include_deleted only helps when 'query' is a GUID.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| query | `str` | yes | — | The query or folder, addressed either by GUID or by its path in the query hierarchy (e.g. 'Shared Queries/Website team/All Bugs'). A path must start with 'Shared Queries' or 'My Queries' — those are the only two roots. A SOFT-DELETED item can only be addressed by GUID: its path stops resolving the moment it is deleted, and include_deleted does not bring it back. Note 'My Queries' is per-identity: it resolves to the personal folder of whatever identity this server authenticates as, which may not be your own. (min_length=1) |
| expand | `Literal['none', 'minimal', 'wiql', 'clauses', 'all']` | no | `'minimal'` | How much of each query to return. This is NOT a simple more-is-more scale (key sets measured live): 'none' returns query_type, created_by and the created/modified dates but NO wiql and NO columns; 'minimal' returns wiql and query_type but DROPS created_by, the dates and the links; 'wiql' is 'none' plus wiql AND columns; 'clauses'/'all' add the structured clause tree on top. query_type comes back at every level. COLUMNS ARRIVE ONLY AT 'wiql' OR 'all' — ask for one of those when you need the query text and its metadata together. |
| depth | `int` | no | `0` | For a folder, how many levels of children to include (0 = none). (ge=0, le=2) |
| include_deleted | `bool` | no | `False` | Also match soft-deleted queries and folders. Only works when 'query' is a GUID: a soft-deleted item's PATH returns 404 even with this set. To find one, set this on the parent FOLDER (with depth=1), or use devops_list_queries, and read the deleted child's GUID. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns a projected JSON object whose keys vary with the request — the shape is not statically derivable from the code.

---

### devops_list_queries

Read · idempotent

Browse the saved-query hierarchy, or search saved queries by name.

**Note:** Results are flat, capped at 'top' (max 200), and there is NO continuation token — if 'has_more' is true, narrow the filter rather than paging. Include_deleted surfaces soft-deleted children here — and this is the ONLY way to recover one, because a soft-deleted item cannot be addressed by path; read its GUID off this listing and use that everywhere afterwards.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| name_filter | `str \| None` | no | `None` | Free-text filter matched against QUERY names only — folder names are NOT searched, so a filter that names a folder exactly returns zero results. Browse the hierarchy (omit this, use 'depth') to find a folder. When set, the tool switches from hierarchy mode to a flat name search (results are not nested and 'depth' is ignored). An empty string is not a valid filter. (min_length=1, max_length=200) |
| depth | `int` | no | `1` | How many levels of children to return in hierarchy mode. 0 returns only the two root folders; 1 returns their immediate children. (ge=0, le=2) |
| expand | `Literal['none', 'minimal', 'wiql', 'clauses', 'all']` | no | `'none'` | How much of each query to return. This is NOT a simple more-is-more scale (key sets measured live): 'none' returns query_type, created_by and the created/modified dates but NO wiql and NO columns; 'minimal' returns wiql and query_type but DROPS created_by, the dates and the links; 'wiql' is 'none' plus wiql AND columns; 'clauses'/'all' add the structured clause tree on top. query_type comes back at every level. COLUMNS ARRIVE ONLY AT 'wiql' OR 'all' — ask for one of those when you need the query text and its metadata together. |
| include_deleted | `bool` | no | `False` | Also return soft-deleted queries and folders. Query delete is soft, so a 'missing' query is often here — and this listing is the only way to get its GUID, which is the only way to address it (a deleted item's path stays a 404 no matter what). |
| top | `int` | no | `50` | Maximum results in search mode (max 200). There is no continuation token on this endpoint — if 'has_more' comes back true, narrow name_filter rather than paging. (ge=1, le=200) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"mode": ..., "count": ..., "queries": ..., "has_more": ..., "note": ...}`.

---

### devops_run_query

Read · idempotent

Execute a saved Azure DevOps query and fetch the resulting work items.

**Note:** A folder cannot be run: addressed by path it is caught on that resolve call, so no run request is ever issued; addressed by GUID there is no resolve call to catch it on, so the service's 'Querying folders is not supported' 400 is mapped instead. A team name that does not exist comes back as an HTTP 500, not a 404.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| query | `str` | yes | — | The query or folder, addressed either by GUID or by its path in the query hierarchy (e.g. 'Shared Queries/Website team/All Bugs'). A path must start with 'Shared Queries' or 'My Queries' — those are the only two roots. A SOFT-DELETED item can only be addressed by GUID: its path stops resolving the moment it is deleted, and include_deleted does not bring it back. Note 'My Queries' is per-identity: it resolves to the personal folder of whatever identity this server authenticates as, which may not be your own. (min_length=1) |
| team | `str \| None` | no | `None` | Team name or ID to run the query as. Matters for queries using @CurrentIteration or @TeamAreas — without it the project's default team is used, which can silently mean the wrong sprint. A team that does not exist is reported by Azure DevOps as an HTTP 500, not a 404. |
| top | `int \| None` | no | `None` | Maximum number of result rows to return. Does not raise or avoid the 20,000-item cap Azure DevOps applies to the underlying result set. (ge=1, le=20000) |
| time_precision | `bool` | no | `False` | Use time-of-day (not date-only) precision for DateTime comparisons. |
| fetch_details | `bool` | no | `True` | Fetch field values for the returned work items (batched in groups of 200). Set False to get only the work item IDs. |
| fields | `list[str] \| None` | no | `None` | Field reference names to fetch (e.g. 'System.Title'). Defaults to the query's own selected columns. (max_length=100) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"query_id": ..., "query_type": ..., "result_type": ..., "as_of": ..., "count": ..., "possibly_truncated": ..., "columns": ..., "work_items": ..., "query_path": ..., "relations": ..., "work_item_ids": ...}`.

---

### devops_update_query

Write · idempotent

Rename, re-WIQL, move, or undelete a saved query or folder.

**Note:** Azure DevOps allows a root rename (HTTP 200, no warning) and it breaks PATH addressing for every query beneath it — paths must start with 'Shared Queries' or 'My Queries', so afterwards only GUIDs resolve. An INTACT root is refused every rename, including a rename to the other root's name (that is a swap, not a repair, and leaves two roots on one path).

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| query | `str` | yes | — | The query or folder, addressed either by GUID or by its path in the query hierarchy (e.g. 'Shared Queries/Website team/All Bugs'). A path must start with 'Shared Queries' or 'My Queries' — those are the only two roots. A SOFT-DELETED item can only be addressed by GUID: its path stops resolving the moment it is deleted, and include_deleted does not bring it back. Note 'My Queries' is per-identity: it resolves to the personal folder of whatever identity this server authenticates as, which may not be your own. (min_length=1) |
| name | `str \| None` | no | `None` | New display name (rename). Omit to leave the name unchanged. The two ROOT folders cannot be renamed through this tool: Azure DevOps allows it (HTTP 200) and it breaks path addressing for every query beneath the root, so the request is refused client-side — including renaming one root to the OTHER root's name, which collides two roots on one path. The one exception is the repair of a root that was ALREADY renamed: addressed by that root's GUID, it may be set back to whichever of 'Shared Queries' / 'My Queries' is not currently in use. (max_length=255) |
| wiql | `str \| None` | no | `None` | New WIQL text. Editing it re-derives queryType/columns/sortColumns server-side, so switching FROM WorkItems to FROM WorkItemLinks changes the query from 'flat' to a link type ('tree', or 'oneHop' for MODE (MustContain)) and changes what devops_run_query returns. (max_length=32000) |
| move_to | `str \| None` | no | `None` | Destination folder (GUID or path) to move this query or folder into. Combined with a rename, the rename is applied first. A ROOT folder ('Shared Queries', 'My Queries') cannot be moved — it has no parent, and the attempt is refused client-side. |
| undelete | `bool` | no | `False` | Restore a soft-deleted query or folder. Content is restored; permission changes on the item are NOT. Address the item by GUID — a soft-deleted item's path does not resolve. Restoring an item that is already live is accepted by Azure DevOps and does nothing; the response reports which of the two happened in 'undelete_state'. |
| undelete_descendants | `bool` | no | `False` | When undeleting a folder, also restore the queries inside it. Requires undelete=True, and only takes effect on the call that actually transitions the folder from deleted to live — re-sending it against an already-restored folder leaves its descendants deleted. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns a projected JSON object whose keys vary with the request — the shape is not statically derivable from the code.

---
