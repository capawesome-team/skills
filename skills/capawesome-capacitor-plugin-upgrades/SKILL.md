---
name: capawesome-capacitor-plugin-upgrades
description: "Guides the agent through upgrading the Capawesome plugins, the Premium SDKs, the Capacitor Firebase plugins and the Capacitor ML Kit plugins of a Capacitor app to their version for a newer Capacitor major version. Supports the step from Capacitor 8 to 9. Covers the plugin version for each Capacitor version, Swift Package Manager requirements, removed Gradle variables, new error codes, and every breaking change per plugin with search patterns for the app code. Use after the app itself is on the new Capacitor version. Do not use for upgrading Capacitor itself (use capacitor-app-upgrades, which runs this skill at its end), for upgrading a plugin project (use capacitor-plugin-upgrades), for installing a new plugin (use capacitor-plugins), or for plugins of other vendors."
license: MIT
compatibility: "Requires Node.js and npm. Xcode on macOS is required for iOS and Android Studio with a matching JDK for Android. The minimum versions are those of the target Capacitor version."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capawesome-capacitor-plugin-upgrades
---

# Capawesome Capacitor Plugin Upgrade

Upgrade the plugins of these four npm scopes in a Capacitor app to their version for a newer Capacitor major version (8 → 9):

| Scope | Plugins |
| --- | --- |
| `@capawesome/*` | Capawesome plugins |
| `@capawesome-team/*` | Premium SDKs and some Capawesome plugins |
| `@capacitor-firebase/*` | Capacitor Firebase plugins |
| `@capacitor-mlkit/*` | Capacitor ML Kit plugins |

To upgrade a whole app, start with the `capacitor-app-upgrades` skill. It upgrades Capacitor first and then runs this skill.

## Prerequisites

1. A Capacitor **app**. For a plugin project, use `capacitor-plugin-upgrades`.
2. The app is on the target Capacitor version. Step 1 checks this.
3. For a Premium SDK: the npm registry and the license key are set up, as for the first install. `references/premium-sdk-setup.md` of the `capacitor-plugins` skill has the check.

## Procedures

### Step 1: Check the Starting Point

Read the version of `@capacitor/core` in `package.json`.

- If the major version is 9, go on. This also holds if the build at the end of `capacitor-app-upgrades` failed inside a plugin of the four scopes. This skill installs the plugin versions that fix such a build.
- If the major version is 8 or lower, stop. The plugin versions of this skill need Capacitor 9. Run the `capacitor-app-upgrades` skill with the target version 9 first. It comes back to this skill in its Step 3.

### Step 2: List the Plugins

```bash
grep -nE '"@(capawesome|capawesome-team|capacitor-firebase|capacitor-mlkit)/' package.json
```

Each line is one package with its installed version range. If the command prints nothing, tell the user that the app has no plugin of the four scopes and stop.

Read `references/plugin-versions.md`. Sort each package of the list into one of these groups:

| The package | What to do |
| --- | --- |
| Is not in `references/plugin-versions.md`, for example `@capawesome/cli` | Not a plugin of this skill. Leave it as it is. |
| Has a version that starts with `file:`, `link:` or `workspace:` | A local package, for example the plugin of an example app. Leave it as it is. |
| Has a range that starts with the value of the column "Capacitor 9" | Up to date. Leave it out of Step 4. Keep it in Steps 5 and 6 if the user is not sure that its breaking changes were applied. |
| Has a range that starts with the value of the column "Capacitor 8" | Upgrade it. This is the case that this skill covers. |
| Has an older range | This skill has the breaking changes from the Capacitor 8 version on. Tell the user. Then read the sections of the older versions in the `BREAKING.md` file of the plugin (see the table below) and apply them first. If that file cannot be read, ask the user whether to go on without it. |

The `BREAKING.md` file of a plugin, for versions that this skill does not cover. `<name>` is the package name after the scope, without the prefix `capacitor-`:

| Scope | `BREAKING.md` |
| --- | --- |
| `@capawesome/*`, `@capawesome-team/*` | `https://github.com/capawesome-team/capacitor-plugins/blob/main/packages/<name>/BREAKING.md` |
| `@capacitor-firebase/*` | `https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/<name>/BREAKING.md` |
| `@capacitor-mlkit/*` | `https://github.com/capawesome-team/capacitor-mlkit/blob/main/packages/<name>/BREAKING.md` |

Then find the block of each plugin to upgrade. The breaking changes from the Capacitor 8 version to the Capacitor 9 version are in one file per scope:

| Scope | File |
| --- | --- |
| `@capawesome/*` | `references/upgrade-v8-to-v9-capawesome.md` |
| `@capawesome-team/*` | `references/upgrade-v8-to-v9-premium.md`. If the package is neither in its Contents list nor in the list at its end, `references/upgrade-v8-to-v9-capawesome.md`. |
| `@capacitor-firebase/*` | `references/upgrade-v8-to-v9-firebase.md` |
| `@capacitor-mlkit/*` | `references/upgrade-v8-to-v9-mlkit.md` |

Open only the files of the scopes that the app uses. In each file, read the intro and the Contents list, then only the blocks of the installed plugins. A plugin in the list "Plugins without a breaking change of their own" at the end of a file has no block. It only needs the new version.

### Step 3: Check the iOS Package Manager

Skip this step if the folder `ios/` does not exist.

Read the section "CocoaPods" in `references/upgrade-v8-to-v9.md`. It lists the plugins whose new version supports Swift Package Manager only.

If the file `ios/App/Podfile` exists and one of these plugins is installed, the iOS project must move to Swift Package Manager. Do not move it yet. In this step:

1. Tell the user that the project must move, and what the section "CocoaPods" says about Capacitor ML Kit plugins if the app has one.
2. If the user does not want to leave CocoaPods, stop before any change. Such a plugin has no version for Capacitor 9 with CocoaPods. Do not install an older version of the plugin. It does not fit Capacitor 9.
3. Run the `grep` command of that section on `ios/App/Podfile` and keep its output. The move removes the file.

The move itself is the second part of Step 4.

### Step 4: Install the New Versions

Follow the section "Install the new versions" in `references/upgrade-v8-to-v9.md`. It builds one `npm install` command with every plugin to upgrade and the packages that some plugins need next to them.

Do not run `npx cap sync` yet. Step 7 runs it once.

**Only if Step 3 found that the iOS project must move to Swift Package Manager**, do the move now, after the install. The order matters: version 8 of the Capacitor ML Kit plugins has no support for Swift Package Manager, so these plugins must be on version 9 before the move.

1. The `capacitor-app-spm-migration` skill needs a clean working tree. Run `git status --short`. If it prints a line, tell the user that the changes so far must be committed first, and commit them after the user's yes.
2. Apply the `capacitor-app-spm-migration` skill. If that skill is not available, stop and tell the user to install the skill set with `npx skills add capawesome-team/skills`.
3. Come back to Step 5 of this skill.

### Step 5: Apply the Changes That Hit Many Plugins

Apply these sections of `references/upgrade-v8-to-v9.md`, in this order:

1. "Removed Gradle variables"
2. "Error codes"
3. "R8 rules"
4. "Deprecated names"

The blocks of the plugins name the data for each section, for example the variables that a plugin no longer reads.

### Step 6: Apply the Breaking Changes per Plugin

Work through the block of each installed plugin, one plugin after another, in the order of Step 2.

For each entry of a block:

1. If the entry has a search command, run it from the project root. No hit means the app does not use the changed name. Go to the next entry, unless the entry says what to do without a hit. Some entries check that something exists, for example a key in `ios/App/App/Info.plist`.
2. For each hit, apply the change that the entry shows. Check each hit against the plugin: a common word such as `duration` can belong to other code.
3. If the entry describes a change of behavior without a rename, do not change code by guess. Add the entry to a list named "test by hand" and show the list to the user in Step 7.

Two rules hold for every entry:

- **Merge changes of the Capacitor configuration.** Some entries add a key under `experimental.ios.spm` in `capacitor.config.json` or `capacitor.config.ts`, for example `packageTraits`, `packageOptions` or `swiftToolsVersion`. If the key already exists, add only the line of the plugin to it. Never add a second key with the same name, because only one of them would count. Skip a line that is already there. If `swiftToolsVersion` already has a higher value than the entry asks for, keep it.
- **Use the saved `Podfile` lines.** Some entries ask which pods of the plugin the old `ios/App/Podfile` named. If Step 4 moved the project to Swift Package Manager, that file is gone. Use the output that Step 3 kept. Ask the user only if there is no such output.

Never apply an entry of a plugin that the app does not have.

### Step 7: Sync and Verify

```bash
npx cap sync
```

Compile both platforms without a device. Run every command from the project root. Skip a platform whose folder (`android/` or `ios/`) does not exist.

```bash
(cd android && ./gradlew assembleDebug)
```

iOS, if the file `ios/App/CapApp-SPM/Package.swift` exists (Swift Package Manager):

```bash
xcodebuild -project ios/App/App.xcodeproj -scheme App -destination 'generic/platform=iOS Simulator' build
```

iOS, if the file `ios/App/Podfile` exists (CocoaPods):

```bash
xcodebuild -workspace ios/App/App.xcworkspace -scheme App -destination 'generic/platform=iOS Simulator' build
```

If the `capacitor-app-upgrades` skill runs this skill, these builds are also its final verification. It does not need to build a second time.

Run the type check or the web build of the app, for example `npm run build`. A renamed option or a removed method shows up there as a type error.

Then give the user:

1. The old and the new version of each plugin.
2. The list "test by hand" of Step 6.
3. The advice to test one Android release build, because the plugins now ship their own R8 rules.

## Error Handling

- **`npm install` stops with `ERESOLVE`:** read the package that the message names. If it is `@capacitor/core`, the app is not on Capacitor 9 (Step 1). If it is a package that a plugin needs next to it, for example `firebase`, the section "Install the new versions" names its version. Add it to the command. Never use `--force` or `--legacy-peer-deps`.
- **`npm install` of a Premium SDK fails with `401`, `403` or "not found":** the registry or the license key is not set up. Use the table under "Install errors" in `references/premium-sdk-setup.md` of the `capacitor-plugins` skill. Never retry with another registry.
- **npm answers that a version does not exist:** the plugin has no release for Capacitor 9 yet. Tell the user and leave that plugin on its version. Go on with the other plugins.
- **The Android build fails in the `build.gradle` file of a plugin:** the app may still set a variable that the plugin replaced. See "Removed Gradle variables" in `references/upgrade-v8-to-v9.md` and the block of the plugin that the error names.
- **The iOS build cannot resolve the package graph:** two packages need versions of the same Swift package that do not fit. Read the block of each plugin that the message names. Some blocks name a native SDK major version that other packages must allow.
- **`npx cap sync` prints `<plugin> is built for Capacitor 8`:** the plugin is still on its old version. Check Step 4 for that plugin.
- **A method that worked before now rejects with `UNAVAILABLE` or `UNIMPLEMENTED`:** see "Error codes" in `references/upgrade-v8-to-v9.md`.

## Related Skills

- **`capacitor-app-upgrades`**: Upgrades Capacitor itself and the official plugins in an app. It must run before this skill, and its Step 3 runs this skill.
- **`capacitor-app-spm-migration`**: Moves the iOS project from CocoaPods to Swift Package Manager. Step 3 calls it.
- **`capacitor-plugins`**: For installing a new plugin and for the setup of each plugin in its current version.
- **`capacitor-plugin-upgrades`**: For upgrading a Capacitor plugin project.
