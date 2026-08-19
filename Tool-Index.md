# Tool index

**This page is generated from the code by `scripts/gen_wiki_tools.py` — do not edit by hand.**

All 66 tools, alphabetically. Use your browser's find (Ctrl+F) to locate a tool, then follow the link for its parameters.

[[Home]]

## Tools by domain

| Domain | Page | Tools |
|---|---|---|
| Pull requests | [[Tools-Pull-Requests]] | 17 |
| Work items | [[Tools-Work-Items]] | 11 |
| Pipelines | [[Tools-Pipelines]] | 10 |
| Repositories | [[Tools-Repositories]] | 8 |
| Queries | [[Tools-Queries]] | 7 |
| Attachments | [[Tools-Attachments]] | 4 |
| Advanced Security | [[Tools-Advanced-Security]] | 3 |
| Discovery | [[Tools-Discovery]] | 2 |
| Service connections | [[Tools-Service-Connections]] | 2 |
| Variable groups | [[Tools-Variable-Groups]] | 2 |
| **Total** | | **66** |

Write tools require `AZDO_ALLOW_WRITE=true`; delete tools require `AZDO_ALLOW_DELETE=true`.

## All tools

| Tool | Domain | Access | Purpose |
|---|---|---|---|
| [devops_abandon_pull_request](Tools-Pull-Requests#devops_abandon_pull_request) | Pull requests | Write | Abandon an Azure DevOps pull request. |
| [devops_add_pull_request_comment](Tools-Pull-Requests#devops_add_pull_request_comment) | Pull requests | Write | Add a reply comment to an existing thread on an Azure DevOps pull request. |
| [devops_add_work_item_comment](Tools-Work-Items#devops_add_work_item_comment) | Work items | Write | Add a comment to an Azure DevOps work item. |
| [devops_complete_pull_request](Tools-Pull-Requests#devops_complete_pull_request) | Pull requests | Write | Complete (merge) an Azure DevOps pull request into its target branch. |
| [devops_create_pull_request](Tools-Pull-Requests#devops_create_pull_request) | Pull requests | Write | Create a new pull request in an Azure DevOps Git repository. |
| [devops_create_pull_request_thread](Tools-Pull-Requests#devops_create_pull_request_thread) | Pull requests | Write | Create a new comment thread on an Azure DevOps pull request. |
| [devops_create_query](Tools-Queries#devops_create_query) | Queries | Write | Save a new WIQL query under a folder in the query hierarchy. |
| [devops_create_query_folder](Tools-Queries#devops_create_query_folder) | Queries | Write | Create a folder in the saved-query hierarchy. |
| [devops_create_work_item](Tools-Work-Items#devops_create_work_item) | Work items | Write | Create a new work item in an Azure DevOps project. |
| [devops_delete_query](Tools-Queries#devops_delete_query) | Queries | Delete | Delete a saved query or folder. |
| [devops_delete_work_item](Tools-Work-Items#devops_delete_work_item) | Work items | Delete | Delete an Azure DevOps work item. |
| [devops_get_advanced_security_alert](Tools-Advanced-Security#devops_get_advanced_security_alert) | Advanced Security | Read | Get a single GitHub Advanced Security (GHAzDo) alert by its numeric ID. |
| [devops_get_build](Tools-Pipelines#devops_get_build) | Pipelines | Read | Get details of a specific Azure DevOps build by build ID. |
| [devops_get_commit](Tools-Repositories#devops_get_commit) | Repositories | Read | Get details of a specific commit from an Azure DevOps Git repository. |
| [devops_get_file_content](Tools-Repositories#devops_get_file_content) | Repositories | Read | Retrieve the text content of a file from an Azure DevOps Git repository. |
| [devops_get_pipeline_run](Tools-Pipelines#devops_get_pipeline_run) | Pipelines | Read | Get detailed information about a specific Azure DevOps pipeline run. |
| [devops_get_pull_request](Tools-Pull-Requests#devops_get_pull_request) | Pull requests | Read | Get details of a specific Azure DevOps pull request. |
| [devops_get_pull_request_changes](Tools-Pull-Requests#devops_get_pull_request_changes) | Pull requests | Read | Get the file-change entries for a specific pull request iteration. |
| [devops_get_pull_request_thread](Tools-Pull-Requests#devops_get_pull_request_thread) | Pull requests | Read | Get a single comment thread from an Azure DevOps pull request. |
| [devops_get_query](Tools-Queries#devops_get_query) | Queries | Read | Read one saved query or folder — including its WIQL — by GUID or by path. |
| [devops_get_repository](Tools-Repositories#devops_get_repository) | Repositories | Read | Get details of a specific Azure DevOps Git repository. |
| [devops_get_repository_image](Tools-Repositories#devops_get_repository_image) | Repositories | Read | Read an image file from a Git repository and return it as viewable content. |
| [devops_get_run_log_content](Tools-Pipelines#devops_get_run_log_content) | Pipelines | Read | Get the plain-text content of a specific log from an Azure DevOps pipeline run. |
| [devops_get_run_timeline](Tools-Pipelines#devops_get_run_timeline) | Pipelines | Read | Get a compact, filtered timeline of an Azure DevOps pipeline build/run. |
| [devops_get_service_connection](Tools-Service-Connections#devops_get_service_connection) | Service connections | Read | Get details of a specific Azure DevOps service connection by GUID. |
| [devops_get_variable_group](Tools-Variable-Groups#devops_get_variable_group) | Variable groups | Read | Get details of a specific Azure DevOps variable group by ID, including values. |
| [devops_get_work_item](Tools-Work-Items#devops_get_work_item) | Work items | Read | Get details of a specific Azure DevOps work item by ID. |
| [devops_get_work_item_attachment](Tools-Attachments#devops_get_work_item_attachment) | Attachments | Read | Download a work item attachment and return it as viewable image content. |
| [devops_link_work_item_attachment](Tools-Attachments#devops_link_work_item_attachment) | Attachments | Write | Attach an already-uploaded attachment to a work item's Attachments tab. |
| [devops_link_work_items_to_pull_request](Tools-Pull-Requests#devops_link_work_items_to_pull_request) | Pull requests | Write | Link Azure Boards work items to an existing Azure DevOps pull request. |
| [devops_list_advanced_security_alerts](Tools-Advanced-Security#devops_list_advanced_security_alerts) | Advanced Security | Read | List GitHub Advanced Security (GHAzDo) alerts for an Azure DevOps repository. |
| [devops_list_branches](Tools-Repositories#devops_list_branches) | Repositories | Read | List branches in an Azure DevOps Git repository. |
| [devops_list_build_artifacts](Tools-Pipelines#devops_list_build_artifacts) | Pipelines | Read | List artifacts produced by an Azure DevOps pipeline build. |
| [devops_list_commits](Tools-Repositories#devops_list_commits) | Repositories | Read | List commits in an Azure DevOps Git repository. |
| [devops_list_pipeline_runs](Tools-Pipelines#devops_list_pipeline_runs) | Pipelines | Read | List runs for a specific Azure DevOps pipeline. |
| [devops_list_pipelines](Tools-Pipelines#devops_list_pipelines) | Pipelines | Read | List pipelines defined in an Azure DevOps project. |
| [devops_list_projects](Tools-Discovery#devops_list_projects) | Discovery | Read | List projects in an Azure DevOps organization. |
| [devops_list_pull_request_iterations](Tools-Pull-Requests#devops_list_pull_request_iterations) | Pull requests | Read | List the push iterations for an Azure DevOps pull request. |
| [devops_list_pull_request_threads](Tools-Pull-Requests#devops_list_pull_request_threads) | Pull requests | Read | List all comment threads on an Azure DevOps pull request. |
| [devops_list_pull_requests](Tools-Pull-Requests#devops_list_pull_requests) | Pull requests | Read | List pull requests in an Azure DevOps Git repository. |
| [devops_list_queries](Tools-Queries#devops_list_queries) | Queries | Read | Browse the saved-query hierarchy, or search saved queries by name. |
| [devops_list_repositories](Tools-Repositories#devops_list_repositories) | Repositories | Read | List Git repositories in an Azure DevOps project. |
| [devops_list_repository_items](Tools-Repositories#devops_list_repository_items) | Repositories | Read | List files and folders in an Azure DevOps Git repository. |
| [devops_list_run_logs](Tools-Pipelines#devops_list_run_logs) | Pipelines | Read | List log entries (metadata) for an Azure DevOps pipeline build/run. |
| [devops_list_service_connections](Tools-Service-Connections#devops_list_service_connections) | Service connections | Read | List service connections (service endpoints) in an Azure DevOps project. |
| [devops_list_teams](Tools-Discovery#devops_list_teams) | Discovery | Read | List teams in an Azure DevOps project. |
| [devops_list_variable_groups](Tools-Variable-Groups#devops_list_variable_groups) | Variable groups | Read | List variable groups in an Azure DevOps project. |
| [devops_list_work_item_attachments](Tools-Attachments#devops_list_work_item_attachments) | Attachments | Read | List every attachment a work item references, from both of its surfaces. |
| [devops_list_work_item_fields](Tools-Work-Items#devops_list_work_item_fields) | Work items | Read | List work item field definitions for an Azure DevOps project. |
| [devops_list_work_item_types](Tools-Work-Items#devops_list_work_item_types) | Work items | Read | List work item types defined in an Azure DevOps project. |
| [devops_list_work_items](Tools-Work-Items#devops_list_work_items) | Work items | Read | Bulk-fetch Azure DevOps work items by their IDs (max 200 per call). |
| [devops_query_work_items](Tools-Work-Items#devops_query_work_items) | Work items | Read | Query Azure DevOps work items using WIQL (Work Item Query Language). |
| [devops_run_pipeline](Tools-Pipelines#devops_run_pipeline) | Pipelines | Write | Trigger a new run of an Azure DevOps pipeline. |
| [devops_run_query](Tools-Queries#devops_run_query) | Queries | Read | Execute a saved Azure DevOps query and fetch the resulting work items. |
| [devops_search_run_log](Tools-Pipelines#devops_search_run_log) | Pipelines | Read | Search (grep) a specific log from an Azure DevOps pipeline run. |
| [devops_set_pull_request_thread_status](Tools-Pull-Requests#devops_set_pull_request_thread_status) | Pull requests | Write | Update the status of a comment thread on an Azure DevOps pull request. |
| [devops_tag_pull_request](Tools-Pull-Requests#devops_tag_pull_request) | Pull requests | Write | Add labels or tags to an Azure DevOps pull request (PR). |
| [devops_update_advanced_security_alert](Tools-Advanced-Security#devops_update_advanced_security_alert) | Advanced Security | Write | Update the state of a GitHub Advanced Security (GHAzDo) alert. |
| [devops_update_pull_request](Tools-Pull-Requests#devops_update_pull_request) | Pull requests | Write | Update an existing Azure DevOps pull request. |
| [devops_update_pull_request_comment](Tools-Pull-Requests#devops_update_pull_request_comment) | Pull requests | Write | Update the content of an existing comment in an Azure DevOps pull request thread. |
| [devops_update_query](Tools-Queries#devops_update_query) | Queries | Write | Rename, re-WIQL, move, or undelete a saved query or folder. |
| [devops_update_work_item](Tools-Work-Items#devops_update_work_item) | Work items | Write | Update an existing Azure DevOps work item. |
| [devops_update_work_item_comment](Tools-Work-Items#devops_update_work_item_comment) | Work items | Write | Update an existing comment on an Azure DevOps work item. |
| [devops_update_work_item_tags](Tools-Work-Items#devops_update_work_item_tags) | Work items | Write | Add and/or remove tags on an Azure DevOps work item. |
| [devops_upload_work_item_attachment](Tools-Attachments#devops_upload_work_item_attachment) | Attachments | Write | Upload an image as an Azure DevOps work item attachment. |
| [devops_vote_pull_request](Tools-Pull-Requests#devops_vote_pull_request) | Pull requests | Write | Cast or update a reviewer vote on an Azure DevOps pull request. |
