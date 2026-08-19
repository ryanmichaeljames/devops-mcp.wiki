# Attachments tools

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

4 tools · module `devops_mcp/tools/attachments.py`

[[Tool-Index]] · [[Home]]

Every tool returns JSON. Errors return `{"error": true, "message": "..."}`. Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

---

### devops_get_work_item_attachment

Read · idempotent

Download a work item attachment and return it as viewable image content.

**Note:** The attachment endpoint requires this server's Entra bearer token, so a URL found in a description cannot be fetched by any other tool. A supplied url is never fetched as given: it is parsed for the GUID and fileName and the request is rebuilt against the resolved organization, and a url naming another host or another organization is refused.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| attachment_id | `str \| None` | no | `None` | Attachment GUID. Supply this or 'url', not both. |
| url | `str \| None` | no | `None` | Full Azure DevOps attachment URL, e.g. copied out of a work item description's `<img src>`. Only the attachment GUID and fileName are used; the request is always re-issued against the resolved organization. |
| file_name | `str \| None` | no | `None` | Optional file name hint. Defaults to the 'fileName' query parameter parsed from 'url'. Used to pick an image format when the bytes carry no recognisable signature. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `list[str | Image]` — element 0 is the JSON metadata string, followed by an image content block when the bytes are a viewable image. The metadata is one of `{"attachment_id": ..., "file_name": ..., "url": ..., "size_bytes": ..., "is_image": ..., "message": ...}` or `{"attachment_id": ..., "file_name": ..., "url": ..., "size_bytes": ..., "content_type": ..., "detected_by": ..., "is_image": ...}`.

---

### devops_link_work_item_attachment

Write · idempotent

Attach an already-uploaded attachment to a work item's Attachments tab.

**Note:** When it does write, the patch carries a /rev test op, so a concurrent edit fails the call rather than silently overwriting.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item to attach the file to. (ge=1) |
| attachment_id | `str \| None` | no | `None` | Attachment GUID, as returned by devops_upload_work_item_attachment. Supply this or 'url', not both. |
| url | `str \| None` | no | `None` | Full Azure DevOps attachment URL (e.g. the 'url' returned by devops_upload_work_item_attachment). Only the attachment GUID and fileName are used; the stored relation is always rebuilt against the resolved organization. |
| file_name | `str \| None` | no | `None` | File name to show on the Attachments tab. Defaults to the 'fileName' query parameter parsed from 'url'. Azure DevOps takes the display name from the relation URL, so without either the file appears unnamed. |
| comment | `str \| None` | no | `None` | Optional comment stored on the relation (attributes.comment). (max_length=1000) |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns one of `{"work_item_id": ..., "attachment_id": ..., "file_name": ..., "changed": ..., "relation": ..., "message": ...}` or `{"work_item_id": ..., "attachment_id": ..., "file_name": ..., "changed": ..., "rev": ..., "relation": ..., "relation_read_back": ..., "message": ...}`.

---

### devops_list_work_item_attachments

Read · idempotent

List every attachment a work item references, from both of its surfaces.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| work_item_id | `int` | yes | — | The ID of the work item to list attachments for. (ge=1) |
| include_comments | `bool` | no | `False` | Also scan the work item's discussion comments for inline attachment URLs. Off by default because it costs an extra API round trip; set it when a screenshot may have been pasted into a comment rather than into the description. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"work_item_id": ..., "attachments": ..., "count": ..., "rejected_urls": ..., "rejected_urls_note": ..., "comments_scanned": ..., "comments_truncated": ..., "comments_note": ...}`.

---

### devops_upload_work_item_attachment

Write · non-idempotent

Upload an image as an Azure DevOps work item attachment.

**Note:** Only real images are accepted: the file name must end in .png/.jpg/.jpeg/.gif/.webp *and* the bytes must carry a matching image signature, so a renamed non-image file is refused before anything is sent.

| Param | Type | Req | Default | Notes |
|---|---|---|---|---|
| file_path | `str \| None` | no | `None` | Absolute path to a local image file on the machine running this MCP server. Supply this or 'data_base64', not both. |
| data_base64 | `str \| None` | no | `None` | Base64-encoded image bytes. Use for images the agent generated in memory; requires 'file_name'. |
| file_name | `str \| None` | no | `None` | Name to store the attachment under. Required with 'data_base64'; defaults to the basename of 'file_path'. Must be a bare file name — no path separators — ending in .png, .jpg, .jpeg, .gif or .webp. |
| area_path | `str \| None` | no | `None` | Optional target project area path for the attachment. |
| organization | `str \| None` | no | `None` | Azure DevOps organization name (e.g., 'myorg'). If omitted, falls back to the AZDO_ORGANIZATION environment variable. |
| project | `str \| None` | no | `None` | Azure DevOps project name or ID. If omitted, falls back to the AZDO_PROJECT environment variable. |

Returns `{"id": ..., "url": ..., "file_name": ..., "size_bytes": ..., "content_type": ..., "embed": ...}`.

---
