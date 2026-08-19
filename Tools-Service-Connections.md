# Service connections tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

2 tools · module `devops_mcp/tools/service_connections.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_get_service_connection

Read · idempotent

Get details of a specific Azure DevOps service connection by GUID.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| endpoint_id | `str` | yes | — | Service connection ID (GUID). |
| include_data | `bool` | no | `True` | Include the (redacted) 'data' bag — non-credential config such as subscription id/name or scope level. Set False to omit it entirely. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"id": ..., "name": ..., "type": ..., "url": ..., "description": ..., "is_ready": ..., "is_disabled": ..., "is_outdated": ..., "is_shared": ..., "created_on": ..., "owner": ..., "auth_scheme": ..., "auth_parameters": ..., "auth_parameters_dropped": ..., "operation_status": ..., "created_by": ..., "project_references": ..., "data": ..., "data_dropped": ...}`.

---

### devops_list_service_connections

Read · idempotent

List service connections (service endpoints) in an Azure DevOps project.

**Note:** Permission-filtered results are not an error: the API only returns connections the signed-in identity can read, so fewer results than the UI shows is a permissions symptom, not a bug.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| type | `str \| None` | no | `None` | Filter by endpoint type (e.g., 'azurerm', 'github', 'dockerregistry'). |
| names | `list[str] \| None` | no | `None` | Filter to specific service connections by exact name. Sent as a single comma-joined value. (max_length=50) |
| auth_schemes | `list[str] \| None` | no | `None` | Filter by authorization scheme(s) (e.g., 'ServicePrincipal', 'Token'). Sent as a single comma-joined value. (max_length=10) |
| include_failed | `bool \| None` | no | `None` | When True, also include service connections whose creation failed. |
| top | `int` | no | `100` | Maximum number of service connections to return (max 500). Applied client-side — the underlying API returns every visible connection in one response with no server-side paging. (ge=1, le=500) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"service_connections": ..., "count": ..., "has_more": ...}`.

---
