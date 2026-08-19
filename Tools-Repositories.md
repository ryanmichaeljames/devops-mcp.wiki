# Repositories tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

8 tools · module `devops_mcp/tools/repositories.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_get_commit

Read · idempotent

Get details of a specific commit from an Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| commit_id | `str` | yes | — | The full or abbreviated commit SHA. (min_length=4) |
| change_count | `int \| None` | no | `None` | Number of file changes to include in the response (0 = none, omit for default). (ge=0) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_get_file_content

Read · idempotent

Retrieve the text content of a file from an Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| path | `str` | yes | — | Path to the file within the repository (e.g., '/src/main.py' or 'README.md'). (min_length=1) |
| branch | `str \| None` | no | `None` | Branch name to read from (e.g., 'main'). Omit to read from the repository's default branch. |
| commit_id | `str \| None` | no | `None` | Commit SHA to read from. Takes precedence over branch when both are supplied. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"path": ..., "content": ..., "commit_id": ..., "branch": ...}`.

---

### devops_get_repository

Read · idempotent

Get details of a specific Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns the Azure DevOps API response object unchanged.

---

### devops_get_repository_image

Read · idempotent

Read an image file from a Git repository and return it as viewable content.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| path | `str` | yes | — | Path to the image file within the repository (e.g., '/docs/architecture.png'). (min_length=1) |
| branch | `str \| None` | no | `None` | Branch name to read from (e.g., 'main'). Omit to read from the repository's default branch. |
| commit_id | `str \| None` | no | `None` | Commit SHA to read from. Takes precedence over branch when both are supplied. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `list[str | Image]` — element 0 is the JSON metadata string, followed by an image content block when the bytes are a viewable image. The metadata is `{"path": ..., "repository_id": ..., "size_bytes": ..., "commit_id": ..., "branch": ..., "content_type": ..., "detected_by": ..., "is_image": ...}`.

---

### devops_list_branches

Read · idempotent

List branches in an Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| filter_contains | `str \| None` | no | `None` | Filter branches by a substring (e.g., 'feature'). |
| top | `int` | no | `100` | Maximum number of branches to return (max 1000). (ge=1, le=1000) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"branches": ..., "count": ..., "has_more": ...}`.

---

### devops_list_commits

Read · idempotent

List commits in an Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| branch | `str \| None` | no | `None` | Branch name to list commits from (e.g., 'main'). Defaults to repository default branch. |
| author | `str \| None` | no | `None` | Filter by author display name or email address. |
| from_date | `str \| None` | no | `None` | Return commits at or after this date (ISO 8601, e.g., '2024-01-01T00:00:00Z'). |
| to_date | `str \| None` | no | `None` | Return commits at or before this date (ISO 8601). |
| top | `int` | no | `100` | Maximum number of commits to return (max 1000). (ge=1, le=1000) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"commits": ..., "count": ...}`.

---

### devops_list_repositories

Read · idempotent

List Git repositories in an Azure DevOps project.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| include_links | `bool` | no | `False` | Include _links in the response. |
| include_all_urls | `bool` | no | `False` | Include all remote URLs (HTTPS and SSH). |
| include_hidden | `bool` | no | `False` | Include hidden repositories. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"repositories": ..., "count": ...}`.

---

### devops_list_repository_items

Read · idempotent

List files and folders in an Azure DevOps Git repository.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| repository_id | `str` | yes | — | Repository ID (UUID) or repository name. |
| scope_path | `str \| None` | no | `None` | Folder path to list (e.g., '/' for root, '/src'). Defaults to repository root. |
| recursion_level | `str` | no | `'oneLevel'` | Traversal depth: 'none' (item only), 'oneLevel' (immediate children), 'full' (all descendants), 'oneLevelPlusNestedEmptyFolders'. |
| branch | `str \| None` | no | `None` | Branch name to read from (e.g., 'main'). Defaults to repository default branch. |
| commit_id | `str \| None` | no | `None` | Commit SHA to read from. Takes precedence over branch when both are supplied. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"items": ..., "count": ...}`.

---
