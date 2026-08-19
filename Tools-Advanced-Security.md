# Advanced Security tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

3 tools · module `devops_mcp/tools/advanced_security.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_get_advanced_security_alert

Read · idempotent

Get a single GitHub Advanced Security (GHAzDo) alert by its numeric ID.

**Note:** Setting expand='validationFingerprint' can return secret values in cleartext in the response.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository | `str` | yes | — | Repository name or ID. Accepts either the repository name or its GUID. |
| alert_id | `int` | yes | — | The numeric alert ID to retrieve. (ge=1) |
| ref | `str \| None` | no | `None` | Git ref to scope the alert to (e.g., 'refs/heads/main'). |
| expand | `Literal['none', 'validationFingerprint'] \| None` | no | `None` | Expand options. 'validationFingerprint' includes the raw secret value in cleartext — use with extreme caution and only when absolutely necessary. Defaults to unset (server default 'none'). |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_list_advanced_security_alerts

Read · idempotent

List GitHub Advanced Security (GHAzDo) alerts for an Azure DevOps repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository | `str` | yes | — | Repository name or ID to list alerts for. Accepts either the repository name (e.g., 'MyRepo') or its GUID. |
| alert_type | `Literal['secret', 'dependency', 'code'] \| None` | no | `None` | Filter by alert type: 'secret' (secret scanning), 'dependency' (dependency/SCA scanning), or 'code' (code scanning / CodeQL). Omit to return all alert types. |
| states | `list[Literal['active', 'dismissed', 'fixed', 'autoDismissed']] \| None` | no | `None` | Filter by alert state(s). Valid values: 'active', 'dismissed', 'fixed', 'autoDismissed'. Omit to return alerts in all states. |
| severities | `list[Literal['low', 'medium', 'high', 'critical', 'note', 'warning', 'error', 'undefined']] \| None` | no | `None` | Filter by severity level(s). Valid values: 'low', 'medium', 'high', 'critical', 'note', 'warning', 'error', 'undefined'. |
| rule_id | `str \| None` | no | `None` | Filter by the rule ID that generated the alert (e.g., a CodeQL query ID). |
| tool_name | `str \| None` | no | `None` | Filter by the scanning tool name that reported the alert (e.g., 'CodeQL'). |
| ref | `str \| None` | no | `None` | Filter alerts by git ref (e.g., 'refs/heads/main'). Not applicable to secret alerts. |
| only_default_branch | `bool \| None` | no | `None` | When True, return only alerts on the repository's default branch. Not applicable to secret alerts. Server default is True when unset. |
| order_by | `Literal['id', 'firstSeen', 'lastSeen', 'fixedOn', 'severity'] \| None` | no | `None` | Sort order for results. Valid values: 'id' (default), 'firstSeen', 'lastSeen', 'fixedOn', 'severity'. |
| top | `int` | no | `100` | Maximum number of alerts to return (max 1000). Defaults to 100. (ge=1, le=1000) |
| continuation_token | `str \| None` | no | `None` | Pagination token from a previous response (x-ms-continuationtoken header). |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"alerts": ..., "count": ..., "continuation_token": ...}`.

---

### devops_update_advanced_security_alert

Write · idempotent

Update the state of a GitHub Advanced Security (GHAzDo) alert.

**Note:** When state='dismissed', dismissed_reason is required.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository | `str` | yes | — | Repository name or ID. Accepts either the repository name or its GUID. |
| alert_id | `int` | yes | — | The numeric alert ID to update. (ge=1) |
| state | `Literal['active', 'dismissed', 'fixed']` | yes | — | New state for the alert: 'active' (re-activate a dismissed alert), 'dismissed' (dismiss — requires dismissed_reason), or 'fixed' (mark resolved). |
| dismissed_reason | `Literal['fixed', 'acceptedRisk', 'falsePositive', 'agreedToGuidance', 'toolUpgrade', 'notDistributed'] \| None` | no | `None` | Reason for dismissal. Required when state='dismissed'. Valid values: 'fixed', 'acceptedRisk', 'falsePositive', 'agreedToGuidance', 'toolUpgrade', 'notDistributed'. |
| dismissed_comment | `str \| None` | no | `None` | Optional comment explaining the dismissal decision. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---
