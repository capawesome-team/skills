# Testing and Development Workflow

## Local Testing

### Link the Plugin to a Capacitor App

To test the plugin locally, install it from the local file system in a Capacitor app project:

```bash
cd /path/to/capacitor-app
npm install ../path/to/plugin-root
npx cap sync
```

This creates a symlink in `node_modules` pointing to the local plugin directory. The `package.json` of the app then lists the plugin with a `file:` path. `npx cap sync` prints the plugin in its list of found Capacitor plugins. If the plugin is missing in that list, check the `capacitor` field in the `package.json` of the plugin (see `publishing.md`).

A generated plugin also has an `example-app/` folder with a small Capacitor app for testing. Read `example-app/package.json` for its scripts. The folder is not published to npm.

### Rebuild After Changes

After modifying the plugin TypeScript source, rebuild:

```bash
cd /path/to/plugin-root
npm run build
```

Then sync and run the app:

```bash
cd /path/to/capacitor-app
npx cap sync
npx cap run android --target <android-target-id>
npx cap run ios --target <ios-target-id>
```

Get the target IDs with `npx cap run android --list` and `npx cap run ios --list`. Without `--target` the CLI asks for a device in the terminal when more than one is available.

For native code changes (Swift/Java/Kotlin), no `npm run build` is needed. Just run `npx cap sync` and rebuild the native project.

### The Sync Rewrites `Package.swift` of the Plugin

**Warning:** In a Capacitor 9 app with Swift Package Manager, `npx cap sync` changes the file `Package.swift` in the plugin root when the app installs the plugin from the local file system. This is the case in `example-app/` and after `npm install ../path/to/plugin-root`. Commands that sync do the same, for example `npx cap add ios` and `npx cap run ios`.

The sync replaces the entry for `https://github.com/ionic-team/capacitor.git` with a path into `node_modules` of the app, and it sets `package:` of the `Capacitor` product to `capacitor-ios`. Leave the file as it is while testing. The next sync writes the same change again.

Read `Package.swift` before every `git commit` and before `npm publish`. If the entry for `https://github.com/ionic-team/capacitor.git` is gone, put it back with the two diffs in the section "Put the Capacitor Entry Back in `Package.swift`" of `scaffolding.md`. Do not stage all files with `git add -A` after a sync without this check.

### Unlink the Plugin

To remove the local plugin link:

```bash
cd /path/to/capacitor-app
npm uninstall <plugin-package-name>
```

## Verification

Run the built-in verification command to check that all platforms build correctly:

```bash
npm run verify
```

This runs `verify:ios`, `verify:android`, and `verify:web` in sequence.

To verify individual platforms:

```bash
npm run verify:ios
npm run verify:android
npm run verify:web
```

## Linting and Formatting

```bash
npm run lint       # Check with ESLint, Prettier and SwiftLint
npm run fmt        # Auto-fix and format with ESLint, Prettier and SwiftLint
```

## Unit Tests (iOS)

The scaffold generates a test file at `ios/Tests/<ClassName>PluginTests/<ClassName>Tests.swift`. The test target is declared in `Package.swift`.

`npm run verify:ios` builds the Swift package. It runs `xcodebuild -scheme <PluginName> -destination generic/platform=iOS`, where `<PluginName>` is the `name` in `Package.swift`.

To run the tests in Xcode, the user can open `Package.swift` in Xcode and run the test target. A plugin with the old structure has the file `ios/Plugin.xcworkspace` for this.

## Unit Tests (Android)

The scaffold generates a unit test in `android/src/test/` and an instrumented test in `android/src/androidTest/`. `npm run verify:android` builds the plugin and runs the unit tests. It runs `cd android && ./gradlew clean build test && cd ..`.

## Documentation Generation

Add JSDoc comments to all public methods and interfaces in `src/definitions.ts`:

```typescript
export interface ExamplePlugin {
  /**
   * Echo the provided value back.
   *
   * @since 1.0.0
   */
  echo(options: EchoOptions): Promise<EchoResult>;
}
```

Then generate the API documentation:

```bash
npm run docgen
```

This reads the JSDoc comments from `src/definitions.ts` and writes a formatted API table into the README.md between the `docgen` markers.

## Plugin Hooks

Starting with Capacitor 6.1, plugins can hook into Capacitor CLI commands by adding scripts to `package.json`:

```json
{
  "scripts": {
    "capacitor:copy:before": "node scripts/before-copy.js",
    "capacitor:copy:after": "node scripts/after-copy.js",
    "capacitor:update:before": "node scripts/before-update.js",
    "capacitor:update:after": "node scripts/after-update.js",
    "capacitor:sync:before": "node scripts/before-sync.js",
    "capacitor:sync:after": "node scripts/after-sync.js"
  }
}
```

Available hook events:

| Event | Triggered |
| --- | --- |
| `capacitor:copy:before` | Before `npx cap copy` copies web assets to native projects. |
| `capacitor:copy:after` | After `npx cap copy` completes. |
| `capacitor:update:before` | Before `npx cap update` updates native dependencies. |
| `capacitor:update:after` | After `npx cap update` completes. |
| `capacitor:sync:before` | Before `npx cap sync` (which runs copy + update). |
| `capacitor:sync:after` | After `npx cap sync` completes. |

The `$CAPACITOR_PLATFORM_NAME` environment variable is available in hook scripts and contains the platform being processed (e.g., `android`, `ios`).

## Configuration Values

Plugins can define runtime configuration values that app developers set in their Capacitor config file. Read `references/plugin-configuration.md` for details.
