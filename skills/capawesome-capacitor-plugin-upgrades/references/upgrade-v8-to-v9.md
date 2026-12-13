# Upgrade 8 → 9: Changes That Hit Many Plugins

The steps that hold for every plugin of the four scopes when an app moves from Capacitor 8 to Capacitor 9. `SKILL.md` names the section for each step. The breaking changes of a single plugin are in the files `upgrade-v8-to-v9-capawesome.md`, `upgrade-v8-to-v9-premium.md`, `upgrade-v8-to-v9-firebase.md` and `upgrade-v8-to-v9-mlkit.md`.

## Contents

- [What the new versions need](#what-the-new-versions-need)
- [CocoaPods](#cocoapods)
- [Install the new versions](#install-the-new-versions)
- [Removed Gradle variables](#removed-gradle-variables)
- [Error codes](#error-codes)
- [R8 rules](#r8-rules)
- [Deprecated names](#deprecated-names)

## What the new versions need

- **Capacitor 9.** Every plugin of the four scopes needs `@capacitor/core` 9.0.0 or later in its new version. The new versions cannot be used in a Capacitor 8 app.
- **Android 8.0 (API level 26) and iOS 16.0** as the minimum versions. The Capacitor 9 upgrade of the app already sets both. A plugin that needs more says so in its block.
- **A new version number for each plugin.** `plugin-versions.md` has the list. Most plugins move to version 9. A plugin with a version below 1.0.0 moves to its next minor version, for example from `0.5` to `0.6`. Some plugins move from `0.1` straight to `9`. A version range in `package.json` never picks up these versions by itself, so every plugin needs the install command below.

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

**If the project uses CocoaPods and one of the plugins of the table is installed:**

1. Note every line of `ios/App/Podfile` that names a pod of such a plugin with a subspec, for example `pod 'CapacitorFirebaseAuthentication/Google'`. The block of the plugin says which package trait replaces it. The move removes the `Podfile`, so run this in Step 3 of `SKILL.md` and keep the output:

   ```bash
   grep -nE "CapacitorFirebaseAnalytics/|CapacitorFirebaseAuthentication/|CapawesomeTeamCapacitorSqlite/" ios/App/Podfile
   ```
2. Install the new versions first (next section). Do not move the project before that.
3. Then move the iOS project to Swift Package Manager with the `capacitor-app-spm-migration` skill, as the second part of Step 4 of `SKILL.md` says.
4. Set the package traits when Step 6 of `SKILL.md` reaches the block of the plugin.

**Capacitor ML Kit plugins in the same app.** The Capacitor ML Kit plugins keep their CocoaPods support, and CocoaPods stays the supported way to use them on iOS. Their version 9 also works in a project with Swift Package Manager, as an experimental feature: the plugin then loads ML Kit from an unofficial community package, which is not from Google and not from the authors of the plugin. An app that has both a Capacitor Firebase plugin in version 9 and a Capacitor ML Kit plugin must use Swift Package Manager, so it uses this experimental way. Tell the user this before the move to Swift Package Manager. Version 8 of the Capacitor ML Kit plugins does not support Swift Package Manager at all, so these plugins must be on version 9 before the move. This is why the install comes first. After the move, some ML Kit plugins need a resource bundle in the app. `upgrade-v8-to-v9-mlkit.md` has the details.

## Install the new versions

Build **one** `npm install` command with every plugin that Step 2 of `SKILL.md` marked for the upgrade.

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

Version 13 of `firebase` needs Node.js 24.12 or later. Check with `node --version` before the install. If Node.js is older, stop and tell the user.

After the install, check that `package.json` holds the new ranges:

```bash
grep -nE '"@(capawesome|capawesome-team|capacitor-firebase|capacitor-mlkit)/' package.json
```

## Removed Gradle variables

Many plugins no longer read the version of a native SDK from the `android/variables.gradle` file of the app. The plugin now sets the version itself. The block of each plugin names its variables.

A variable that the plugin no longer reads does no harm. The plugin ignores it. Remove it to keep the file true:

1. For each variable that a block names, search the Android project:

   ```bash
   grep -rn "<variable>" android --include="*.gradle" --include="*.kts" --include="*.properties"
   ```

2. Search the other plugins of the app. They can read the same variable. For example, `@capacitor/geolocation` reads `playServicesLocationVersion`:

   ```bash
   grep -rl "<variable>" node_modules --include="build.gradle"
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

After the upgrade, build and test one Android release build. A missing rule only shows in a release build:

```bash
(cd android && ./gradlew assembleRelease)
```

If the release build is not set up for signing, tell the user to test a release build in their normal release process.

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
