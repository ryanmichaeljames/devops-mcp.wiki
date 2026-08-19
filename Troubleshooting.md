## First, read the shape of the failure

Two different things can go wrong and they look different:

| | Looks like | Means |
|---|---|---|
| **Input validation** | `Error executing tool devops_x: 1 validation error for devops_xArguments` followed by a field name and a reason | The call never left your machine. A wrong or invented argument, or a value the model rejected. No token was minted. |
| **Everything else** | JSON: `{"error": true, "message": "..."}` | The call ran. Azure DevOps, the network, or the credential failed. |

Server logs go to **stderr**, which your client shows as server output — that is where startup lines, retry warnings, throttling notices and the traceback behind `Unexpected error` live. Check it before anything else. Raise the detail with `AZDO_LOG_LEVEL=DEBUG`, which also logs every request URL.

## Symptom → cause → fix

| Symptom | Cause | Fix |
|---|---|---|
| The agent says a tool does not exist, or it is missing from the client's tool list | It was never registered — the write or delete gate is closed | See below |
| `Extra inputs are not permitted [type=extra_forbidden]` | An argument name the tool does not define; every input model sets `extra="forbid"` | See below |
| `No Azure DevOps organization provided. Supply 'organization' on the tool input, or set AZDO_ORGANIZATION as a default.` | Neither the call nor the environment named one. The same message exists for `project` | Set `AZDO_ORGANIZATION` / `AZDO_PROJECT` in the client config and restart, or tell the agent which organization and project to use |
| `Azure DevOps returned HTTP 401` mentioning `TF400813` | The signed-in identity is authenticated but is not a member of that organization | Have an administrator add the account to the organization; check you signed in as the intended account and tenant (`AZDO_TENANT_ID`, `AZDO_TOKEN_CACHE_PROFILE`) |
| Startup fails with `AZDO_AUTH_TYPE=client_secret requires: ...` | One or more of `AZDO_TENANT_ID`, `AZDO_CLIENT_ID`, `AZDO_CLIENT_SECRET` is missing — the message names which | Supply all three in the `env` block, then restart |
| Startup fails naming `AZDO_TOKEN_CACHE_PROFILE` | The value contains a character outside `[A-Za-z0-9_-]` | Rename the profile; it refuses to sanitise rather than risk two profiles sharing one cache |
| `Credential acquisition timed out after 30s.` | Browser sign-in with MFA outran the default cap | Raise `AZDO_AUTH_TIMEOUT_SECONDS` to `120`, restart, and retry the call |
| No browser appears and the first call hangs, then times out | `interactive` opens a browser and a loopback listener **on the machine running the server** — a remote host or container has no desktop session to show it | Use `azure_cli` (with `az login` on that host), `managed_identity`, or `client_secret` |
| The browser lands on a **SIGN-IN FAILED** page after signing in | Entra redirected back with an error rather than a code; the page shows the `AADSTS` code and description | Read the code on the page — `AADSTS65004` is a declined consent prompt, `AADSTS50020` a guest account the tenant will not admit. Fix the account or tenant (`AZDO_TENANT_ID`) and retry the tool call |
| A browser prompt on **every** restart | `AZDO_EPHEMERAL_TOKEN=true`, or the `AuthenticationRecord` sidecar could not be read or written | Check stderr for `Could not load AuthenticationRecord`; confirm `~/.devops-mcp` is writable, and that the host has an OS secret store |
| Two server entries keep signing each other out | They share the default token cache and sidecar filenames | Give each a distinct `AZDO_TOKEN_CACHE_PROFILE` ([[Authentication]]) |
| Calls worked for an hour, then started failing on auth with nothing changed | Silent token refresh needs egress to `login.microsoftonline.com` | Allow that host through the proxy or firewall on the machine running the server |
| `Response exceeded 5,000,000 bytes. Narrow your query, use paging (top / continuation_token), or use start_line/end_line to fetch a portion of log content.` | The serialised response passed the 5 MB cap | Lower `top`, name the `fields` you need, page with `continuation_token`, or use the tool's own lever — `devops_get_run_timeline` and `devops_search_run_log` instead of whole logs |
| A saved query returns 404 although it plainly exists | Its path was percent-encoded, so the `/` separators arrived as `%2F` | Pass the path with real separators — `Shared Queries/Website team/All Bugs` — or address the query by GUID |
| `include_deleted=true` on a deleted query's path still returns 404 | A soft-deleted item is addressable **only by GUID** | Read the **parent folder** with `devops_get_query(depth=1, include_deleted=true)`, take the child's GUID, then `devops_update_query(query=<guid>, undelete=true)` |
| Creating a query fails with `TF237018` at HTTP 400 | A query or folder of that name already exists in that folder. Azure DevOps never answers 409 here | Match on the code, not the status: pick another name, or delete the existing item |
| A work item update fails with HTTP 412 and `VS403351 TestPatchOperationFailedException` | Optimistic concurrency — the work item's `rev` changed between your read and your write | Re-read the work item and reapply the change. It is a 412, not the 400 you might grep for |
| `TF237023: You cannot delete root folders.` at HTTP 400 | `Shared Queries` and `My Queries` cannot be deleted — the service refuses it | Delete the folders and queries inside the root instead |
| A file read came back as JSON metadata (`objectId`, `gitObjectType`) instead of the file | The Git Items route needs `$format=octetStream`; without it the API answers 200 with the item's description | Use `devops_get_file_content`, which sends it. A binary file is refused with a pointer to `devops_get_repository_image` |
| A work item description now renders as markdown and will not go back to HTML | Large-text fields are saved as markdown by default, and Azure DevOps converts one way only | There is no way back for that field. Pass `format="html"` on the write **before** it happens, on `devops_create_work_item`, `devops_update_work_item` and the comment tools |
| A list returns fewer items than the web UI shows | Azure DevOps filters results by permission | Not a server setting — check the account's access to the repository, pipeline, variable group or service connection |
| `Unexpected error: <ExceptionType>: <detail>` | An unhandled exception inside a tool | The full traceback is on stderr. Capture it and open an issue |

## "That tool doesn't exist"

Gated tools are **not registered**, so the client genuinely cannot see them. Three reasons, in order of likelihood:

1. **The flag is not set.** Write tools need `AZDO_ALLOW_WRITE=true`; `devops_delete_work_item` and `devops_delete_query` need `AZDO_ALLOW_DELETE=true`.
2. **The flag is set to something else.** Only the exact string `true` (any case) counts. `"1"`, `"yes"` and `"true "` with a trailing space all mean off, silently.
3. **The server was not restarted.** Both flags are read once at import, so an edited config does nothing until the server process restarts.

Count the tools your client lists to confirm which state you are in: 41 with neither flag, 43 with delete only, 64 with write only, 66 with both. See [[Safety-and-Permissions]].

## Unknown parameter rejected

Every input model sets `extra="forbid"`, so a misspelled or invented argument fails rather than being quietly ignored:

```
Error executing tool devops_list_teams: 1 validation error for devops_list_teamsArguments
params.bogus
  Extra inputs are not permitted [type=extra_forbidden, input_value=1, input_type=int]
```

This is usually the agent guessing at a parameter that belongs to a different tool. The field name after `params.` tells you what it invented; the tool's entry in [[Tool-Index]] lists what it actually accepts. Re-prompting with the correct argument name normally resolves it in one turn.

## Still stuck

Capture the stderr output around the failure and open an [issue](https://github.com/ryanmichaeljames/devops-mcp/issues). Redact organization names, project names and tokens before pasting logs.
