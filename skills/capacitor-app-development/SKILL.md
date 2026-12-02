---
name: capacitor-app-development
description: "Guides the agent through general Capacitor app development topics. Covers core concepts (native bridge, plugins, web layer), Capacitor CLI usage, app configuration (capacitor.config.ts, splash screens, app icons, deep links), platform management (Android, iOS, Electron, Tauri, PWA), edge-to-edge and safe area handling with the SystemBars API, live reload setup, storage solutions, file handling, security best practices, CI/CD references, iOS package managers (SPM, CocoaPods), the UIScene lifecycle of Capacitor 8.5, and troubleshooting for Android and iOS. Do not use for creating new Capacitor apps, Capacitor plugin APIs, creating Capacitor plugins, in-app purchases, upgrading Capacitor versions, Cordova or PhoneGap migration, or framework-specific patterns (Angular, React, Vue)."
license: MIT
compatibility: "Requires Node.js and npm. Xcode on macOS is required for iOS and Android Studio for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-app-development
---

# Capacitor App Development

General guidance for developing cross-platform apps with Capacitor, covering core concepts, CLI usage, app configuration, platform management, and troubleshooting.

## Prerequisites

1. **Capacitor 6, 7, or 8** app already created and initialized. Capacitor 9 is not covered by this skill yet.
2. Node.js and npm installed. The tool versions depend on the Capacitor version:

   | Capacitor | Node.js | Xcode | Android Studio | JDK | iOS deployment target | Android `minSdkVersion` |
   | --------- | ------- | ----- | -------------- | --- | --------------------- | ----------------------- |
   | 6 | 18+ | 15.0+ | Hedgehog 2023.1.1+ | 17 | 13.0 | 22 |
   | 7 | 20+ | 16.0+ | Ladybug 2024.2.1+ | 21 | 14.0 | 23 |
   | 8 | 22+ | 26.0+ | Otter 2025.2.1+ | 21 | 15.0 | 24 |

3. For **Android**: Android Studio installed.
4. For **iOS**: Xcode installed on macOS. Xcode 27 requires the UIScene lifecycle, which Capacitor adopts in version 8.5 (see `references/troubleshooting-ios.md`).

## Agent Behavior

- **Auto-detect before asking.** Inspect the project for platforms (`android/`, `ios/`, `electron/`, `src-tauri/`), framework (`vite.config.ts`, `angular.json`, `webpack.config.js`, `next.config.js`), Capacitor version (`@capacitor/core` in `package.json`), and iOS dependency manager (`ios/App/Podfile` for CocoaPods, `ios/App/CapApp-SPM/Package.swift` for SPM).
- **Route to the right reference file.** Use the topic index below to identify the correct reference file and read it before providing guidance.
- **One topic at a time.** Address the user's specific question. Do not provide a general overview unless explicitly requested.
- **Prefer actionable instructions.** Provide exact file paths, commands, and diff blocks rather than conceptual explanations.
- **Match the Capacitor version.** Many values differ per major version. Use the values for the version detected in the project, never the newest ones by default.
- **Pin official packages.** The npm tag `latest` of the official Capacitor packages no longer fits a Capacitor 8 project, so always pin the version. Install an official `@capacitor/*` package with the major version of `@capacitor/core` in `package.json`, for example `npm install @capacitor/app@8`. A few official plugins count their versions in another way. The reference files of the `capacitor-plugins` skill name the version to install.

## MCP Servers

Two hosted MCP servers serve the current documentation, so both are always ahead of the guidance bundled with this skill:

- The **[Capacitor MCP server](https://capawesome.io/docs/ai/mcp/capacitor/)** (unofficial) covers Capacitor itself: the CLI, the `capacitor.config` file, the native Android and iOS projects, and the official plugin APIs.
- The **[Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome/)** covers the Capawesome plugins, the Capawesome CLI, and Capawesome Cloud.

If the MCP tools are available, call `search_docs` on the server that owns the topic and read the matching page with `get_doc_page` before applying the guidance below. Pass the `version` that matches the major version of `@capacitor/core`. Where the documentation and this skill disagree, follow the documentation. If the tools are not available, continue with this skill. See the `capacitor-mcp` and `capawesome-mcp` skills for the setup.

## Procedures

### Step 1: Identify the Topic

Match the user's request to a topic from the index below. If the request spans multiple topics, address them sequentially.

If the request matches a topic covered by a **different skill**, redirect the user to that skill (see Related Skills at the bottom).

### Step 2: Analyze the Project

Auto-detect the following by reading project files:

1. **Capacitor version**: Read `@capacitor/core` version from `package.json`.
2. **Platforms**: Check which directories exist (`android/`, `ios/`, `electron/`, `src-tauri/`).
3. **Framework**: Check for build tool config files.
4. **Capacitor config format**: Check for `capacitor.config.ts` or `capacitor.config.json`.
5. **iOS dependency manager**: `ios/App/Podfile` means CocoaPods. `ios/App/CapApp-SPM/Package.swift` means SPM.

### Step 3: Read the Reference File and Apply Guidance

Read the reference file for the matched topic and apply the instructions to the user's project.

## Topic Index

| Topic | Reference |
| ----- | --------- |
| Core concepts (native bridge, how Capacitor works) | `references/core-concepts.md` |
| Capacitor platforms (Android, iOS, Electron, Tauri, PWA) | `references/platforms.md` |
| Capacitor CLI commands | `references/cli.md` |
| App configuration (`capacitor.config.ts`) | `references/app-configuration.md` |
| Splash screens and app icons | `references/splash-screens-and-icons.md` |
| Deep links and universal links | `references/deep-links.md` |
| Android edge-to-edge support and the SystemBars API | `references/edge-to-edge.md` |
| Safe area handling (CSS, Ionic, plugins) | `references/safe-area.md` |
| Live reload setup | `references/live-reload.md` |
| Storage solutions | `references/storage.md` |
| File handling best practices | `references/file-handling.md` |
| Security best practices | `references/security.md` |
| iOS package managers (SPM, CocoaPods) | `references/ios-package-managers.md` |
| CI/CD for Capacitor apps | `references/ci-cd.md` |
| Testing (unit and E2E) | `references/testing.md` |
| Cross-platform best practices | `references/cross-platform-best-practices.md` |
| Android troubleshooting | `references/troubleshooting-android.md` |
| iOS troubleshooting, including Xcode 27 and UIScene | `references/troubleshooting-ios.md` |

## Error Handling

- **`npx cap sync` fails**: Verify `@capacitor/core`, `@capacitor/cli`, `@capacitor/android` and `@capacitor/ios` are on the same version in `package.json`. On iOS with CocoaPods, run `cd ios/App && pod install`. Run `npx cap doctor` for a report.
- **A package does not work after `npm install` with npm 12**: npm 12 does not run the install scripts of dependencies until they are approved. With Capacitor CLI 8.6.0 or later, `npx cap doctor` lists the blocked packages. Approve each one with `npm install-scripts approve <package>`, then run `npm rebuild`.
- **Android build fails after configuration changes**: Clean the build with `cd android && ./gradlew clean`, then rebuild.
- **iOS build fails after configuration changes**: With CocoaPods, delete `ios/App/Pods` and run `cd ios/App && pod install`. With SPM, run `npx cap sync ios`. If the build still fails, ask the user to clean the build folder in Xcode (Product > Clean Build Folder).
- **Plugin not found at runtime**: Run `npx cap sync` after any plugin installation. Run `npx cap ls` and verify the plugin is listed for the platform.
- **Live reload not connecting**: Verify the device and development machine are on the same network. Check that the server URL in `capacitor.config` uses the correct LAN IP address.
- **Deep links not working**: Verify the site association file is accessible at `https://<domain>/.well-known/apple-app-site-association` (iOS) or `https://<domain>/.well-known/assetlinks.json` (Android). Verify the app is signed with the correct certificate.
- **Content is hidden behind the status bar or the navigation bar on Android**: See `references/edge-to-edge.md`.

## Related Skills

- **`capacitor-app-creation`** — Create a new Capacitor app.
- **`capacitor-angular`** — Angular-specific Capacitor development.
- **`capacitor-react`** — React-specific Capacitor development.
- **`capacitor-vue`** — Vue-specific Capacitor development.
- **`capacitor-plugins`**: Install and configure Capacitor plugins, including the Premium SDKs of Capawesome Cloud.
- **`capacitor-plugin-development`** — Create custom Capacitor plugins.
- **`capacitor-app-upgrades`** — Upgrade Capacitor to a newer major version.
- **`capacitor-app-spm-migration`**: Move an existing iOS project from CocoaPods to Swift Package Manager.
- **`capacitor-platforms`**: Add the Electron or Tauri desktop platform.
- **`capacitor-android-dex-optimization`** — Enable R8 and meet the Google Play DEX code optimization requirement.
- **`capacitor-push-notifications`**: Set up push notifications with Firebase Cloud Messaging.
- **`capacitor-in-app-purchases`** — Set up in-app purchases.
- **`capawesome-cloud`**: Cloud builds, live updates, app store publishing, and automations.
- **`capacitor-mcp`** — Connect an MCP client to the current Capacitor documentation.
- **`capawesome-mcp`**: Connect an MCP client to the Capawesome documentation and Capawesome Cloud.
