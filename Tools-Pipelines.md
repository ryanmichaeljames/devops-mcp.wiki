# Pipelines tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

10 tools · module `devops_mcp/tools/pipelines.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_get_build

Read · idempotent

Get details of a specific Azure DevOps build by build ID.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| build_id | `int` | yes | — | The build ID. This is the 'buildId' value from the Azure DevOps build URL (e.g., ?buildId=12345). Identical to run_id. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_get_pipeline_run

Read · idempotent

Get detailed information about a specific Azure DevOps pipeline run.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| pipeline_id | `int` | yes | — | The pipeline ID. (ge=1) |
| run_id | `int` | yes | — | The run ID. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_get_run_log_content

Read · idempotent

Get the plain-text content of a specific log from an Azure DevOps pipeline run.

**Note:** A call with no start_line/end_line/tail now returns at most max_lines lines (default 500) instead of the whole log — check has_more and next_start_line in the response to continue reading.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| build_id | `int` | yes | — | The build/run ID (run_id and build_id are the same value). (ge=1) |
| log_id | `int` | yes | — | The log ID (obtain from devops_list_run_logs). (ge=1) |
| start_line | `int \| None` | no | `None` | Start line for partial log retrieval (1-based, inclusive). (ge=1) |
| end_line | `int \| None` | no | `None` | End line for partial log retrieval (inclusive). (ge=1) |
| max_lines | `int` | no | `500` | Page size cap. With start_line set and no end_line, returns start_line..start_line+max_lines-1. With neither start_line nor end_line set, returns lines 1..max_lines (head). Ignored when both start_line and end_line are given. (ge=1, le=5000) |
| tail | `int \| None` | no | `None` | Return the last N lines of the log (most errors are at the end). Mutually exclusive with start_line/end_line. Requires the log's total line count to be available (fetched automatically); fails if the log is still in progress and has no line count yet. (ge=1, le=5000) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"build_id": ..., "log_id": ..., "total_line_count": ..., "start_line": ..., "end_line": ..., "returned_line_count": ..., "has_more": ..., "next_start_line": ..., "content": ...}`.

---

### devops_get_run_timeline

Read · idempotent

Get a compact, filtered timeline of an Azure DevOps pipeline build/run.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| build_id | `int` | yes | — | The build/run ID (run_id and build_id are the same value). (ge=1) |
| failed_only | `bool` | no | `True` | When True (default), only return records that failed, were canceled, succeeded with issues, or have errorCount > 0. Set False to return all timeline records. |
| include_issues | `bool` | no | `True` | Include each record's inline issues[] (error/warning messages). These frequently contain the actual failure text, avoiding a separate log fetch. |
| include_log_line_counts | `bool` | no | `True` | Join each record's log line count from a supplemental call to devops_list_run_logs, so the model can size a tail window without an extra round-trip. Disable to skip that extra call. |
| record_types | `list[str] \| None` | no | `None` | Optional case-insensitive filter on the record 'type' field (e.g., ['Task']). Type is an opaque string that varies between classic and YAML pipelines — omit to keep all types. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"build_id": ..., "overall_result": ..., "counts": ..., "records": ..., "has_more": ...}`.

---

### devops_list_build_artifacts

Read · idempotent

List artifacts produced by an Azure DevOps pipeline build.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| build_id | `int` | yes | — | The build/run ID. (ge=1) |
| artifact_name | `str \| None` | no | `None` | Filter to a specific artifact by name. Omit to list all artifacts. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"artifacts": ..., "count": ...}`.

---

### devops_list_pipeline_runs

Read · idempotent

List runs for a specific Azure DevOps pipeline.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| pipeline_id | `int` | yes | — | The pipeline ID. (ge=1) |
| top | `int` | no | `100` | Maximum number of runs to return — client-side limit (max 10000, Azure DevOps server-side cap). (ge=1, le=10000) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"runs": ..., "count": ..., "has_more": ...}`.

---

### devops_list_pipelines

Read · idempotent

List pipelines defined in an Azure DevOps project.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| top | `int` | no | `100` | Maximum number of pipelines to return (max 1000). (ge=1, le=1000) |
| continuation_token | `str \| None` | no | `None` | Pagination token from a previous response. |
| order_by | `str \| None` | no | `None` | Sort expression (e.g., 'name asc'). |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"pipelines": ..., "count": ..., "has_more": ...}`.

---

### devops_list_run_logs

Read · idempotent

List log entries (metadata) for an Azure DevOps pipeline build/run.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| build_id | `int` | yes | — | The build/run ID. This is the 'buildId' value from the Azure DevOps build URL (e.g., ?buildId=12345). Identical to run_id. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"logs": ..., "count": ...}`.

---

### devops_run_pipeline

Write · non-idempotent

Trigger a new run of an Azure DevOps pipeline.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| pipeline_id | `int` | yes | — | The pipeline ID. (ge=1) |
| branch | `str \| None` | no | `None` | Branch to run against (e.g., 'main' or 'refs/heads/main'). Omit to use the pipeline's configured default branch. |
| template_parameters | `dict \| None` | no | `None` | Template parameter overrides as a dict mapping parameter name to value string (e.g., {'environment': 'staging'}). |
| variables | `dict \| None` | no | `None` | Pipeline variable overrides as a dict mapping variable name to value string (e.g., {'MY_VAR': 'my_value'}). Variables must be marked as settable at queue time. |
| stages_to_skip | `list[str] \| None` | no | `None` | Stage names to skip in this run (e.g., ['Deploy']). These are the YAML 'stage:' identifiers, not the stage display names shown in the UI and in run timelines; an unknown name is rejected with HTTP 400. Omit to run every stage. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_search_run_log

Read · idempotent

Search (grep) a specific log from an Azure DevOps pipeline run.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| build_id | `int` | yes | — | The build/run ID (run_id and build_id are the same value). (ge=1) |
| log_id | `int` | yes | — | The log ID to search (obtain from devops_list_run_logs). (ge=1) |
| pattern | `str` | yes | — | The search string (literal substring by default; see is_regex). (min_length=1, max_length=200) |
| is_regex | `bool` | no | `False` | When True, treat pattern as a regular expression. Defaults to False (literal substring match), which is safer and faster. |
| ignore_case | `bool` | no | `False` | Case-insensitive matching. |
| context | `int` | no | `2` | Number of lines of context to include before/after each match. (ge=0, le=10) |
| max_matches | `int` | no | `50` | Maximum number of matches to return (caps payload; sets 'truncated'). (ge=1, le=200) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"build_id": ..., "log_id": ..., "total_line_count": ..., "match_count": ..., "truncated": ..., "matches": ...}`.

---
