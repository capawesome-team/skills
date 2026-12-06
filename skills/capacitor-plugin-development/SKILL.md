---
name: capacitor-plugin-development
description: "Guides the agent through creating and maintaining Capacitor plugins from scratch. Covers scaffolding a new plugin project, designing the TypeScript API, implementing native iOS (Swift) and Android (Java/Kotlin) bridges, implementing the web layer, defining TypeScript type definitions, plugin configuration values, plugin hooks, development workflow with local testing, documentation generation, and publishing to npm. Do not use for installing existing plugins into an app, upgrading existing plugins to newer Capacitor versions, adding SPM support to plugins, or non-Capacitor plugin frameworks."
license: MIT
compatibility: "Requires Node.js 24+ and npm 6+. Xcode 27+ on macOS is required for iOS and Android Studio 2026.1.4+ for Android. A plugin for an older Capacitor major version needs the tool versions of that version."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-plugin-development
---

# Capacitor Plugin Development

Create and maintain Capacitor plugins — scaffolding, native API bridging (iOS/Android), type definitions, testing, and publishing.

## Prerequisites

This skill creates a Capacitor 9 plugin. It runs the plugin generator in the pinned version `0.23.0`, which creates a plugin for Capacitor 9. The requirements of Capacitor 9 are:

| Requirement | Version |
| --- | --- |
| Node.js | 24+ |
| npm | 6+ |
| Xcode | 27+ (for iOS) |
| Android Studio | 2026.1.4+ (for Android) |
| Capacitor | 9 |

Create a Capacitor 8 plugin only if the user asks for one. The pinned generator version for Capacitor 8 is `0.22.0`. See `references/scaffolding.md`.

To see the Capacitor major version of an existing plugin, read `@capacitor/core` in `devDependencies` of its `package.json`. To maintain an existing plugin on an older Capacitor major version, use the tool versions of that version (Capacitor 8: Node.js 22+, Xcode 26+, Android Studio Otter 2025.2.1+). To move a plugin to a newer Capacitor major version, use the `capacitor-plugin-upgrades` skill.

## Agent Behavior

- **Auto-detect before asking.** Read `package.json`, inspect the directory structure, and infer the plugin's current state before prompting the user.
- **Guide step-by-step.** Walk the user through one phase at a time. Do not present multiple unrelated tasks simultaneously.
- **Skip what exists.** If the plugin is already scaffolded, skip scaffolding. If the iOS implementation already exists, skip to the next platform.
- **Ask which platforms to target.** If the user does not specify, implement all three (iOS, Android, Web).

## Procedures

### Step 1: Determine the Task

Ask the user what they want to do. Common tasks:

1. **Create a new plugin from scratch** — proceed to Step 2.
2. **Add a new method to an existing plugin** — skip to Step 5.
3. **Add a new platform implementation** — skip to the relevant platform step (Step 6, 7, or 8).
4. **Set up plugin configuration** — read `references/plugin-configuration.md` and apply.
5. **Set up plugin hooks** — read `references/testing-and-workflow.md` (Plugin Hooks section) and apply.
6. **Publish the plugin** — skip to Step 10.

If the user's intent is clear from context, skip this question and proceed directly.

### Step 2: Scaffold the Plugin

Read `references/scaffolding.md` and guide the user through generating a new plugin project using the Capacitor plugin generator.

Gather the following from the user (or infer from context):

- Plugin npm package name
- Directory for the plugin
- Android package ID
- Plugin class name
- Repository URL
- Author
- License
- Description
- Android language (`java` or `kotlin`)

Run the generator with **all** options and with the pinned version, as shown in `references/scaffolding.md`. In a shell without a terminal, the generator exits with an error when a value is missing or invalid. Do not use the `latest` tag of the generator. It can create a plugin for a newer Capacitor major version than this skill covers. After the run, confirm that `@capacitor/core` in `devDependencies` of the generated `package.json` is `^9.0.0`. For a Capacitor 8 plugin from the generator `0.22.0` it is `^8.0.0`. Check the generated example app as described in the section "Check the Example App" of `references/scaffolding.md`. In a Capacitor 9 plugin, read `Package.swift` in the plugin root next. The sync of the example app rewrites the Capacitor entry of this file. Put the entry back as described in the section "Put the Capacitor Entry Back in `Package.swift`" of `references/scaffolding.md`. Do the same before every commit and before a publish. Then verify the scaffold with `npm run verify`.

### Step 3: Design the TypeScript API

Read `references/designing-api.md` and guide the user through defining the plugin interface.

1. Ask the user what methods the plugin should expose and what data each method accepts/returns.
2. Define the plugin interface and all supporting types in `src/definitions.ts`.
3. Register the plugin in `src/index.ts` using `registerPlugin()`.

Ensure:
- Every method and property has JSDoc comments with `@since` tags.
- Options and result types are defined as separate interfaces.
- String union types are used instead of TypeScript enums.

### Step 4: Implement the Web Layer

Read `references/web-guide.md` and implement the web layer in `src/web.ts`.

1. Extend `WebPlugin` and implement the plugin interface.
2. For methods that use Web APIs, implement the browser-based logic.
3. For methods that have no web equivalent, throw `this.unimplemented()`.
4. For methods that require a web API not available in all browsers, check for the API's existence and throw `this.unavailable()` if missing.

After implementation, build and verify:

```bash
npm run build
npm run verify:web
```

### Step 5: Define Method Signatures Across Platforms

Before implementing native code, determine the method types for each plugin method:

| Type | TypeScript | iOS | Android |
| --- | --- | --- | --- |
| Promise (resolves once, with a value or with nothing) | `Promise<T>` or `Promise<void>` | `CAPPluginReturnPromise` | `@PluginMethod()` |
| None (JavaScript gets no response) | `never` | `CAPPluginReturnNone` | `@PluginMethod(returnType = PluginMethod.RETURN_NONE)` |
| Callback (repeated) | `(callback) => Promise<string>` | `CAPPluginReturnCallback` | `@PluginMethod(returnType = PluginMethod.RETURN_CALLBACK)` |

Most methods use the promise type. This includes methods that return `Promise<void>`: JavaScript awaits them, so the native side must resolve or reject the call. Use "none" only for a method whose result JavaScript never awaits. Use "callback" only for continuous data streams (e.g., geolocation watching).

### Step 6: Implement the iOS Plugin

Read `references/ios-guide.md` and implement the iOS layer.

1. Create or update the **implementation class** (e.g., `ios/Sources/<ClassName>Plugin/Example.swift`) with the platform logic. Extend `NSObject` and mark methods with `@objc`.
2. Create or update the **plugin class** (e.g., `ios/Sources/<ClassName>Plugin/ExamplePlugin.swift`):
   - Extend `CAPPlugin` and conform to `CAPBridgedPlugin`.
   - Set `identifier`, `jsName`, and `pluginMethods` properties.
   - Implement each `@objc func` method, reading data from `CAPPluginCall` and calling `resolve()`, `reject()`, `unavailable()`, or `unimplemented()`.
3. If the plugin requires third-party iOS dependencies, add them to **both** `Package.swift` (Swift Package Manager) and the `.podspec` file (CocoaPods). A generated plugin supports both package managers.
4. If the plugin requires permissions, override `checkPermissions()` and `requestPermissions()`, list both in `pluginMethods`, and document the required `Info.plist` keys.

After implementation, verify:

```bash
npm run verify:ios
```

### Step 7: Implement the Android Plugin

Read `references/android-guide.md` and implement the Android layer.

A plugin that was generated with `--android-lang kotlin` has its sources in `android/src/main/kotlin/<package-path>/` with the file extension `.kt`.

1. Create or update the **implementation class** (e.g., `android/src/main/java/<package-path>/Example.java`) with the platform logic.
2. Create or update the **plugin class** (e.g., `android/src/main/java/<package-path>/ExamplePlugin.java`):
   - Extend `Plugin` and add `@CapacitorPlugin(name = "<JSName>")`.
   - Implement each `@PluginMethod` method, reading data from `PluginCall` and calling `resolve()`, `reject()`, `unavailable()`, or `unimplemented()`.
3. If the plugin requires third-party Android dependencies, add them to `android/build.gradle`.
4. If the plugin requires permissions:
   - Define permission aliases in the `@CapacitorPlugin` annotation.
   - Implement `checkPermissions()` and `requestPermissions()`.
   - Document which permissions the app developer must add to `AndroidManifest.xml`.
5. In a Capacitor 9 plugin, apply the Gradle and R8 rules in the section "Best Practices" of `references/android-guide.md`. Capacitor 9 apps run R8 in release builds.

After implementation, verify:

```bash
npm run verify:android
```

### Step 8: Add Events (If Needed)

If the plugin emits events to JavaScript:

1. **TypeScript**: Add `addListener()` and `removeAllListeners()` methods to the plugin interface in `src/definitions.ts`. Define an event interface for each event type.
2. **Web**: Call `this.notifyListeners('eventName', data)` when the event occurs.
3. **iOS**: Call `self.notifyListeners("eventName", data: [...])` when the event occurs. Register observers in `load()` if listening to system notifications.
4. **Android**: Call `notifyListeners("eventName", jsObject)` when the event occurs. Override `handleOnConfigurationChanged()` or register broadcast receivers as needed.

Ensure the event name string is identical across all platforms and matches the `eventName` parameter in `addListener()`.

### Step 9: Generate Documentation and Verify

1. Add JSDoc comments to all methods and interfaces in `src/definitions.ts` if not already present.
2. Generate documentation:

```bash
npm run docgen
```

3. Run the full verification:

```bash
npm run verify
```

4. Lint and format:

```bash
npm run lint
npm run fmt
```

### Step 10: Publish

Read `references/publishing.md` and guide the user through the publishing process.

1. Verify `package.json` fields are correct (name, version, description, files, capacitor).
2. Run the pre-publish checklist.
3. Ask the user for confirmation. Publishing cannot be undone.
4. Publish to npm:

```bash
npm publish --access public
```

## Error Handling

- **The plugin generator fails**: Ensure Node.js 24+ and npm 6+ are installed. Run `node -v` and `npm -v` to check. For a Capacitor 8 plugin, Node.js 22+ is enough.
- **The generated `package.json` has `@capacitor/core` in an unexpected major version**: A Capacitor 9 plugin from the generator `0.23.0` has `^9.0.0` in `devDependencies`. A Capacitor 8 plugin from the generator `0.22.0` has `^8.0.0`. Any other value means that the generator ran in another version. Delete the generated folder and run the pinned command from `references/scaffolding.md` again.
- **`Package.swift` of a Capacitor 9 plugin has a local path for Capacitor instead of `https://github.com/ionic-team/capacitor.git`**: `npx cap sync` in a Capacitor 9 app rewrote the file. This is no error of the generator. Put the entry back before a commit and before a publish, as described in the section "Put the Capacitor Entry Back in `Package.swift`" of `references/scaffolding.md`.
- **The generator exits with "Refusing to prompt for missing/invalid options"**: An option is missing or invalid. Run it again with all options from `references/scaffolding.md`.
- **`npm run verify:ios` fails with "module not found"**: In a generated plugin, `verify:ios` builds the Swift package from `Package.swift`. Check that the missing module is listed in `Package.swift`, both as a `.package(...)` entry in `dependencies` and as a `.product(...)` entry in the `dependencies` of the target. In a plugin with the old structure (the file `ios/Podfile` exists), run `cd ios && pod install --repo-update && cd ..` to install CocoaPods dependencies.
- **`npm run verify:android` fails with build errors**: Open `android/` in Android Studio, sync Gradle, and check for missing dependencies or SDK version mismatches.
- **The Android build of a Capacitor 9 plugin fails with a duplicate plugin error for Kotlin**: `android/build.gradle` still applies `kotlin-android` or lists `kotlin-gradle-plugin`. Remove them as described in the section "Using Kotlin" of `references/android-guide.md`.
- **The Android build of a Capacitor 9 app fails because two modules have the same namespace**: The plugin uses a `namespace` that another module of the app also uses, often the generator default `com.mycompany.plugins.example`. Set a unique `namespace` in `android/build.gradle` of the plugin.
- **A plugin method works in a debug build but fails in a release build of a Capacitor 9 app**: R8 removed or renamed code that the plugin looks up by name. Add keep rules as described in the section "Best Practices" of `references/android-guide.md`.
- **`npm run build` fails with TypeScript errors**: Check `src/definitions.ts` for type mismatches. Ensure the web implementation in `src/web.ts` correctly implements the plugin interface.
- **`registerPlugin()` name mismatch**: The first argument to `registerPlugin()` in `src/index.ts` must exactly match the `jsName` property on iOS and the `@CapacitorPlugin(name = "...")` value on Android. A mismatch causes the plugin to not load.
- **iOS: Methods not callable from JavaScript**: Ensure all plugin methods are marked with `@objc` and listed in the `pluginMethods` array of `CAPBridgedPlugin`.
- **Android: Methods not callable from JavaScript**: Ensure all plugin methods have the `@PluginMethod()` annotation and are `public`.
- **Events not received in JavaScript**: Verify the event name string is identical in the native `notifyListeners()` call and the TypeScript `addListener()` definition. Verify `addListener()` is called before the event fires.
- **Plugin configuration values not reading**: Verify the key names in `getConfig().getString("key")` match the keys in the Capacitor config file under `plugins.<PluginJSName>`.
- **`npm run docgen` produces empty output**: Ensure JSDoc comments are present on the plugin interface methods in `src/definitions.ts`, not on the implementation classes.

## Related Skills

- **`capacitor-plugin-spm-support`** — Add Swift Package Manager support to a Capacitor plugin.
- **`capacitor-plugin-upgrades`** — Upgrade a Capacitor plugin to a newer Capacitor major version.
- **`capacitor-plugins`** — Install and configure existing Capacitor plugins in an app project.
