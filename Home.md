`devops-mcp` is a local [MCP](https://modelcontextprotocol.io/) server that gives an AI client 66 tools over the [Azure DevOps REST API](https://learn.microsoft.com/en-us/rest/api/azure/devops/) — pipelines, repositories, pull requests, work items, saved queries, and security surfaces such as Advanced Security alerts, service connections and variable groups. It runs on your own machine over stdio, signs in with your own Microsoft Entra ID identity (or a service principal you configure), and takes the organization and project from environment variables or from the arguments of each tool call.

## Start here

[[Installation]] · [[Tool-Index]] · [[Troubleshooting]]

## Tool domains

| Domain | Page | Covers |
|---|---|---|
| Pull requests | [[Tools-Pull-Requests]] | 17 tools — get/list/create/update PRs, complete, abandon, vote, tag, work item links, threads and comments, iterations and changed files |
| Work items | [[Tools-Work-Items]] | 11 tools — get, bulk-get, WIQL query, create, update, tags, comments, types and fields, delete |
| Pipelines | [[Tools-Pipelines]] | 10 tools — pipelines, runs, builds, log metadata, log content, log search, run timeline, artifacts, trigger a run |
| Repositories | [[Tools-Repositories]] | 8 tools — repositories, branches, file content, committed images, folder browsing, commits |
| Saved queries | [[Tools-Queries]] | 7 tools — browse and search the query hierarchy, read WIQL, run a saved query, create, update, delete |
| Attachments | [[Tools-Attachments]] | 4 tools — list a work item's attachments from both surfaces, view one as an image, upload an image, link it to the Attachments tab |
| Advanced Security | [[Tools-Advanced-Security]] | 3 tools — list, get and update GHAzDo alerts (secret, dependency, code) |
| Discovery | [[Tools-Discovery]] | 2 tools — list projects in an organization, list teams in a project |
| Service connections | [[Tools-Service-Connections]] | 2 tools — list and get service endpoints, with credentials redacted |
| Variable groups | [[Tools-Variable-Groups]] | 2 tools — list and get variable groups, with secret values redacted |

Counts are the full set with `AZDO_ALLOW_WRITE` and `AZDO_ALLOW_DELETE` both enabled. With neither flag set, 41 read-only tools register — see [[Safety-and-Permissions]].

## What you can ask for

- "Why did the latest build of the `YourProject` release pipeline fail?"
- "List the active pull requests in the `web` repository and tell me which ones I still owe a review on."
- "Show me the bugs assigned to me that changed in the last week."
- "Read `src/settings.py` on the `release/2026.08` branch and explain the retry logic."
- "Run the saved query `Shared Queries/Website team/All Bugs` and group the results by state."
- "Which service connections in `YourProject` are marked outdated, and are any secret alerts still open on the `web` repository?"
