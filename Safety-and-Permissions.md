Three server-side settings decide what an agent connected to this server can do. They are the guardrail between a prompt-injected or simply confused agent and your Azure DevOps organization: with the defaults, there is no tool it can call that edits a work item, merges a pull request, deletes a saved query, or reads a file off your disk.

They are not a substitute for Azure DevOps permissions — both apply, and the stricter wins. The server always acts as the signed-in identity ([[Authentication]]).

| Flag | Default | Stops |
|---|---|---|
| `AZDO_ALLOW_WRITE` | off | Creating and updating work items, pull requests, comments, tags, links, saved queries and attachments — and triggering pipeline runs |
| `AZDO_ALLOW_DELETE` | off | Deleting a work item or a saved query |
| `AZDO_ATTACHMENT_ROOT` | *(unset — allows all)* | An attachment upload reading a file from outside one directory tree |

## Write and delete

The gates work by **registration, not refusal**. A gated tool is defined in the code but never exposed over MCP, so the agent cannot see it in its tool list, cannot call it, and cannot be talked into calling it. The tool list itself is the enforcement.

| Configuration | Tools registered |
|---|---:|
| Neither flag | 41 |
| `AZDO_ALLOW_DELETE=true` only | 43 |
| `AZDO_ALLOW_WRITE=true` only | 64 |
| Both flags | 66 |

Only the exact string `true` (any case) enables a flag — `1`, `yes`, and `true ` with a trailing space silently mean off. Both are read once at import, so a change needs a **server restart** before the client sees a different tool list.

Four tools are annotated `destructiveHint: true`, and two of them are behind the *write* gate rather than the delete gate:

- **`devops_complete_pull_request`** merges the pull request. It is irreversible, and the merge strategy and source-branch deletion are decided by the arguments — confirm both before letting an agent run it.
- **`devops_abandon_pull_request`** closes a pull request without merging.

The two delete tools are recoverable by default:

- **`devops_delete_work_item`** sends the work item to the project's recycle bin, from which a human can restore it in Boards → Work Items → Recycle Bin. Its `destroy=true` argument is a different operation: the item and all its revisions are erased with no undo. Azure DevOps guards that separately with the project-level **Permanently delete work items** permission, which Project Administrators hold by default, so an ordinary contributor's token gets HTTP 403 rather than a silent permanent delete.
- **`devops_delete_query`** is a soft delete with no permanent option — restore it with `devops_update_query(undelete=true)`. Deleting a folder cascades to everything inside it, and permissions set on the item do not come back with it.

## What is never returned

Two read-only domains return credential-shaped payloads, and the server projects them before the model ever sees them.

**Variable groups.** A variable marked `isSecret` never has its value returned, whatever Azure DevOps sends back. A non-secret variable whose *name* looks credential-like — `DB_PASSWORD`, `apiKey`, `sas_token` — is withheld too and flagged `redacted: "name_heuristic"`, with `devops_get_variable_group` also reporting a `redacted_variable_count`. It is a safety net for values whose author forgot to tick the secret box. `devops_list_variable_groups` omits values entirely by default, so a discovery call cannot leak one at all.

**Service connections.** `authorization.parameters` is projected onto an explicit **allowlist** of non-secret identity fields (`authenticationType`, `tenantId`, `serviceprincipalid`, `username`, `scope`, `role` and similar), never a denylist — parameter names are type-specific and open-ended, so a denylist fails open on the first endpoint type nobody anticipated. The `data` bag is scrubbed by name substring as well.

In both cases the withheld field **names** are reported — `auth_parameters_dropped`, `data_dropped` — and the values never are. An agent can tell that a credential exists, and that it cannot have it.

**Advanced Security is the exception to watch.** `devops_get_advanced_security_alert` accepts `expand="validationFingerprint"`, and that expansion returns the detected secret **in cleartext** — it is what the alert is about. Leave it unset unless you genuinely need the raw value, and remember the response goes to the model and into your client's transcript.

## Attachment uploads

`devops_upload_work_item_attachment` reads a local file chosen by a model, which in the general case is a data-exfiltration primitive. Four guards apply, all before any HTTP call:

- It is registered only under `AZDO_ALLOW_WRITE`.
- The file name must end in `.png`, `.jpg`, `.jpeg`, `.gif` or `.webp`.
- The **bytes** must carry a matching image signature, so renaming `id_rsa` to `x.png` is refused.
- The path is resolved — `~` expanded, `..` collapsed — and must be a regular file.

`AZDO_ATTACHMENT_ROOT` adds directory confinement on top:

```json
"AZDO_ATTACHMENT_ROOT": "C:\\devops-uploads"
```

Anything resolving outside it is refused with a message naming the variable. Unset, uploads are unrestricted, which matches the server's trust model — it runs as you, with your credentials. Set it when the server runs with broader credentials than the human at the keyboard. Weakening the extension allowlist or the magic-byte check, for example "to support PDFs", is a security change rather than a feature tweak.

The attachment *read* path is hardened for the opposite reason. A work item description is user-authored content, so an `<img src>` inside it is attacker-influenceable: fetching that URL with an `Authorization: Bearer …` header would hand a live Azure DevOps token to whatever host the description names. So a caller-supplied attachment URL is never followed. It is parsed and discarded — scheme, host, port, userinfo and route are checked, the organization named in the URL must match the resolved one, and only the attachment GUID and file name survive. The request is then rebuilt against the resolved organization. Every rejection happens **before** a token is acquired, so a crafted URL never causes one to be minted. `devops_list_work_item_attachments`, which scrapes URLs out of field and comment text, only *counts* the URLs it rejects — echoing one back would relay to the model the very payload the guard just caught.

## Two profiles to paste

### Read-only

Nothing can be changed, and no local file can be read. This is the default posture, written out explicitly.

```json
{
  "mcpServers": {
    "devops-mcp": {
      "command": "uvx",
      "args": ["devops-mcp"],
      "env": {
        "AZDO_ORGANIZATION": "your-org",
        "AZDO_PROJECT": "YourProject"
      }
    }
  }
}
```

Omitting `AZDO_ALLOW_WRITE` and `AZDO_ALLOW_DELETE` is the point — do not set them to `"false"` and assume that is stronger; absent and `"false"` are identical here.

### Full access against a sandbox

```json
{
  "mcpServers": {
    "devops-sandbox": {
      "command": "uvx",
      "args": ["devops-mcp"],
      "env": {
        "AZDO_AUTH_TYPE": "interactive",
        "AZDO_TENANT_ID": "<sandbox-tenant-id>",
        "AZDO_TOKEN_CACHE_PROFILE": "sandbox",
        "AZDO_ORGANIZATION": "your-sandbox-org",
        "AZDO_PROJECT": "SandboxProject",
        "AZDO_ALLOW_WRITE": "true",
        "AZDO_ALLOW_DELETE": "true",
        "AZDO_ATTACHMENT_ROOT": "C:\\devops-uploads"
      }
    }
  }
}
```

Point the permissive entry at a sandbox organization, and keep the read-only entry for everything else. `AZDO_ORGANIZATION` is only a default — a tool call can still name another organization — so the real boundary is the account's own Azure DevOps permissions. Enable the delete gate where you would be comfortable letting a colleague run the same command unsupervised.

Next: [[Configuration]] for the full variable table, or [[How-It-Works]] for what the tools return.
