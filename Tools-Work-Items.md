# Work items tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

11 tools · module `devops_mcp/tools/work_items.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_add_work_item_comment

Write · non-idempotent

Add a comment to an Azure DevOps work item.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item to add a comment to. (ge=1) |
| text | `str` | yes | — | Text of the comment. Interpreted according to 'format' (markdown by default). (min_length=1) |
| format | `Literal['markdown', 'html']` | no | `'markdown'` | Format the comment text is authored in. Defaults to 'markdown'; pass 'html' only when the text is raw HTML. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_create_work_item

Write · non-idempotent

Create a new work item in an Azure DevOps project.

**Note:** Azure DevOps cannot convert such a field back to HTML once it is markdown.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_type | `str` | yes | — | The work item type to create (e.g., 'Bug', 'Task', 'User Story', 'Feature', 'Epic'). |
| title | `str` | yes | — | Title of the work item (System.Title). |
| description | `str \| None` | no | `None` | Description of the work item (System.Description). |
| assigned_to | `str \| None` | no | `None` | Assign to a user by display name or email (e.g., 'Jane Doe' or 'jane@example.com'). |
| state | `str \| None` | no | `None` | Initial state (e.g., 'New', 'Active', 'To Do'). Defaults to the work item type's initial state if omitted. |
| area_path | `str \| None` | no | `None` | Area path (System.AreaPath), e.g., 'MyProject\\Team'. |
| iteration_path | `str \| None` | no | `None` | Iteration path (System.IterationPath), e.g., 'MyProject\\Sprint 1'. |
| priority | `int \| None` | no | `None` | Priority (Microsoft.VSTS.Common.Priority): 1 (high) to 4 (low). (ge=1, le=4) |
| tags | `str \| None` | no | `None` | Semicolon-separated tags (System.Tags), e.g., 'backend; needs-review'. |
| parent_id | `int \| None` | no | `None` | Work item ID of the parent to set a child-parent hierarchy link. (ge=1) |
| additional_fields | `dict \| None` | no | `None` | Additional field values as a dict mapping field reference name to value (e.g., {'Microsoft.VSTS.Scheduling.StoryPoints': 5, 'Custom.MyField': 'value'}). |
| format | `Literal['markdown', 'html']` | no | `'markdown'` | Format the large-text fields (description, repro steps, acceptance criteria, discussion comment) are authored in. Defaults to 'markdown'; pass 'html' only when those values are raw HTML. Note: Azure DevOps cannot convert a large-text field back to HTML once it has been saved as markdown. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_delete_work_item

Delete · idempotent · destructive

Delete an Azure DevOps work item. THIS TOOL DESTROYS DATA — read both modes.

**Note:** There is NO undo, NO restore, and NO support path to get it back. Requires the project-level 'Permanently delete work items' permission (Project Administrators only, by default), so it commonly fails with HTTP 403.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item to delete. (ge=1) |
| destroy | `bool` | no | `False` | Leave False (the default) to send the work item to the project's recycle bin, where it stays until someone restores or permanently deletes it. Set True ONLY on an explicit, informed instruction from the user: destroy=true PERMANENTLY destroys the work item and all of its revisions — it does NOT go to the recycle bin and there is NO way to restore or recover it afterwards. It also requires the project-level 'Permanently delete work items' permission (granted to Project Administrators by default), so it will fail with HTTP 403 for an ordinary contributor. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"work_item_id": ..., "deleted": ..., "destroyed": ..., "recoverable": ..., "project": ..., "message": ..., "work_item_type": ..., "title": ..., "deleted_by": ..., "deleted_date": ...}`.

---

### devops_get_work_item

Read · idempotent

Get details of a specific Azure DevOps work item by ID.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The work item ID. (ge=1) |
| fields | `list[str] \| None` | no | `None` | Specific field reference names to return (e.g., ['System.Id', 'System.Title', 'System.State']). Omit to return all default fields. |
| expand | `str \| None` | no | `None` | Expand options: 'none', 'relations', 'fields', 'links', 'all'. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_list_work_item_fields

Read · idempotent

List work item field definitions for an Azure DevOps project.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_type | `str \| None` | no | `None` | Work item type name to list fields for (e.g., 'Bug', 'Task', 'User Story'). Omit to list all fields defined in the process. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"fields": ..., "count": ...}`.

---

### devops_list_work_item_types

Read · idempotent

List work item types defined in an Azure DevOps project.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"work_item_types": ..., "count": ...}`.

---

### devops_list_work_items

Read · idempotent

Bulk-fetch Azure DevOps work items by their IDs (max 200 per call).

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| ids | `list[int]` | yes | — | Work item IDs to fetch (max 200 per call). (min_length=1, max_length=200) |
| fields | `list[str] \| None` | no | `None` | Specific field reference names to return. Omit for all default fields. |
| expand | `str \| None` | no | `None` | Expand options: 'none', 'relations', 'fields', 'links', 'all'. |
| error_policy | `str \| None` | no | `'omit'` | How to handle invalid IDs: 'fail' raises an error, 'omit' skips them silently. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"work_items": ..., "count": ...}`.

---

### devops_query_work_items

Read · non-idempotent

Query Azure DevOps work items using WIQL (Work Item Query Language).

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| wiql | `str` | yes | — | WIQL query string. Example: "SELECT [System.Id], [System.Title] FROM WorkItems WHERE [System.TeamProject] = @project AND [System.State] <> 'Closed'" |
| top | `int \| None` | no | `50` | Maximum number of results to return (max 200). (ge=1, le=200) |
| fetch_details | `bool` | no | `True` | When True (default), automatically fetches full work item field values for all returned IDs. When False, returns only IDs and URLs. |
| fields | `list[str] \| None` | no | `None` | Specific field reference names to return when fetch_details=True. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns one of `{"work_items": ..., "count": ..., "query_type": ..., "as_of": ...}` or `{"work_item_ids": ..., "count": ..., "query_type": ..., "as_of": ...}`.

---

### devops_update_work_item

Write · idempotent

Update an existing Azure DevOps work item.

**Note:** Azure DevOps cannot convert such a field back to HTML once it is markdown, so updating an HTML description with the default format permanently switches that field to markdown.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item to update. (ge=1) |
| title | `str \| None` | no | `None` | New title (System.Title). |
| description | `str \| None` | no | `None` | New description (System.Description). |
| assigned_to | `str \| None` | no | `None` | Assign to a user by display name or email. Pass an empty string to unassign. |
| state | `str \| None` | no | `None` | New state (e.g., 'Active', 'Resolved', 'Closed', 'Done'). |
| area_path | `str \| None` | no | `None` | New area path (System.AreaPath). |
| iteration_path | `str \| None` | no | `None` | New iteration path (System.IterationPath). |
| priority | `int \| None` | no | `None` | New priority (Microsoft.VSTS.Common.Priority): 1 (high) to 4 (low). (ge=1, le=4) |
| tags | `str \| None` | no | `None` | Replace all tags with this semicolon-separated string (System.Tags). Pass an empty string to clear all tags. |
| comment | `str \| None` | no | `None` | Add a discussion comment (System.History). |
| additional_fields | `dict \| None` | no | `None` | Additional field updates as a dict mapping field reference name to value (e.g., {'Microsoft.VSTS.Scheduling.StoryPoints': 8}). |
| format | `Literal['markdown', 'html']` | no | `'markdown'` | Format the large-text fields (description, repro steps, acceptance criteria, discussion comment) are authored in. Defaults to 'markdown'; pass 'html' only when those values are raw HTML. Note: Azure DevOps cannot convert a large-text field back to HTML once it has been saved as markdown. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_update_work_item_comment

Write · idempotent

Update an existing comment on an Azure DevOps work item.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item that owns the comment. (ge=1) |
| comment_id | `int` | yes | — | The ID of the comment to update. (ge=1) |
| text | `str` | yes | — | The updated text of the comment. Interpreted according to 'format' (markdown by default). (min_length=1) |
| format | `Literal['markdown', 'html']` | no | `'markdown'` | Format the comment text is authored in. Defaults to 'markdown'; pass 'html' only when the text is raw HTML. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_update_work_item_tags

Write · idempotent

Add and/or remove tags on an Azure DevOps work item.

**Note:** Matching is case-insensitive; the casing of tags that remain is preserved, and newly added tags keep the casing you supplied.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item to update tags on. (ge=1) |
| add | `list[str] \| None` | no | `None` | Tags to add. Matched case-insensitively against existing tags — a tag already present (in any casing) is left unchanged rather than duplicated. A tag may not contain a semicolon (';'). |
| remove | `list[str] \| None` | no | `None` | Tags to remove. Matched case-insensitively; tags not currently present are ignored. A tag may not contain a semicolon (';'). |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"work_item_id": ..., "changed": ..., "tags": ..., "added": ..., "removed": ..., "count": ...}`.

---
