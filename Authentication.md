`AZDO_AUTH_TYPE` selects the credential, and the server hands the rest to [`azure-identity`](https://pypi.org/project/azure-identity/). Every call runs as that identity against the Azure DevOps resource scope `499b84ac-1321-427f-aa17-267ca6975798/.default` — the server never elevates you and holds no rights of its own. An unrecognised value fails at startup, listing the five that are valid.

| `AZDO_AUTH_TYPE` | Uses | Prompts | Extra variables | Best for |
|---|---|---|---|---|
| `default` *(default)* | `DefaultAzureCredential` — environment variables, then an Azure CLI session, then managed identity, in that order | No | None | Local development, and the right first choice |
| `azure_cli` | The active Azure CLI session (`az login`) | No | None | A host where a CLI session already exists |
| `interactive` | A browser sign-in, with a persistent token cache | Yes, once | `AZDO_TENANT_ID` recommended | Desktop use with MFA or several accounts |
| `client_secret` | A service principal | No | `AZDO_TENANT_ID`, `AZDO_CLIENT_ID`, `AZDO_CLIENT_SECRET` — all three | CI/CD and unattended automation |
| `managed_identity` | The host's managed identity | No | None | Azure-hosted workloads (VMs, Functions, Container Apps) |

`default` is the recommendation because it needs no configuration and finds whatever you already have: run `az login` once and it works. Choose `interactive` when there is no CLI session, or when you need to be signed in as a specific account on a host that is also used by another. `client_secret` fails at startup if any of its three variables is missing, and the error names the missing ones.

`interactive` opens a browser and a loopback listener **on the machine running the server**. That is your own machine for a stdio server, but a server running on a remote host or in a container has no desktop session to show it — use `azure_cli` or `client_secret` there.

On Windows, the server also probes `C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin` and its `(x86)` equivalent and prepends them to `PATH` when `az` is not already on it, because MCP clients often launch the server without a login shell.

## First sign-in

1. The client starts the server. The credential is constructed; no token is requested, and nothing reaches the network yet.
2. The agent calls its first tool. The server asks the credential for an Azure DevOps token.
3. Under `interactive` a browser window opens for sign-in and MFA. Under `default` or `azure_cli` the existing session is used silently. Under `client_secret` the secret is exchanged for a token.
4. The token is cached in the process and the tool call proceeds.

Under `interactive`, Entra redirects the browser back to a loopback port (`http://localhost:8400` upwards) that the server is listening on. That page is served by the server itself: it confirms the sign-in, or names the Entra error if one came back instead of a code. Close it — the token is already held by the server. The authorization code in the URL is never displayed.

Credential acquisition is bounded by `AZDO_AUTH_TIMEOUT_SECONDS` (default 30). A browser sign-in with MFA regularly takes longer than that, so raise it to `120` if the first call fails with a timeout and a retry succeeds. The timeout releases the per-scope lock, so a slow sign-in does not serialise every other pending call behind it.

Silent refresh talks to `login.microsoftonline.com`. On a network that blocks it, the first call after a token expires fails as an auth error even though nothing about your configuration changed.

## What is cached, and where

Two layers.

**In-process access tokens.** One per scope, held in the server process and reused until five minutes before expiry. A cold cache runs the blocking credential call on a worker thread under a lock, so ten concurrent tool calls produce one sign-in rather than ten. Everything here is lost when the server stops.

**On-disk MSAL cache** — `interactive` only. The cache is encrypted at rest by the OS secret store (Windows DPAPI, macOS Keychain, Linux libsecret) and named `devops-mcp.cache`, or `devops-mcp.<profile>.cache` when `AZDO_TOKEN_CACHE_PROFILE` is set. Alongside it the server writes an `AuthenticationRecord` sidecar to `~/.devops-mcp/auth-record.json`, or `~/.devops-mcp/auth-record.<profile>.json` with a profile, with best-effort `0600` permissions. The sidecar holds account metadata only — home account id, tenant, authority, username — and no tokens or secrets. It is what lets MSAL re-select the same account silently on restart.

| Variable | Default | Effect |
|---|---|---|
| `AZDO_EPHEMERAL_TOKEN` | `false` | `true` uses an in-memory-only cache: no disk cache, no sidecar, and a browser prompt on every restart. No effect on any auth type but `interactive`. |
| `AZDO_TOKEN_CACHE_PROFILE` | *(empty)* | Suffixes both the cache name and the sidecar filename so concurrent servers signed in to different tenants or accounts do not overwrite each other. `[A-Za-z0-9_-]` only — any other character fails at startup rather than being sanitised, because sanitising could silently collapse two profiles onto one shared cache. |

If the sidecar is missing or unreadable the server logs a warning and falls back to a fresh prompt. On a host with no OS secret store — typically headless Linux without libsecret or GNOME Keyring — the encrypted cache cannot be built, so the server logs an actionable warning and continues with an in-memory cache. Set `AZDO_EPHEMERAL_TOKEN=true` on such a host to make that the deliberate choice and silence the warning.

## Multiple tenants and accounts

`organization` and `project` are per-call arguments, so **one server instance already reaches every organization your single sign-in can reach**. A second entry is only needed when you must be signed in as a different account or tenant.

Under `interactive`, give each entry its own `AZDO_TOKEN_CACHE_PROFILE` (`prod`, `dev`, a customer name — anything matching `[A-Za-z0-9_-]`) and, ideally, its own `AZDO_TENANT_ID` to constrain the sign-in. Each profile prompts once and then restarts silently as its own account; without profiles both entries share the default filenames and each restart re-pins whichever account signed in last. The side-by-side example is in [[Client-Setup]].

## Azure DevOps permissions the account needs

Azure DevOps enforces its own permissions on every call, independently of the server's write and delete gates. Both apply, and the stricter wins.

| To do this | The account needs |
|---|---|
| Anything at all | Membership of the organization. A valid Entra token for an account that is not a member returns HTTP 401 |
| Read repositories, pipelines, work items, queries | Read access on the project and the specific repository or pipeline — Azure DevOps filters lists by permission, so fewer results than the web UI shows is a permissions symptom, not a bug |
| Create or update work items, PRs, comments, queries | The matching contribute permission, and a token carrying the `vso.work_write` scope for work item and query writes |
| Delete a work item | The project-level **Delete and restore work items** permission (Contributors hold it by default) |
| Permanently destroy a work item (`destroy=true`) | The project-level **Permanently delete work items** permission (Project Administrators only, by default) — an ordinary contributor gets HTTP 403 rather than a silent permanent delete |
| Read Advanced Security alerts | GitHub Advanced Security enabled on the repository, plus access to it. These tools call a different host, `advsec.dev.azure.com` |
| Read service connections | At least the Reader role on the connection — Project Settings → Service connections → (connection) → Security — and the `vso.serviceendpoint` scope |
| Read variable groups | At least the Reader role on the group — Pipelines → Library → (group) → Security — and the `vso.variablegroups_read` scope |

Next: [[First-Steps]].
