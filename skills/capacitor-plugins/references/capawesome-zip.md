# Zip

Zip and unzip files and directories with support for password-based encryption.

**Package:** `@capawesome-team/capacitor-zip`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/zip/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-zip
npx cap sync
```

## Configuration

### Android

#### Proguard

If using Proguard, add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

#### Variables

The `$zip4jVersion` variable in `android/variables.gradle` can override the default `net.lingala.zip4j:zip4j` version (default: `2.11.5`).

### iOS

#### Minimum Deployment Target

The iOS deployment target must be at least `16.0`. If `ios/App/Podfile` exists, the project uses CocoaPods. Otherwise it uses Swift Package Manager.

With Swift Package Manager, replace **all** occurrences of a lower value in `ios/App/App.xcodeproj/project.pbxproj`. Leave a value of `16.0` or higher as it is:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 15.0;
+IPHONEOS_DEPLOYMENT_TARGET = 16.0;
```

With CocoaPods, set in `ios/App/Podfile`:

```ruby
platform :ios, '16.0'
```

## Usage

### Unzip a file

```typescript
import { Zip } from '@capawesome-team/capacitor-zip';

await Zip.unzip({
  source: 'file:///path/to/archive.zip',
  destination: 'file:///path/to/output/',
  password: 'secret',
});
```

### Zip a file or directory

```typescript
import { Zip } from '@capawesome-team/capacitor-zip';

await Zip.zip({
  source: 'file:///path/to/directory/',
  destination: 'file:///path/to/archive.zip',
  password: 'secret',
});
```

## Notes

- Both `source` and `destination` use file URIs.
- The `password` parameter is optional; omit it for unencrypted archives.
- Compatible with the File Compressor plugin.
