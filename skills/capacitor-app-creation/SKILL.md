---
name: capacitor-app-creation
description: "Guides the agent through creating a new Capacitor app from scratch. Covers project scaffolding with the Capacitor CLI, configuring the app (appId, appName, webDir), adding native platforms (iOS, Android), and syncing. Includes decision points for Ionic Framework integration, live updates, and CI/CD setup. Do not use for upgrading existing Capacitor apps, migrating from other frameworks, or plugin installation."
license: MIT
compatibility: "Requires Node.js 24+ and npm. Xcode 27+ on macOS is required for iOS and Android Studio 2026.1.4+ with the Android SDK for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-app-creation
---

# Capacitor App Creation

Create a new Capacitor app from scratch, including project scaffolding, platform setup, and optional integrations.

## Prerequisites

The commands in this skill create a Capacitor 9 app. Every command that installs a `@capacitor/*` package names the version `9`.

The requirements of Capacitor 9 are:

1. **Node.js 24+** installed. Verify with `node --version`.
2. For **iOS**: macOS with Xcode 27.0+ installed. Verify with `xcodebuild -version`. Install Xcode Command Line Tools: `xcode-select --install`.
3. For **Android**: Android Studio 2026.1.4+ installed with the Android SDK Platform for API 37. A Capacitor 9 project compiles against API 37 (`compileSdkVersion = 37` in `android/variables.gradle`). API 26 is only the lowest Android version that the app runs on (`minSdkVersion = 26`).

If a tool is older, stop and tell the user which tool to update. Do not install an older Capacitor version unless the user asks for it.

If the user asks for a Capacitor 8 app, replace `@9` with `@8` in every command of this skill. Capacitor 8 needs Node.js 22+, Xcode 26.0+ and Android Studio 2025.2.1+ with the Android SDK Platform for API 36. A Capacitor 8 project has `compileSdkVersion = 36` and `minSdkVersion = 24`.

## Agent Behavior

- **Guide step-by-step.** Walk the user through the process one step at a time. Never present multiple unrelated questions at once.
- **One decision at a time.** When a step requires user input, ask that single question, wait for the answer, then continue.
- **Present clear options.** Provide concrete choices (e.g., "Do you want to add the iOS platform? (yes/no)") instead of open-ended questions.
- **Use commands that ask no questions.** Every command in this skill has the options that keep the CLI from asking in the terminal. Do not leave these options out.

## Procedures

### Step 1: Check for Ionic Framework

**Before** creating the app, ask the user:

> Do you want to use the Ionic Framework for UI components and theming? (yes/no)

If the user answers **yes**, stop this skill and switch to the **`ionic-app-creation`** skill instead. If **no**, continue with Step 2.

### Step 2: Create the Web App

Ask the user which web framework they want to use. Present these options:

1. **Angular**
2. **React**
3. **Vue**
4. **None** (vanilla JS/TS or existing web app)

Based on the selection, scaffold the web project. Replace `my-app` with the project name in all commands.

#### Angular

```bash
npx --yes @angular/cli@latest new my-app --interactive=false --ssr=false
cd my-app
```

`--yes` keeps `npx` from asking whether it may install the package. `--interactive=false` turns off the terminal questions of the Angular CLI. The CLI uses its default for every option that is not passed. `--ssr=false` creates a client-side app. Capacitor needs static web files and cannot run a server-rendered app. The command also installs the npm packages. No global install of the Angular CLI is needed. The project has its own copy, which `npx ng` runs.

The default web asset directory for Angular is `dist/my-app/browser`. Adjust the directory name based on the actual project name.

#### React

```bash
npm create --yes vite@latest my-app -- --template react-ts --no-interactive
cd my-app
npm install
```

`--yes` keeps npm from asking whether it may install `create-vite`. `--no-interactive` turns off the terminal questions of `create-vite`.

The default web asset directory for React (Vite) is `dist`.

#### Vue

```bash
npm create --yes vite@latest my-app -- --template vue-ts --no-interactive
cd my-app
npm install
```

The default web asset directory for Vue (Vite) is `dist`.

#### None (vanilla or existing web app)

If the user has an existing web app, confirm it meets these requirements:

1. A `package.json` file exists at the project root.
2. A build output directory exists (e.g., `dist`, `www`, `build`).
3. An `index.html` file exists at the root of the build output directory.
4. The `index.html` file contains a `<head>` tag (required for Capacitor plugins to work).

If the user wants a vanilla project:

```bash
mkdir my-app && cd my-app
npm init -y
mkdir www
```

Then create `www/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My App</title>
</head>
<body>
  <h1>My App</h1>
</body>
</html>
```

The web asset directory is `www`.

### Step 3: Install Capacitor

Navigate to the project root directory and install the Capacitor core packages in version 9:

```bash
npm install @capacitor/core@9
npm install -D @capacitor/cli@9
```

Always name the version. Do not use the `latest` tag and do not leave the version out. Both can install a newer major version than this skill covers. `@9` installs the newest Capacitor 9 release. Use `@8` only for a Capacitor 8 app.

Confirm the result:

```bash
npm ls @capacitor/core @capacitor/cli
```

Both packages must show a version that starts with `9.`. For a Capacitor 8 app it is `8.`.

### Step 4: Initialize Capacitor

Run the Capacitor init command with the app name, app ID, and web asset directory. Pass all three values. Without them the CLI asks for them in the terminal.

```bash
npx cap init "<appName>" <appID> --web-dir <webDir>
```

- **`<appName>`**: Ask the user for the display name of the app (e.g., `"My App"`).
- **`<appID>`**: Ask the user for the app ID in reverse-domain format (e.g., `com.example.myapp`).
- **`<webDir>`**: Use the web asset directory determined in Step 2 (e.g., `dist`, `www`, `dist/my-app/browser`).

This creates the Capacitor config file in the project root. The file is `capacitor.config.ts` if the `typescript` package is installed in the project (Angular, and the `react-ts` and `vue-ts` templates). Otherwise it is `capacitor.config.json` (the vanilla project of Step 2).

### Step 5: Build the Web App

Before adding native platforms, build the web app so the output directory exists:

#### Angular

```bash
npx ng build
```

#### React / Vue (Vite)

```bash
npm run build
```

#### Vanilla

No build step needed if using a static `www/` directory.

### Step 6: Add Native Platforms

Ask the user which platforms to add:

> Which platforms do you want to add? (android/ios/both)

#### Add Android

```bash
npm install @capacitor/android@9
npx cap add android
```

This creates the `android/` directory with a native Android project.

#### Add iOS

```bash
npm install @capacitor/ios@9
npx cap add ios
```

The platform packages must have the same major version as `@capacitor/core` in `package.json`. Always name the version here too. Use `@8` only for a Capacitor 8 app.

This creates the `ios/` directory with a native iOS project. Since Capacitor 8, the CLI uses Swift Package Manager (SPM) for iOS dependency management by default. Use SPM. Only if the user explicitly asks for CocoaPods, run `npx cap add ios --packagemanager CocoaPods` instead.

In a Capacitor 9 app with SPM, Xcode builds Capacitor from the folder `node_modules/@capacitor/ios`. So `npm install` and then `npx cap sync ios` must run before Xcode resolves the packages. A CI pipeline that builds the iOS app needs both commands before `xcodebuild`.

### Step 7: Sync the Project

Sync the web assets and native dependencies:

```bash
npx cap sync
```

This copies the built web assets into each native platform project and installs native dependencies (Gradle for Android, SPM for iOS).

### Step 8: Run the App

Run the app on a connected device or emulator/simulator. List the available targets first, then pass the ID of one target. Without `--target` the CLI asks for a device in the terminal when more than one is available.

#### Android

```bash
npx cap run android --list
npx cap run android --target <android-target-id>
```

#### iOS

```bash
npx cap run ios --list
npx cap run ios --target <ios-target-id>
```

If the list is empty, ask the user to start an emulator or simulator, or to connect a device.

### Step 9: Post-Creation Options

After the app is running, ask the user:

> Do you want to set up Live Updates for over-the-air updates? (yes/no)

If **yes**, refer the user to the **`capawesome-cloud`** skill for live update setup.

Then ask:

> Do you want to set up CI/CD for native builds and app store publishing? (yes/no)

If **yes**, refer the user to the **`capawesome-cloud`** skill for CI/CD setup.

If official `@capacitor/*` plugins are installed later, name the version too, for example `npm install @capacitor/app@9`. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for a Capacitor 8 app. Some official plugins have an own version number that differs from the Capacitor major. The `capacitor-plugins` skill names the version of each plugin. Do not use the `latest` tag and do not leave the version out.

## Error Handling

- **`npx cap init` fails with "Cannot run init for a project using a non-JSON configuration file"**: A `capacitor.config.ts` file already exists. The project is already a Capacitor project. Edit the existing config file, or delete it if re-initialization is intended.
- **`npx cap add` fails with "platform already exists"**: The `android/` or `ios/` directory already exists. Remove the directory first: `rm -rf android` or `rm -rf ios`, then re-run `npx cap add`.
- **`npx cap sync` fails with "could not find the web assets directory"**: The web app has not been built yet, or the `webDir` in the Capacitor config file points to a non-existent directory. Run the web app build command first (e.g., `npm run build`, `npx ng build`).
- **A command fails because Node.js is too old**: Capacitor 9 requires Node.js 24 or later. Capacitor 8 requires Node.js 22 or later. Check with `node --version`.
- **`npm ls @capacitor/core` shows a version that does not start with `9.`**: A package was installed without the version `9`. Install it again with the version, for example `npm install @capacitor/core@9`, and do the same for `@capacitor/cli`, `@capacitor/android` and `@capacitor/ios`. For a Capacitor 8 app the version is `8`.
- **iOS build fails with "no such module"**: Run `npm install`, then `npx cap sync ios` to ensure SPM dependencies are resolved. In a Capacitor 9 app the iOS project builds Capacitor from `node_modules/@capacitor/ios`, so both commands must run before the build.
- **Android build fails with SDK errors**: Verify that Android SDK is installed and `ANDROID_HOME` or `ANDROID_SDK_ROOT` environment variable is set. Open Android Studio SDK Manager to install missing SDK versions.
- **`index.html` missing `<head>` tag**: Capacitor plugins inject scripts into the `<head>` tag. Ensure the `index.html` in the web asset directory contains a `<head>` element.
- **A build fails or a feature is missing after `npm install` with npm 12**: npm 12 does not run the install scripts of dependencies until they are approved. Run `npx cap doctor` (Capacitor CLI 8.6.0 or later) to list the blocked packages. Approve each one with `npm install-scripts approve <package>`, then run `npm rebuild`.

## Related Skills

- **`ionic-app-creation`** — Create a new Ionic app with UI components and theming instead of a plain Capacitor app.
- **`capacitor-app-development`** — General Capacitor app development guidance after app creation.
- **`capacitor-angular`** — Angular-specific patterns and best practices for Capacitor apps.
- **`capacitor-react`** — React-specific patterns and best practices for Capacitor apps.
- **`capacitor-vue`** — Vue-specific patterns and best practices for Capacitor apps.
- **`capacitor-plugins`** — Install and configure Capacitor plugins after app creation.
- **`capawesome-cloud`** — Set up live updates, native builds, and CI/CD for the app.
