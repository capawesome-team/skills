---
name: capawesome-mcp
description: "Guides the agent through connecting an MCP client to the hosted Capawesome MCP server, which exposes always-current Capawesome documentation search and the Capawesome Cloud management API (apps, builds, deployments, automations, channels, devices, environments, certificates, destinations, webhooks, statistics, usage, audit logs, license keys, organizations). Covers setup for Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, Zed and stdio-only clients, API token creation, toolset selection, read-only mode, secret handling, verification, and troubleshooting. Do not use for installing Capacitor plugins, migrating apps or plugins to a newer version, running Capawesome CLI commands, or MCP servers other than Capawesome."
license: MIT
compatibility: "Designed for MCP clients such as Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, and Zed. Requires network access to https://mcp.capawesome.io. The Capawesome Cloud tools additionally require a Capawesome Cloud API token. Stdio-only clients additionally require Node.js 22 or later."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capawesome-mcp
---

# Capawesome MCP Server

Connect an MCP client to the hosted Capawesome MCP server for always-current documentation search and Capawesome Cloud management.

The server is hosted by Capawesome — there is nothing to install and nothing to keep up to date:

```
https://mcp.capawesome.io/mcp
```

It serves two things:

- **Documentation** — search and read the current Capawesome documentation and blog. No token required. This is always more up to date than any reference file bundled with a skill.
- **Capawesome Cloud**: manage apps, builds, deployments, automations, channels, devices, environments, certificates, native configurations, store destinations, Git connections, webhooks, live update statistics, usage, audit logs, the telemetry export, license keys, organizations, teams and jobs. Requires an API token.

## Prerequisites

1. An MCP client: Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, Zed, or any other client that implements the [Model Context Protocol](https://modelcontextprotocol.io).
2. For Capawesome Cloud tools only: a [Capawesome Cloud](https://capawesome.io/cloud/) account and an API token.
3. For clients that only start local commands: Node.js 22 or later.

## Agent Behavior

- **Guide step-by-step.** Walk the user through the process one step at a time. Never present multiple unrelated questions at once.
- **Auto-detect before asking.** Detect the MCP client from the project and environment before asking the user which one they use.
- **Never ask for a token unless Cloud tools are wanted.** The documentation tools work without authentication. Only start the token flow when the user wants Capawesome Cloud management.
- **Never ask the user to paste a token into the chat.** The user puts the token into the configuration or into an environment variable themselves. See [Handling Tokens](#handling-tokens).
- **Never write a token into a file that is tracked by Git.** See [Handling Tokens](#handling-tokens).

## Procedures

### Step 1: Determine Which Toolsets Are Needed

Ask the user which of the following they want, and register only that:

1. **Documentation only** — search and read the Capawesome documentation. No token needed. Use `?toolsets=docs` (the default when no query parameter is given).
2. **Documentation and Capawesome Cloud** — the full surface. Requires a token. Use `?toolsets=all`. This is what most setups want.
3. **A specific subset** — read `references/toolsets.md` and pick the toolsets matching the user's task. Fewer tools take up less context and make the client pick the right tool more often.

If the user is unsure, recommend option 2.

Additionally, ask whether the server should be **read-only**. The query parameter `readonly=true` registers read-only tools only, so nothing can be created, changed, or deleted. Recommend it for shared, unattended, or CI setups.

### Step 2: Create an API Token

Skip this step if the user chose documentation only in Step 1.

1. Tell the user to open the [Capawesome Cloud Console](https://console.cloud.capawesome.io/settings/tokens) and create an API token.
2. Warn the user that the token is shown **only once** and must be copied immediately.
3. Tell the user to keep the token to themselves. Never ask for its value.
4. **Wait** for the user to confirm they have the token before continuing.

A token acts on behalf of the account that created it, so the server can do whatever that account can do across its organizations and apps. Requests go through the same Cloud API as the Capawesome CLI, which means the same permissions, network restrictions, and rate limits apply.

### Step 3: Detect the MCP Client

Detect the client instead of asking, by checking the project in this order:

1. `.mcp.json` or `.claude/` in the project root → **Claude Code**
2. `.cursor/mcp.json` or `.cursor/` in the project root → **Cursor**
3. `.vscode/` in the project root → **VS Code**

If none of these exist, or if more than one matches, ask the user which client to configure. Claude Desktop, Windsurf, and Zed keep their configuration outside the project, so they cannot be detected this way.

### Step 4: Add the Server

Read `references/client-setup.md` and apply the section for the detected client. Follow its token rules. The agent never runs a command that takes the token. The user runs such a command in their own terminal. Build the server URL from the choices made in Step 1:

| Choice | URL |
| ------ | --- |
| Documentation only | `https://mcp.capawesome.io/mcp` |
| Documentation and Capawesome Cloud | `https://mcp.capawesome.io/mcp?toolsets=all` |
| Capawesome Cloud only | `https://mcp.capawesome.io/mcp?toolsets=cloud` |
| Specific toolsets | `https://mcp.capawesome.io/mcp?toolsets=docs,cloud-apps,cloud-app-builds` |
| Read-only | Append `&readonly=true`, or `?readonly=true` when there is no other parameter |

Always quote the URL when passing it on the command line, otherwise the shell interprets the query parameters.

Omit the `Authorization` header entirely for a documentation-only setup.

### Step 5: Restart the Client and Verify

1. Tell the user to restart their MCP client so it picks up the new server.
2. Verify the documentation tools by asking the client to run `search_docs` with a query such as `live update rollback`.
3. If Cloud tools were registered, verify them by asking the client to run `cloud_get_current_user`. It returns the account the token belongs to.
4. If either call fails, go to [Error Handling](#error-handling).

### Step 6: Use the Server

Once connected, prefer the MCP tools over bundled reference files and over model knowledge whenever the topic is Capawesome.

Documentation tools:

| Tool | Parameters | Use for |
| ---- | ---------- | ------- |
| `search_docs` | `query` (required), `section`, `limit` | Searching the documentation and blog by keyword. Start here. Snippets are short by design. |
| `get_doc_page` | `url` (required) | Reading a full page as Markdown, using a URL from `search_docs`. |
| `list_blog_posts` | none | Listing the 20 most recent blog posts, for announcements and release notes. |

Apply these rules:

- **Read the whole page before writing code** against a plugin API, a CLI command, or a Cloud workflow. Search snippets regularly omit required configuration steps.
- **Narrow with `section`** when the question belongs to one part of the documentation: `sdks` (plugin references and guides), `cloud` (Capawesome Cloud and the license keys of the Premium SDKs) or `blog`.

Capawesome Cloud tools (`cloud_*`). Read `references/toolsets.md` for the full tool list and the toolset each tool belongs to.

- **Resolve IDs first.** Call `cloud_list_organizations` for the organization ID, then `cloud_list_apps` for the app ID. Nearly every other tool needs the app ID.
- **Start work** with `cloud_create_app_build` (a build from a Git reference or a ZIP URL), `cloud_create_app_deployment` (a build to a channel or a store destination) or `cloud_create_app_automation` (a build on every matching Git push).
- **Follow a build or a deployment** with `cloud_get_job`. When it failed, call `cloud_diagnose_job` for the AI failure summary and `cloud_get_job_logs` for the log lines.
- **Use the Capawesome CLI for local files.** The server cannot upload files. A live update from a local folder and a build from local source files need the CLI. See the `capawesome-cli` skill.

## Handling Tokens

A few Cloud tools accept sensitive values — environment secrets, signing certificates, app store credentials, and webhook URLs of chat channels. Anything passed to a tool becomes part of the conversation and is sent to the AI provider, and it may end up in chat history or logs outside the user's control.

Apply these rules:

- **Never commit a token.** `.mcp.json` and `.cursor/mcp.json` in a project are tracked by Git. Prefer a setup that keeps the token out of the file: the VS Code `inputs` prompt, an environment variable, or the user-scoped configuration.
- **Never run a command that takes the token, and never put the token into the chat.** This is also true for a command with a reference such as `$CAPAWESOME_TOKEN`, because the shell replaces the reference with the token and the client can print it. The user runs such a command in their own terminal. The agent only writes configuration files that hold a placeholder or the text of a variable reference.
- **Set production secrets, upload signing certificates, and connect store destinations with the Capawesome CLI or the Console**, not through MCP tools. Use the MCP server for reading and for values the user would be fine seeing in a transcript.
- **If a token may have leaked**, tell the user to revoke it in the [Capawesome Cloud Console](https://console.cloud.capawesome.io/settings/tokens) and create a new one.

## Error Handling

- **Server not listed after setup**: The client was not restarted. Restart it. In Claude Code, run `claude mcp list` to confirm the server is registered. For a setup with a token, tell the user to run it in their own terminal.
- **`401 Unauthorized`**: The token is malformed or revoked. Verify the header value is `Bearer <TOKEN>` including the space, and that the token still exists in the Console.
- **Documentation tools work but no `cloud_*` tools appear**: The URL is missing `?toolsets=all` (or a `cloud-*` toolset), or the `Authorization` header was not sent. Without a token the server registers the documentation tools only. Check the URL and the header.
- **Only read tools appear**: The URL contains `readonly=true`. Remove it to register write tools.
- **Shell reports "no matches found" or drops the query parameters**: The URL was not quoted on the command line. Wrap it in double quotes.
- **Claude Desktop shows the documentation tools only**: The server was added as a custom connector. A connector cannot send a token. Use `mcp-remote` as shown in `references/client-setup.md`.
- **The client cannot reach a remote server**: It only starts local commands. Use the `@capawesome/mcp` stdio proxy as shown in `references/client-setup.md`. It requires Node.js 22 or later.
- **A `cloud_*` tool reports that access is denied**: The account lacks permission for that organization or app, or an organization network restriction blocks the request. Verify with `cloud_get_current_user` and `cloud_list_organizations`.
- **`429 Too Many Requests`**: The endpoint allows 100 requests per minute per IP. Retry after a short wait.
- **A tool call needs a local file**: The server cannot upload files. Use the Capawesome CLI for that step.

## Related Skills

- **`capawesome-cloud`** — For setting up native builds, live updates, and app store publishing.
- **`capawesome-cli`** — For the Capawesome CLI, which covers the same Cloud API from the terminal and CI/CD.
- **`capacitor-plugins`** — For installing and configuring Capacitor plugins, including the Capawesome plugins documented by this server.
- **`capacitor-expert`** — For a broad Capacitor reference covering plugins, framework integration, and Capawesome Cloud.
- **`capacitor-mcp`** — For the Capacitor MCP server, which covers Capacitor itself and the community plugin list.
- **`ionic-framework-mcp`** — For the Ionic Framework MCP server, which covers the UI components and their usage examples.
