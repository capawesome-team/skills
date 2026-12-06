# Firebase Plugins After the Move to Swift Package Manager

Step 9 of `SKILL.md` sends the agent here when Step 2 recorded a `@capacitor-firebase/*` plugin. Read two major versions from `package.json`: the one of `@capacitor/core` and the one of the `@capacitor-firebase/*` plugins. Then pick the section:

| `@capacitor/core` | `@capacitor-firebase/*` | Section |
| ----------------- | ----------------------- | ------- |
| 9 | 9 | "Version 9" |
| 9 | 8 | "Version 8 in a Capacitor 9 Project", then "Version 9" |
| 8 | 8 | "Version 8" |

The settings go into the Capacitor configuration file (`capacitor.config.ts` or `capacitor.config.json`). Run `npx cap sync ios` again after every change to it.

If `@capacitor-firebase/crashlytics` is installed, also apply the section "Crashlytics: Add the dSYM Upload Again". It holds for every plugin version.

## Version 8 in a Capacitor 9 Project

Check this case first. It is the state of an app that was upgraded to Capacitor 9 while it still used CocoaPods. Version 9 of the plugins has no CocoaPods support, so the app stayed on version 8.

Version 8 of the plugins is the version for Capacitor 8. Never apply the section "Version 8" in a Capacitor 9 project. It adds one `symlink` entry for every Firebase plugin, and with Capacitor CLI 9.0.0 such an entry stops the iOS build.

Update all `@capacitor-firebase/*` plugins to version 9 now. The project uses Swift Package Manager at this point, so version 9 works. Put every Firebase plugin that Step 2 recorded into one command, because all of them need the same major version. If `package.json` lists the `firebase` package, add `firebase@13`:

```bash
npm install @capacitor-firebase/app@9 @capacitor-firebase/messaging@9 firebase@13
```

The rules for these versions are in the file `references/firebase-sdk-setup.md` of the `capacitor-plugins` skill, section "Plugin version".

Version 9 has breaking changes. The file `BREAKING.md` of each package lists them, for example https://github.com/capawesome-team/capacitor-firebase/blob/main/packages/messaging/BREAKING.md. Read it for every updated plugin and tell the user which changes touch the app. Then run `npx cap sync ios` and go on with "Version 9".

## Version 9

Capacitor 9, Swift Package Manager only.

- `pod 'CapacitorFirebaseAnalytics/AnalyticsWithoutAdIdSupport'` becomes the package trait `AnalyticsWithoutAdIdSupport`. Package traits need `swiftToolsVersion` `'6.1'`. The pod `CapacitorFirebaseAnalytics/Analytics` needs no replacement.
- `pod 'CapacitorFirebaseAuthentication/Google'` and `pod 'CapacitorFirebaseAuthentication/Facebook'` become the package traits `Google` and `Facebook` of `@capacitor-firebase/authentication`. In version 9 these two SDKs are not included without the trait.
- `@capacitor-firebase/app-check` needs `symlink: true` under `packageOptions`. `@capacitor-firebase/app` needs it too when `@capacitor/app` is installed. The option needs Capacitor CLI 9.1.0 or later. Read the installed version from `version` in `node_modules/@capacitor/cli/package.json`.
- No other Firebase plugin gets a `symlink` entry. With Capacitor CLI 9.0.0 such an entry stops the iOS build.

In `capacitor.config.ts`, with only the entries that the project needs. Leave out `swiftToolsVersion` and `packageTraits` when no trait is needed. If the `experimental.ios.spm` object already exists, add only the missing entries to it:

```diff
 const config: CapacitorConfig = {
+  experimental: {
+    ios: {
+      spm: {
+        swiftToolsVersion: '6.1',
+        packageTraits: {
+          '@capacitor-firebase/analytics': ['AnalyticsWithoutAdIdSupport'],
+        },
+        packageOptions: {
+          '@capacitor-firebase/app-check': {
+            symlink: true,
+          },
+        },
+      },
+    },
+  },
 };
```

## Version 8

Capacitor 8 only. The plugins ask for other settings under SPM, for example one `symlink` entry per Firebase plugin. Follow the file `references/firebase-sdk-setup.md` of the `capacitor-plugins` skill and the reference file of each plugin there.

## Crashlytics: Add the dSYM Upload Again

The dSYM upload of Crashlytics is a Run Script build phase in the Xcode project. The old `project.pbxproj` is not restored, so the new project does not have this phase. Section 4 of `references/xcode-project.md` lists the Run Script phases of the old project. It does not carry this phase over, because its old script uses a path of CocoaPods.

Tell the user that the upload must be set up again in Xcode. Follow the section "dSYM upload" in the file `references/firebase-crashlytics.md` of the `capacitor-plugins` skill:

- Use the script and the input files for Swift Package Manager from that section. The old script with `${PODS_ROOT}` no longer works.
- Set the build setting **Debug Information Format** as that section says. The new project has the values of the scaffold again.

Until this is done, new crash reports of the iOS app are not readable.
