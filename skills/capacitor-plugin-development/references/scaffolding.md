# Scaffolding a New Capacitor Plugin

## Using the Plugin Generator

The official Capacitor plugin generator is the npm package `@capacitor/create-plugin`. Each version of the generator creates a plugin for one Capacitor major version. This skill uses these pinned versions:

| Capacitor version of the plugin | Generator version | Node.js |
| --- | --- | --- |
| 9 | `0.23.0` | 24 or later |
| 8 | `0.22.0` | 22 or later |

Create a new plugin for Capacitor 9. Use the generator `0.22.0` only if the user asks for a Capacitor 8 plugin.

Always run the generator with one of these two versions. Do not use the `latest` tag and do not leave the version out. Both can create a plugin for a newer Capacitor major version than this skill covers.

Run the generator with a directory and **all** options. For a Capacitor 8 plugin, replace `0.23.0` with `0.22.0`:

```bash
npx --yes @capacitor/create-plugin@0.23.0 capacitor-example \
  --name @capawesome/capacitor-example \
  --package-id io.capawesome.capacitorexample \
  --class-name Example \
  --repo "https://github.com/capawesome-team/capacitor-plugins" \
  --author "Capawesome" \
  --license "MIT" \
  --description "Capacitor plugin for example functionality." \
  --android-lang java
```

The first argument (`capacitor-example`) is the directory that the generator creates. Replace every value with the values of the user. `--yes` keeps `npx` from asking whether it may install the generator.

In a shell without a terminal, the generator does not ask for a missing value. It exits with `ERR: Refusing to prompt for missing/invalid options in non-TTY environment.` An invalid value counts as missing too. Fix the options and run the command again.

| Option | Description | Example |
| --- | --- | --- |
| `<path>` (first argument) | The directory for the plugin. | `capacitor-example` |
| `--name` | The npm package name (scoped or unscoped). | `@capawesome/capacitor-example` |
| `--package-id` | The unique plugin ID in reverse-DNS notation. It is the Android namespace and the Java/Kotlin package. | `io.capawesome.capacitorexample` |
| `--class-name` | The PascalCase class name used in native code. | `Example` |
| `--repo` | The Git repository URL. | `https://github.com/capawesome-team/capacitor-plugins` |
| `--author` | The package author (name and email). | `Capawesome` |
| `--license` | The SPDX license identifier. | `MIT` |
| `--description` | A one-line package description. | `Capacitor plugin for example functionality.` |
| `--android-lang` | The Android language, `java` or `kotlin`. The default is `java`. | `java` |

Do **not** use the default package ID of the generator, `com.mycompany.plugins.example`. Use an ID that is unique to the plugin. The package ID becomes the `namespace` in `android/build.gradle`. In a Capacitor 9 app, the Android build fails when two modules have the same namespace.

The interactive form of the generator is `npm init @capacitor/plugin`. It asks for each value in the terminal, and it is not pinned to a version. An agent must not use it. Use the pinned command with all options above.

## Generated Project Structure

After scaffolding, the plugin project has this structure:

```
<plugin-root>/
  android/
    src/main/
      AndroidManifest.xml
      java/<package-path>/
        Example.java            # Android implementation class
        ExamplePlugin.java      # Android plugin bridge
    build.gradle
    proguard-rules.pro
  example-app/                  # Capacitor app to test the plugin, not published to npm
  ios/
    Sources/ExamplePlugin/
      ExamplePlugin.swift       # iOS plugin bridge
      Example.swift             # iOS implementation class
    Tests/ExamplePluginTests/
      ExampleTests.swift        # iOS test file
  src/
    definitions.ts              # TypeScript API definitions
    index.ts                    # Plugin registration and re-exports
    web.ts                      # Web/PWA implementation
  package.json
  tsconfig.json
  eslint.config.cjs             # ESLint configuration, only from the generator 0.23.0
  rollup.config.mjs
  Package.swift                 # Swift Package Manager manifest for iOS
  <PluginName>.podspec          # CocoaPods spec for iOS
```

With `--android-lang kotlin`, the Android sources are `android/src/main/kotlin/<package-path>/Example.kt` and `ExamplePlugin.kt`.

`<PluginName>` is derived from the npm package name. For `@capawesome/capacitor-example` it is `CapawesomeCapacitorExample`. The same name is the `name` in `Package.swift`.

Confirm the Capacitor version of the generated plugin. Read the generated `package.json` and the generated `Package.swift` and compare them with the row of the generator version that was used:

| Generator version | `@capacitor/core`, `@capacitor/android` and `@capacitor/ios` in `devDependencies` | `@capacitor/core` in `peerDependencies` | Capacitor package in `Package.swift` |
| --- | --- | --- | --- |
| `0.23.0` (Capacitor 9) | `^9.0.0` | `>=9.0.0` | One of the two entries below the table |
| `0.22.0` (Capacitor 8) | `^8.0.0` | `>=8.0.0` | `https://github.com/ionic-team/capacitor-swift-pm.git` with `from: "8.0.0"` |

A plugin from the generator `0.23.0` has one of these two entries in `dependencies` of `Package.swift`. Both pass the check:

- `.package(url: "https://github.com/ionic-team/capacitor.git", from: "9.0.0")`. The generator writes this entry.
- `.package(name: "capacitor-ios", path: "example-app/node_modules/@capacitor/ios")`. The sync of the example app writes this entry over the first one. This is the usual case right after the generator has run. See the section "Put the Capacitor Entry Back in `Package.swift`" below.

If the versions in `package.json` are different, or `Package.swift` has neither of the two entries, the generator did not run in the pinned version. Delete the generated folder and run the pinned command again.

## What the Generator Runs

The generator does more than write files. After it has written the plugin, it runs these steps by itself:

1. `npm install --no-package-lock` and `npm run fmt` in the plugin folder.
2. It creates `example-app/` with the app template `@capacitor/create-app`, links the plugin into it, runs `npm install` there and adds the iOS and Android platforms.
3. If the plugin folder is not inside a Git repository, it runs `git init` and creates a first commit.

If step 2 fails, the generator prints `WARN: Could not create test application`. The plugin itself is still complete.

In a Capacitor 9 plugin, step 2 also changes `Package.swift` in the plugin root, and the first commit of step 3 holds the changed file. See the section "Put the Capacitor Entry Back in `Package.swift`" below.

## Check the Example App

The generator pins the Capacitor version of the plugin. It does **not** pin the app template of the example app. `@capacitor/create-app` writes `latest` for `@capacitor/core` and `@capacitor/cli` into `example-app/package.json`. The generator sets only `@capacitor/android` and `@capacitor/ios` to the Capacitor major version of the plugin, `^9.0.0` or `^8.0.0`. So the example app can end up with two Capacitor major versions:

- **Generator `0.23.0` (Capacitor 9):** the four packages fit together as long as the npm tag `latest` of `@capacitor/core` is a Capacitor 9 release. Once a newer major version is `latest`, the repair below is needed.
- **Generator `0.22.0` (Capacitor 8):** `latest` is newer than Capacitor 8. Expect the repair below to be needed.

Check the result in this order. `<major>` is the Capacitor major version of the plugin, `9` or `8`:

1. If the folder `example-app/` is missing, the generator could not create it. Tell the user. Test the plugin in a Capacitor `<major>` app as described in `testing-and-workflow.md`.
2. Read the installed versions. Run this from the plugin root:

   ```bash
   npm ls --prefix example-app @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
   ```

   If all four versions start with `<major>.`, nothing is to do. Do not read the versions from `example-app/package.json`. The word `latest` there is not a version.
3. If one of the four versions does not start with `<major>.`, or a package is missing, tell the user and apply this repair. Run it from the plugin root. The commands are for a Capacitor 9 plugin. For a Capacitor 8 plugin, replace every `@9` with `@8`:

   ```bash
   cd example-app
   npm install @capacitor/core@9 @capacitor/android@9 @capacitor/ios@9
   npm install -D @capacitor/cli@9
   rm -rf ios android
   npm run build
   npx cap add ios
   npx cap add android
   ```

The example app is only for testing. It is not published to npm. If the repair fails, test the plugin in a Capacitor `<major>` app as described in `testing-and-workflow.md`.

## Put the Capacitor Entry Back in `Package.swift`

This section is for a Capacitor 9 plugin. Skip it for a Capacitor 8 plugin from the generator `0.22.0`.

In a Capacitor 9 app with Swift Package Manager, `npx cap sync` rewrites the `Package.swift` of every plugin, so that the app and its plugins use the same `@capacitor/ios` package. The example app installs the plugin from the plugin root (`file:..`). So the sync changes the file `Package.swift` in the plugin root itself. `npx cap add ios` syncs too. The generator runs it before its first commit, so that commit already holds the rewritten file.

The rewritten entry is a path into `node_modules` of the example app. That folder is not part of the Git repository and not part of the npm package. So the file must not be committed or published in this form.

Read `Package.swift` in the plugin root at these points:

- Right after the generator has run.
- Before every `git commit`.
- Before `npm publish`.

If the file does not contain the text `https://github.com/ionic-team/capacitor.git`, a sync has rewritten it. Change these two lines back:

```diff
     dependencies: [
-        .package(name: "capacitor-ios", path: "example-app/node_modules/@capacitor/ios")
+        .package(url: "https://github.com/ionic-team/capacitor.git", from: "9.0.0")
     ],
```

```diff
             dependencies: [
-                .product(name: "Capacitor", package: "capacitor-ios")
+                .product(name: "Capacitor", package: "capacitor")
             ],
```

The path in the file can differ from the one shown. It points at the `@capacitor/ios` package of the app that was synced last. Change no other line of the file.

The next sync rewrites the file again. This is expected. Leave the file as it is while testing, and put the entry back before the next commit.

## Post-Scaffold Steps

After generation, make sure the dependencies of the plugin are installed:

```bash
cd <plugin-root>
npm install
```

Verify the scaffold is correct:

```bash
npm run verify
```

This command builds the Swift package for iOS, builds and tests the Android project, and builds the web code.

## Available Package Scripts

The generated `package.json` includes these scripts:

| Script | Purpose |
| --- | --- |
| `npm run build` | Clean, generate the docs, compile the TypeScript source and bundle it with Rollup. |
| `npm run verify` | Run `verify:ios`, `verify:android`, and `verify:web`. |
| `npm run lint` | Check the code with ESLint, Prettier and SwiftLint. |
| `npm run fmt` | Auto-fix and format the code with ESLint, Prettier and SwiftLint. |
| `npm run docgen` | Generate API documentation from JSDoc comments into the README. |
| `npm run verify:ios` | Build the Swift package with `xcodebuild`. |
| `npm run verify:android` | Build and test the Android project with Gradle. |
| `npm run verify:web` | Run `npm run build`. |

`npm publish` runs `npm run build` first through the `prepublishOnly` script.
