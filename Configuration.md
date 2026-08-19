All configuration is environment variables, set in the `env` block of your MCP client entry ([[Client-Setup]]). There is no `.env` file and no command-line flag. Every value is read **once at startup** — restart the server for a change to take effect.

Nothing is required. With no variables set at all the server starts, registers its read-only tools, and authenticates with `DefaultAzureCredential`; each tool call then has to name its own `organization` and `project`.

## All variables

| Variable | Accepted values | Default | Effect |
|---|---|---|---|
| `AZDO_AUTH_TYPE` | `default`, `azure_cli`, `interactive`, `client_secret`, `managed_identity` | `default` | Credential type. Any other value aborts startup. See [[Authentication]]. |
| `AZDO_ORGANIZATION` | An organization name | *(unset)* | Default organization for every tool call. Unset means each call must pass `organization`. |
| `AZDO_PROJECT` | A project name or id | *(unset)* | Default project for every project-scoped tool call. Unset means each call must pass `project`. |
| `AZDO_TENANT_ID` | An Entra tenant id | *(unset)* | Required for `client_secret`; recommended for `interactive` to constrain sign-in to one tenant. |
| `AZDO_CLIENT_ID` | A service principal client id | *(unset)* | Required for `client_secret`. |
| `AZDO_CLIENT_SECRET` | A service principal secret | *(unset)* | Required for `client_secret`. |
| `AZDO_ALLOW_WRITE` | `true` | off | Registers the create, update, tag, link, comment and run tools. See [[Safety-and-Permissions]]. |
| `AZDO_ALLOW_DELETE` | `true` | off | Registers `devops_delete_work_item` and `devops_delete_query`. See [[Safety-and-Permissions]]. |
| `AZDO_LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING`, `ERROR` | `INFO` | Verbosity of the stderr log. Stdout is reserved for the stdio protocol. |
| `AZDO_EPHEMERAL_TOKEN` | `true`, `1`, `yes`, `false`, `0`, `no` | `false` | `interactive` only. `true` keeps the token cache in memory — no disk cache, no sidecar, a prompt on every restart. See [[Authentication]]. |
| `AZDO_TOKEN_CACHE_PROFILE` | `[A-Za-z0-9_-]` | *(empty)* | `interactive` only. Suffixes the token cache and its `AuthenticationRecord` sidecar so concurrent sign-ins to different tenants or accounts do not collide. See [[Authentication]]. |
| `AZDO_AUTH_TIMEOUT_SECONDS` | A positive number | `30` | Seconds to wait for credential acquisition before failing the call with an auth error. |
| `AZDO_ATTACHMENT_ROOT` | A directory path | *(unset)* | Confines the `file_path` argument of `devops_upload_work_item_attachment` to one directory tree. Unset means unrestricted. See [[Safety-and-Permissions]]. |

There is no variable that selects tool domains: the write and delete gates are the only control over which tools are registered.

## How invalid values behave

Not uniform — worth knowing which typos are loud and which are silent.

| Variable | On an unrecognised value |
|---|---|
| `AZDO_AUTH_TYPE` | **Startup fails**, listing the five supported values |
| `AZDO_TENANT_ID`, `AZDO_CLIENT_ID`, `AZDO_CLIENT_SECRET` | **Startup fails** under `AZDO_AUTH_TYPE=client_secret` when any is missing, naming which ones |
| `AZDO_TOKEN_CACHE_PROFILE` | **Startup fails.** Sanitising could collapse two profiles onto one shared cache, so it refuses instead |
| `AZDO_ALLOW_WRITE`, `AZDO_ALLOW_DELETE` | **Silently treated as off.** Only the exact string `true` (any case) enables them; `1`, `yes`, and `true ` with a trailing space all mean off |
| `AZDO_LOG_LEVEL` | **Silently treated as `DEBUG`.** An unrecognised level falls back to the most verbose setting, not to `INFO` |
| `AZDO_EPHEMERAL_TOKEN` | Warning logged, `false` used |
| `AZDO_AUTH_TIMEOUT_SECONDS` | Warning logged, `30` used — also when the value is zero or negative |
| `AZDO_ORGANIZATION`, `AZDO_PROJECT` | Not validated at startup. A name that does not exist surfaces as an Azure DevOps 401 or 404 on the first call that uses it |
| `AZDO_ATTACHMENT_ROOT` | Not validated at startup. A path that cannot be resolved fails the upload call itself, with an error naming the variable |

Warnings go to stderr, where your client shows them as server output.

## Timeouts

`AZDO_AUTH_TIMEOUT_SECONDS` covers **credential acquisition only** — the wait for a browser sign-in, an `az` token fetch, or a client-secret exchange. Raise it to `120` or more when interactive MFA regularly outruns the default 30 seconds. When it fires, the per-scope lock is released so other pending calls are not serialised behind the hung one.

It does not cover HTTP requests to Azure DevOps. Those use fixed timeouts — 10 s connect, 30 s read, 60 s write — over a shared connection pool (20 connections, 10 kept alive). None of them are configurable.

## Token cache

`AZDO_EPHEMERAL_TOKEN` and `AZDO_TOKEN_CACHE_PROFILE` apply to `interactive` auth only and have no effect on the other four credential types. [[Authentication]] covers them in full — what is cached, where it is written, what the sidecar contains, and what happens on a host with no OS secret store.

## See also

- [[Safety-and-Permissions]] — the write and delete gates, secret redaction, and attachment upload confinement.
- [[How-It-Works]] — response shapes, size caps, pagination, retry and throttling.
