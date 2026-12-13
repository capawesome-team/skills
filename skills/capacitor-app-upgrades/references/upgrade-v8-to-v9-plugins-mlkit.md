# Upgrade 8 → 9: Capacitor ML Kit plugins

This file lists the breaking changes of the Capacitor ML Kit plugins between their version for Capacitor 8 and their version for Capacitor 9. Part 4 of the procedure in `upgrade-v8-to-v9-plugins.md` uses this file. Read only the blocks of the plugins that are in the app's `package.json`, and run every `grep` command from the project root.

## Contents

- [`@capacitor-mlkit/barcode-scanning`](#capacitor-mlkitbarcode-scanning)
- [`@capacitor-mlkit/digital-ink-recognition`](#capacitor-mlkitdigital-ink-recognition)
- [`@capacitor-mlkit/document-scanner`](#capacitor-mlkitdocument-scanner)
- [`@capacitor-mlkit/entity-extraction`](#capacitor-mlkitentity-extraction)
- [`@capacitor-mlkit/face-detection`](#capacitor-mlkitface-detection)
- [`@capacitor-mlkit/face-mesh-detection`](#capacitor-mlkitface-mesh-detection)
- [`@capacitor-mlkit/genai-image-description`](#capacitor-mlkitgenai-image-description)
- [`@capacitor-mlkit/genai-prompt`](#capacitor-mlkitgenai-prompt)
- [`@capacitor-mlkit/genai-proofreading`](#capacitor-mlkitgenai-proofreading)
- [`@capacitor-mlkit/genai-rewriting`](#capacitor-mlkitgenai-rewriting)
- [`@capacitor-mlkit/genai-speech-recognition`](#capacitor-mlkitgenai-speech-recognition)
- [`@capacitor-mlkit/genai-summarization`](#capacitor-mlkitgenai-summarization)
- [`@capacitor-mlkit/image-labeling`](#capacitor-mlkitimage-labeling)
- [`@capacitor-mlkit/language-identification`](#capacitor-mlkitlanguage-identification)
- [`@capacitor-mlkit/object-detection`](#capacitor-mlkitobject-detection)
- [`@capacitor-mlkit/pose-detection`](#capacitor-mlkitpose-detection)
- [`@capacitor-mlkit/selfie-segmentation`](#capacitor-mlkitselfie-segmentation)
- [`@capacitor-mlkit/smart-reply`](#capacitor-mlkitsmart-reply)
- [`@capacitor-mlkit/subject-segmentation`](#capacitor-mlkitsubject-segmentation)
- [`@capacitor-mlkit/text-recognition`](#capacitor-mlkittext-recognition)
- [`@capacitor-mlkit/translation`](#capacitor-mlkittranslation)

## `@capacitor-mlkit/barcode-scanning`

**Version:** `9` (Capacitor 8: `8`)

### Variables

On Android, the default of these variables is now `1.7.0`:

- `androidxCameraCamera2Version`
- `androidxCameraCoreVersion`
- `androidxCameraLifecycleVersion`
- `androidxCameraViewVersion`

If `android/variables.gradle` sets one of these variables, the app keeps its own value and does not get the new default. Tell the user if that value is lower than `1.7.0`.

### Android Gradle variables

The plugin no longer reads these variables. See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

- `listenableFutureVersion` (`com.google.guava:listenablefuture`)
- `mlkitBarcodeScanningVersion` (`com.google.mlkit:barcode-scanning`)
- `playServicesCodeScannerVersion` (`com.google.android.gms:play-services-code-scanner`)

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

The plugin was not part of the iOS app before, so the iOS setup of the plugin may be missing. The plugin needs a usage description for the camera. Do this check also if no other search of this block had a hit:

```bash
grep -n "NSCameraUsageDescription" ios/App/App/Info.plist
```

If the command prints nothing, add the key to `ios/App/App/Info.plist`. Without it, iOS ends the app when the plugin opens the camera. Ask the user for the text that fits the app:

```diff
+<key>NSCameraUsageDescription</key>
+<string>The app enables the scanning of various barcodes.</string>
```

### Error codes

More methods now reject with the error code `UNAVAILABLE` if the device cannot do the job:

- On Android and iOS, `startScan(...)`, `stopScan()`, `enableTorch()`, `disableTorch()`, `toggleTorch()`, `isTorchEnabled()`, `setZoomRatio(...)`, `getZoomRatio()`, `getMinZoomRatio()` and `getMaxZoomRatio()` reject on a device without a camera.
- On Android and iOS, `checkPermissions()` and `requestPermissions()` reject on a device without a camera, for example the iOS Simulator. Before, they resolved with a permission state.
- On Android and iOS, `startScan(...)` rejects if the device has no camera with the requested lens facing. On iOS, `scan(...)` does the same. Both no longer ask for the camera permission on such a device.
- On Android and iOS, `enableTorch()`, `disableTorch()`, `toggleTorch()` and `isTorchEnabled()` reject during a scan if the camera has no torch. Before, the first three resolved without doing anything. `isTorchEnabled()` resolved with `enabled: false` on iOS and with a value that did not match the torch on Android.
- On Web, `startScan(...)` rejects if the browser has no `getUserMedia()`.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

On Android, `isTorchAvailable()` now checks the camera of the active scan, as on iOS. Without an active scan, it resolves with `available: false`. Before, it told whether the device has a flash at all. The app must call it after `startScan(...)` has resolved.

Without an active scan, `enableTorch()`, `toggleTorch()` and `setZoomRatio(...)` now reject with the message "There is no active scan session." Before, they resolved without doing anything. On iOS, `getZoomRatio()`, `getMinZoomRatio()` and `getMaxZoomRatio()` now use the same message.

```bash
grep -rnE "BarcodeScanner\.(startScan|stopScan|scan|enableTorch|disableTorch|toggleTorch|isTorchEnabled|isTorchAvailable|setZoomRatio|getZoomRatio|getMinZoomRatio|getMaxZoomRatio|checkPermissions|requestPermissions)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Another plugin can export an object with the same name, so change only the files that import `BarcodeScanner` from `@capacitor-mlkit/barcode-scanning`. If the app handles the cases above, check for the `UNAVAILABLE` error code. Make sure that the torch and zoom calls run only during a scan, and that `isTorchAvailable()` runs after `startScan(...)` has resolved.

## `@capacitor-mlkit/digital-ink-recognition`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitDigitalInkRecognitionVersion` (`com.google.mlkit:digital-ink-recognition`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/document-scanner`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `scanDocument(...)`, `isGoogleDocumentScannerModuleAvailable()` and `installGoogleDocumentScannerModule()` already rejected with `UNIMPLEMENTED`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "DocumentScanner\.(addListener|removeAllListeners)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each hit. Another plugin can export an object with the same name, so change only the files that import `DocumentScanner` from `@capacitor-mlkit/document-scanner`. If the folder `ios` exists, make sure that each hit runs only on Android.

The CocoaPods pod `CapacitorMlkitDocumentScanner` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitDocumentScannerVersion` (`com.google.android.gms:play-services-mlkit-document-scanner`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/entity-extraction`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitEntityExtractionVersion` (`com.google.mlkit:entity-extraction`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/face-detection`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitFaceDetectionVersion` (`com.google.mlkit:face-detection`) and `playServicesMlkitFaceDetectionVersion` (`com.google.android.gms:play-services-mlkit-face-detection`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/face-mesh-detection`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `processImage(...)` already rejected with `UNIMPLEMENTED`. The app code needs no change.

The CocoaPods pod `CapacitorMlkitFaceMeshDetection` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitFaceMeshDetectionVersion` (`com.google.mlkit:face-mesh-detection`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/genai-image-description`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `checkFeatureStatus()`, `describeImage(...)` and `downloadFeature()` rejected with `UNAVAILABLE`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "GenAiImageDescription\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android. If the app checks for the error code `UNAVAILABLE` on an error of one of these calls on iOS, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

Do not change a check of `FeatureStatus.Unavailable`. It is a result of `checkFeatureStatus()`, not an error code.

The CocoaPods pod `CapacitorMlkitGenaiImageDescription` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitGenaiImageDescriptionVersion` (`com.google.mlkit:genai-image-description`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/genai-prompt`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `checkFeatureStatus()`, `downloadFeature()` and `generateContent(...)` rejected with `UNAVAILABLE`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "GenAiPrompt\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android. If the app checks for the error code `UNAVAILABLE` on an error of one of these calls on iOS, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

Do not change a check of `FeatureStatus.Unavailable`. It is a result of `checkFeatureStatus()`, not an error code.

The CocoaPods pod `CapacitorMlkitGenaiPrompt` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitGenaiPromptVersion` (`com.google.mlkit:genai-prompt`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/genai-proofreading`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `checkFeatureStatus(...)`, `downloadFeature(...)` and `proofread(...)` rejected with `UNAVAILABLE`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "GenAiProofreading\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android. If the app checks for the error code `UNAVAILABLE` on an error of one of these calls on iOS, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

Do not change a check of `FeatureStatus.Unavailable`. It is a result of `checkFeatureStatus(...)`, not an error code.

The CocoaPods pod `CapacitorMlkitGenaiProofreading` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitGenaiProofreadingVersion` (`com.google.mlkit:genai-proofreading`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/genai-rewriting`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `checkFeatureStatus(...)`, `downloadFeature(...)` and `rewrite(...)` rejected with `UNAVAILABLE`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "GenAiRewriting\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android. If the app checks for the error code `UNAVAILABLE` on an error of one of these calls on iOS, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

Do not change a check of `FeatureStatus.Unavailable`. It is a result of `checkFeatureStatus(...)`, not an error code.

The CocoaPods pod `CapacitorMlkitGenaiRewriting` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitGenaiRewritingVersion` (`com.google.mlkit:genai-rewriting`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/genai-speech-recognition`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `checkFeatureStatus(...)`, `checkPermissions()`, `downloadFeature(...)`, `requestPermissions()`, `startRecognition(...)` and `stopRecognition()` rejected with `UNAVAILABLE`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "GenAiSpeechRecognition\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android. If the app checks for the error code `UNAVAILABLE` on an error of one of these calls on iOS, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

Do not change a check of `FeatureStatus.Unavailable`. It is a result of `checkFeatureStatus(...)`, not an error code.

The CocoaPods pod `CapacitorMlkitGenaiSpeechRecognition` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android variables

The plugin no longer reads `mlkitGenaiSpeechRecognitionVersion` (`com.google.mlkit:genai-speech-recognition`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

The `kotlinVersion` variable is no longer used either, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it in `android/variables.gradle`.

## `@capacitor-mlkit/genai-summarization`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `checkFeatureStatus(...)`, `downloadFeature(...)` and `summarize(...)` rejected with `UNAVAILABLE`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "GenAiSummarization\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android. If the app checks for the error code `UNAVAILABLE` on an error of one of these calls on iOS, check for `UNIMPLEMENTED` instead:

```diff
-if (error.code === 'UNAVAILABLE') {
+if (error.code === 'UNIMPLEMENTED') {
```

Do not change a check of `FeatureStatus.Unavailable`. It is a result of `checkFeatureStatus(...)`, not an error code.

The CocoaPods pod `CapacitorMlkitGenaiSummarization` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitGenaiSummarizationVersion` (`com.google.mlkit:genai-summarization`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/image-labeling`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitImageLabelingVersion` (`com.google.mlkit:image-labeling`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/language-identification`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitLanguageIdVersion` (`com.google.mlkit:language-id`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/object-detection`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitObjectDetectionVersion` (`com.google.mlkit:object-detection`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/pose-detection`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitPoseDetectionVersion` (`com.google.mlkit:pose-detection`) and `mlkitPoseDetectionAccurateVersion` (`com.google.mlkit:pose-detection-accurate`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/selfie-segmentation`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitSelfieSegmentationVersion` (`com.google.mlkit:segmentation-selfie`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/smart-reply`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitSmartReplyVersion` (`com.google.mlkit:smart-reply`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/subject-segmentation`

**Version:** `9` (Capacitor 8: `8`)

### iOS support

This plugin is only available on Android and no longer ships any iOS code. On iOS, every method now rejects with the error code `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

Before, `processImage(...)`, `isGoogleSubjectSegmentationModuleAvailable()` and `installGoogleSubjectSegmentationModule()` already rejected with `UNIMPLEMENTED`. `addListener(...)` and `removeAllListeners()` resolved without doing anything. They now reject too.

```bash
grep -rnE "SubjectSegmentation\.(addListener|removeAllListeners)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the folder `ios` exists, make sure that each hit runs only on Android.

The CocoaPods pod `CapacitorMlkitSubjectSegmentation` is gone. Step 5 of `SKILL.md` runs `npx cap sync`, which removes it from the iOS project.

### Android Gradle variables

The plugin no longer reads `mlkitSubjectSegmentationVersion` (`com.google.android.gms:play-services-mlkit-subject-segmentation`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capacitor-mlkit/text-recognition`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads these variables. See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

- `mlkitTextRecognitionVersion` (`com.google.mlkit:text-recognition`)
- `mlkitTextRecognitionChineseVersion` (`com.google.mlkit:text-recognition-chinese`)
- `mlkitTextRecognitionDevanagariVersion` (`com.google.mlkit:text-recognition-devanagari`)
- `mlkitTextRecognitionJapaneseVersion` (`com.google.mlkit:text-recognition-japanese`)
- `mlkitTextRecognitionKoreanVersion` (`com.google.mlkit:text-recognition-korean`)

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## `@capacitor-mlkit/translation`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `mlkitTranslateVersion` (`com.google.mlkit:translate`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Swift Package Manager

An app that uses Swift Package Manager (SPM) for its iOS project now includes this plugin on iOS. Before, the Capacitor CLI left the plugin out of such an app. Support for SPM is experimental. With SPM, the plugin loads ML Kit from [google-mlkit-swiftpm](https://github.com/d-date/google-mlkit-swiftpm), an unofficial community package. It is not from Google and not from the authors of this plugin, and it may stop working at any time. CocoaPods is the supported way to use this plugin on iOS.

This entry applies only if the folder `ios` exists and the file `ios/App/Podfile` does not. Then tell the user about it, build the iOS app after `npx cap sync` and test the plugin on iOS. The plugin was not part of the iOS app before, so its iOS setup may be missing. Read the section "Swift Package Manager" of `node_modules/<package>/README.md`. If it lists a resource bundle, run `grep -c "<bundle name>" ios/App/App.xcodeproj/project.pbxproj`. For each bundle with the result `0`, give the user the steps of that README. Without the bundle, the feature of the plugin has no model on iOS.

## Plugins without a breaking change of their own

None. Every Capacitor ML Kit plugin has a block in this file.
