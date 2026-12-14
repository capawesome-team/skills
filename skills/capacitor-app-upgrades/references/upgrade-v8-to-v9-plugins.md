# Upgrade 8 → 9: Capawesome, Firebase and ML Kit Plugins

This file upgrades the plugins of four npm scopes in an app from their version for Capacitor 8 to their version for Capacitor 9. It is not part of the official Capacitor upgrade guide, which is in `upgrade-v8-to-v9.md`.

| Scope | Plugins | Breaking changes per plugin |
| --- | --- | --- |
| `@capawesome/*` | Capawesome plugins | `upgrade-v8-to-v9-plugins-capawesome.md` |
| `@capawesome-team/*` | Premium SDKs and some Capawesome plugins | `upgrade-v8-to-v9-plugins-premium.md`. If the package is neither in its Contents list nor in the list at its end, `upgrade-v8-to-v9-plugins-capawesome.md`. |
| `@capacitor-firebase/*` | Capacitor Firebase plugins | `upgrade-v8-to-v9-plugins-firebase.md` |
| `@capacitor-mlkit/*` | Capacitor ML Kit plugins | `upgrade-v8-to-v9-plugins-mlkit.md` |

`SKILL.md` uses this file twice. Step 2 runs "Checks before the first change". Step 4 runs "Procedure". The other sections are read from the procedure and from the blocks of the plugins.

## Contents

- [Checks before the first change](#checks-before-the-first-change)
- [Procedure](#procedure)
- [What the new versions need](#what-the-new-versions-need)
- [CocoaPods](#cocoapods)
- [Removed Gradle variables](#removed-gradle-variables)
- [Error codes](#error-codes)
- [R8 rules](#r8-rules)
- [Deprecated names](#deprecated-names)
- [Error handling](#error-handling)

## Checks before the first change

Do these checks before any file of the project changes. Do all four and tell the user every blocker at once. Each one can end the upgrade, and a stop in the middle would leave the app on Capacitor 9 with plugins that do not fit it.

**1. Node.js.** If `package.json` names the `firebase` package and a `@capacitor-firebase/*` plugin, the upgrade installs version 13 of `firebase`, which needs Node.js 24.12 or later. Run `node --version`. If Node.js is older, stop and tell the user.

**2. The iOS package manager.** Skip this check if the folder `ios/` does not exist. Read the section "CocoaPods" of this file. If the file `ios/App/Podfile` exists and `package.json` names a plugin of the table in that section, the app cannot be upgraded as it is. The version of such a plugin for Capacitor 9 supports Swift Package Manager only. Stop here and tell the user:

- The iOS project must move from CocoaPods to Swift Package Manager first, as a step of its own. The `capacitor-app-spm-migration` skill does that. After the move and its commit, run this skill again. If the app is on Capacitor 8 and `ios/App/App/Info.plist` has no key `UIApplicationSceneManifest`, apply `upgrade-v8-to-v8-5.md` before the move. Xcode 27 does not build an app without that change, so the move could not check its result.
- If `package.json` also names a `@capacitor-mlkit/*` plugin, what the section "CocoaPods" says about Capacitor ML Kit plugins.
- If the user does not want to leave CocoaPods, these plugins have no version for Capacitor 9. The app then cannot move to Capacitor 9 with them. It keeps its current versions, or the user removes these plugins.

Never start the upgrade to Capacitor 9 in a CocoaPods project that has one of these plugins.

**3. Premium SDKs.** If `package.json` names a Premium SDK, the npm registry and the license key must be set up on this computer, as for the first install. `references/premium-sdk-setup.md` of the `capacitor-plugins` skill has the check. Run it now.

**4. Old plugin versions.** Do Part 1 of the procedure now, without a change. If it finds a plugin with a range older than its version for Capacitor 8, tell the user what Part 1 says about it.

## Procedure

Run every command from the project root.

### Part 1: List the plugins

```bash
grep -nE '"@(capawesome|capawesome-team|capacitor-firebase|capacitor-mlkit)/' package.json
```

Each line is one package with its installed version range. Read `plugin-versions.md`. Sort each package into one of these groups. Read a range without its leading `^` or `~`, so `^8.1.0` starts with `8`. For another kind of range, for example `*` or `latest`, read the installed version with `npm ls <package>` and sort by it:

| The package | What to do |
| --- | --- |
| Is not in `plugin-versions.md`, for example `@capawesome/cli` | Not a plugin of this file. Leave it as it is. |
| Has a version that starts with `file:`, `link:` or `workspace:` | A local package, for example the plugin of an example app. Leave it as it is. |
| Has a range that starts with the value of the column "Capacitor 9" | Up to date. Leave it out of Part 2. Apply Parts 3 and 4 to it only if the user is not sure that its breaking changes were applied, or if it was raised without them: by rule 1 of Step 3 in `SKILL.md`, or by the `capacitor-app-spm-migration` skill. |
| Has a range that starts with the value of the column "Capacitor 8" | Upgrade it. This is the case that this file covers. |
| Has an older range | This file has the breaking changes from the version for Capacitor 8 on. Tell the user. Then open the `BREAKING.md` file of the plugin (see below). Apply its sections for the versions after the installed one, up to the version of the column "Capacitor 8". For example, for an installed `^7.0.0` and the column value `8`, apply only the section `## Version 8.x.x`. Then upgrade the plugin like one of the row above. If the file cannot be read, ask the user whether to go on without it. |

The `BREAKING.md` file of a plugin. `<name>` is the package name after the scope, without the prefix `capacitor-`:

| Scope | `BREAKING.md` |
| --- | --- |
| `@capawesome/*`, `@capawesome-team/*` | `https://github.com/capawesome-team/capacitor-plugins/blob/main/packages/<name>/BREAKING.md` |
| `@capacitor-firebase/*` | `https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/<name>/BREAKING.md` |
| `@capacitor-mlkit/*` | `https://github.com/capawesome-team/capacitor-mlkit/blob/main/packages/<name>/BREAKING.md` |

**If the user asked for certain plugins only**, upgrade only those. If one of them is a `@capacitor-firebase/*` plugin, upgrade all `@capacitor-firebase/*` plugins, because they must be on the same major version. Name the other plugins with an old version to the user.

If no package is left for Part 2 and no package needs Parts 3 and 4, tell the user and end the procedure.

Then open the file of each scope that the app uses (see the table at the top). In each file, read the intro and the Contents list, then only the blocks of the plugins to upgrade. A plugin in the list "Plugins without a breaking change of their own" at the end of a file has no block. It only needs the new version.

### Part 2: Install the new versions

Build **one** `npm install` command with every plugin to upgrade.

1. For each plugin, take the value of the column "Capacitor 9" in `plugin-versions.md` and write it after an `@`.
2. Add the packages that a plugin needs next to it. The block of the plugin names them in an entry such as "Peer Dependencies". The two that many apps have:

   | Installed plugin | Add to the command | Condition |
   | --- | --- | --- |
   | Any `@capacitor-firebase/*` plugin | `firebase@13` | `package.json` names `firebase`, or the block of the plugin says that the plugin now needs it |
   | `@capawesome/capacitor-formbricks` | `@formbricks/js@5` | `package.json` names `@formbricks/js` |

3. Keep all `@capacitor-firebase/*` plugins of the app on the same major version. Put all of them into the command.

Example for an app with four plugins:

```bash
npm install @capawesome/capacitor-live-update@9 @capawesome-team/capacitor-sqlite@0.6 @capacitor-firebase/app@9 @capacitor-firebase/messaging@9 firebase@13
```

Do not use `--force` or `--legacy-peer-deps` without the user's consent. Do not run `npx cap sync` yet. Step 5 of `SKILL.md` runs it after all changes.

After the install, check that `package.json` holds the new ranges:

```bash
grep -nE '"@(capawesome|capawesome-team|capacitor-firebase|capacitor-mlkit)/' package.json
```

### Part 3: Apply the changes that hit many plugins

Apply these sections of this file, in this order:

1. "Removed Gradle variables"
2. "Error codes"
3. "R8 rules"
4. "Deprecated names"

The blocks of the plugins name the data for each section, for example the variables that a plugin no longer reads.

### Part 4: Apply the breaking changes per plugin

Work through the block of each plugin to upgrade, one plugin after another.

For each entry of a block:

1. If the entry has a search command, run it. No hit means the app does not use the changed name. Go to the next entry, unless the entry says what to do without a hit. Some entries check that something exists, for example a key in `ios/App/App/Info.plist`.
2. For each hit, apply the change that the entry shows. Check each hit against the plugin: a common word such as `duration` can belong to other code.
3. If the entry describes a change of behavior without a rename, do not change code by guess. Add the entry to a list named "test by hand". Step 5 of `SKILL.md` shows the list to the user.

Three rules hold for every entry:

- **Merge changes of the Capacitor configuration.** Some entries add a key under `experimental.ios.spm` in `capacitor.config.json` or `capacitor.config.ts`, for example `packageTraits`, `packageOptions` or `swiftToolsVersion`. If the key already exists, add only the line of the plugin to it. Never add a second key with the same name, because only one of them would count. Skip a line that is already there. If `swiftToolsVersion` already has a higher value than the entry asks for, keep it.
- **The old `Podfile`.** Some entries ask which pods of the plugin the `Podfile` of the app named. A project that moved to Swift Package Manager no longer has that file. Read its last version from git. If `git ls-files --error-unmatch ios/App/Podfile` succeeds, git still tracks the file, because the move is not committed yet. Then read it with `git show HEAD:ios/App/Podfile`. Otherwise the first command below prints the commit that removed the file. Put it into the second command:

  ```bash
  git log -1 --format=%H -- ios/App/Podfile
  git show <commit>^:ios/App/Podfile | grep -nE "CapacitorFirebaseAnalytics/|CapacitorFirebaseAuthentication/|CapawesomeTeamCapacitorSqlite/"
  ```

  If the first command prints nothing, git never had the file. Then follow what the entry says for this case, or ask the user.
- **Only installed plugins.** Never apply an entry of a plugin that the app does not have.

## What the new versions need

- **Capacitor 9.** Every plugin of the four scopes needs `@capacitor/core` 9.0.0 or later in its new version. The new versions cannot be used in a Capacitor 8 app.
- **Android 8.0 (API level 26) and iOS 16.0** as the minimum versions. The Capacitor 9 upgrade of the app already sets both. A plugin that needs more says so in its block.
- **A new version number for each plugin.** `plugin-versions.md` has the list. Most plugins move to version 9. A plugin with a version below 1.0.0 moves to its next minor version, for example from `0.5` to `0.6`. Some plugins move from `0.1` straight to `9`. A version range in `package.json` never picks up these versions by itself, so every plugin needs the install command of Part 2.

## CocoaPods

The new version of these plugins supports Swift Package Manager only, because new versions of their native SDKs are no longer published to CocoaPods:

| Scope | Plugins |
| --- | --- |
| `@capawesome/*` | `capacitor-crisp`, `capacitor-formbricks`, `capacitor-intercom`, `capacitor-maplibre`, `capacitor-posthog`, `capacitor-singular`, `capacitor-superwall` |
| `@capawesome-team/*` | `capacitor-oauth`, `capacitor-sqlite` |
| `@capacitor-firebase/*` | All plugins: `analytics`, `app`, `app-check`, `authentication`, `crashlytics`, `firestore`, `functions`, `messaging`, `performance`, `remote-config`, `storage` |

Four more plugins never supported CocoaPods: `@capawesome/capacitor-ferrostar-navigation`, `@capawesome/capacitor-libsql`, `@capawesome/capacitor-nodejs` and `@capawesome/capacitor-realtimekit`.

All other plugins still support both CocoaPods and Swift Package Manager.

**Check.** The project uses CocoaPods if the file `ios/App/Podfile` exists. It uses Swift Package Manager if the file `ios/App/CapApp-SPM/Package.swift` exists.

**The move is a step of its own.** This upgrade never changes the package manager of the iOS project. A CocoaPods project with one of the plugins of the table moves to Swift Package Manager first, with the `capacitor-app-spm-migration` skill, before this upgrade starts. "Checks before the first change" stops the upgrade for such a project.

**Capacitor ML Kit plugins in the same app.** The Capacitor ML Kit plugins keep their CocoaPods support, and CocoaPods stays the supported way to use them on iOS. Their version 9 also works in a project with Swift Package Manager, as an experimental feature: the plugin then loads ML Kit from an unofficial community package, which is not from Google and not from the authors of the plugin. An app that has both a Capacitor Firebase plugin in version 9 and a Capacitor ML Kit plugin must use Swift Package Manager, so it uses this experimental way. Tell the user this before the move.

Version 8 of the Capacitor ML Kit plugins does not support Swift Package Manager at all. So between the move and the end of this upgrade, the ML Kit plugins are not part of the iOS app. The upgrade installs their version 9 and brings them back. Tell the user not to release the iOS app in between. After the upgrade, some ML Kit plugins need a resource bundle in the app. `upgrade-v8-to-v9-plugins-mlkit.md` has the details.

## Removed Gradle variables

Many plugins no longer read the version of a native SDK from the `android/variables.gradle` file of the app. The plugin now sets the version itself. The block of each plugin names its variables.

A variable that the plugin no longer reads does no harm. The plugin ignores it. Remove it to keep the file true:

1. For each variable that a block names, search the Android project:

   ```bash
   grep -rn "<variable>" android --include="*.gradle" --include="*.kts" --include="*.properties"
   ```

2. Search the other plugins of the app. They can read the same variable. For example, `@capacitor/geolocation` reads `playServicesLocationVersion`:

   ```bash
   grep -Rl "<variable>" node_modules --include="build.gradle"
   ```

3. If the only hit of both searches is the line in `android/variables.gradle` that sets the variable, remove that line.
4. If another file of the app reads the variable, for example `android/app/build.gradle`, or a plugin other than the one that dropped it, keep the line. Something else still uses it.

**A renamed variable is different.** If a block says that a variable was replaced by another one, rename it in `android/variables.gradle`. Some blocks say that the build fails while the old name is set.

**If the app needs another version of a native SDK** than the plugin sets, add a constraint to `android/app/build.gradle`. Only do this if the variable held a version that the user chose on purpose. Ask the user.

```groovy
dependencies {
    constraints {
        implementation('<group>:<artifact>') {
            version {
                strictly '<version>'
            }
        }
    }
}
```

The block of the plugin names `<group>:<artifact>` next to each variable.

**Variables of platform libraries stay.** A plugin still reads the variables of AndroidX libraries, for example `androidxCameraCoreVersion`. Only their default value is newer. An app that sets such a variable keeps its own value. If a build fails in such a library after the upgrade, remove the old value from `android/variables.gradle`, so that the plugin uses its new default.

**The Kotlin version variable.** Plugins no longer read `kotlin_version` or `kotlinVersion`, because the Android Gradle Plugin 9 compiles Kotlin itself. Keep the variable only if the app itself uses it.

## Error codes

The plugins now use two error codes in the same way on every platform:

| Code | Meaning |
| --- | --- |
| `UNAVAILABLE` | The method exists on this platform, but it cannot work on this device. Examples: no NFC hardware, no camera, an operating system version that is too old, a browser without the API. |
| `UNIMPLEMENTED` | The method does not exist on this platform at all. Example: an Android only method that is called on iOS. |

What this changes for an app:

1. **Some methods reject with one of these codes where they had another code before**, for example `NOT_SUPPORTED`. The block of the plugin names the method, the platform and the old code. Its search command finds the old code in the app.
2. **Some methods reject where they resolved before.** A call with `await` and without a `catch` then throws on such a device, and the code after it no longer runs. The block names these methods.
3. **`isAvailable()` no longer rejects.** It exists on every platform and resolves with `false` where the plugin cannot work.

Apply an entry of this kind as follows:

1. Run the search command of the entry. It finds the old code or the calls of the method.
2. Where the app compares the error code, compare with the new code. Read the code from `error.code`, never from the error message:

   ```diff
    try {
      await PdfAnnotator.open({ path });
    } catch (error) {
   -  if (error.code === ErrorCode.NotSupported) {
   +  if (error.code === 'UNAVAILABLE') {
        showNotSupportedMessage();
      }
    }
   ```

   Most plugins have no member for the two codes in their `ErrorCode` enum. Compare with the strings `'UNAVAILABLE'` and `'UNIMPLEMENTED'`, or with `ExceptionCode.Unavailable` and `ExceptionCode.Unimplemented` of `@capacitor/core`.
3. Where a method now rejects and the call has no error handling, do not add a `try` block by guess. If the plugin has `isAvailable()`, the clean way is to call it once and skip the feature where it returns `false`. Show the call to the user and ask how the app should behave on a device without the feature.
4. Where the app has a `catch` block that only exists because `isAvailable()` rejected, the block is no longer needed. Remove it only if it does nothing else.

Some plugins also changed the text of these two errors. An app that compares the error message must compare the code instead.

## R8 rules

The plugins now ship the R8 rules that they need. An app no longer has to add keep rules for them.

1. Search the rule files of the app:

   ```bash
   grep -rnE "io\.capawesome\.capacitorjs\.plugins|com\.google\.firebase\.components\.ComponentRegistrar" android/app --include="*.pro"
   ```

2. A rule such as `-keep class io.capawesome.capacitorjs.plugins.** { *; }` was added for these plugins. It does no harm, but it keeps more code than needed. Tell the user that the rule can be removed, and remove it if the user agrees.
3. A rule for `com.google.firebase.components.ComponentRegistrar` was added for ML Kit. The Capacitor ML Kit plugins and the Premium SDKs `capacitor-barcode-scanner`, `capacitor-document-scanner` and `capacitor-llm` now ship it. It can be removed only if the app uses ML Kit through one of these plugins and through nothing else. If you are not sure, keep it.
4. Leave every other rule as it is.

A missing rule only shows in a release build. Do not build now. Step 5 of `SKILL.md` builds a release after all changes.

## Deprecated names

These names still work in the new versions. The plugins mark them as deprecated. Change them only if the user wants it. Nothing breaks if they stay.

| Old | New | Where |
| --- | --- | --- |
| `available` in the result of `isAvailable()` | `isAvailable` | Every plugin whose `isAvailable()` returned `available` |
| `isSupported()` with the result field `isSupported` | `isAvailable()` with the result field `isAvailable` | `@capawesome/capacitor-badge`, `@capacitor-firebase/messaging` |
| `isSupported()` with the result field `supported` | `isAvailable()` with the result field `isAvailable` | `@capacitor-mlkit/barcode-scanning` |

The method and its result field change together. Change both at each hit, or the app reads a field that does not exist. On Android, `Badge.isSupported()` also sends the stored badge count to the launcher again, and `Badge.isAvailable()` does not. Tell the user this before the change in an app that uses the Badge plugin.

Search:

```bash
grep -rnwE "available|isSupported|supported" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

The search is wide on purpose, so that it also finds a destructured result such as `const { available } = await KeepAwake.isAvailable()`. Change only the hits that belong to a plugin of the table. Other code and other plugins use the same words.

## Error handling

- **`npm install` stops with `ERESOLVE`:** read the package that the message names. If it is `@capacitor/core`, the app is not on Capacitor 9. If it is a package that a plugin needs next to it, for example `firebase`, Part 2 names its version. Add it to the command. Do not use `--force` or `--legacy-peer-deps` without the user's consent.
- **`npm install` of a Premium SDK fails with `401`, `403` or "not found":** the registry or the license key is not set up. Use the table under "Install errors" in `references/premium-sdk-setup.md` of the `capacitor-plugins` skill. Never retry with another registry.
- **npm answers that a version does not exist:** every plugin of the four scopes has a version for Capacitor 9. Compare the version in the command with the column "Capacitor 9" in `plugin-versions.md`. If the plugin is a Premium SDK and the version is right, npm did not ask the Capawesome registry. Then use the table under "Install errors" in `references/premium-sdk-setup.md` of the `capacitor-plugins` skill. If the answer names a date, as in `No matching version found ... with a date before ...`, npm is set to refuse very new releases (`min-release-age`). Tell the user and ask how to go on. Never turn this check off yourself.
- **The Android build fails in the `build.gradle` file of a plugin:** the app may still set a variable that the plugin replaced. See "Removed Gradle variables" and the block of the plugin that the error names.
- **The iOS build cannot resolve the package graph:** two packages need versions of the same Swift package that do not fit. Read the block of each plugin that the message names. Some blocks name a native SDK major version that other packages must allow.
- **`npx cap sync` prints `<plugin> is built for Capacitor 8`:** the plugin is still on its old version. Check Part 2 for that plugin.
- **A method that worked before now rejects with `UNAVAILABLE` or `UNIMPLEMENTED`:** see "Error codes".
