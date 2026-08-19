The server is a Python package published to PyPI as [`devops-mcp`](https://pypi.org/project/devops-mcp/). It speaks **stdio only** and takes **no command-line flags** — everything is configured through environment variables ([[Configuration]]).

You do not normally run it by hand. Your MCP client launches it as a subprocess; see [[Client-Setup]].

## Prerequisites

| | |
|---|---|
| Python | 3.10 or later |
| Sign-in | A Microsoft Entra ID identity with access to the Azure DevOps organization — a browser on the same machine (`interactive`), an Azure CLI session (`azure_cli`, `default`), or a service principal (`client_secret`). See [[Authentication]] |
| Azure DevOps | Membership of the organization you intend to reach, and the project permissions for what you ask the agent to do |

## uvx (recommended)

[`uv`](https://docs.astral.sh/uv/) provides `uvx`, which downloads and runs the package in a throwaway isolated environment — nothing to create, activate or upgrade.

```bash
pip install uv
uvx devops-mcp
```

Point your client at `command: "uvx"`, `args: ["devops-mcp"]`.

Use 1.4.0 or later. Releases up to and including 1.3.0 require MCP Python SDK 1.x, and `uvx` ignores lockfiles and resolves the latest SDK — so an older release installed today fails at import with `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`. The current package requires `mcp[cli]>=2.0.0,<3.0.0`.

## pipx

Installs the `devops-mcp` console script onto your PATH.

```bash
pipx install devops-mcp
devops-mcp
```

Use `command: "devops-mcp"`, `args: []` in your client config. Upgrade with `pipx upgrade devops-mcp`.

## Local checkout (development)

```bash
git clone https://github.com/ryanmichaeljames/devops-mcp.git
cd devops-mcp
uv sync
```

`uv sync` creates `.venv` and installs the runtime and dev dependencies. There is no build step for running the server — code changes are picked up on the next start, so restart the server in your client after editing.

```bash
uv run devops-mcp                    # run the server
uv run pytest                        # unit tests (no network, no credentials)
uv run ruff check src tests          # lint
uv run python -m build               # build a distributable package
```

The test suite intercepts HTTP with an `httpx.AsyncBaseTransport` stub, so it needs neither an Azure DevOps organization nor a sign-in.

## Verify it starts

Run the server with stdin closed. It initialises, finds no input, and shuts down cleanly — the startup lines go to **stderr**, because stdout is reserved for the stdio protocol.

```bash
uvx devops-mcp < /dev/null        # macOS / Linux / Git Bash
```

```powershell
$null | uvx devops-mcp            # PowerShell
```

Expected output, in order:

```
... - devops_mcp.client - INFO - Azure DevOps auth type: default
... - devops_mcp.client - INFO - No AZDO_ORGANIZATION set; tools must supply 'organization'
... - devops_mcp.client - INFO - No AZDO_PROJECT set; tools must supply 'project'
... - devops_mcp.client - INFO - Azure DevOps MCP server initialized
... - devops_mcp.client - INFO - Azure DevOps MCP server shutting down
```

The two "not set" lines are informational: with no `AZDO_ORGANIZATION` or `AZDO_PROJECT`, every tool call has to name them itself. `azure-identity` logs a few lines of its own above these.

No browser opens and no token is requested. The credential is only constructed at startup — the first token, and the first interactive sign-in prompt, happen on the first tool call.

Run without redirecting stdin and nothing appears to happen after the startup lines: that is correct, the process is waiting for MCP protocol traffic on stdin.

Next: [[Client-Setup]], then [[First-Steps]].
