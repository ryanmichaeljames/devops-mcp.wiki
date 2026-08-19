# Pull requests tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

17 tools · module `devops_mcp/tools/pull_requests.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_abandon_pull_request

Write · idempotent · destructive

Abandon an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID to abandon. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_add_pull_request_comment

Write · non-idempotent

Add a reply comment to an existing thread on an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| thread_id | `int` | yes | — | The thread ID to reply to. (ge=1) |
| content | `str` | yes | — | Text of the comment. (min_length=1) |
| parent_comment_id | `int` | no | `0` | ID of the parent comment to reply to within the thread. Use 0 (default) for a top-level reply on the thread. (ge=0) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_complete_pull_request

Write · non-idempotent · destructive

Complete (merge) an Azure DevOps pull request into its target branch.

**Note:** Completing a PR is irreversible — it merges code into the target branch and cannot be undone. The wrong merge strategy can cause an unwanted merge type or loss of commit history (e.g. squash collapses all commits into one; rebase rewrites commit SHAs).

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID to complete. (ge=1) |
| merge_strategy | `Literal['noFastForward', 'squash', 'rebase', 'rebaseMerge'] \| None` | no | `None` | Merge strategy to use on completion: 'noFastForward' (merge commit, preserves full history), 'squash' (collapses all commits into one — loses individual commit history), 'rebase' (replays commits linearly — rewrites commit SHAs), or 'rebaseMerge' (rebase then merge commit). If omitted, the repository's default strategy is used. Confirm with the user before omitting — the default may not be what they expect. |
| delete_source_branch | `bool \| None` | no | `None` | Delete the source branch after the PR is completed. Confirm with the user before setting. |
| merge_commit_message | `str \| None` | no | `None` | Custom commit message for the merge commit. |
| transition_work_items | `bool \| None` | no | `None` | Transition linked work items to the next logical state on completion. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_create_pull_request

Write · non-idempotent

Create a new pull request in an Azure DevOps Git repository.

**Note:** Azure DevOps does not honour workItemRefs on the PR create/PATCH API, so that field is never set here.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| source_ref_name | `str` | yes | — | Source branch ref name (e.g., 'refs/heads/feature/my-branch'). |
| target_ref_name | `str` | yes | — | Target branch ref name (e.g., 'refs/heads/main'). |
| title | `str` | yes | — | Title of the pull request. |
| description | `str \| None` | no | `None` | Description of the pull request (up to 4000 characters). |
| is_draft | `bool` | no | `False` | Create as a draft (WIP) pull request. |
| reviewers | `list[str] \| None` | no | `None` | List of reviewer identity IDs (UUIDs) to add. |
| labels | `list[str] \| None` | no | `None` | List of label names to attach to the pull request. |
| work_item_ids | `list[int] \| None` | no | `None` | List of work item IDs to associate with the pull request. |
| delete_source_branch | `bool` | no | `False` | Delete the source branch after the pull request is completed. |
| merge_strategy | `str \| None` | no | `None` | Merge strategy on completion: 'noFastForward', 'squash', 'rebase', or 'rebaseMerge'. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_create_pull_request_thread

Write · non-idempotent

Create a new comment thread on an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| content | `str` | yes | — | Text of the initial comment on the thread. (min_length=1) |
| status | `str` | no | `'active'` | Initial thread status. Valid values: 'active', 'fixed', 'wontFix', 'closed', 'byDesign', 'pending'. Defaults to 'active'. |
| file_path | `str \| None` | no | `None` | File path to anchor the thread to a specific code line (e.g., '/src/main.py'). Omit to create a general PR-level comment. |
| right_file_start_line | `int \| None` | no | `None` | Start line in the file (1-based, inclusive). Required when file_path is provided. (ge=1) |
| right_file_end_line | `int \| None` | no | `None` | End line in the file (1-based, inclusive). Required when file_path is provided. (ge=1) |
| right_file_start_offset | `int` | no | `1` | Column offset of the start position (1-based). Defaults to 1. (ge=1) |
| right_file_end_offset | `int` | no | `1` | Column offset of the end position (1-based). Defaults to 1. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_get_pull_request

Read · idempotent

Get details of a specific Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| include_commits | `bool` | no | `False` | Include the commits associated with the pull request. |
| include_work_item_refs | `bool` | no | `False` | Include work item references associated with the pull request. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_get_pull_request_changes

Read · idempotent

Get the file-change entries for a specific pull request iteration.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| iteration_id | `int` | yes | — | The iteration ID to retrieve changes for. Obtain from devops_list_pull_request_iterations. (ge=1) |
| compare_to | `int \| None` | no | `None` | Iteration ID to diff against. When supplied, the response contains only the incremental changes between compare_to and iteration_id. When omitted, changes are relative to the PR target branch. (ge=1) |
| top | `int \| None` | no | `None` | Maximum number of change entries to return (for pagination). (ge=1) |
| skip | `int \| None` | no | `None` | Number of change entries to skip (for pagination). (ge=0) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"changes": ..., "count": ..., "nextSkip": ...}`.

---

### devops_get_pull_request_thread

Read · idempotent

Get a single comment thread from an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| thread_id | `int` | yes | — | The thread ID. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_link_work_items_to_pull_request

Write · idempotent

Link Azure Boards work items to an existing Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| work_item_ids | `list[int]` | yes | — | List of work item IDs to associate with the pull request. (min_length=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_list_pull_request_iterations

Read · idempotent

List the push iterations for an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| include_commits | `bool` | no | `False` | When True, includes the commits associated with each iteration in the response. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"iterations": ..., "count": ...}`.

---

### devops_list_pull_request_threads

Read · idempotent

List all comment threads on an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"threads": ..., "count": ...}`.

---

### devops_list_pull_requests

Read · idempotent

List pull requests in an Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| status | `str \| None` | no | `'active'` | Filter by PR status: 'active', 'abandoned', 'completed', 'all'. Defaults to 'active'. |
| source_ref_name | `str \| None` | no | `None` | Filter by source branch (e.g., 'refs/heads/feature/my-branch'). |
| target_ref_name | `str \| None` | no | `None` | Filter by target branch (e.g., 'refs/heads/main'). |
| creator_id | `str \| None` | no | `None` | Filter by creator identity ID (UUID). |
| reviewer_id | `str \| None` | no | `None` | Filter by reviewer identity ID (UUID). |
| labels | `list[str] \| None` | no | `None` | Filter by label names. All specified labels must match (AND). |
| title | `str \| None` | no | `None` | Filter by title substring. |
| top | `int` | no | `100` | Maximum number of pull requests to return (max 1000). (ge=1, le=1000) |
| skip | `int \| None` | no | `None` | Number of pull requests to skip (for pagination). (ge=0) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"pullRequests": ..., "count": ..., "has_more": ...}`.

---

### devops_set_pull_request_thread_status

Write · idempotent

Update the status of a comment thread on an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| thread_id | `int` | yes | — | The thread ID to update. (ge=1) |
| status | `str` | yes | — | New thread status. Valid values: 'active', 'fixed', 'wontFix', 'closed', 'byDesign', 'pending'. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_tag_pull_request

Write · non-idempotent

Add labels or tags to an Azure DevOps pull request (PR).

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| labels | `list[str]` | yes | — | One or more label names to add. Labels are created automatically if they do not already exist. (min_length=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"labels": ..., "count": ...}`.

---

### devops_update_pull_request

Write · idempotent

Update an existing Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID to update. (ge=1) |
| title | `str \| None` | no | `None` | New title for the pull request. |
| description | `str \| None` | no | `None` | New description (up to 4000 characters). |
| status | `str \| None` | no | `None` | New status: 'active', 'abandoned', or 'completed'. |
| is_draft | `bool \| None` | no | `None` | Set draft status (True = draft/WIP, False = ready for review). |
| target_ref_name | `str \| None` | no | `None` | Retarget the PR to a different branch (requires retargeting policy). |
| auto_complete_identity_id | `str \| None` | no | `None` | Identity ID (UUID) to enable auto-complete. Set to the current user's ID to enable auto-complete. |
| delete_source_branch | `bool \| None` | no | `None` | Whether to delete the source branch on completion. |
| merge_strategy | `str \| None` | no | `None` | Merge strategy on completion: 'noFastForward', 'squash', 'rebase', or 'rebaseMerge'. |
| merge_commit_message | `str \| None` | no | `None` | Custom commit message for the merge commit. |
| transition_work_items | `bool \| None` | no | `None` | Transition linked work items to the next logical state on completion. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_update_pull_request_comment

Write · idempotent

Update the content of an existing comment in an Azure DevOps pull request thread.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| thread_id | `int` | yes | — | The thread ID that owns the comment. (ge=1) |
| comment_id | `int` | yes | — | The comment ID to update. (ge=1) |
| content | `str` | yes | — | The updated text for the comment. (min_length=1) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_vote_pull_request

Write · idempotent

Cast or update a reviewer vote on an Azure DevOps pull request.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| pull_request_id | `int` | yes | — | The pull request ID. (ge=1) |
| reviewer_id | `str` | yes | — | Identity ID (UUID) of the reviewer casting the vote. Must be a valid GUID (format: 8-4-4-4-12 hex). |
| vote | `Literal[-10, -5, 0, 5, 10]` | yes | — | Vote value: 10 = Approved, 5 = Approved with suggestions, 0 = No vote (reset), -5 = Waiting for author, -10 = Rejected. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---
