---
name: capacitor-platforms
description: "Guides the agent through adding, configuring, and using the Capawesome desktop platforms for Capacitor — @capawesome/capacitor-electron and @capawesome/capacitor-tauri. Covers choosing between Electron and Tauri, installation and scaffolding, sync/run workflows, live reload, deep links, splash screens, tray icons, plugin compatibility (Electron plugin implementations and web fallback; Tauri plugin tiers), packaging, app updates including Capawesome Cloud Live Updates on Electron, monorepo setup, and the migration from @capacitor-community/electron. Do not use for the Android or iOS platforms, installing individual Capacitor plugins, migrating Capacitor apps or plugins to newer versions, or non-Capacitor desktop frameworks."
license: MIT
compatibility: "Requires Node.js and npm in the version the Capacitor version of the app needs. Tauri additionally requires Capacitor 8, the Rust toolchain and its system dependencies."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-platforms
---

# Capacitor Platforms (Desktop)

Bring a Capacitor app to macOS, Windows, and Linux with the Capawesome desktop platforms: [`@capawesome/capacitor-electron`](https://capawesome.io/docs/sdks/capacitor/electron.md) and [`@capawesome/capacitor-tauri`](https://capawesome.io/docs/sdks/capacitor/tauri.md). Both use the standard Capacitor workflow (`cap add` / `cap sync` / `cap run`), report `Capacitor.isNativePlatform()` as `true`, and deliver deep links through the standard `@capacitor/app` events. `Capacitor.getPlatform()` returns `'electron'` or `'tauri'`.

## Prerequisites

| Requirement | Electron | Tauri |
| --- | --- | --- |
| Capacitor | 6+ | 8 |
| Node.js | The version the Capacitor version needs: 18+ for Capacitor 6, 20+ for Capacitor 7, 22+ for Capacitor 8, 24+ for Capacitor 9 | 22+ (Capacitor 8) |
| Electron | >= 28 (installed by the scaffold) | — |
| Tauri | — | >= 2 |
| Rust toolchain + system dependencies | — | Required — see the [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/) |

On Capacitor 6 and 7, the Capacitor CLI ignores the exit code of platform hooks — a failing `npx cap sync` still reports success. Check the log output for `[capacitor-electron]` errors. Capacitor 8 fails the command properly.

Capacitor 9 is covered for the Electron platform. The package `@capawesome/capacitor-electron` supports Capacitor 6 and later. The Tauri part of this skill is written for Capacitor 8. It does not cover Capacitor 9 yet, because the package `@capawesome/capacitor-tauri` does not declare which Capacitor versions it supports. Before adding the Tauri platform to a Capacitor 9 app, read the [Tauri platform documentation](https://capawesome.io/docs/sdks/capacitor/tauri.md) and tell the user that this skill has not confirmed this combination.

## Agent Behavior

- **Auto-detect before asking.** Read `package.json` and the Capacitor config to determine installed platforms and plugins before prompting the user.
- **Help choose the platform first.** If the user has not committed to Electron or Tauri, apply Step 1 — plugin requirements usually decide it.
- **Always use the full package name** with Capacitor CLI commands (e.g. `npx cap sync @capawesome/capacitor-electron`). A bare `npx cap sync` only processes Android, iOS and web. `npx cap sync electron` resolves to the `electron` npm package and silently does nothing. `npx cap sync tauri` does nothing either.
- **Check plugin compatibility early.** On Tauri, list the app's Capacitor plugins and verify each is covered by a web implementation or a curated shim (see `references/tauri.md`) before recommending it.
- **Never weaken the security defaults.** The sandboxed renderer, context isolation and validated IPC of the Electron platform are not configurable. Do not try to work around them.

## MCP Servers

Two hosted MCP servers serve the current documentation, so both are always ahead of the guidance bundled with this skill:

- **[Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome.md)** — the Capawesome plugins, the Capawesome CLI, and Capawesome Cloud.
- **[Capacitor MCP server](https://capawesome.io/docs/ai/mcp/capacitor.md)** (unofficial) — Capacitor itself: the CLI, the `capacitor.config` file, the native Android and iOS projects, and the official plugin APIs.

Both expose `search_docs` and `get_doc_page`, so pick the server by topic before calling either.

- **If the MCP tools are available**, call `search_docs` on the server that owns the topic and read the matching page with `get_doc_page` before applying the guidance below. Where the two disagree, follow the documentation.
- **If they are not available**, mention once that the servers can be added with the commands below, then continue with this skill. Never block on it.

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
claude mcp add --transport http capacitor "https://capacitor-mcp.capawesome.io/mcp"
```

Neither server needs an account or a token for documentation. See the `capawesome-mcp` and `capacitor-mcp` skills for full setup, including the Capawesome Cloud tools.

## Procedures

### Step 1: Choose a Platform

If the task is a migration from `@capacitor-community/electron`, the platform is Electron. Go to `references/electron.md`, section "Migration from `@capacitor-community/electron`".

| The app needs… | Choose |
| --- | --- |
| Reuse of Capacitor plugins with native (Node) desktop implementations | **Electron** |
| Web-bundle over-the-air updates | **Electron**. Capawesome Cloud Live Updates work via `@capawesome/capacitor-live-update` >= 8.5.0 and require Capacitor 8 or later, see `references/electron.md`. Tauri compiles web assets into the binary and offers only full signed binary updates. |
| A single, predictable bundled Chromium across all OSes | **Electron** |
| Smallest binaries (about 3 to 10 MB vs about 80 to 150 MB) and lowest memory use | **Tauri** |
| A deny-by-default security model with a Rust core | **Tauri** |
| No Rust toolchain in dev/CI | **Electron** |
| An app on Capacitor 6 or 7 | **Electron** (Tauri requires Capacitor 8) |

Tauri's trade-offs are inherent, not bugs: no Node runtime (so no arbitrary Capacitor plugin reuse), three different system webviews (WKWebView/WebView2/WebKitGTK), no web-bundle OTA, and a required Rust toolchain. They are listed in `references/tauri.md`, section "Honest Limitations".

### Step 2: Install and Add the Platform

Electron:

```bash
npm install @capawesome/capacitor-electron
npx cap add @capawesome/capacitor-electron
cd electron && npm install && cd ..
```

The `npm install` inside `electron/` generates `electron/package-lock.json`. Commit this file. Then add a `postinstall` script to the app's root `package.json` so the Electron dependencies are always installed together with the main app dependencies. `npm ci` needs the committed lock file:

```diff
 {
   "scripts": {
+    "postinstall": "cd electron && npm ci && cd .."
   }
 }
```

If the root `package.json` already has a `postinstall` script, append the command to it with `&&`.

Tauri (verify `rustc --version` works first; if not, stop and walk the user through the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)):

```bash
npm install @capawesome/capacitor-tauri
npx cap add @capawesome/capacitor-tauri
```

Both scaffolds contain only files the user owns (config, icons, a few-line entry point); all runtime logic lives in the versioned package/crate and updates via `npm update` / `cargo update`.

In an Nx workspace or another monorepo, read the "Monorepos" section of `references/electron.md` before running `npx cap add`.

### Step 3: Sync and Run

```bash
npx cap sync @capawesome/capacitor-electron   # or @capawesome/capacitor-tauri
npx cap run @capawesome/capacitor-electron    # or @capawesome/capacitor-tauri
```

Build the web assets first (`npm run build`), unless `server.url` is set for live reload.

Electron sync copies web assets and regenerates the plugin manifest. Tauri sync additionally scans the app's Capacitor plugin dependencies and generates a deny-by-default capability file, the curated `tauri-plugin-*` crate dependencies, and the Rust plugin registrations.

For live reload on either platform, set `server.url` in the Capacitor config to the local dev server and run the platform — see the platform reference for details.

### Step 4: Configure

- Electron: typed options in `electron/capacitor.electron.config.ts` (window, CSP, deep links, splash screen, plugin configuration, hooks) — see `references/electron.md`.
- Tauri: `src-tauri/tauri.conf.json` (window, CSP, deep links via `plugins.deep-link.desktop.schemes`, bundle) — see `references/tauri.md`.

### Step 5: Package for Distribution

- Electron: `cd electron && npm run pack` (electron-builder; vendors the runtime and plugin implementations automatically) — see `references/electron.md`.
- Tauri: `npx cap sync @capawesome/capacitor-tauri && npx tauri build` (native installers per OS) — see `references/tauri.md`.

### Step 6: Set Up Updates (Optional)

- Electron: binary updates with `electron-updater`, and web-bundle updates with Capawesome Cloud Live Updates. See `references/electron.md`, section "App Updates".
- Tauri: full signed binary updates with `tauri-plugin-updater` only. See `references/tauri.md`.

## Error Handling

- **`npx cap sync electron` or `npx cap sync tauri` does nothing**: The short name does not resolve to the platform. Use `npx cap sync @capawesome/capacitor-electron` or `npx cap sync @capawesome/capacitor-tauri`.
- **`npx cap sync @capawesome/capacitor-electron` reports success but the app is broken (Capacitor 6 or 7)**: The Capacitor CLI ignores the exit code of platform hooks on these versions. Read the log output for `[capacitor-electron]` errors.
- **`npx cap add @capawesome/capacitor-electron` does nothing in an Nx workspace**: The `capacitor:*` scripts are missing in the `package.json` of the workspace root. See `references/electron.md`, section "Monorepos".
- **`npm ci` fails in the `postinstall` script**: `electron/package-lock.json` is missing or not committed. Run `cd electron && npm install && cd ..` once and commit the lock file.
- **A plugin does nothing on Electron**: The plugin has neither an Electron implementation nor a sufficient web implementation. iOS and Android native code does not run on the desktop. See `references/electron.md`, section "Plugin Support".
- **A plugin does nothing on Tauri**: The plugin is not built-in, not curated and has no web implementation. See `references/tauri.md`, section "Plugin Tiers". Recommend the Electron platform if the plugin is required.
- **The packaged Electron app misses a native Node module**: Native Node addons are not rebuilt automatically. Rebuild them against Electron's ABI, for example with `@electron/rebuild`, before packaging.
- **The splash screen works in development but not in the packaged Electron app**: `assets/**/*` is missing in the `files` entry of `electron/electron-builder.config.js`.
- **A Live Update does not reach an Electron app**: See the troubleshooting list in `references/electron.md`, section "App Updates".
- **`rustc: command not found` on Tauri**: The Rust toolchain is missing. Stop and send the user to the [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/).

## References

- `references/electron.md` — scaffold layout, monorepos, configuration, live reload, deep links, splash screen, debugging, tray icon, plugin support and plugin development contract, packaging and vendoring, app updates (binary updates and Live Updates), migration from `@capacitor-community/electron`, limitations.
- `references/tauri.md` — Rust prerequisites, scaffold layout, sync-time codegen, the plugin tier model (built-in / curated / web fallback), configuration, live reload, deep links, desktop patterns (start hidden, tray icon, splash screen), packaging, honest limitations.

## Related Skills

- **`capacitor-app-creation`** — Create a new Capacitor app before adding a desktop platform.
- **`capacitor-app-development`** — General Capacitor development topics, configuration, and troubleshooting.
- **`capacitor-app-upgrades`**: Upgrade an app on Capacitor 6 or 7. The Tauri platform needs Capacitor 8, and Live Updates on Electron need Capacitor 8 or later.
- **`capacitor-plugins`** — Install and configure Capacitor plugins, including checking desktop platform support.
- **`capacitor-plugin-development`**: Create a Capacitor plugin. The Electron implementation contract is in `references/electron.md`.
- **`capawesome-cloud`** — Set up Capawesome Cloud Live Updates for the Electron platform (same app and config as Android/iOS).
- **`capawesome-mcp`** — Connect an MCP client to the hosted Capawesome MCP server for always-current documentation and Capawesome Cloud management.
- **`capacitor-mcp`**: Connect an MCP client to the hosted Capacitor MCP server for the current Capacitor documentation.
