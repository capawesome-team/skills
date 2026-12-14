---
name: capacitor-app-spm-migration
description: "Guides the agent through migrating an existing Capacitor app project from CocoaPods to Swift Package Manager (SPM) for iOS dependency management. Converts the iOS project in place: keeps the `ios/` folder and the app's own `project.pbxproj`, removes the CocoaPods entries from it, adds the Swift Package Manager entries of the Capacitor template, creates the `CapApp-SPM` package folder, removes `Podfile`, `Podfile.lock`, `Pods` and `App.xcworkspace`, syncs the plugins, verifies the build from the command line, commits the result, and reverts the migration with git. Covers prerequisite checks, plugins without SPM support, hand-written pods and the settings of the Firebase plugins. Performs all migration steps manually and does not use the interactive `npx cap spm-migration-assistant` command. Do not use for Capacitor plugin projects, app projects already on SPM, app projects without an existing `ios/` folder, or non-Capacitor mobile frameworks."
license: MIT
compatibility: "Requires Node.js, npm and Xcode on macOS in the versions that the installed Capacitor major version needs (Capacitor 6: Node.js 18+ and Xcode 15+, Capacitor 9: Node.js 24+ and Xcode 27+). The project must be a git repository. Git is the way back."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-app-spm-migration
---

# Capacitor App: CocoaPods → SPM Migration

Migrate an existing Capacitor app project's iOS dependency management from CocoaPods to Swift Package Manager (SPM). The project is converted in place. The `ios/` folder and the app's own `ios/App/App.xcodeproj/project.pbxproj` stay. The skill removes what CocoaPods added and adds what Swift Package Manager needs. No file of the app is copied or created again. Only what the app keeps in `ios/App/App.xcworkspace` moves into the Xcode project, because the workspace is deleted. Git is the way back (see "Revert the Migration").

## Prerequisites

Capacitor 6 or later is required. Node.js and Xcode must match the installed Capacitor major version:

| Capacitor | Node.js | Xcode |
| --------- | ------- | ----- |
| 6         | 18+     | 15+   |
| 7         | 20+     | 16+   |
| 8         | 22+     | 26+   |
| 9         | 24+     | 27+   |

- The project is a Capacitor **app** (not a plugin) and uses CocoaPods (`ios/App/Podfile` exists).
- The project is a git repository, and git tracks the `ios/` folder. Step 1 checks this.
- The packages of the project are installed. The skill reads the iOS template of the installed Capacitor CLI in `node_modules/@capacitor/cli`.
- CocoaPods does not need to be installed. No step of the migration runs `pod`. Only the way back needs it.

Some plugins support Swift Package Manager only. Version 9 of the `@capacitor-firebase/*` plugins, the version for Capacitor 9, has no CocoaPods support, because Firebase no longer publishes its Apple SDKs to CocoaPods as of version 13. An app on CocoaPods must finish this migration before it can use them. Step 7 and `references/firebase-plugins.md` hold the settings these plugins need under SPM.

Other plugins support CocoaPods only. Version 8 and older of the ML Kit plugins (`@capacitor-mlkit/*`) are such plugins. An app that has one of them in such a version cannot move to Swift Package Manager. Step 1 checks this before anything is changed. Check 4 of Step 1 has the one exception. Version 9 of the ML Kit plugins, the version for Capacitor 9, supports Swift Package Manager as experimental. Google ships no Swift packages for ML Kit. With Swift Package Manager these plugins load ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugins, and it may stop working at any time. CocoaPods stays the supported way to use these plugins on iOS. An app that also uses version 9 of a `@capacitor-firebase/*` plugin has no other way than Swift Package Manager, because those plugins have no CocoaPods support. For an app with version 9 of the ML Kit plugins, the skill goes on with the migration and prints a warning in the final summary (Step 10).

## Procedures

### Step 1: Check the Project

Run every check of this step before the first change. If a check fails, stop. The project is unchanged then.

1. Verify the project is a Capacitor **app**, not a plugin. Confirm `package.json` lists `@capacitor/ios` in `dependencies` and the project root contains a `capacitor.config.*` file.
2. Verify the project uses CocoaPods and not SPM:

   ```bash
   ls ios/App/Podfile
   ls -d ios/App/CapApp-SPM
   ```

   The first command must print the path. The second command must fail with `No such file or directory`. If the second command prints the path, the project is already on SPM. The Capacitor CLI takes every project with this folder as a Swift Package Manager project. Stop and inform the user. If both commands print a path, an earlier migration was not finished. Stop and ask the user.

3. Read `@capacitor/core` version from `package.json` (`dependencies` or `devDependencies`). Confirm the major version is **6 or higher**. If lower, stop and direct the user to the `capacitor-app-upgrades` skill first.
4. Check `package.json` for ML Kit plugins:

   ```bash
   grep -n '"@capacitor-mlkit/' package.json
   ```

   - The command prints nothing: go on with check 5.
   - The command prints a line: read the installed version of every ML Kit plugin:

     ```bash
     grep -H -m1 '"version"' node_modules/@capacitor-mlkit/*/package.json
     ```

     If the command fails, the packages are not installed, or they are in the `node_modules` folder of a parent directory. Do the first part of check 6 first. Then run the command again with the folder that holds the packages.

     - **Every printed version is `9.0.0` or higher**: go on with check 5. Do not stop and do not ask the user. Version 9 of the ML Kit plugins supports Swift Package Manager as experimental. Remember that the app has ML Kit plugins. Step 10 prints a warning for them.
     - **A printed version is lower than `9.0.0`**: stop. Version 8 and older of the ML Kit plugins support only CocoaPods on iOS. One iOS project uses only one of the two, CocoaPods or SPM. Tell the user that the app cannot move to SPM with this version of the ML Kit plugins. Ask how to go on: stay on CocoaPods, update the ML Kit plugins to version 9 first, or do without the ML Kit plugins on iOS. Version 9 needs Capacitor 9. The `capacitor-app-upgrades` skill upgrades the app. If `package.json` also lists a `@capacitor-firebase/*` plugin, tell the user that version 8 or older of the ML Kit plugins and version 9 of the Firebase plugins cannot be in the same iOS project. Then the ways to go on are: stay on version 8 of the Firebase plugins with Capacitor 8, update the ML Kit plugins to version 9 first, do without the ML Kit plugins on iOS, or do without the Firebase plugins on iOS. Never start the move to SPM before the user has decided. One more way exists if the move is the first step of an upgrade to the plugin versions for Capacitor 9, for example because the `capacitor-app-upgrades` skill asked for it: go on with the ML Kit plugins on their old version. The Capacitor CLI leaves them out of the iOS app until that upgrade has installed their version 9. Tell the user this, and that the iOS app must not be released in between. Go on only after the user's yes. These plugins are called the waiting ML Kit plugins below. Check 6, Step 7, Step 8 and Step 10 each have an exception for them.

5. Verify that git can bring the project back:

   ```bash
   git status --porcelain
   git ls-files --error-unmatch ios/App/App.xcodeproj/project.pbxproj ios/App/Podfile
   ```

   The first command must print nothing. If it prints a line, ask the user to commit or stash the changes first. The second command must print both paths. If it fails, git does not track the iOS project and cannot bring it back. Stop and ask the user.

6. Verify that the packages are installed and that every plugin supports SPM:

   ```bash
   ls node_modules/@capacitor/cli/assets/ios-spm-template.tar.gz
   ```

   If the command fails, the packages can be in the `node_modules` folder of a parent directory, as in a monorepo. `node -p "require.resolve('@capacitor/cli/package.json')"` prints where the CLI is. Then use that folder in every command of this skill.

   If the `node` command fails too, the packages are not installed. Stop. NEVER run `npm install` between the checks. Ask the user first. After a yes, run `npm install` and start Step 1 again with check 1. The install can change `package-lock.json`, so check 5 must pass again.

   Then list every package of `package.json` that is not installed, and every Capacitor plugin with iOS code that has no `Package.swift`. The command looks for each package in the `node_modules` folder of the project and of every parent directory:

   ```bash
   node -e '
   const fs = require("fs");
   const path = require("path");
   const pkg = require("./package.json");
   const findPackageDir = (name) => {
     for (let dir = process.cwd(); ; dir = path.dirname(dir)) {
       const packageDir = path.join(dir, "node_modules", name);
       if (fs.existsSync(path.join(packageDir, "package.json"))) return packageDir;
       if (dir === path.dirname(dir)) return null;
     }
   };
   for (const name of Object.keys({ ...pkg.dependencies, ...pkg.devDependencies })) {
     const packageDir = findPackageDir(name);
     if (!packageDir) { console.log(name + ": not installed"); continue; }
     const manifest = JSON.parse(fs.readFileSync(path.join(packageDir, "package.json"), "utf8"));
     if (manifest.capacitor && manifest.capacitor.ios && !fs.existsSync(path.join(packageDir, "Package.swift"))) console.log(name + ": no Package.swift");
   }'
   ```

   The command must print nothing. If it prints a line, stop. The one exception is a line for a waiting ML Kit plugin of check 4. Go on for such a line.

   - `<package>: not installed` names a package that is in no `node_modules` folder. Go on as for packages that are not installed, see above.
   - `<package>: no Package.swift` names a plugin without SPM support. The Capacitor CLI leaves such a plugin out and at most prints a warning, so the app would build without it. Tell the user each printed name. The user must update the plugin to a version with SPM support, add SPM support to it with the `capacitor-plugin-spm-support` skill, or remove it.

7. Read whether the iOS template of the installed CLI has the file `debug.xcconfig`:

   ```bash
   tar -tzf node_modules/@capacitor/cli/assets/ios-spm-template.tar.gz | grep -x debug.xcconfig
   ```

   The command prints `debug.xcconfig` with Capacitor CLI 8 and with later versions of CLI 7. It prints nothing with CLI 9 and with CLI 6. Remember the result. Steps 3 and 4 need it.

8. Verify that the Xcode project file has the form that this skill expects. Read `references/xcode-project.md` and run its section 1.

### Step 2: Read the Podfile

Step 5 deletes `ios/App/Podfile`. Swift Package Manager does not read this file. But a line that the app added to it names something that needs a new home. Print the file:

```bash
cat ios/App/Podfile
```

These lines come from Capacitor. They need nothing:

- `require_relative '…/pods_helpers'`, `platform :ios, '…'`, `use_frameworks!`, `install! 'cocoapods', …` and the comments
- The block `def capacitor_pods … end`. The Capacitor CLI writes it.
- `target 'App' do`, `capacitor_pods`, `end`
- `post_install do |installer|`, `assertDeploymentTarget(installer)`, `end`

Every other line is a line of the app:

| Line of the app | What it needs |
| --------------- | ------------- |
| A `pod` line of a Capacitor plugin with a subspec, for example `pod 'CapacitorFirebaseAuthentication/Google', :path => '…'` | SPM has no subspecs. The plugin offers another setting for it. For a Firebase plugin see `references/firebase-plugins.md`. For another plugin read the Swift Package Manager setup in `node_modules/<package>/README.md`. Step 7 applies it. |
| Any other `pod` line in `target 'App' do` | The dependency needs a Swift package. Only the user can choose it and add it to the `App` target in Xcode. |
| A block `target '<name>' do … end` for another target, for example a Notification Service Extension | The pods of that target are gone after the migration. The user must add a Swift package for each one to that target in Xcode. |
| A line in `post_install` other than `assertDeploymentTarget(installer)` | The hook changed settings of the Pods project. SPM has no Pods project. Tell the user what the hook did. |
| Anything else, for example `source`, `plugin` or `script_phase` | Tell the user the line. |

Show the user this list with what each line needs. If the list has a pod without a setting of a Capacitor plugin, or a block for another target, the build of Step 8 fails as long as code of the app imports a module of that pod. Ask the user whether to go on. If there is no line of the app, go on.

### Step 3: Create the `CapApp-SPM` Folder

`CapApp-SPM` is a local Swift package in `ios/App/`. It lists Capacitor and every plugin. The installed CLI has it in the archive of its iOS template. Extract only this folder:

```bash
tar -xzf node_modules/@capacitor/cli/assets/ios-spm-template.tar.gz -C ios App/CapApp-SPM
ls -A ios/App/CapApp-SPM
```

The second command must list `.gitignore`, `Package.swift`, `README.md` and `Sources`. From now on the Capacitor CLI takes the project as a Swift Package Manager project. `npx cap sync ios` writes `Package.swift` again in Step 7. Never edit a file in this folder by hand.

**Only if check 7 of Step 1 printed `debug.xcconfig`** (Capacitor CLI 8 and later versions of CLI 7). In these versions Capacitor reads the key `CAPACITOR_DEBUG` to make the web view inspectable in debug builds.

1. Extract the file:

   ```bash
   tar -xzf node_modules/@capacitor/cli/assets/ios-spm-template.tar.gz -C ios debug.xcconfig
   ```

   This creates `ios/debug.xcconfig` with the line `CAPACITOR_DEBUG = true`.

2. Run `grep -c "CAPACITOR_DEBUG" ios/App/App/Info.plist`. If it prints `0`, add the key to `ios/App/App/Info.plist`, as the first key of the top-level `<dict>`:

   ```diff
    <plist version="1.0">
    <dict>
   +	<key>CAPACITOR_DEBUG</key>
   +	<string>$(CAPACITOR_DEBUG)</string>
   ```

In a Capacitor 9 project, do neither. Capacitor 9 does not use `CAPACITOR_DEBUG` and has no `ios/debug.xcconfig`.

### Step 4: Convert the Xcode Project File

Read `references/xcode-project.md` and apply its sections 2 to 6 to `ios/App/App.xcodeproj/project.pbxproj`:

- Section 2 removes the entries of CocoaPods: the `[CP]` build phases, the library `Pods_*.framework`, the files `Pods-*.xcconfig` with the lines that point to them, and the groups `Pods` and `Frameworks` if they are empty then.
- Section 3 adds the entries of the Swift Package Manager template: the local package `CapApp-SPM` and its product in the `App` target.
- Section 4 adds `debug.xcconfig`. Only if Step 3 created `ios/debug.xcconfig`.
- Section 5 is for a project that already has own Swift packages.
- Section 6 checks the result.

No other line of the project file changes. Never change a build setting, a signing setting, a group, another target or an own Run Script phase of the app.

### Step 5: Delete the CocoaPods Files

1. Move what the app keeps in the workspace into the Xcode project. Item 4 deletes the workspace. List its files:

   ```bash
   find ios/App/App.xcworkspace -type f -not -path '*/xcuserdata/*'
   ```

   If `find` fails with `No such file or directory`, the project has no workspace. Go on with item 3. The folder `xcuserdata/` is left out. It holds the state of Xcode of one user. Two kinds of files move:

   | File in `ios/App/App.xcworkspace/` | New path in `ios/App/App.xcodeproj/` | What it is |
   | ---------------------------------- | ------------------------------------ | ---------- |
   | `xcshareddata/swiftpm/Package.resolved` | `project.xcworkspace/xcshareddata/swiftpm/Package.resolved` | The lock file of the Swift packages that the app added itself. In a CocoaPods project Xcode keeps it in the workspace. Without it Xcode resolves these packages again and can take newer versions. |
   | `xcshareddata/xcschemes/<name>.xcscheme` | `xcshareddata/xcschemes/<name>.xcscheme` | A shared scheme |

   If the list has no file of these two kinds, go on with item 2. Otherwise do this for each such file:

   - Run `ls` with the new path. The command must fail with `No such file or directory`. If it prints the path, the Xcode project already has such a file. Stop. Show the user both paths and ask which file to keep.
   - Create the folder of the new path and move the file with `git mv`. For the lock file:

     ```bash
     mkdir -p ios/App/App.xcodeproj/project.xcworkspace/xcshareddata/swiftpm
     git mv ios/App/App.xcworkspace/xcshareddata/swiftpm/Package.resolved ios/App/App.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved
     ```

     For a shared scheme:

     ```bash
     mkdir -p ios/App/App.xcodeproj/xcshareddata/xcschemes
     git mv "ios/App/App.xcworkspace/xcshareddata/xcschemes/<name>.xcscheme" "ios/App/App.xcodeproj/xcshareddata/xcschemes/<name>.xcscheme"
     ```

   - If `git mv` fails with `not under version control`, git does not track the file. Run the same command with `mv` in place of `git mv`. Remember the old path and the new path of every file that `mv` moved. Git cannot bring such a file back. "Revert the Migration" needs both paths.

2. List what is left in the workspace:

   ```bash
   find ios/App/App.xcworkspace -type f -not -path '*/xcuserdata/*'
   ```

   `contents.xcworkspacedata` and `xcshareddata/IDEWorkspaceChecks.plist` are expected. Any other file belongs to the app, for example `xcshareddata/WorkspaceSettings.xcsettings`. Show it to the user and ask before the delete.

3. Read whether git tracks the lock file of CocoaPods:

   ```bash
   git ls-files ios/App/Podfile.lock
   ```

   If the command prints the path, git can bring the file back. Go on with item 4. If it prints nothing, copy the file into the git folder of the project. A file in that folder can never be committed, and "Revert the Migration" takes it from there:

   ```bash
   cp ios/App/Podfile.lock "$(git rev-parse --git-dir)/Podfile.lock.before-spm-migration"
   ```

   If `cp` fails with `No such file or directory`, the project has no `Podfile.lock`. Go on.

4. Delete the four entries by name:

   ```bash
   rm -rf ios/App/Podfile ios/App/Podfile.lock ios/App/Pods ios/App/App.xcworkspace
   ```

   NEVER delete `ios/App/App.xcodeproj/project.xcworkspace`. It belongs to the Xcode project and holds the lock file of the Swift packages.

5. Find the other files that still name the workspace or CocoaPods:

   ```bash
   git grep -n "App.xcworkspace\|pod install\|Pods/" -- . ':!ios/App/Podfile' ':!ios/App/Podfile.lock' ':!ios/App/App.xcodeproj/project.pbxproj'
   ```

   Tell the user every printed line, for example a line of a CI workflow, of a `Fastfile` or of an own `.xcconfig` file that includes a file from `Pods/`. The project has no workspace and no `Pods` folder any more. A build tool must open `ios/App/App.xcodeproj` instead, and a step that runs `pod install` must go. `npx cap open ios`, `npx cap run ios` and `npx cap build ios` use the project file by themselves. Change such a file only with the user's yes.

   A line `#include "…/Pods/…"` in an own `.xcconfig` file must go. The file that it names is deleted now. Every build with a build configuration that reads the own file stops with `could not find included file`. Tell the user, and after a yes remove the whole line. Keep every other line of the file:

   ```diff
   -#include "../Pods/Target Support Files/Pods-App/Pods-App.release.xcconfig"
   ```

### Step 6: Update `.gitignore`

1. Print the lines that the Swift Package Manager template ignores and `ios/.gitignore` does not have:

   ```bash
   tar -xzOf node_modules/@capacitor/cli/assets/ios-spm-template.tar.gz .gitignore | grep -v '^#' | grep . | grep -vxFf ios/.gitignore
   ```

   Add every printed line to the end of `ios/.gitignore`, each on its own line. If the command prints nothing, add nothing. If `ios/.gitignore` does not exist, create it as an empty file first.

2. Run `grep -cxF 'App/CapApp-SPM/symlinks' ios/.gitignore`. If it prints `0`, add the line to the end of `ios/.gitignore`:

   ```diff
   +App/CapApp-SPM/symlinks
   ```

   For a plugin with the option `symlink: true`, `npx cap sync ios` creates a link in `ios/App/CapApp-SPM/symlinks/`. The link holds an absolute path of this computer. It must never be committed. The sync creates it again on every run.

Keep every line that `ios/.gitignore` already has. The folder `ios/App/CapApp-SPM/` has its own `.gitignore` from Step 3.

### Step 7: Sync the Plugins

#### Settings of the Plugins

Apply these settings before the sync.

- **Firebase plugins.** Skip this if `package.json` lists no `@capacitor-firebase/*` package. Otherwise read `references/firebase-plugins.md` and apply it. It holds the package traits and the `symlink` entries that replace the subspec pods, for version 9 and for version 8 of the plugins. It holds the case of a Capacitor 9 project that still has version 8 of the plugins. These plugins are updated to version 9 first. And it holds the dSYM upload of `@capacitor-firebase/crashlytics`.
- **Every other plugin pod with a subspec** from the list of Step 2. Apply the Swift Package Manager setup from `node_modules/<package>/README.md`. `git show HEAD:ios/App/Podfile` prints the old `Podfile` again.

#### Sync

```bash
npx cap sync ios
```

The command writes `ios/App/CapApp-SPM/Package.swift` with one `.package(` line for Capacitor and one for each plugin. Read its output:

- `All Capacitor plugins have a Package.swift file and will be included in Package.swift` is expected.
- `Some installed Capacitor plugins are not compatible with SPM` with a line `<plugin> does not have a Package.swift` names a plugin that the CLI left out. Stop and tell the user. See check 6 of Step 1. A waiting ML Kit plugin of check 4 is expected here. Do not stop for it.
- A line `Found <n> Cordova plugins for ios` means that the CLI created a Swift package for each Cordova plugin. Tell the user to test the features of these plugins.

Then read how the project gets Capacitor itself:

```bash
grep -n "capacitor-ios\|capacitor-swift-pm" ios/App/CapApp-SPM/Package.swift
```

- **In a Capacitor 9 project** the line is `.package(name: "capacitor-ios", path: "../../../node_modules/@capacitor/ios")`. Capacitor is built from the sources in `node_modules`. So `npm install` must run before `npx cap sync ios` and before every build, also in CI.
- **In a Capacitor 8 project or older** the line starts with `.package(url: "https://github.com/ionic-team/capacitor-swift-pm.git"`. Xcode downloads this package at the first build.

#### Paths of CocoaPods in the Project File

Section 2.4 of `references/xcode-project.md` printed every line of the project file that still has the text `Pods` or `PODS_`. Such a line belongs to the app. Read each line and sort it:

- **The text is only in a name or in a comment**, for example in the name of a build phase or in a comment of a script. In a `shellScript` line a comment starts with `#` and ends at the next `\n`. Such a line needs nothing. Do not report it as broken.
- **The line uses a path or a variable of CocoaPods**, for example `${PODS_ROOT}` or a path with `Pods/`. It no longer works, because the variable is empty and the folder is gone. A Run Script phase with such a path fails and stops the build.
  - The dSYM upload of Firebase Crashlytics (`"${PODS_ROOT}/FirebaseCrashlytics/run"`): `references/firebase-plugins.md` has the new path and the change.
  - Any other such line: tell the user the name of the build phase or of the build setting, and the line. Ask for the new path. Xcode checks a remote Swift package out to `${BUILD_DIR%/Build/*}/SourcePackages/checkouts/<repository name>/`. Change the line only to what the user confirms. Never remove the build phase on your own.

### Step 8: Verify the Build

The project has no workspace any more. Always pass `-project ios/App/App.xcodeproj` to `xcodebuild`, never `-workspace`.

The commands of this step use the scheme `App`. `xcodebuild -list -project ios/App/App.xcodeproj` prints the schemes and the build configurations of the project. If the list has no scheme `App`, the app has a shared scheme with another name. Use that name in every command of this step.

1. Check the project file once more. Step 7 can have changed it:

   ```bash
   plutil -lint ios/App/App.xcodeproj/project.pbxproj
   ```

   The command must print `ios/App/App.xcodeproj/project.pbxproj: OK`.

2. Resolve the Swift packages:

   ```bash
   xcodebuild -resolvePackageDependencies -project ios/App/App.xcodeproj -scheme App
   ```

   The output must list `CapApp-SPM` and one package for each plugin under `Resolved source packages`. A waiting ML Kit plugin of check 4 has no package.

3. Build for a simulator, once with the `Debug` and once with the `Release` configuration:

   ```bash
   xcodebuild -project ios/App/App.xcodeproj -scheme App -configuration Debug -destination 'generic/platform=iOS Simulator' build
   xcodebuild -project ios/App/App.xcodeproj -scheme App -configuration Release -destination 'generic/platform=iOS Simulator' build
   ```

   The output of each command must end with `** BUILD SUCCEEDED **`. One build does not prove the other. Each build configuration can read its own configuration file. If the project has more build configurations than these two, build with each of them.

4. Run the app on a simulator or a device. List the targets first and pass one ID. Without `--target` the CLI asks for a device in the terminal when more than one is available.

   ```bash
   npx cap run ios --list
   npx cap run ios --target <ios-target-id>
   ```

5. Ask the user to check the features that need a person, for example push notifications, deep links and sign-in. If check 4 of Step 1 found ML Kit plugins on version 9, ask the user to test every ML Kit feature of the app on a real device. Waiting ML Kit plugins cannot be tested before the upgrade is done. Remind the user of every line of the list of Step 2 that still needs a Swift package or a manual step.

### Step 9: Commit

1. Read what changed:

   ```bash
   git status --short -uall
   ```

   Step 1 verified a clean working tree without untracked files. So every line names a change of this migration. These lines are expected:

   | Line | From |
   | ---- | ---- |
   | ` M ios/App/App.xcodeproj/project.pbxproj` | Step 4 |
   | ` D ios/App/Podfile`, ` D ios/App/Podfile.lock`, ` D` for a file in `ios/App/App.xcworkspace/` | Step 5 |
   | `R ` or `RM` for a line with two paths, from `ios/App/App.xcworkspace/` to `ios/App/App.xcodeproj/` | Step 5, a file that `git mv` moved. `RM` means that Xcode wrote the lock file of the Swift packages again in Step 8 |
   | ` M` for a file that Step 5 changed with the user's yes, for example an own `.xcconfig` file | Step 5 |
   | `??` for `.gitignore`, `Package.swift`, `README.md` and `Sources/CapApp-SPM/CapApp-SPM.swift` in `ios/App/CapApp-SPM/` | Steps 3 and 7 |
   | ` M ios/.gitignore` | Step 6 |
   | `?? ios/debug.xcconfig`, ` M ios/App/App/Info.plist` | Step 3, only with `debug.xcconfig` |
   | `??` or ` M` for a file in `ios/App/App.xcodeproj/project.xcworkspace/` | Xcode wrote it in Step 8, for example `xcshareddata/swiftpm/Package.resolved`, the lock file of the Swift packages |
   | ` M` for the Capacitor configuration file, `package.json` or `package-lock.json` | Step 7, the settings and the update of plugins |

   Show the user every other line and ask before going on, for example `??` for a shared scheme that Step 5 moved with `mv`. A file in `ios/App/Pods/` or in `ios/App/CapApp-SPM/symlinks/` must never be in the output. If one is, repeat Step 6.

2. Stage the paths of the output by name. NEVER run `git add -A` or `git add .` here.

   ```bash
   git add ios/App/App.xcodeproj/project.pbxproj ios/App/CapApp-SPM ios/.gitignore
   git add ios/App/Podfile ios/App/Podfile.lock ios/App/App.xcworkspace
   ```

   `git add` stops when one of its paths is not in the output of item 1, for example `ios/App/Podfile.lock` in a project that never committed it. Leave out such a path and run the command again. Then stage every other expected path of the output with `git add <path>`, for example `ios/debug.xcconfig`, `ios/App/App/Info.plist` and `ios/App/App.xcodeproj/project.xcworkspace`. For a line with two paths, stage the second path. Check the result:

   ```bash
   git status --short
   ```

   Every line must now start with a letter in the first column and have a space in the second column. A line that starts with a space or with `??` names a path that is not staged yet.

3. Show the user the output of the last command. It is the list of the changes that the commit will hold. Ask whether to commit them and wait for the answer. NEVER run `git commit` without the user's yes. After a yes:

   ```bash
   git commit -m "chore(ios): migrate from CocoaPods to Swift Package Manager"
   ```

### Step 10: Final Summary

Tell the user the result in a short summary:

1. The iOS project now uses Swift Package Manager. Name the commit of Step 9, or say that the changes are not committed yet.
2. Every line of the list of Step 2 that still needs a Swift package or a manual step.
3. **Only if check 4 of Step 1 found ML Kit plugins.** For waiting ML Kit plugins, write this in the summary and leave out the rest of this item: "The ML Kit plugins are not part of the iOS app until the upgrade to their version 9 is done. Do not release the iOS app before that. Run the `capacitor-app-upgrades` skill next." For ML Kit plugins on version 9, print this warning in the summary and name the ML Kit plugins of the app that have iOS code. A plugin has iOS code if `node_modules/<package>/package.json` has the key `ios` under `capacitor`. If no ML Kit plugin of the app has iOS code, leave the warning out:

   > **Warning:** Support for Swift Package Manager in the ML Kit plugins is experimental. Google ships no Swift packages for ML Kit. With Swift Package Manager these plugins load ML Kit from google-mlkit-swiftpm (https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugins. Its binaries are rebuilt and changed by a third party and may stop working at any time. CocoaPods is the supported way to use these plugins on iOS.

   If `package.json` lists a `@capacitor-firebase/*` plugin in version 9, add: "This app has no other way, because version 9 of the Capacitor Firebase plugins has no CocoaPods support." Otherwise add: "To go back to CocoaPods, revert the migration." The section "Revert the Migration" has the steps. Some ML Kit plugins also need resource bundles in the app. CocoaPods added them by itself, and Swift Package Manager does not. For each ML Kit plugin with iOS code, read the section "Swift Package Manager" of `node_modules/<package>/README.md`. For each bundle that it lists, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. List every bundle with the result `0` in the summary as a step that the user must do, with the instructions of that README. Without the bundle, the feature of the plugin has no model on iOS.

## Revert the Migration

Git brings the project back. Use this section when the user wants the CocoaPods project again, or when a step has failed and the user does not want to go on.

**In both cases**, start with the files that Step 5 moved with `mv`, if there are any. Git does not hold them. For each one, create the folder of its old path with `mkdir -p` and move the file back with `mv`.

**Before the commit of Step 9:**

```bash
git reset -q
git checkout -- ios
git clean -fdx ios/App/CapApp-SPM ios/debug.xcconfig
git clean -fd ios/App/App.xcodeproj/project.xcworkspace ios/App/App.xcodeproj/xcshareddata
git status --porcelain
```

`git reset -q` takes the moves of Step 5 out of the index. `git checkout -- ios` brings back every tracked file under `ios/`: the project file, `Podfile`, `Podfile.lock`, the workspace with the files that `git mv` had moved, `Info.plist` and `ios/.gitignore`. The two `git clean` commands remove what the migration created: the folder `CapApp-SPM` with the files that git ignores in it, `ios/debug.xcconfig`, the lock file of the Swift packages and the moved files in `ios/App/App.xcodeproj/`. The last command prints a line only for a file outside `ios/` that Step 5 or Step 7 changed, for example a CI workflow, the Capacitor configuration file or `package.json`. Bring each one back with `git checkout -- <path>`.

**After the commit of Step 9**, with the user's yes:

```bash
git revert --no-edit <commit>
git clean -fdx ios/App/CapApp-SPM
```

The second command is needed. Files that git ignores are still in `ios/App/CapApp-SPM/`, and the Capacitor CLI takes the project as a Swift Package Manager project as long as this folder exists.

**In both cases**, finish with:

1. `npm install`, if the migration had changed `package.json`.
2. Run `ls ios/App/Podfile.lock`. If it prints the path, go on. If it fails, git does not track the lock file, and item 3 of Step 5 kept a copy in the git folder. Copy it back:

   ```bash
   cp "$(git rev-parse --git-dir)/Podfile.lock.before-spm-migration" ios/App/Podfile.lock
   ```

   If `cp` fails with `No such file or directory`, the project had no `Podfile.lock`.

3. `npx cap sync ios`. Git does not hold the folder `ios/App/Pods/`. For a CocoaPods project this command runs `pod install` and creates the folder again. It needs CocoaPods. `pod install` takes the version of each pod from `Podfile.lock`, so the pods are the same as before.

The state of Xcode that was stored in `ios/App/App.xcworkspace/xcuserdata/` does not come back. It holds no part of the app.

## Error Handling

- **A check of Step 1 fails**: Nothing has changed yet. Tell the user which check failed and stop.
- **An anchor of `references/xcode-project.md` matches twice or not at all**: Stop and ask the user. If the project file was already changed, `git checkout -- ios/App/App.xcodeproj/project.pbxproj` brings it back. The one exception is the list `packageProductDependencies = (` of section 5. It is counted only inside the block of the `App` target, because every target can have such a list.
- **`plutil -lint ios/App/App.xcodeproj/project.pbxproj` reports an error**: A change removed or added a part of a line. Run `git checkout -- ios/App/App.xcodeproj/project.pbxproj` and apply sections 2 to 6 of `references/xcode-project.md` again. Remove and add whole lines only.
- **`npx cap sync ios` still runs `pod install`**: The folder `ios/App/CapApp-SPM` is missing. Repeat Step 3.
- **`npx cap sync ios` reports a plugin without `Package.swift`**: That plugin cannot be used under SPM until it ships a `Package.swift`. Inform the user and pause the migration. Do not silently drop the plugin. A waiting ML Kit plugin of check 4 of Step 1 is the one exception.
- **Capacitor 9: `npx cap sync ios` stops because `@capacitor/ios` has no `Package.swift`**: Run `npm install`. If the file `node_modules/@capacitor/ios/Package.swift` is still missing, tell the user that `@capacitor/ios` must be updated to the newest version 9.
- **Build fails with "No such module" for a module of a pod**: The pod was a line of the app in the `Podfile` (Step 2). The dependency needs a Swift package.
- **Build fails with "Module 'X' not found" for a plugin**: The plugin's Swift package was not resolved. Run `npm install` and `npx cap sync ios`, then `xcodebuild -resolvePackageDependencies -project ios/App/App.xcodeproj -scheme App`.
- **Build stops in a Run Script phase with `No such file or directory`**: The script uses a path of CocoaPods. See "Paths of CocoaPods in the Project File" in Step 7.
- **Build stops with `could not find included file` for a file in `Pods/`**: An own `.xcconfig` file still has an `#include` line for a file of CocoaPods. See item 5 of Step 5.
- **Build fails in the target of an extension**: The target had pods in a `target` block of the `Podfile` (Step 2). The user must add the Swift packages to that target in Xcode.
- **Web view cannot be inspected in a debug build (Capacitor 8 or older)**: The key `CAPACITOR_DEBUG` is missing in `ios/App/App/Info.plist`, or the `Debug` configurations do not read `ios/debug.xcconfig`. See Step 3 and section 4 of `references/xcode-project.md`.
- **Capacitor 9: the iOS build stops because of a `symlink` entry in `packageOptions`**: The option needs Capacitor CLI 9.1.0 or later. Version 9 of the `@capacitor-firebase/*` plugins needs the entry only for `@capacitor-firebase/app-check`, and for `@capacitor-firebase/app` when `@capacitor/app` is installed too. Remove the entry of every other Firebase plugin. If the project needs one of the two entries and `version` in `node_modules/@capacitor/cli/package.json` is lower than `9.1.0`, update the Capacitor packages after the user's yes. The section "Version 9" of `references/firebase-plugins.md` has the commands.
- **A Firebase feature is missing after the migration, for example Google sign-in or the IDFA setting of Analytics**: A subspec pod of the old `Podfile` was not replaced by its package trait. See `references/firebase-plugins.md`.
- **Crash reports of the iOS app in Firebase Crashlytics are no longer readable**: The Run Script build phase that uploads the dSYM files still has the path of CocoaPods. See `references/firebase-plugins.md`.
- **A CI build or a build tool cannot find `App.xcworkspace`**: The workspace is gone. The tool must open `ios/App/App.xcodeproj` (Step 5, item 5).
- **The user wants to revert**: See "Revert the Migration".

## Related Skills

- **`capacitor-plugin-spm-support`**: For adding SPM support to a Capacitor **plugin** (not an app). Use this if Step 1 finds a plugin without SPM support and the user controls that plugin's source.
- **`capacitor-plugins`**: For installing or reconfiguring Capacitor plugins after the migration.
- **`capacitor-app-upgrades`**: If the project is on Capacitor 5 or earlier, upgrade it to Capacitor 6+ first using this skill, then return here. That skill also sends an app here before the upgrade to Capacitor 9, if a plugin of the app needs Swift Package Manager in its version for Capacitor 9.
- **`capacitor-push-notifications`**: Set up push notifications with `@capacitor-firebase/messaging`. Its version 9 needs Swift Package Manager.
- **`capacitor-app-development`**: For general Capacitor app development topics, troubleshooting, and best practices after the migration.
