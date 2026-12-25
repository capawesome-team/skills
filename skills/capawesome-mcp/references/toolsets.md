# Toolsets

The Capawesome MCP server groups its tools into toolsets. Select them with the `toolsets` query parameter on the server URL.

Every tool carries MCP annotations that mark it as read-only or destructive, which is what clients use to decide when to ask for confirmation before running a tool.

## Selecting Toolsets

| URL | Registers |
| --- | --------- |
| `https://mcp.capawesome.io/mcp` | `docs` only. No token needed. |
| `https://mcp.capawesome.io/mcp?toolsets=all` | `docs` plus every Capawesome Cloud toolset. The Cloud tools need a token. |
| `https://mcp.capawesome.io/mcp?toolsets=cloud` | Every Capawesome Cloud toolset, without `docs`. Requires a token. |
| `https://mcp.capawesome.io/mcp?toolsets=docs,cloud-apps,cloud-app-builds` | Only the named toolsets. |
| `https://mcp.capawesome.io/mcp?toolsets=all&readonly=true` | Read-only tools only. Nothing can be created, changed, or deleted. |

Without a token the server registers the documentation tools only, whatever the `toolsets` parameter says.

Every tool takes up context in the client, and fewer tools makes it pick the right one more often. Name the specific toolsets needed for the task instead of registering every tool, and keep `docs` for documentation search.

Quote the URL when passing it on the command line, otherwise the shell interprets the query parameters.

## Documentation

Registered by default. Needs no token.

| Toolset | Tools | Description |
| ------- | ----- | ----------- |
| `docs` | 3 | `search_docs`, `get_doc_page`, and `list_blog_posts` — search and read the Capawesome documentation and blog. |

## Capawesome Cloud

Opt in with `?toolsets=cloud` or by name. Each requires an API token. A toolset named `cloud-app-*` acts on a single app, so its tools all take an app ID.

| Toolset | Tools | Description |
| ------- | ----- | ----------- |
| `cloud-app-automations` | 5 | Manage automations that build on Git events. |
| `cloud-app-build-presets` | 5 | Manage build presets that save the settings of a build. |
| `cloud-app-builds` | 5 | Trigger app builds and share them. |
| `cloud-app-certificates` | 5 | Manage signing certificates and provisioning profiles. |
| `cloud-app-channels` | 5 | Manage live update channels. |
| `cloud-app-configurations` | 5 | Manage native configurations. |
| `cloud-app-deployments` | 4 | Deploy builds to channels and app stores, and roll back. |
| `cloud-app-destinations` | 5 | Manage app store destinations. |
| `cloud-app-devices` | 5 | Inspect devices and control which update they receive. |
| `cloud-app-environments` | 5 | Manage build environments, variables, and secrets. |
| `cloud-app-repository` | 3 | Link an app to a Git repository, and see which one it uses. |
| `cloud-app-statistics` | 3 | Read how live updates perform and what devices run. |
| `cloud-app-webhooks` | 9 | Manage and test webhooks, and read and resend their deliveries. |
| `cloud-apps` | 6 | Create, list, update, transfer, and delete apps. |
| `cloud-audit-logs` | 2 | Read the audit logs of an organization. |
| `cloud-git` | 6 | Manage the Git connections of an organization and browse their repositories. |
| `cloud-jobs` | 5 | Track, cancel, and diagnose builds and deployments, and read their logs. |
| `cloud-license-keys` | 6 | Manage license keys for the Premium SDKs. |
| `cloud-organizations` | 11 | Identify the account, list organizations (and the IDs other tools need), manage members and invitations. |
| `cloud-teams` | 5 | Manage teams and their apps and members. |
| `cloud-telemetry-export` | 4 | Read and test the telemetry export and its deliveries. |
| `cloud-usage` | 2 | Read the usage of an organization and of its apps. |

Toolset names and tool counts change as the server grows. For the current list, call `get_doc_page` with `https://capawesome.io/docs/ai/mcp/capawesome.md` and read the Toolsets and Tool reference sections.

## Recipes

Pick the smallest set that covers the task.

| Task | Toolsets |
| ---- | -------- |
| Look up plugin, CLI, or Cloud documentation | `docs` |
| Ship a live update that Capawesome Cloud builds from Git | `docs,cloud-apps,cloud-app-builds,cloud-app-channels,cloud-app-deployments,cloud-jobs` |
| Build a native app in the cloud | `docs,cloud-apps,cloud-app-builds,cloud-app-certificates,cloud-app-environments,cloud-jobs` |
| Publish to the App Store or Google Play | `docs,cloud-apps,cloud-app-builds,cloud-app-destinations,cloud-app-deployments,cloud-jobs` |
| Debug a failed build or deployment | `docs,cloud-jobs,cloud-app-builds,cloud-app-deployments` |
| Set up Git-triggered automations | `docs,cloud-apps,cloud-git,cloud-app-repository,cloud-app-automations` |
| Investigate why a device is not updating | `docs,cloud-apps,cloud-app-channels,cloud-app-devices` |
| Manage license keys for the Premium SDKs | `docs,cloud-organizations,cloud-license-keys` |
| Set up a webhook or find out why one failed | `docs,cloud-apps,cloud-app-webhooks` |
| Check how a live update performs | `docs,cloud-apps,cloud-app-channels,cloud-app-deployments,cloud-app-statistics` |
| Find out which app causes the usage | `docs,cloud-organizations,cloud-usage` |
| Find out who changed something | `docs,cloud-organizations,cloud-audit-logs` |
| Shared or unattended setup | Any of the above plus `readonly=true` |

Add `cloud-organizations` to a recipe when the organization ID is not known. `cloud_list_apps` needs the organization ID, and `cloud_list_organizations` returns it.

The server cannot upload files. To publish a live update from a local folder, or to build from local source files, use the Capawesome CLI (see the `capawesome-cli` skill).

## Frequently Used Tools

| Tool | Toolset | Use for |
| ---- | ------- | ------- |
| `search_docs` | `docs` | Finding the documentation page for a plugin, CLI command, or Cloud feature. |
| `get_doc_page` | `docs` | Reading a full page before writing code against an API. |
| `cloud_get_current_user` | `cloud-organizations` | Verifying the token works and identifying the account. |
| `cloud_list_organizations` | `cloud-organizations` | Getting the organization ID that most other tools require. |
| `cloud_list_apps` | `cloud-apps` | Getting the app ID that every `cloud-app-*` tool requires. |
| `cloud_create_app_build` | `cloud-app-builds` | Starting a build from a Git ref or a ZIP URL. |
| `cloud_create_app_deployment` | `cloud-app-deployments` | Deploying a build to a channel or a store destination. Deploying an earlier build is how a rollback is performed. |
| `cloud_create_app_automation` | `cloud-app-automations` | Creating an automation that starts a build when a matching branch or tag is pushed. The app needs a linked Git repository. |
| `cloud_get_job` | `cloud-jobs` | Reading the status of a build or a deployment. |
| `cloud_diagnose_job` | `cloud-jobs` | Fetching the AI failure summary of a failed job. |
| `cloud_get_job_logs` | `cloud-jobs` | Reading the last lines of a build or deployment log, whatever the job status. |
| `cloud_probe_app_device` | `cloud-app-devices` | Checking which live update a specific device would receive right now. |

## Tool Reference

All 114 tools, grouped by toolset.

### docs

| Tool | Description |
| ---- | ----------- |
| `search_docs` | Search the Capawesome documentation and blog. |
| `get_doc_page` | Fetch a documentation or blog page as Markdown. |
| `list_blog_posts` | List the 20 most recent posts from the Capawesome blog. |

### cloud-app-automations

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_automations` | List the automations of an app. |
| `cloud_get_app_automation` | Get a single automation. |
| `cloud_create_app_automation` | Create an automation. |
| `cloud_update_app_automation` | Update an automation. |
| `cloud_delete_app_automation` | Delete an automation. |

### cloud-app-build-presets

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_build_presets` | List the build presets of an app. |
| `cloud_get_app_build_preset` | Get a single build preset. |
| `cloud_create_app_build_preset` | Create a build preset. |
| `cloud_update_app_build_preset` | Update a build preset. |
| `cloud_delete_app_build_preset` | Delete a build preset. |

### cloud-app-builds

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_builds` | List builds, filtered by platform or build number. |
| `cloud_get_app_build` | Get a build with its job status and artifact download links. |
| `cloud_create_app_build` | Start a build from a Git ref or a ZIP URL, with the settings of a build preset if `appBuildPresetId` is passed. |
| `cloud_create_app_build_share` | Create a share link with QR code for a build. |
| `cloud_delete_app_build_share` | Revoke a share link immediately. |

### cloud-app-certificates

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_certificates` | List the signing certificates of an app, including their expiry. |
| `cloud_get_app_certificate` | Get a single certificate. |
| `cloud_create_app_certificate` | Upload a signing certificate and optional provisioning profiles. |
| `cloud_update_app_certificate` | Update the name, passwords, or type of a certificate. |
| `cloud_delete_app_certificate` | Delete a certificate. |

### cloud-app-channels

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_channels` | List the channels of an app. |
| `cloud_get_app_channel` | Get a single channel. |
| `cloud_create_app_channel` | Create a channel. |
| `cloud_update_app_channel` | Rename, pause, or resume a channel. |
| `cloud_delete_app_channel` | Delete a channel. |

### cloud-app-configurations

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_configurations` | List the native configurations of an app. |
| `cloud_get_app_configuration` | Get a single native configuration. |
| `cloud_create_app_configuration` | Create a native configuration. |
| `cloud_update_app_configuration` | Update the display name, name, or package name of a native configuration. |
| `cloud_delete_app_configuration` | Delete a native configuration. |

### cloud-app-deployments

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_deployments` | List deployments, filtered by build, channel, or destination. |
| `cloud_get_app_deployment` | Get a deployment with its job status. |
| `cloud_create_app_deployment` | Deploy a build to a channel or an app store destination, optionally with release notes. Deploying an earlier build is how a rollback is performed. |
| `cloud_update_app_deployment` | Adjust the rollout percentage of a deployment. |

### cloud-app-destinations

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_destinations` | List the app store destinations of an app. |
| `cloud_get_app_destination` | Get a single destination. |
| `cloud_create_app_destination` | Connect an App Store Connect, Google Play, Huawei AppGallery, or Firebase App Distribution destination. |
| `cloud_update_app_destination` | Update a destination, such as its Google Play track, TestFlight beta groups, or App Review submission. |
| `cloud_delete_app_destination` | Delete a destination. |

### cloud-app-devices

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_devices` | List the devices registered for an app. |
| `cloud_get_app_device` | Get a single device. |
| `cloud_probe_app_device` | Check which live update a device would receive right now. |
| `cloud_update_app_device` | Assign or clear the channel a device is pinned to. |
| `cloud_delete_app_device` | Delete a device. It re-registers on its next sync. |

### cloud-app-environments

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_environments` | List the environments of an app. |
| `cloud_get_app_environment` | Get a single environment. |
| `cloud_create_app_environment` | Create an environment. |
| `cloud_update_app_environment` | Rename an environment and set or unset its variables and secrets. |
| `cloud_delete_app_environment` | Delete an environment. |

### cloud-app-repository

| Tool | Description |
| ---- | ----------- |
| `cloud_get_app_repository` | Show which repository an app is linked to. |
| `cloud_set_app_repository` | Link an app to a repository. |
| `cloud_delete_app_repository` | Unlink an app from its repository. |

### cloud-app-statistics

| Tool | Description |
| ---- | ----------- |
| `cloud_get_app_live_update_statistics` | Count the applied, failed and rolled back live updates per day, with the reasons. |
| `cloud_get_app_deployment_statistics` | Get the adoption of a deployment per day. |
| `cloud_get_app_device_statistics` | Count the devices per day by build, native version, platform and SDK version. |

### cloud-app-webhooks

| Tool | Description |
| ---- | ----------- |
| `cloud_list_app_webhooks` | List the webhooks of an app. |
| `cloud_get_app_webhook` | Get a single webhook. |
| `cloud_create_app_webhook` | Create a webhook. |
| `cloud_update_app_webhook` | Change the name, URL or events of a webhook, or turn it on or off. |
| `cloud_delete_app_webhook` | Delete a webhook. |
| `cloud_test_app_webhook` | Send a test event and read the answer of the endpoint. |
| `cloud_list_app_webhook_deliveries` | List the deliveries of a webhook, filtered by status. |
| `cloud_get_app_webhook_delivery` | Get a delivery with the answer of the endpoint. |
| `cloud_resend_app_webhook_delivery` | Send the event of a delivery again. |

### cloud-apps

| Tool | Description |
| ---- | ----------- |
| `cloud_create_app` | Create an app in an organization. |
| `cloud_list_apps` | List the apps of an organization. |
| `cloud_get_app` | Get a single app. |
| `cloud_update_app` | Update an app. |
| `cloud_transfer_app` | Transfer an app to another organization. |
| `cloud_delete_app` | Delete an app. |

### cloud-audit-logs

| Tool | Description |
| ---- | ----------- |
| `cloud_list_audit_logs` | List the audit logs of an organization, filtered by type, app, user, object and time. |
| `cloud_list_audit_log_types` | List the event types that an audit log can have. |

### cloud-git

| Tool | Description |
| ---- | ----------- |
| `cloud_list_git_connections` | List the Git connections of an organization. |
| `cloud_get_git_connection` | Get a single Git connection. |
| `cloud_create_git_connection` | Create a token or HTTP(S) Git connection. |
| `cloud_update_git_connection` | Update a Git connection. |
| `cloud_delete_git_connection` | Delete a Git connection. |
| `cloud_list_git_repositories` | Browse the repositories available through a connection. |

### cloud-jobs

| Tool | Description |
| ---- | ----------- |
| `cloud_list_jobs` | List the jobs of an organization, filtered by status. |
| `cloud_get_job` | Get a single job. |
| `cloud_get_job_logs` | Read the last lines of a build or deployment log, whatever the job status. |
| `cloud_cancel_job` | Cancel a running build or deployment. |
| `cloud_diagnose_job` | Fetch the AI failure summary of a failed job. |

### cloud-license-keys

| Tool | Description |
| ---- | ----------- |
| `cloud_list_license_keys` | List the license keys of an organization. |
| `cloud_get_license_key` | Get a single license key. |
| `cloud_create_license_key` | Create a license key. |
| `cloud_update_license_key` | Update a license key. |
| `cloud_rotate_license_key` | Rotate a license key. The old key stops working immediately. |
| `cloud_delete_license_key` | Delete a license key. |

### cloud-organizations

| Tool | Description |
| ---- | ----------- |
| `cloud_get_current_user` | Show which account the token belongs to. |
| `cloud_list_organizations` | List the organizations the account has access to. |
| `cloud_get_organization` | Get a single organization. |
| `cloud_create_organization` | Create an organization, optionally with a trial code. |
| `cloud_update_organization` | Update an organization. |
| `cloud_list_members` | List the members of an organization. |
| `cloud_update_member` | Change the role of a member. |
| `cloud_delete_member` | Remove a member from an organization. |
| `cloud_list_invitations` | List the pending invitations of an organization. |
| `cloud_create_invitation` | Invite someone to an organization with a given role. |
| `cloud_delete_invitation` | Revoke a pending invitation. |

### cloud-teams

| Tool | Description |
| ---- | ----------- |
| `cloud_list_teams` | List the teams of an organization. |
| `cloud_get_team` | Get a team with its apps and members. |
| `cloud_create_team` | Create a team. |
| `cloud_update_team` | Rename a team and add or remove apps and members. |
| `cloud_delete_team` | Delete a team. |

### cloud-telemetry-export

| Tool | Description |
| ---- | ----------- |
| `cloud_get_telemetry_export` | Get the telemetry export of an organization. |
| `cloud_test_telemetry_export` | Send a test log and read the answer of the log system. |
| `cloud_list_telemetry_export_deliveries` | List the deliveries of the export, filtered by status. |
| `cloud_get_telemetry_export_delivery` | Get a delivery with the answer of the log system. |

### cloud-usage

| Tool | Description |
| ---- | ----------- |
| `cloud_get_organization_usage` | Get the monthly active users and the build time of an organization per usage period. |
| `cloud_list_app_usage` | List the usage of every app of an organization in one usage period. |
