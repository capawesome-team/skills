# MCP Client Setup

Per-client configuration for the hosted Capawesome MCP server.

All examples use `?toolsets=all`, which registers the documentation tools plus every Capawesome Cloud toolset. Adjust the query parameters as described in `toolsets.md`.

For a documentation-only setup, drop the `Authorization` header entirely and use `https://mcp.capawesome.io/mcp` as the URL.

## Token Rules

The Capawesome Cloud tools need the API token from the [Capawesome Cloud Console](https://console.cloud.capawesome.io/settings/tokens). Apply these rules in every section below:

- Never ask the user to paste the token into the chat.
- Never write the token into a file that Git tracks.
- Never run a command that takes the token. This is also true for a command that holds a reference such as `$CAPAWESOME_TOKEN`. The shell replaces the reference with the token, and the client can print the header it saved. Give such a command to the user to run in their own terminal.
- Never run a command that prints the saved configuration of the server once a token is saved, such as `claude mcp get capawesome`. The output can hold the token.
- Where a section shows `YOUR_TOKEN`, write the file with this placeholder. Then tell the user to replace `YOUR_TOKEN` with the token in an editor.
- Where a section shows the text `${CAPAWESOME_TOKEN}` inside a file, write the file with a file tool and keep this text as it is. Never write that file with a shell command. The shell would replace the text with the token.
- Where a section needs the environment variable `CAPAWESOME_TOKEN`, the user sets it in the terminal or shell profile that starts the MCP client, then restarts the client. Check that it is set with this command. It never puts the token on the command line:

```bash
[ -n "${CAPAWESOME_TOKEN:+x}" ] && echo "set" || echo "missing"
```

## Claude Code

### Documentation Only

Run in the project root:

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
```

### With Capawesome Cloud Tools, for One User

Give this command to the user to run in their own terminal. Never run it in the agent shell. The shell replaces `$CAPAWESOME_TOKEN` with the token, and the client can print the header it saved.

```bash
claude mcp add --scope user --transport http capawesome "https://mcp.capawesome.io/mcp?toolsets=all" \
  --header "Authorization: Bearer $CAPAWESOME_TOKEN"
```

Tell the user these three points:

- `CAPAWESOME_TOKEN` must hold the token in that terminal before the command runs. In bash or zsh, `read -s CAPAWESOME_TOKEN` takes the token as hidden input and leaves no trace in the shell history.
- `--scope user` stores the server in the user configuration of Claude Code, outside the repository, and makes it available in every project.
- The command must keep `--scope user` when a token is involved. Project scope writes the server to `.mcp.json` in the project root, which is usually tracked by Git.

**Wait** until the user confirms that the command ran. Then continue with [Verify and Remove](#verify-and-remove).

### With Capawesome Cloud Tools, Shared with the Team

Create `.mcp.json` in the project root, or add the `capawesome` entry to the existing file. Use a file tool, not a shell command, so that the text `${CAPAWESOME_TOKEN}` stays in the file as it is. Claude Code replaces `${CAPAWESOME_TOKEN}` with the value of the environment variable when it starts. The file holds no secret and is safe to commit. Every team member sets `CAPAWESOME_TOKEN` in the terminal or shell profile that starts Claude Code, then restarts Claude Code.

```json
{
  "mcpServers": {
    "capawesome": {
      "type": "http",
      "url": "https://mcp.capawesome.io/mcp?toolsets=all",
      "headers": {
        "Authorization": "Bearer ${CAPAWESOME_TOKEN}"
      }
    }
  }
}
```

### Verify and Remove

Verify a setup without a token with:

```bash
claude mcp list
```

For a setup with a token, do not run a command that prints the configuration of the server, such as `claude mcp get capawesome`. Its output can hold the token. Verify with Step 5 of `SKILL.md`, or tell the user to run `claude mcp list` in their own terminal.

Remove with:

```bash
claude mcp remove capawesome
```

## Claude Desktop

### Documentation Only

Tell the user to open **Settings → Connectors → Add custom connector** and enter:

- **Name**: `Capawesome`
- **URL**: `https://mcp.capawesome.io/mcp`

The same connector works on [claude.ai](https://claude.ai). A connector cannot send an `Authorization` header, so it gives the documentation tools only.

### With Capawesome Cloud Tools

Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) to reach the hosted server with a token.

Tell the user to open the config file `claude_desktop_config.json` via **Settings → Developer → Edit Config** and to add the `capawesome` entry to `mcpServers`:

```json
{
  "mcpServers": {
    "capawesome": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.capawesome.io/mcp?toolsets=all",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

The header value comes from `env` because a header with spaces is not passed through reliably on the command line.

Restart Claude Desktop after saving.

## Cursor

Add the `capawesome` entry to `.cursor/mcp.json` in the project root, or to `~/.cursor/mcp.json` to use the server in every project:

```json
{
  "mcpServers": {
    "capawesome": {
      "url": "https://mcp.capawesome.io/mcp?toolsets=all",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

`.cursor/mcp.json` in a project is tracked by Git. Use `~/.cursor/mcp.json` whenever a token is involved, or add `.cursor/mcp.json` to `.gitignore`.

Restart Cursor after saving.

## VS Code

Add the `capawesome` entry to `.vscode/mcp.json` in the project root:

```json
{
  "servers": {
    "capawesome": {
      "type": "http",
      "url": "https://mcp.capawesome.io/mcp?toolsets=all",
      "headers": {
        "Authorization": "Bearer ${input:capawesome-token}"
      }
    }
  },
  "inputs": [
    {
      "id": "capawesome-token",
      "type": "promptString",
      "description": "Capawesome Cloud API token",
      "password": true
    }
  ]
}
```

VS Code prompts for the token the first time the server starts and stores it securely, so the file stays safe to commit.

Restart VS Code after saving.

## Windsurf

Add the `capawesome` entry to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "capawesome": {
      "serverUrl": "https://mcp.capawesome.io/mcp?toolsets=all",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

The file is in the home folder of the user, outside the repository.

Restart Windsurf after saving.

## Zed

Add the `capawesome` entry to the Zed `settings.json`:

```json
{
  "context_servers": {
    "capawesome": {
      "url": "https://mcp.capawesome.io/mcp?toolsets=all",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

Use the user settings file of Zed, not a settings file inside the project, whenever a token is involved.

Restart Zed after saving.

## Other MCP Clients

Any client that supports a remote MCP server over HTTP works. Configure:

- **Transport**: HTTP
- **URL**: `https://mcp.capawesome.io/mcp?toolsets=all`
- **Header**: `Authorization: Bearer YOUR_TOKEN`

A client that cannot connect to a remote server over HTTP can run the [`@capawesome/mcp`](https://www.npmjs.com/package/@capawesome/mcp) package, which proxies stdio to the hosted server:

```json
{
  "mcpServers": {
    "capawesome": {
      "command": "npx",
      "args": ["-y", "@capawesome/mcp"],
      "env": {
        "CAPAWESOME_TOKEN": "YOUR_TOKEN",
        "CAPAWESOME_MCP_TOOLSETS": "all"
      }
    }
  }
}
```

This requires Node.js 22 or later. Omit `env` to use the documentation tools only.

The proxy takes environment variables in place of a header and query parameters:

| Variable | Purpose |
| -------- | ------- |
| `CAPAWESOME_TOKEN` | API token, sent as `Authorization: Bearer`. Optional. Without it only the documentation tools are available. |
| `CAPAWESOME_MCP_TOOLSETS` | Comma-separated toolsets to register, sent as `?toolsets=`. Use `cloud` for every Capawesome Cloud toolset or `all` for everything. Defaults to `docs`. |
| `CAPAWESOME_MCP_READONLY` | Set to `true` to skip every tool that writes or deletes, sent as `?readonly=true`. |
| `CAPAWESOME_MCP_URL` | Overrides the endpoint. For development only. |
