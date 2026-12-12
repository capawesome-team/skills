# Convert the Xcode Project File

Steps 1 and 4 of `SKILL.md` send the agent here. This file changes one file: `ios/App/App.xcodeproj/project.pbxproj`. It removes the entries that CocoaPods added. It adds the entries that the Swift Package Manager template of Capacitor has. Every other line stays as it is: build settings, signing, groups, more targets, own Run Script phases.

Rules for every change:

- A change removes whole lines or adds whole lines. Never change a part of a line.
- The file is indented with tab characters. The diff blocks in this file have tabs too. Keep them.
- An anchor is the line that an instruction names to find its place. An anchor must match exactly once in the whole file. Section 1 counts the anchors. `grep -cF '<anchor>' ios/App/App.xcodeproj/project.pbxproj` counts a single one. If an anchor matches twice or not at all, stop. Tell the user which anchor it is and ask. Never guess a place.
- The one exception is the anchor `packageProductDependencies = (` of section 5. Every target can have such a list. So this anchor is counted only inside the block of the `App` target, and a second match in the block of another target is no reason to stop.
- The ids of the added entries are the fixed ids of the Capacitor template. Never make up an id.
- The way back for this file alone is `git checkout -- ios/App/App.xcodeproj/project.pbxproj`.

## 1. Check the Anchors

Run this section in Step 1 of `SKILL.md`, before any change. It changes nothing.

Count each anchor:

```bash
for anchor in 'objectVersion = ' '/* End PBXBuildFile section */' '504EC3011FED79650016851F /* Frameworks */ = {' 'productName = App;' 'mainGroup = 504EC2FB1FED79650016851F;' '/* End XCConfigurationList section */'; do printf '%s  %s\n' "$(grep -cF -- "$anchor" ios/App/App.xcodeproj/project.pbxproj)" "$anchor"; done
```

The number at the start of every printed line must be exactly `1`. Any other number, for example `0`, `2` or `11`, fails the check. The ids in these anchors are in every project that `npx cap add ios` created.

Only if Step 1 of `SKILL.md` found `debug.xcconfig` in the template of the CLI, count four more anchors:

```bash
for anchor in '/* End PBXFileReference section */' '504EC3061FED79650016851F /* App */,' '504EC3141FED79650016851F /* Debug */ = {' '504EC3171FED79650016851F /* Debug */ = {'; do printf '%s  %s\n' "$(grep -cF -- "$anchor" ios/App/App.xcodeproj/project.pbxproj)" "$anchor"; done
```

The number at the start of every printed line must be exactly `1` here too.

Check that the file has none of the ids that this file adds:

```bash
grep -c "4D22ABE92AF431CB00220026\|4D22ABE82AF431CB00220026\|D4C12C0A2AAA248700AAC8A2\|958DCC722DB07C7200EA8C5F" ios/App/App.xcodeproj/project.pbxproj
```

The command must print `0`.

If one of the three checks gives another result, stop. Show the user the output and ask. The project file was not created from the Capacitor template, or an earlier try has left entries in it.

## 2. Remove the CocoaPods Entries

### 2.1 The Build Phases of CocoaPods

List them:

```bash
grep -n "\[CP" ios/App/App.xcodeproj/project.pbxproj
```

A build phase with `[CP]` or `[CP-User]` at the start of its name belongs to CocoaPods, for example `[CP] Check Pods Manifest.lock`, `[CP] Embed Pods Frameworks` and `[CP] Copy Pods Resources`. A project with more targets can have the same name several times. Each phase has three lines in the output: its line in a `buildPhases` list, the first line of its block and the `name` line in the block.

Remove the blocks, then the lines in the `buildPhases` lists:

```bash
perl -0pi -e 's/^\t\t[0-9A-F]{24} \/\* \[CP[^\n]*\*\/ = \{\n.*?^\t\t\};\n//msg' ios/App/App.xcodeproj/project.pbxproj
perl -ni -e 'print unless /^\t+[0-9A-F]{24} \/\* \[CP[^*]*\*\/,$/' ios/App/App.xcodeproj/project.pbxproj
```

A block goes from its first line to the next line that holds only two tabs and `};`. A script is a single line in this file. So a `;` or a `}` inside a script does not end the block early.

If the app has no own Run Script phase, the section is empty now. Remove its two comment lines. The command changes nothing if the section still has a phase:

```bash
perl -0pi -e 's/\/\* Begin PBXShellScriptBuildPhase section \*\/\n\/\* End PBXShellScriptBuildPhase section \*\/\n\n//' ios/App/App.xcodeproj/project.pbxproj
```

Check:

```bash
grep -c "\[CP" ios/App/App.xcodeproj/project.pbxproj
```

The command must print `0`. If it prints another number, an own entry of the app holds the text `[CP`. Print the lines with `grep -n`, show them to the user and ask.

### 2.2 The Library and the Configuration Files of CocoaPods

List the lines:

```bash
grep -n "Pods_.*\.framework\|libPods-.*\.a\|Pods-.*\.xcconfig" ios/App/App.xcodeproj/project.pbxproj
```

CocoaPods adds one library per target (`Pods_App.framework` or `libPods-App.a`) and one configuration file per target and build configuration (`Pods-App.debug.xcconfig`). Every printed line is one whole entry of one of these kinds:

| The line has | Kind |
| ------------ | ---- |
| `isa = PBXBuildFile` | The library in a build phase |
| `isa = PBXFileReference` | The file reference of the library or of a configuration file |
| `in Frameworks */,` | The line of the library in a `Frameworks` build phase |
| A name and `*/,` only | The line of the file in a group |
| `baseConfigurationReference =` | The line that makes a build configuration read the file of CocoaPods |

Remove all of them:

```bash
perl -ni -e 'print unless /\/\* (Pods_[^*]*\.framework|libPods-[^*]*\.a|Pods-[^*]*\.xcconfig)( in Frameworks)? \*\//' ios/App/App.xcodeproj/project.pbxproj
```

Check:

```bash
grep -c "Pods_.*\.framework\|libPods-.*\.a\|Pods-.*\.xcconfig" ios/App/App.xcodeproj/project.pbxproj
```

The command must print `0`. If it prints another number, print the lines with `grep -n`, show them to the user and ask.

### 2.3 The Groups `Pods` and `Frameworks`

The two groups are empty now, unless the app has put own entries into them. Print the empty ones:

```bash
perl -0ne 'print "$2 $1\n" while /^\t\t([0-9A-F]{24}) \/\* (Pods|Frameworks) \*\/ = \{\n\t\t\tisa = PBXGroup;\n\t\t\tchildren = \(\n\t\t\t\);\n/mg' ios/App/App.xcodeproj/project.pbxproj
```

The output has one line per empty group, with its name and its id. For a project from the Capacitor template:

```
Frameworks 27E2DDA53C4D2A4D1A88CE4A
Pods 7F8756D8B27F46E3366F6CEA
```

Remove each empty group: its block, and the line with its id in the group above it. The command takes only a group that is named `Pods` or `Frameworks` and has an empty `children` list:

```bash
perl -0pi -e 'while (/^\t\t([0-9A-F]{24}) \/\* (?:Pods|Frameworks) \*\/ = \{\n\t\t\tisa = PBXGroup;\n\t\t\tchildren = \(\n\t\t\t\);\n/m) { my $id = $1; s/^\t\t$id \/\* [^\n]* = \{\n.*?^\t\t\};\n//ms; s/^\t+$id \/\* [^\n]*\*\/,\n//mg; }' ios/App/App.xcodeproj/project.pbxproj
```

Run the first command of this section again. It must print nothing now.

A `Pods` or `Frameworks` group that still holds an entry stays. It belongs to the app. The build phase with the name `Frameworks` stays too. It is not a group.

### 2.4 What Is Left

```bash
plutil -lint ios/App/App.xcodeproj/project.pbxproj
grep -n "Pods\|PODS_" ios/App/App.xcodeproj/project.pbxproj
```

The first command must print `ios/App/App.xcodeproj/project.pbxproj: OK`.

Every line that the second command prints belongs to the app. NEVER remove such a line here. Not every printed line is broken. A line that has the text only in a name or in a comment needs nothing, for example the name of a build phase or a comment in a script. A line that uses a path or a variable of CocoaPods no longer works, for example an own Run Script phase with `${PODS_ROOT}` in its script. Keep the output. Step 7 of `SKILL.md` sorts the lines and names the broken ones to the user.

## 3. Add the Swift Package Manager Entries

These are the entries that the Swift Package Manager template of Capacitor has and the CocoaPods template does not have. They are the same in Capacitor 6 to 9.

First read which form the project has:

```bash
grep -c "packageReferences = (" ios/App/App.xcodeproj/project.pbxproj
grep -c "packageProductDependencies = (\|Begin XCLocalSwiftPackageReference section\|Begin XCSwiftPackageProductDependency section" ios/App/App.xcodeproj/project.pbxproj
```

- The first number is `1` or `0`. Section 3.5 has one change for each case. A project that was created with Capacitor 5 or older has no such list.
- The second number is `0` for a project without own Swift packages. If it is higher, the app already uses Swift packages. Then read section 5 before sections 3.4 and 3.6.

### 3.1 The Project Format

```bash
grep -n "objectVersion = " ios/App/App.xcodeproj/project.pbxproj
```

The Swift Package Manager template of Capacitor has `60`. If the number is lower than `60`, set it to `60`. The old number can be another one than `48`:

```diff
-	objectVersion = 48;
+	objectVersion = 60;
```

If the number is `60` or higher, change nothing.

### 3.2 The Build File

Anchor: `/* End PBXBuildFile section */`. Add the line directly above it:

```diff
+		4D22ABE92AF431CB00220026 /* CapApp-SPM in Frameworks */ = {isa = PBXBuildFile; productRef = 4D22ABE82AF431CB00220026 /* CapApp-SPM */; };
 /* End PBXBuildFile section */
```

### 3.3 The `Frameworks` Build Phase of the App

Anchor: `504EC3011FED79650016851F /* Frameworks */ = {`. Add the line as the first line of the `files` list of this block:

```diff
 		504EC3011FED79650016851F /* Frameworks */ = {
 			isa = PBXFrameworksBuildPhase;
 			buildActionMask = 2147483647;
 			files = (
+				4D22ABE92AF431CB00220026 /* CapApp-SPM in Frameworks */,
```

Lines that the list already has stay below the new line.

### 3.4 The `App` Target

Anchor: the line `productName = App;` with the line `name = App;` directly above it. Add three lines between the two:

```diff
 			name = App;
+			packageProductDependencies = (
+				4D22ABE82AF431CB00220026 /* CapApp-SPM */,
+			);
 			productName = App;
```

### 3.5 The Project

If the first number of section 3 was `1`, the anchor is `packageReferences = (`. Add the line as the first line of the list:

```diff
 			packageReferences = (
+				D4C12C0A2AAA248700AAC8A2 /* XCLocalSwiftPackageReference "CapApp-SPM" */,
```

If it was `0`, the anchor is `mainGroup = 504EC2FB1FED79650016851F;`. Add the whole list directly below it:

```diff
 			mainGroup = 504EC2FB1FED79650016851F;
+			packageReferences = (
+				D4C12C0A2AAA248700AAC8A2 /* XCLocalSwiftPackageReference "CapApp-SPM" */,
+			);
```

### 3.6 The Two Sections of the Package

Anchor: `/* End XCConfigurationList section */`. Add the two sections directly below it, with one empty line before each:

```diff
 /* End XCConfigurationList section */
+
+/* Begin XCLocalSwiftPackageReference section */
+		D4C12C0A2AAA248700AAC8A2 /* XCLocalSwiftPackageReference "CapApp-SPM" */ = {
+			isa = XCLocalSwiftPackageReference;
+			relativePath = "CapApp-SPM";
+		};
+/* End XCLocalSwiftPackageReference section */
+
+/* Begin XCSwiftPackageProductDependency section */
+		4D22ABE82AF431CB00220026 /* CapApp-SPM */ = {
+			isa = XCSwiftPackageProductDependency;
+			package = D4C12C0A2AAA248700AAC8A2 /* XCLocalSwiftPackageReference "CapApp-SPM" */;
+			productName = "CapApp-SPM";
+		};
+/* End XCSwiftPackageProductDependency section */
```

The path `CapApp-SPM` is relative to `ios/App/`. Step 3 of `SKILL.md` created that folder.

## 4. Add `debug.xcconfig`

Only if the file `ios/debug.xcconfig` exists. Step 3 of `SKILL.md` created it when the template of the installed CLI has it. That is the case with Capacitor CLI 8 and with later versions of CLI 7. A Capacitor 9 project has no such file. Skip this section there.

1. Anchor: `/* End PBXFileReference section */`. Add the line directly above it:

   ```diff
   +		958DCC722DB07C7200EA8C5F /* debug.xcconfig */ = {isa = PBXFileReference; lastKnownFileType = text.xcconfig; name = debug.xcconfig; path = ../debug.xcconfig; sourceTree = SOURCE_ROOT; };
    /* End PBXFileReference section */
   ```

2. Anchor: `504EC3061FED79650016851F /* App */,`. It is a line of the root group. Add the line directly above it:

   ```diff
   +				958DCC722DB07C7200EA8C5F /* debug.xcconfig */,
    				504EC3061FED79650016851F /* App */,
   ```

3. Anchors: `504EC3141FED79650016851F /* Debug */ = {` and `504EC3171FED79650016851F /* Debug */ = {`. These are the `Debug` configuration of the project and the `Debug` configuration of the `App` target. Add the same line to both blocks, directly below the `isa` line:

   ```diff
    		504EC3141FED79650016851F /* Debug */ = {
    			isa = XCBuildConfiguration;
   +			baseConfigurationReference = 958DCC722DB07C7200EA8C5F /* debug.xcconfig */;
    			buildSettings = {
   ```

   ```diff
    		504EC3171FED79650016851F /* Debug */ = {
    			isa = XCBuildConfiguration;
   +			baseConfigurationReference = 958DCC722DB07C7200EA8C5F /* debug.xcconfig */;
    			buildSettings = {
   ```

   If one of the two blocks already has a `baseConfigurationReference` line, the app uses an own configuration file there. A build configuration reads only one such file. Do not add the line to that block. Add it to the other block only. That is enough, and the own file needs no change. The `App` target reads `CAPACITOR_DEBUG` from its own `Debug` configuration and from the one of the project.

   If both blocks already have a `baseConfigurationReference` line, add the line to neither block. Tell the user to add the line `CAPACITOR_DEBUG = true` to one of the two own files.

The `Release` configurations get no such line. If the project has more build configurations than `Debug` and `Release`, tell the user. A configuration for debug builds needs the same line as `Debug`.

## 5. The Project Already Has Swift Packages

Only if the second number of section 3 was higher than `0`. The app then has own Swift packages, and a list or a section of sections 3.4 and 3.6 can exist already. Never add a list or a section a second time. Add only the line or the entry of `CapApp-SPM` to the one that exists.

**The `App` target.** Print its block:

```bash
perl -ne 'print if /^\t\t504EC3031FED79650016851F \/\* App \*\/ = \{$/ .. /^\t\t\};$/' ios/App/App.xcodeproj/project.pbxproj
```

If the printed block has no line `packageProductDependencies = (`, apply section 3.4 as it is. If it has the line, add only one line as the first line of that list.

This anchor is counted inside the printed block only. The block of another target, for example an extension, can have the same line. Then the anchor matches twice in the whole file. That is expected here and no reason to stop. Change only the list of the `App` target. It is the one with the line `name = App;` directly above it:

```diff
 			name = App;
 			packageProductDependencies = (
+				4D22ABE82AF431CB00220026 /* CapApp-SPM */,
```

**The two sections.** Check each one:

```bash
grep -c "End XCLocalSwiftPackageReference section" ios/App/App.xcodeproj/project.pbxproj
grep -c "End XCSwiftPackageProductDependency section" ios/App/App.xcodeproj/project.pbxproj
```

For a section with the result `0`, add the whole section as section 3.6 shows it, directly below `/* End XCConfigurationList section */`. For a section with the result `1`, add only its entry directly above its `End` line:

```diff
+		D4C12C0A2AAA248700AAC8A2 /* XCLocalSwiftPackageReference "CapApp-SPM" */ = {
+			isa = XCLocalSwiftPackageReference;
+			relativePath = "CapApp-SPM";
+		};
 /* End XCLocalSwiftPackageReference section */
```

```diff
+		4D22ABE82AF431CB00220026 /* CapApp-SPM */ = {
+			isa = XCSwiftPackageProductDependency;
+			package = D4C12C0A2AAA248700AAC8A2 /* XCLocalSwiftPackageReference "CapApp-SPM" */;
+			productName = "CapApp-SPM";
+		};
 /* End XCSwiftPackageProductDependency section */
```

Sections 3.1, 3.2, 3.3 and 3.5 apply as they are.

## 6. Check the Result

1. The file is valid:

   ```bash
   plutil -lint ios/App/App.xcodeproj/project.pbxproj
   ```

   The command must print `ios/App/App.xcodeproj/project.pbxproj: OK`.

2. The package has all its lines:

   ```bash
   grep -c "CapApp-SPM" ios/App/App.xcodeproj/project.pbxproj
   ```

   The command must print `9`.

3. Every entry of the app is still there. Compare the names in the file with the names in the last commit:

   ```bash
   diff <(git show HEAD:ios/App/App.xcodeproj/project.pbxproj | grep -o "/\* [^*]* \*/" | sort -u) <(grep -o "/\* [^*]* \*/" ios/App/App.xcodeproj/project.pbxproj | sort -u)
   ```

   `diff` ends with exit status 1 here, because the files differ. That is expected.

   | The line starts with | It must hold |
   | -------------------- | ------------ |
   | `<` (a name that is gone) | `[CP`, `Pods`, or `PBXShellScriptBuildPhase section` |
   | `>` (a name that is new) | `CapApp-SPM`, `debug.xcconfig`, `XCLocalSwiftPackageReference section` or `XCSwiftPackageProductDependency section` |

   Any other line with `<` names an entry of the app that was removed. Run `git checkout -- ios/App/App.xcodeproj/project.pbxproj`, tell the user which name it is and stop.

4. The kinds of entries. Count them before and after:

   ```bash
   diff <(git show HEAD:ios/App/App.xcodeproj/project.pbxproj | grep -o "isa = [A-Za-z]*" | sort | uniq -c) <(grep -o "isa = [A-Za-z]*" ios/App/App.xcodeproj/project.pbxproj | sort | uniq -c)
   ```

   The output may only have lines for these kinds:

   | Kind | Change |
   | ---- | ------ |
   | `PBXShellScriptBuildPhase` | Lower by the number of build phases of section 2.1 |
   | `PBXBuildFile` | Lower by the number of libraries of CocoaPods, then higher by 1 |
   | `PBXFileReference` | Lower by the number of libraries and configuration files of CocoaPods. Higher by 1 with `debug.xcconfig` |
   | `PBXGroup` | Lower by the number of groups of section 2.3 |
   | `XCLocalSwiftPackageReference`, `XCSwiftPackageProductDependency` | New, or higher by 1 |

   A line for any other kind, for example `PBXNativeTarget`, `XCBuildConfiguration` or `PBXVariantGroup`, means that an entry of the app was lost or added. Run `git checkout -- ios/App/App.xcodeproj/project.pbxproj`, tell the user and stop.

The build of Step 8 of `SKILL.md` is the last check. It compiles the Swift files of the app and copies its resources into the app.
