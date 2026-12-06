# The Entries of the App in the New Xcode Project

Step 8 of `SKILL.md` sends the agent here. The new project file knows only the files of the scaffold. The old project file knows every file of the app. This file copies the missing entries from the old project file to the new one. Every change is a file change.

| Name in this file | File |
| ----------------- | ---- |
| OLD | `.spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj`. Read it only. NEVER change it. |
| NEW | `ios/App/App.xcodeproj/project.pbxproj` |

Rules for every change:

- Copy whole lines and whole blocks from OLD to NEW, exactly as they are, with their IDs. Never write a line or an ID by hand.
- Find an entry by the name in its comment, for example `/* GoogleService-Info.plist */`. The ID of a file of the template can differ between OLD and NEW.
- Before a line or a block goes into NEW, run `grep -c "<ID>" ios/App/App.xcodeproj/project.pbxproj` with the ID at its start. The command must print `0`. If it prints another number, NEW already has this entry. Do not add it again.
- If a line of OLD fits no case of this file, stop and tell the user what the line is. Do not guess.

The IDs in the examples are made up. Use the IDs of OLD.

## 1. List the Entries of the App

Print the groups of both files:

```bash
sed -n '/Begin PBXGroup section/,/End PBXGroup section/p' .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
sed -n '/Begin PBXGroup section/,/End PBXGroup section/p' ios/App/App.xcodeproj/project.pbxproj
```

The `App` group is the block whose `children` list holds `AppDelegate.swift`. Each line of this list is one entry, in the form `<ID> /* <name> */,`. Compare the two lists by name. Every name that the list of OLD has and the list of NEW does not have is an entry of the app. Example of such a line:

```
				7C0000002F00000000AAAA01 /* GoogleService-Info.plist */,
```

A file that is on disk but has no entry in OLD was not part of the old project. It gets no entry in NEW.

If OLD has no entry that NEW lacks, skip sections 2 and 3.

## 2. Carry Each Entry Over

Print every line of OLD that holds the ID of the entry:

```bash
grep -n "7C0000002F00000000AAAA01" .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
```

Example output for a resource file:

```
15:		7C0000012F00000000AAAA01 /* GoogleService-Info.plist in Resources */ = {isa = PBXBuildFile; fileRef = 7C0000002F00000000AAAA01 /* GoogleService-Info.plist */; };
35:		7C0000002F00000000AAAA01 /* GoogleService-Info.plist */ = {isa = PBXFileReference; lastKnownFileType = text.plist.xml; path = "GoogleService-Info.plist"; sourceTree = "<group>"; };
97:				7C0000002F00000000AAAA01 /* GoogleService-Info.plist */,
```

Copy each line to NEW:

| Line of OLD | Place in NEW |
| ----------- | ------------ |
| The line with `isa = PBXFileReference` | Directly above the line `/* End PBXFileReference section */` |
| The line of the `children` list, `<ID> /* <name> */,` | In the `children` list of the `App` group, directly below the line of `AppDelegate.swift` |
| A line with `isa = PBXBuildFile` | Directly above the line `/* End PBXBuildFile section */`. Then copy its build phase line, see below |
| A line that ends with `= {` | The entry is a block. See section 3 |

A line with `isa = PBXBuildFile` puts the file into a build phase. It starts with its own ID. Print the lines of OLD with that ID:

```bash
grep -n "7C0000012F00000000AAAA01" .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
```

The output holds one more line, the build phase line, for example `7C0000012F00000000AAAA01 /* GoogleService-Info.plist in Resources */,`. Copy it to NEW:

| The build phase line ends with | Place in NEW |
| ------------------------------ | ------------ |
| `in Resources */,` | Directly below the line `/* Assets.xcassets in Resources */,` |
| `in Sources */,` | Directly below the line `/* AppDelegate.swift in Sources */,` |

An entry without a line with `isa = PBXBuildFile` is complete with its first two lines. An entitlements file is such an entry. It must never be in a build phase.

Two kinds of lines are not copied. Tell the user about each one:

- A build phase line that ends in another way, for example `in Frameworks */,` or `in Embed Frameworks */,`. The new project has no such entry for a file of the app. Leave out this line and its line with `isa = PBXBuildFile`.
- A line with `baseConfigurationReference`. The old project used the file as the base of a build configuration, for example an own `.xcconfig` file.

## 3. Blocks: Localized Files and Subfolders

Print the block of an entry whose first line ends with `= {`:

```bash
sed -n '/7C0000062F00000000AAAA01 .* = {$/,/};/p' .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
```

**The block has `isa = PBXVariantGroup`.** The entry is a localized file, for example `Localizable.strings`. The block has one child per language:

```
		7C0000062F00000000AAAA01 /* Localizable.strings */ = {
			isa = PBXVariantGroup;
			children = (
				7C0000082F00000000AAAA01 /* de */,
			);
			name = Localizable.strings;
			sourceTree = "<group>";
		};
```

1. Copy the whole block to NEW, directly above the line `/* End PBXVariantGroup section */`.
2. For each child, print the lines of OLD with the ID of the child. Copy the line with `isa = PBXFileReference` to NEW, as in section 2.
3. Copy the other lines of the entry as in section 2: the line of the `children` list of the `App` group, the line with `isa = PBXBuildFile` and its build phase line.
4. Add each language to the list `knownRegions` in NEW, if the list does not have it yet. Use the names that the list of OLD has:

   ```diff
    			knownRegions = (
    				en,
    				Base,
   +				de,
    			);
   ```

**The block of `LaunchScreen.storyboard` or `Main.storyboard`.** Both files have this block. If the block of OLD has more children than the block of NEW, the app has translated the storyboard. Copy each missing child line into the `children` list of the block in NEW. Then do items 2 and 4 for each of these children.

**The block has `isa = PBXGroup`.** The entry is a subfolder of the `App` group.

1. Copy the whole block to NEW, directly above the line `/* End PBXGroup section */`.
2. Copy the line of the `children` list of the `App` group as in section 2.
3. Carry over every child of the block as in sections 2 and 3. The line of a child in the `children` list is already part of the copied block.

## 4. Carry the Run Script Build Phases Over

List the Run Script phases of OLD and their scripts:

```bash
grep -B1 "isa = PBXShellScriptBuildPhase" .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
grep -n "shellScript = " .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
```

The first command prints the ID and the name of each phase, the name between `/*` and `*/`. A phase whose name starts with `[CP]` belongs to CocoaPods. NEVER carry it over. Every other phase is a build phase of the app.

Read the script of each phase of the app:

- **The script uses a path of CocoaPods, such as `${PODS_ROOT}`.** Do not carry the phase over. The script no longer works and needs the path of the Swift package. Tell the user the name and the script of the phase. The user must add the phase again in Xcode (target `App`, tab **Build Phases**). For the dSYM upload of Firebase Crashlytics, see `references/firebase-plugins.md`.
- **Any other script.** Carry the phase over:

  1. Print the block of the phase with the `sed` command of section 3 and the ID of the phase. Copy the whole block to NEW, directly above the line `/* Begin PBXSourcesBuildPhase section */`.
  2. Find the line of the phase in the `buildPhases` list of OLD. It has the form `<ID> /* <name> */,`. The list is in the block with `isa = PBXNativeTarget` and `name = App;`. Add the line to the `buildPhases` list of that block in NEW. Keep its place relative to the lines `Sources`, `Frameworks` and `Resources`. A phase that stood below `Resources` in OLD goes below `Resources` in NEW.

## 5. Check the Result

Check that the project file is still valid:

```bash
plutil -lint ios/App/App.xcodeproj/project.pbxproj
```

The command must print `ios/App/App.xcodeproj/project.pbxproj: OK`. If it reports an error, see "Error Handling" in `SKILL.md`.

Then count the lines with the name of each carried entry in both files, for example:

```bash
grep -c "GoogleService-Info.plist" .spm-migration-backup/ios/App/App.xcodeproj/project.pbxproj
grep -c "GoogleService-Info.plist" ios/App/App.xcodeproj/project.pbxproj
```

Both commands must print the same number. A lower number for NEW means that a line of the entry is missing, unless section 2 left a line out on purpose. For an entitlements file the numbers also count the `CODE_SIGN_ENTITLEMENTS` lines of Step 7.

The build of Step 10 is the last check. It compiles the Swift files of the app and copies its resources into the app.
