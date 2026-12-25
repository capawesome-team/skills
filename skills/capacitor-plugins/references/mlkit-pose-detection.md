# MLKit Pose Detection

Unofficial Capacitor plugin for ML Kit Pose Detection. Detects the pose of a person in an image as 33 skeletal landmarks on the device.

**Package:** `@capacitor-mlkit/pose-detection`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/pose-detection.md

## Installation

On iOS, version 9 of the plugin supports CocoaPods and Swift Package Manager (SPM). Version 8 and older support CocoaPods only. In a Capacitor 8 project with SPM, the plugin is left out of the iOS app: tell the user this before the install and ask whether to go on. Check the iOS project before the install:

- `ios/App/Podfile` exists: the project uses CocoaPods. CocoaPods is the supported way to use this plugin on iOS, because Google ships ML Kit only for CocoaPods. Go on.
- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Support for SPM is experimental. Google ships no Swift packages for ML Kit. With SPM the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugin. Its binaries are rebuilt and changed by a third party and may stop working at any time. Tell the user this and install the plugin only after the user's yes.
- No `ios/` directory exists and the user wants iOS: Capacitor creates new iOS projects with SPM by default. For the supported setup, add the iOS platform with CocoaPods: `npx cap add ios --packagemanager CocoaPods`. Do not do this if `package.json` lists a `@capacitor-firebase/*` plugin in version 9, because such an app must use SPM.

An app that also uses a Capacitor Firebase plugin (`@capacitor-firebase/*`) in version 9 must use SPM, because version 9 of the Capacitor Firebase plugins does not support CocoaPods. Such an app gets ML Kit through the experimental package above. This combination was tested only with `@capacitor-mlkit/barcode-scanning` and Firebase iOS SDK 13.3.0. There the two build and run together without an extra step.

```bash
npm install @capacitor-mlkit/pose-detection@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. This plugin has no version for Capacitor 7 or older.

## Configuration

### Android

No configuration required.

### iOS

With CocoaPods there is no step.

With SPM, so only if `ios/App/CapApp-SPM/Package.swift` exists, the app must include these resource bundles of ML Kit:

- `MLKitPoseDetectionFastResources.bundle`
- `MLKitPoseDetectionAccurateResources.bundle`
- `MLKitPoseDetectionCommonResources.bundle`
- `MLKitXenoResources.bundle`

Check for each bundle whether the Xcode project knows it:

```bash
grep -c "MLKitPoseDetectionFastResources.bundle" ios/App/App.xcodeproj/project.pbxproj
grep -c "MLKitPoseDetectionAccurateResources.bundle" ios/App/App.xcodeproj/project.pbxproj
grep -c "MLKitPoseDetectionCommonResources.bundle" ios/App/App.xcodeproj/project.pbxproj
grep -c "MLKitXenoResources.bundle" ios/App/App.xcodeproj/project.pbxproj
```

For each bundle with the result `0`, ask the user to do this: download the bundle as a zip file from the [release page of google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm/releases/tag/9.0.4) and unzip it. Then add the bundle to the app target in Xcode, so that it is listed under **Build Phases** > **Copy Bundle Resources**.

## Usage

```typescript
import { PoseDetection, PerformanceMode } from '@capacitor-mlkit/pose-detection';

const { poses } = await PoseDetection.processImage({
  path: 'path/to/image.jpg',
  performanceMode: PerformanceMode.Base,
});
for (const pose of poses) {
  console.log(pose.landmarks); // 33 landmarks
}
```

## Notes

- The underlying ML Kit Pose Detection API is in **beta**.
- `processImage()` is only available on Android and iOS; the Web platform is not supported by the underlying ML Kit SDK.
- Returns at most one pose per image. `PerformanceMode.Accurate` is slower but more precise than `PerformanceMode.Base` (default).
