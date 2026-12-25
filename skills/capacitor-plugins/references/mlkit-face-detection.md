# MLKit Face Detection

Unofficial Capacitor plugin for ML Kit Face Detection. Detects faces in images with landmarks, contours, and classification.

**Package:** `@capacitor-mlkit/face-detection`

**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/face-detection.md

## Installation

On iOS, version 9 of the plugin supports CocoaPods and Swift Package Manager (SPM). Version 8 and older support CocoaPods only. In a Capacitor 8 project with SPM, the plugin is left out of the iOS app: tell the user this before the install and ask whether to go on. Check the iOS project before the install:

- `ios/App/Podfile` exists: the project uses CocoaPods. CocoaPods is the supported way to use this plugin on iOS, because Google ships ML Kit only for CocoaPods. Go on.
- `ios/App/CapApp-SPM/Package.swift` exists: the project uses SPM. Support for SPM is experimental. Google ships no Swift packages for ML Kit. With SPM the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of the plugin. Its binaries are rebuilt and changed by a third party and may stop working at any time. Tell the user this and install the plugin only after the user's yes.
- No `ios/` directory exists and the user wants iOS: Capacitor creates new iOS projects with SPM by default. For the supported setup, add the iOS platform with CocoaPods: `npx cap add ios --packagemanager CocoaPods`. Do not do this if `package.json` lists a `@capacitor-firebase/*` plugin in version 9, because such an app must use SPM.

An app that also uses a Capacitor Firebase plugin (`@capacitor-firebase/*`) in version 9 must use SPM, because version 9 of the Capacitor Firebase plugins does not support CocoaPods. Such an app gets ML Kit through the experimental package above. This combination was tested only with `@capacitor-mlkit/barcode-scanning` and Firebase iOS SDK 13.3.0. There the two build and run together without an extra step.

```bash
npm install @capacitor-mlkit/face-detection@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, use `@7` or `@6`.

## Configuration

### Android

Add inside `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data android:name="com.google.mlkit.vision.DEPENDENCIES" android:value="face"/>
```

If the entry already exists for another ML Kit model, add `face` to its comma-separated value, for example `android:value="face,barcode_ui"`.

### iOS

With CocoaPods there is no step.

With SPM, so only if `ios/App/CapApp-SPM/Package.swift` exists, the app must include this resource bundle of ML Kit:

- `GoogleMVFaceDetectorResources.bundle`

Check whether the Xcode project knows the bundle:

```bash
grep -c "GoogleMVFaceDetectorResources.bundle" ios/App/App.xcodeproj/project.pbxproj
```

If the result is `0`, ask the user to do this: download the bundle as a zip file from the [release page of google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm/releases/tag/9.0.4) and unzip it. Then add the bundle to the app target in Xcode, so that it is listed under **Build Phases** > **Copy Bundle Resources**.

## Usage

```typescript
import { FaceDetection, PerformanceMode, LandmarkMode, ContourMode, ClassificationMode } from '@capacitor-mlkit/face-detection';

const { faces } = await FaceDetection.processImage({
  path: 'path/to/image.jpg',
  performanceMode: PerformanceMode.Fast,
  landmarkMode: LandmarkMode.All,
  contourMode: ContourMode.All,
  classificationMode: ClassificationMode.All,
  minFaceSize: 0.1,
  enableTracking: false,
});
```

## Notes

- `processImage()` is Android/iOS only.
- Contour detection returns contours for up to 5 faces.
- Disable face tracking when processing non-consecutive still images.
- No camera permissions needed (processes static images only).
