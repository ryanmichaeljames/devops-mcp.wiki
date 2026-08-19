Five minutes, four prompts. Type these into your AI client after finishing [[Client-Setup]]. Nothing here changes anything in Azure DevOps — the default configuration registers read-only tools only.

If you set `AZDO_ORGANIZATION` and `AZDO_PROJECT` in the client config, you can leave them out of the prompts. If you did not, name the organization in the first prompt and most clients will carry it through the conversation.

## 1. Confirm the connection

> Using the Azure DevOps tools, list the projects in the `your-org` organization.

This calls `devops_list_projects` and triggers the first sign-in — a browser window under `interactive` auth, silent otherwise. Projects come back as Azure DevOps returns them:

```json
{
  "projects": [
    {
      "id": "00000000-0000-0000-0000-000000000000",
      "name": "YourProject",
      "state": "wellFormed",
      "visibility": "private",
      "lastUpdateTime": "2026-08-01T09:14:22.117Z"
    }
  ],
  "count": 1,
  "has_more": false
}
```

A list of projects means auth, network and organization membership are all working. If you get `{"error": true, ...}` instead, go to [[Troubleshooting]]. To find the teams inside one, ask for those next — `devops_list_teams` supports "just the teams I'm in".

## 2. Find out why a build failed

> Which pipelines are in `YourProject`? Then tell me why the last run of the nightly build failed.

`devops_list_pipelines` finds the pipeline id, `devops_list_pipeline_runs` finds the run, and `devops_get_run_timeline` explains it. The timeline returns only the failing records by default, with the error text inline — most "why did it fail" questions are answered here without fetching a single log:

```json
{
  "build_id": 4821,
  "overall_result": "failed",
  "counts": { "records": 46, "returned": 1, "errors": 1, "warnings": 3 },
  "records": [
    {
      "type": "Task",
      "name": "Run unit tests",
      "state": "completed",
      "result": "failed",
      "error_count": 1,
      "duration_seconds": 74.2,
      "log_id": 18,
      "issues": [
        { "type": "error", "message": "Bash exited with code '1'." }
      ]
    }
  ],
  "has_more": false
}
```

*(trimmed — each record also carries `id`, `parent_id`, `order`, `start_time` and `finish_time`)*

When the inline issue is not enough, `log_id` is the handle: `devops_search_run_log` greps that log in the server and returns only matching lines, and `devops_get_run_log_content` reads a bounded window of it (500 lines by default, with `tail` and `start_line`/`end_line`). Both are far cheaper than asking for the whole log.

## 3. Query work items

> Show me the bugs assigned to me that changed in the last 7 days.

`devops_query_work_items` runs WIQL and hydrates the results in one step — WIQL itself returns only ids, and the tool does the second fetch for you:

```
SELECT [System.Id] FROM WorkItems
WHERE [System.WorkItemType] = 'Bug'
  AND [System.AssignedTo] = @me
  AND [System.ChangedDate] >= @today - 7
```

```json
{
  "work_items": [
    {
      "id": 12345,
      "rev": 7,
      "fields": {
        "System.WorkItemType": "Bug",
        "System.Title": "Login fails on first attempt after deploy",
        "System.State": "Active",
        "System.ChangedDate": "2026-08-17T16:02:44.9Z"
      }
    }
  ],
  "count": 1,
  "query_type": "flat",
  "as_of": "2026-08-18T08:00:00Z"
}
```

Ask for the fields you want. Left to itself the query returns every field on every item, which is the usual cause of an oversized response. If your team already has a saved query, run that instead — `devops_run_query` takes `Shared Queries/Website team/All Bugs` or its GUID and handles flat, `tree` and `oneHop` result shapes.

## 4. Read a pull request

> What's open in the `web` repository, and summarise the review comments on the top one.

`devops_list_pull_requests` returns the open PRs under a `pullRequests` key with `count` and `has_more`; `devops_get_pull_request` returns one in full, exactly as Azure DevOps describes it:

```json
{
  "pullRequestId": 214,
  "title": "Retry token refresh on 429",
  "status": "active",
  "isDraft": false,
  "sourceRefName": "refs/heads/feature/retry",
  "targetRefName": "refs/heads/main",
  "mergeStatus": "succeeded",
  "createdBy": { "displayName": "A. Developer" },
  "reviewers": [ { "displayName": "R. Reviewer", "vote": 0 } ]
}
```

*(trimmed — the real response also carries `repository`, `url`, `creationDate` and completion options)*

From there, `devops_list_pull_request_threads` reads the discussion, `devops_get_pull_request_changes` lists the changed files for an iteration, and `devops_get_file_content` reads any of them at the source branch. Replying, voting and completing are write tools — they are not registered until you opt in.

## Next

- [[Tool-Index]] — all 66 tools, searchable.
- [[Safety-and-Permissions]] — read this before you enable writes; the gates are the guardrail worth understanding first.
- [[Troubleshooting]] — symptom, cause and fix for the failures you are most likely to hit.
