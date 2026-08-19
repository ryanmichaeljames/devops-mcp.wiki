Every client launches the same stdio process. Only the JSON wrapper differs: Claude and Cursor use `mcpServers`; VS Code uses `servers` with an explicit `"type": "stdio"`.

Add environment variables in the `env` block — the server reads no `.env` file and accepts no CLI flags. Start with `AZDO_ORGANIZATION` and `AZDO_PROJECT` only, so the agent does not have to name them on every call; add the write and delete gates from [[Safety-and-Permissions]] once it works.

## Where the config file lives

| Client | File |
|---|---|
| Claude Code | `.mcp.json` in the project root (project scope), or `~/.claude.json` for the default local scope |
| Claude Desktop (Windows) | `%APPDATA%\Claude\claude_desktop_config.json` |
| Claude Desktop (macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| VS Code / GitHub Copilot | `.vscode/mcp.json` in the workspace root; for a user-level entry run **MCP: Open User Configuration** from the Command Palette |
| Cursor | `.cursor/mcp.json` in the project root, or `~/.cursor/mcp.json` for all projects |

Restart the client (or restart the server from its MCP panel) after editing. The write and delete gates are read once at import, so a change to those needs a restart to take effect.

**Note:** the project's own `.vscode/mcp.json` is gitignored, because a client config can hold a tenant id, a client id and a client secret. Keep your own out of source control for the same reason.

## Claude Code, Claude Desktop, Cursor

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

With `AZDO_AUTH_TYPE` unset the server uses `default`, which picks up an existing `az login` session. See [[Authentication]] for the alternatives.

## VS Code / GitHub Copilot

```json
{
  "servers": {
    "devops-mcp": {
      "type": "stdio",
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

## Local checkout

Let `uv` run the server out of the checkout. `--directory` points it at the project so the client's working directory does not matter, and `uv` syncs the environment before launching.

```json
{
  "mcpServers": {
    "devops-mcp-local": {
      "command": "uv",
      "args": ["--directory", "C:\\path\\to\\devops-mcp", "run", "devops-mcp"],
      "env": {
        "AZDO_ORGANIZATION": "your-org",
        "AZDO_PROJECT": "YourProject"
      }
    }
  }
}
```

On macOS and Linux use a forward-slash path such as `/path/to/devops-mcp`. The VS Code form is the same with `"type": "stdio"` added and `mcpServers` renamed to `servers`.

## Two organizations side by side

One server instance already reaches any organization you are allowed to reach — `organization` and `project` are per-call arguments, and the env vars are only defaults. Register two entries when you want each one pinned to a different organization, or when the two need **different accounts or tenants**.

```json
{
  "mcpServers": {
    "devops-contoso": {
      "command": "uvx",
      "args": ["devops-mcp"],
      "env": {
        "AZDO_AUTH_TYPE": "interactive",
        "AZDO_TENANT_ID": "<contoso-tenant-id>",
        "AZDO_TOKEN_CACHE_PROFILE": "contoso",
        "AZDO_ORGANIZATION": "contoso-org",
        "AZDO_PROJECT": "YourProject"
      }
    },
    "devops-fabrikam": {
      "command": "uvx",
      "args": ["devops-mcp"],
      "env": {
        "AZDO_AUTH_TYPE": "interactive",
        "AZDO_TENANT_ID": "<fabrikam-tenant-id>",
        "AZDO_TOKEN_CACHE_PROFILE": "fabrikam",
        "AZDO_ORGANIZATION": "fabrikam-org",
        "AZDO_PROJECT": "OtherProject",
        "AZDO_ALLOW_WRITE": "true"
      }
    }
  }
}
```

Under `interactive` auth, two entries signed in to different tenants or accounts must each carry their own `AZDO_TOKEN_CACHE_PROFILE`, or they share one cache and each restart re-pins whichever account signed in last ([[Authentication]]). Each entry signs in once and restarts silently afterwards. Registering two servers also doubles the tool count the client sees, so leave the gates off on the entry that only needs to read.

Next: [[Authentication]], then [[First-Steps]].
