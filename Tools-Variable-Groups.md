# Variable groups tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

2 tools · module `devops_mcp/tools/variable_groups.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_get_variable_group

Read · idempotent

Get details of a specific Azure DevOps variable group by ID, including values.

**Note:** Secret variables (isSecret=true) never have their value returned — value_available=False is reported instead, regardless of what the server sends back.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| group_id | `int` | yes | — | The variable group ID. (ge=1) |
| include_values | `bool` | no | `True` | When False, return only variable names and flags (no values). |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"id": ..., "name": ..., "type": ..., "description": ..., "is_shared": ..., "created_on": ..., "created_by": ..., "modified_on": ..., "modified_by": ..., "provider_data": ..., "project_references": ..., "variable_count": ..., "secret_variable_count": ..., "redacted_variable_count": ..., "variables": ...}`.

---

### devops_list_variable_groups

Read · idempotent

List variable groups in an Azure DevOps project.

**Note:** Permission-filtered results are not an error: the API only returns groups the signed-in identity can read, so fewer results than the UI shows is a permissions symptom, not a bug.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| group_name | `str \| None` | no | `None` | Filter by group name. Supports a trailing wildcard (e.g., 'Prod*'). |
| top | `int` | no | `100` | Maximum number of variable groups to return (max 500). (ge=1, le=500) |
| continuation_token | `str \| None` | no | `None` | Pagination token from a previous response's continuation_token field. Pass it back verbatim to fetch the next page. |
| query_order | `Literal['IdAscending', 'IdDescending'] \| None` | no | `None` | Sort order by group ID. Server default is 'IdDescending' when unset. |
| include_values | `bool` | no | `False` | When True, include variable values (subject to secret redaction — see devops_get_variable_group). Defaults to False so discovery calls cannot leak a value at all. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"variable_groups": ..., "count": ..., "continuation_token": ...}`.

---
