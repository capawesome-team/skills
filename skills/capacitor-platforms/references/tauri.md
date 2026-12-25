# Tauri Platform Reference

Package: [`@capawesome/capacitor-tauri`](https://capawesome.io/docs/sdks/capacitor/tauri.md) (MIT) + the [`capacitor-tauri`](https://crates.io/crates/capacitor-tauri) Rust crate (version-locked to the npm package). Lean, secure desktop apps with tiny system-webview binaries and a deny-by-default Rust core, with a deliberately scoped plugin story.

## Compatibility

| Platform version | Capacitor version | Tauri version | Status |
| ---------------- | ----------------- | ------------- | ------ |
| 0.x | 8 and later | 2 and later | Active support |

## Prerequisites

Tauri requires the **Rust toolchain** (1.77.2+) and platform system dependencies (WebKitGTK dev packages on Linux, MSVC Build Tools on Windows, Xcode Command Line Tools on macOS). Verify with `rustc --version`; if missing, follow the [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/) before installing. Do not install the toolchain without asking the user.

The app must be on Capacitor 8. Check `@capacitor/core` in `package.json`. On an older version, use the `capacitor-app-upgrades` skill first or recommend the Electron platform.

## Scaffold Layout

`npx cap add @capawesome/capacitor-tauri` creates a `src-tauri/` directory containing only user-owned files:

| File | Purpose |
| --- | --- |
| `src/main.rs` | ~3 lines: starts the app via the platform crate |
| `src/generated.rs` | Generated plugin registrations (regenerated at sync, gitignored) |
| `tauri.conf.json` | App configuration (window, CSP, deep links, bundle) |
| `capabilities/` | Permission grants (regenerated at sync) |
| `Cargo.toml` | Crate dependencies (curated plugin crates added at sync) |
| `build.rs` | Standard Tauri build script |
| `icons/` | App icons |

All runtime logic lives in the `capacitor-tauri` crate and updates via `cargo update`.

## Commands

Always pass the full package name. A bare `npx cap sync tauri` does nothing:

```bash
# Copy web assets and generate capabilities and plugin registrations
npx cap sync @capawesome/capacitor-tauri

# Run the app (uses server.url for live reload when configured)
npx cap run @capawesome/capacitor-tauri
```

## Sync-Time Codegen

`npx cap sync @capawesome/capacitor-tauri` copies web assets (skipped when `server.url` is set) and then statically scans the app's Capacitor plugin dependencies to generate:

- a **deny-by-default capability file** (`capabilities/capacitor.json`) containing only the permissions the enabled curated plugins need,
- the matching `tauri-plugin-*` crate dependencies in the managed block of `Cargo.toml`,
- the Rust plugin registrations in `src/generated.rs`.

Detection scans the app `package.json` `dependencies` only — a curated plugin listed under `devDependencies` is **not** detected. Rerun sync after adding or removing Capacitor plugins.

## Plugin Tiers

| Plugin | Tier | Backed by |
| --- | --- | --- |
| `@capacitor/app` | Built-in | The platform crate and the deep-link plugin (commands, lifecycle and deep-link events) |
| `@capacitor/filesystem` | Curated | `tauri-plugin-fs` |
| `@capacitor/preferences` | Curated | `tauri-plugin-store` |
| `@capacitor/dialog` | Curated | `tauri-plugin-dialog` |
| `@capacitor/local-notifications` | Curated | `tauri-plugin-notification` |
| Any plugin with a web implementation, e.g. `@capacitor/device` | Web fallback | The plugin's own `web` implementation |

Plugins needing native functionality beyond this require a bespoke Rust implementation (Tier 3). Before recommending Tauri, list the app's plugins and verify coverage; if a required plugin is uncovered, recommend the [Electron platform](https://capawesome.io/docs/sdks/capacitor/electron.md) instead. Requests for new curated plugins go to the [issue tracker](https://github.com/capawesome-team/capacitor-tauri/issues).

`Capacitor.getPlatform()` returns `'tauri'` and `Capacitor.isNativePlatform()` returns `true`.

The platform emits the `appStateChange`, `pause` and `resume` events of `@capacitor/app`, like on mobile.

## Configuration Notes

- The scaffold ships a default CSP in `tauri.conf.json` (`default-src 'self'; img-src 'self' data: blob:; style-src 'self' 'unsafe-inline'`) — apps loading remote resources must extend it.
- The default window is labeled `main` and the generated capability file grants permissions to `["main"]` only — renaming or adding windows requires updating `capabilities/` manually.

## Live Reload

Set `server.url` in the Capacitor config to the dev server, then `npx cap run @capawesome/capacitor-tauri` — it launches `tauri dev` pointing at the dev server with full HMR.

## Deep Links

Declare the scheme in `src-tauri/tauri.conf.json` under `plugins.deep-link.desktop.schemes` and listen with the standard `@capacitor/app` plugin:

```typescript
import { App } from '@capacitor/app';

await App.addListener('appUrlOpen', ({ url }) => {
  console.log('App opened with URL:', url);
});
```

OS URL-scheme handlers are registered for packaged apps; single instance is enforced so links route to the running app.

## Desktop Patterns

These are recipes that are added to the user's own `src-tauri/`. They are not platform features.

### Start Hidden

To launch without showing an empty window, mark the main window as hidden in `src-tauri/tauri.conf.json`:

```json
{
  "app": {
    "windows": [{ "label": "main", "visible": false }]
  }
}
```

Show it from the frontend once the app is ready:

```typescript
import { getCurrentWindow } from '@tauri-apps/api/window';

await getCurrentWindow().show();
```

When the user starts the app again, the platform unminimizes, shows and focuses the existing `main` window instead of starting a second instance.

### Tray Icon

Switch `src-tauri/src/main.rs` from `run` to `builder(...)`. It returns the preconfigured `tauri::Builder`, so a `.setup(...)` hook can be added before the app starts:

```rust
mod generated;

use tauri::{
    menu::{Menu, MenuItem},
    tray::TrayIconBuilder,
    Manager,
};

fn main() {
    capacitor_tauri::builder(generated::register_plugins)
        .setup(|app| {
            let show = MenuItem::with_id(app, "show", "Show", true, None::<&str>)?;
            let quit = MenuItem::with_id(app, "quit", "Quit", true, None::<&str>)?;
            let menu = Menu::with_items(app, &[&show, &quit])?;

            TrayIconBuilder::new()
                .icon(app.default_window_icon().expect("window icon is configured in tauri.conf.json").clone())
                .menu(&menu)
                .on_menu_event(|app, event| match event.id.as_ref() {
                    "show" => {
                        if let Some(window) = app.get_webview_window("main") {
                            let _ = window.show();
                            let _ = window.set_focus();
                        }
                    }
                    "quit" => app.exit(0),
                    _ => {}
                })
                .build(app)?;

            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

The tray API needs the `tray-icon` feature on Tauri in `src-tauri/Cargo.toml`:

```toml
tauri = { version = "2", features = ["tray-icon"] }
```

### Splash Screen

Add a second `splashscreen` window next to the hidden `main` window in `src-tauri/tauri.conf.json`:

```json
{
  "app": {
    "windows": [
      { "label": "main", "visible": false },
      { "label": "splashscreen", "url": "splashscreen.html", "width": 400, "height": 300 }
    ]
  }
}
```

Ship a `splashscreen.html` in the web assets. Close the splash and show the main window from the frontend once the app has booted:

```typescript
import { getCurrentWindow, Window } from '@tauri-apps/api/window';

await Window.getByLabel('splashscreen').then((splash) => splash?.close());
await getCurrentWindow().show();
```

## Packaging

```bash
npx cap sync @capawesome/capacitor-tauri
npx tauri build
```

Tauri's bundler produces native installers for the current OS (`.dmg`/`.app`, `.msi`/`.exe`, `.deb`/`.AppImage`). Signing, updater, and target configuration live in `src-tauri/tauri.conf.json` — see the [Tauri distribution guide](https://v2.tauri.app/distribute/).

## Honest Limitations

Inherent trade-offs, not bugs — communicate them before the user commits:

1. **No plugin-ecosystem reuse.** No Node runtime; only web implementations, curated shims, and bespoke Rust plugins work.
2. **Three webview engines.** WKWebView (macOS), WebView2 (Windows), WebKitGTK (Linux) behave differently — a real cross-engine testing burden, worst on Linux.
3. **No web-bundle OTA.** Web assets are compiled into the binary; only full signed binary updates (via `tauri-plugin-updater`) are possible. Capawesome Cloud Live Updates do not work on Tauri.
4. **Rust toolchain required** for developers and CI, with longer first builds and large `target/` directories.
