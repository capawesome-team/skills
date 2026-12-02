# Scaffolding a New Capacitor Plugin

## Using the Plugin Generator

The official Capacitor plugin generator is the npm package `@capacitor/create-plugin`. This skill uses the pinned version `0.22.0`. This version creates a plugin for Capacitor 8. It needs Node.js 22 or later.

Always run the generator with the version `0.22.0`. Do not use the `latest` tag and do not leave the version out. Both can create a plugin for a newer Capacitor major version than this skill covers.

Run the generator with a directory and **all** options:

```bash
npx --yes @capacitor/create-plugin@0.22.0 capacitor-example \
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

Do **not** use the default package ID of the generator, `com.mycompany.plugins.example`. Use an ID that is unique to the plugin.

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
  rollup.config.mjs
  Package.swift                 # Swift Package Manager manifest for iOS
  <PluginName>.podspec          # CocoaPods spec for iOS
```

With `--android-lang kotlin`, the Android sources are `android/src/main/kotlin/<package-path>/Example.kt` and `ExamplePlugin.kt`.

`<PluginName>` is derived from the npm package name. For `@capawesome/capacitor-example` it is `CapawesomeCapacitorExample`. The same name is the `name` in `Package.swift`.

Confirm the Capacitor version of the generated plugin. In the generated `package.json`, `@capacitor/core`, `@capacitor/android` and `@capacitor/ios` in `devDependencies` must be `^8.0.0`, and `@capacitor/core` in `peerDependencies` must be `>=8.0.0`. The generated `Package.swift` must name `capacitor-swift-pm` with `from: "8.0.0"`. If the versions are different, the generator did not run in version `0.22.0`. Delete the generated folder and run the pinned command again.

## What the Generator Runs

The generator does more than write files. After it has written the plugin, it runs these steps by itself:

1. `npm install --no-package-lock` and `npm run fmt` in the plugin folder.
2. It creates `example-app/` with the app template `@capacitor/create-app`, links the plugin into it, runs `npm install` there and adds the iOS and Android platforms.
3. If the plugin folder is not inside a Git repository, it runs `git init` and creates a first commit.

If step 2 fails, the generator prints `WARN: Could not create test application`. The plugin itself is still complete.

## Check the Example App

The generator pins the Capacitor version of the plugin. It does **not** pin the app template of the example app. `@capacitor/create-app` writes `latest` for `@capacitor/core` and `@capacitor/cli` into `example-app/package.json`. That installs a newer Capacitor than this skill covers, while the generator sets `@capacitor/android` and `@capacitor/ios` to `^8.0.0`. So expect the repair below to be needed.

Check the result in this order:

1. If the folder `example-app/` is missing, the generator could not create it. Tell the user. Test the plugin in a Capacitor 8 app as described in `testing-and-workflow.md`.
2. Read the installed versions. Run this from the plugin root:

   ```bash
   npm ls --prefix example-app @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
   ```

   If all four versions start with `8.`, nothing is to do. Do not read the versions from `example-app/package.json`. The word `latest` there is not a version.
3. If one of the four versions does not start with `8.`, or a package is missing, tell the user and apply this repair. Run it from the plugin root:

   ```bash
   cd example-app
   npm install @capacitor/core@8 @capacitor/android@8 @capacitor/ios@8
   npm install -D @capacitor/cli@8
   rm -rf ios android
   npm run build
   npx cap add ios
   npx cap add android
   ```

The example app is only for testing. It is not published to npm. If the repair fails, test the plugin in a Capacitor 8 app as described in `testing-and-workflow.md`.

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
