# Discovery tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

2 tools · module `devops_mcp/tools/discovery.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_list_projects

Read · idempotent

List projects in an Azure DevOps organization.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| state_filter | `str \| None` | no | `None` | Filter by project state: 'new', 'wellFormed', 'deleting', 'createPending', 'all'. Omit to return well-formed projects only. |
| top | `int` | no | `100` | Maximum number of projects to return (max 1000). (ge=1, le=1000) |
| continuation_token | `str \| None` | no | `None` | Pagination token from a previous response. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |

Returns `{"projects": ..., "count": ..., "has_more": ...}`.

---

### devops_list_teams

Read · idempotent

List teams in an Azure DevOps project.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| mine | `bool` | no | `False` | When true, return only teams the authenticated user belongs to. |
| top | `int` | no | `100` | Maximum number of teams to return (max 100). (ge=1, le=100) |
| skip | `int \| None` | no | `None` | Number of teams to skip (for pagination). (ge=0) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"teams": ..., "count": ...}`.

---
