# Upgrade 8 → 9: Premium SDKs

This file lists the breaking changes of the Premium SDKs (`@capawesome-team/*`) between their version for Capacitor 8 and their version for Capacitor 9. Part 4 of the procedure in `upgrade-v8-to-v9-plugins.md` uses this file. Read only the blocks of the plugins that the `package.json` of the app lists. Run every search command from the project root.

A `@capawesome-team/*` package that has no block here and is not in the list at the end of this file is in `upgrade-v8-to-v9-plugins-capawesome.md`.

## Contents

- [`@capawesome-team/capacitor-accelerometer`](#capawesome-teamcapacitor-accelerometer)
- [`@capawesome-team/capacitor-admob`](#capawesome-teamcapacitor-admob)
- [`@capawesome-team/capacitor-audio-player`](#capawesome-teamcapacitor-audio-player)
- [`@capawesome-team/capacitor-audio-recorder`](#capawesome-teamcapacitor-audio-recorder)
- [`@capawesome-team/capacitor-background-geolocation`](#capawesome-teamcapacitor-background-geolocation)
- [`@capawesome-team/capacitor-barcode-scanner`](#capawesome-teamcapacitor-barcode-scanner)
- [`@capawesome-team/capacitor-barometer`](#capawesome-teamcapacitor-barometer)
- [`@capawesome-team/capacitor-biometrics`](#capawesome-teamcapacitor-biometrics)
- [`@capawesome-team/capacitor-bluetooth-low-energy`](#capawesome-teamcapacitor-bluetooth-low-energy)
- [`@capawesome-team/capacitor-contacts`](#capawesome-teamcapacitor-contacts)
- [`@capawesome-team/capacitor-document-scanner`](#capawesome-teamcapacitor-document-scanner)
- [`@capawesome-team/capacitor-file-manager`](#capawesome-teamcapacitor-file-manager)
- [`@capawesome-team/capacitor-file-transfer`](#capawesome-teamcapacitor-file-transfer)
- [`@capawesome-team/capacitor-geocoder`](#capawesome-teamcapacitor-geocoder)
- [`@capawesome-team/capacitor-geofences`](#capawesome-teamcapacitor-geofences)
- [`@capawesome-team/capacitor-health`](#capawesome-teamcapacitor-health)
- [`@capawesome-team/capacitor-llm`](#capawesome-teamcapacitor-llm)
- [`@capawesome-team/capacitor-media-session`](#capawesome-teamcapacitor-media-session)
- [`@capawesome-team/capacitor-nfc`](#capawesome-teamcapacitor-nfc)
- [`@capawesome-team/capacitor-oauth`](#capawesome-teamcapacitor-oauth)
- [`@capawesome-team/capacitor-pedometer`](#capawesome-teamcapacitor-pedometer)
- [`@capawesome-team/capacitor-purchases`](#capawesome-teamcapacitor-purchases)
- [`@capawesome-team/capacitor-secure-preferences`](#capawesome-teamcapacitor-secure-preferences)
- [`@capawesome-team/capacitor-share-target`](#capawesome-teamcapacitor-share-target)
- [`@capawesome-team/capacitor-speech-recognition`](#capawesome-teamcapacitor-speech-recognition)
- [`@capawesome-team/capacitor-speech-synthesis`](#capawesome-teamcapacitor-speech-synthesis)
- [`@capawesome-team/capacitor-sqlite`](#capawesome-teamcapacitor-sqlite)
- [`@capawesome-team/capacitor-vault`](#capawesome-teamcapacitor-vault)
- [`@capawesome-team/capacitor-watch`](#capawesome-teamcapacitor-watch)
- [`@capawesome-team/capacitor-wifi`](#capawesome-teamcapacitor-wifi)
- [`@capawesome-team/capacitor-zip`](#capawesome-teamcapacitor-zip)

## `@capawesome-team/capacitor-accelerometer`

**Version:** `9` (Capacitor 8: `8`)

### Accelerometer not available

`getMeasurement()`, `startMeasurementUpdates()`, `stopMeasurementUpdates()`, `checkPermissions()` and `requestPermissions()` now reject with the error code `UNAVAILABLE` if the device has no accelerometer, or on the Web if the browser does not support it. Before, on Android and iOS, `getMeasurement()` and `startMeasurementUpdates()` rejected with an error message and no error code, `stopMeasurementUpdates()` did the same on iOS and resolved on Android, and `checkPermissions()` and `requestPermissions()` returned `granted`. On the Web, the first three already rejected with `UNAVAILABLE`, and `checkPermissions()` and `requestPermissions()` asked the browser for the permission state, which fails with a browser error in most of these browsers. Use `isAvailable()` to check for the accelerometer before you call them.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Accelerometer\.(getMeasurement|startMeasurementUpdates|stopMeasurementUpdates|checkPermissions|requestPermissions)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-admob`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Coarse location on Android

On Android, the Google Mobile Ads SDK has been updated to version `1.7.0`. Since this version, the SDK collects the coarse location for ad requests by default if the user has granted your app the `ACCESS_COARSE_LOCATION` permission. See [Collect coarse location](https://developers.google.com/admob/android/next-gen/targeting#collect_coarse_location) to learn more.

Nothing to change in the code. Tell the user about it if `android/app/src/main/AndroidManifest.xml` has the permission:

```bash
grep -n "ACCESS_COARSE_LOCATION" android/app/src/main/AndroidManifest.xml
```

### Android Gradle variables

The plugin no longer reads `adsMobileSdkVersion` (`com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk`) and `userMessagingPlatformVersion` (`com.google.android.ump:user-messaging-platform`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome-team/capacitor-audio-player`

**Version:** `9` (Capacitor 8: `8`)

### Variables

- On Android, the `androidxMedia3ExoPlayerVersion` variable has been updated to `1.11.1`.
- On Android, the `androidxMedia3SessionVersion` variable has been updated to `1.11.1`.

These are the new defaults. If `android/variables.gradle` sets one of the variables, the app keeps its own version:

```bash
grep -nE "androidxMedia3ExoPlayerVersion|androidxMedia3SessionVersion" android/variables.gradle
```

No hit means that the app uses the new defaults. For a hit, tell the user which version the app sets.

Since version `1.9.0`, the `androidx.media3:media3-exoplayer` library adds the `WAKE_LOCK` permission to the manifest of your app and holds a wake lock during playback by default. Tell the user about the new permission.

## `@capawesome-team/capacitor-audio-recorder`

**Version:** `9` (Capacitor 8: `8`)

### Duration

The `duration` property of the `StopRecordingResult` and `RecordingStoppedEvent` interfaces has been renamed to `durationMs`. On iOS, the value is now in milliseconds instead of seconds, as on Android and Web. On Web, the value is now rounded to a whole number.

`duration` is a common word. So the search finds the places that get the result or the event. Check the code at each hit for the `duration` property:

```bash
grep -rnE "stopRecording\(|recordingStopped|RecordingStoppedEvent|StopRecordingResult" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const { duration } = await AudioRecorder.stopRecording();
+ const { durationMs } = await AudioRecorder.stopRecording();
```

```diff
  await AudioRecorder.addListener('recordingStopped', (event) => {
-   console.log(event.duration);
+   console.log(event.durationMs);
  });
```

If the app converts the iOS value from seconds to milliseconds, remove that conversion.

### Failed event

The `recordingError` event has been renamed to `recordingFailed` and the `RecordingErrorEvent` interface to `RecordingFailedEvent`. The event is emitted on Android, iOS and Web. It always means that the recording has been cancelled, so its status is `INACTIVE` and no audio is available.

```bash
grep -rnE "recordingError|RecordingErrorEvent" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await AudioRecorder.addListener('recordingError', (event: RecordingErrorEvent) => {});
+ await AudioRecorder.addListener('recordingFailed', (event: RecordingFailedEvent) => {});
```

On iOS, the event is no longer emitted when the recording cannot be resumed automatically after an interruption. The recording stays paused in this case.

### Auto resume

On iOS, the `autoResumeAfterInterruption` option of `startRecording(...)` is now `true` by default. The recording resumes automatically after an interruption ends, for example after a phone call, if the system indicates that resuming is appropriate. Set the option to `false` to keep the recording paused.

Ask the user which behavior the app needs. To keep the behavior of version 8, pass the option:

```diff
- await AudioRecorder.startRecording();
+ await AudioRecorder.startRecording({ autoResumeAfterInterruption: false });
```

### Stopped event

On iOS, the `recordingStopped` event is no longer emitted when the recording is cancelled. Check that the app does not wait for this event after `cancelRecording()`.

### Error code

On Web, `cancelRecording()`, `checkPermissions()`, `getRecordingStatus()`, `pauseRecording()`, `requestPermissions()`, `resumeRecording()`, `startRecording(...)` and `stopRecording()` now reject with `UNAVAILABLE` when the browser cannot record audio. Before, `checkPermissions()` resolved with the state of the permission query or with `denied`, `requestPermissions()` resolved with `denied`, `startRecording(...)` rejected with a browser error and the other methods resolved or rejected without a code. If your app handles these cases, check for `UNAVAILABLE` instead.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "AudioRecorder\.(cancelRecording|checkPermissions|getRecordingStatus|pauseRecording|requestPermissions|resumeRecording|startRecording|stopRecording)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-background-geolocation`

**Version:** `0.3` (Capacitor 8: `0.2`)

### Android Gradle variables

The plugin no longer reads `playServicesLocationVersion` (`com.google.android.gms:play-services-location`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome-team/capacitor-barcode-scanner`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Variables

- On Android, the `androidxCameraVersion` variable has been updated to `1.7.0`.

This is the new default. If `android/variables.gradle` sets the variable, the app keeps its own version:

```bash
grep -n "androidxCameraVersion" android/variables.gradle
```

No hit means that the app uses the new default. For a hit, tell the user which version the app sets.

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

The search finds every read of `data.code`. Change only the hits that handle an error of this plugin:

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const code = error.data?.code;
+ const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `mlkitBarcodeScanningVersion` (`com.google.mlkit:barcode-scanning`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Camera not available

These methods now reject with the error code `UNAVAILABLE` if they cannot work on the device:

- `scan(...)` and `startScan(...)` if the device has no camera with the requested `lensFacing`. Before, they rejected with `SCAN_FAILED` on iOS and with an error message and no error code on Android.
- `setTorchEnabled(...)` if the active camera has no torch. Before, it resolved without doing anything.
- On Android and iOS, `checkPermissions()`, `requestPermissions()`, `getZoomRatioRange()`, `pauseScan()`, `resumeScan()`, `setScanFrame(...)`, `setTorchEnabled(...)`, `setZoomRatio(...)` and `stopScan()` if the device has no camera at all. Before, the permission methods returned a permission state and the other methods rejected with `NOT_SCANNING`.
- On the Web, `checkPermissions()`, `requestPermissions()`, `pauseScan()`, `resumeScan()`, `setScanFrame(...)`, `startScan(...)` and `stopScan()` if the browser has no camera access or no `BarcodeDetector` API, which is the case in which `isAvailable()` returns `false`. Before, `checkPermissions()` returned `prompt`, `requestPermissions()` returned `denied`, `startScan(...)` rejected with `PERMISSION_DENIED` or with `UNAVAILABLE` and the other methods rejected with `NOT_SCANNING`.

Use `isAvailable()` and `getAvailableCameras()` to check before you call them.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls and the checks for the old error codes:

```bash
grep -rnE "BarcodeScanner\.(scan|startScan|setTorchEnabled|checkPermissions|requestPermissions|getZoomRatioRange|pauseScan|resumeScan|setScanFrame|setZoomRatio|stopScan)\(|SCAN_FAILED|NOT_SCANNING|ErrorCode\.(ScanFailed|NotScanning)" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

`SCAN_FAILED` and `NOT_SCANNING` still exist for other failures. Change a check for one of them only if it stands for a missing camera.

## `@capawesome-team/capacitor-barometer`

**Version:** `9` (Capacitor 8: `8`)

### Barometer not available

`getMeasurement()`, `startMeasurementUpdates()`, `stopMeasurementUpdates()`, `checkPermissions()` and `requestPermissions()` now reject with the error code `UNAVAILABLE` if the device has no barometer. Before, `stopMeasurementUpdates()` resolved, `checkPermissions()` resolved on iOS, and the other methods rejected with an error message and no error code. Use `isAvailable()` to check for the barometer before you call them.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Barometer\.(getMeasurement|startMeasurementUpdates|stopMeasurementUpdates|checkPermissions|requestPermissions)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `isAvailable()` without usage description

On iOS, `isAvailable()` no longer rejects if the `NSMotionUsageDescription` key is missing in the `Info.plist` file. It now resolves with the availability of the barometer. The other methods still need the key.

## `@capawesome-team/capacitor-biometrics`

**Version:** `0.6` (Capacitor 8: `0.5`)

### Variables

- On Android, the `androidxBiometricVersion` variable has been updated to `1.4.0`.

This is the new default. If `android/variables.gradle` sets the variable, the app keeps its own version:

```bash
grep -n "androidxBiometricVersion" android/variables.gradle
```

No hit means that the app uses the new default. For a hit, tell the user which version the app sets.

### `isAvailable()`

On Web, `isAvailable()` now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. See "Error codes" in `upgrade-v8-to-v9-plugins.md`.

```bash
grep -rnE "Biometrics\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

If the app catches the error of one of these calls to find out that the plugin is not available, read `isAvailable` from the result instead.

## `@capawesome-team/capacitor-bluetooth-low-energy`

**Version:** `9` (Capacitor 8: `8`)

### Scan results

The `deviceScanned` event is now emitted for every advertisement packet and no longer only once per device. On iOS, the system still reports each device only once per scan while the app is in the background. The `allowDuplicates` option of `startScan(...)` has been removed.

```bash
grep -rnE "allowDuplicates" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await BluetoothLowEnergy.startScan({ allowDuplicates: true });
+ await BluetoothLowEnergy.startScan();
```

If your app needs one entry per device, keep the last event of each device:

```ts
const devices = new Map<string, DeviceScannedEvent>();
await BluetoothLowEnergy.addListener('deviceScanned', (event) => {
  devices.set(event.id, event);
});
```

The default of the removed option was `false`. So an app that did not set it got one event per device before. Check the `deviceScanned` listener of the app, also if the search finds nothing.

### Bluetooth LE not available

On Android, all methods except `isAvailable()` and `isExtendedAdvertisingAvailable()` now reject with the error code `UNAVAILABLE` if the device has no Bluetooth LE. Before, they rejected with an error message and no error code, or resolved. Use `isAvailable()` to check before you call them.

On Android, `startScan(...)` now rejects with an error message and no error code if Bluetooth is turned off. Before, it resolved without starting a scan.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "BluetoothLowEnergy\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Characteristic value updates

`setCharacteristicValue(...)` now resolves when the system has taken the value for the subscribed devices. Before, it resolved right away. Several calls are sent one after the other in the order of the calls. If the system does not take a value within 5 seconds, the call rejects with the message "Operation timed out". Use the new `timeout` option to change this time. The value of a call that timed out can still reach a device.

The search finds the calls. Check that each call handles a rejection:

```bash
grep -rnE "setCharacteristicValue\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Advertising start

`startAdvertising(...)` now adds the services first and starts advertising when the system has confirmed all of them. Before, advertising started while the services were still being added. If the system refuses a service, the call now rejects with an error message and no error code, and advertising does not start. Before, the call resolved and the service was missing. The call also rejects while an earlier `startAdvertising(...)` call has not finished, and when `stopAdvertising()` is called before it has finished.

The search finds the calls. Check that each call handles a rejection and that the app does not start two calls at the same time:

```bash
grep -rnE "startAdvertising\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-contacts`

**Version:** `9` (Capacitor 8: `8`)

### Canceled picker

The `pickContact(...)` and `pickContacts(...)` methods now reject with the `USER_CANCELED` error code when the user cancels the picker. Before, they resolved with an empty list. On the Web, an empty selection counts as canceled. The `displayCreateContact(...)` and `displayUpdateContactById(...)` methods reject with the same error code and the message `The user canceled the operation.` when the user cancels the modal. Before, the messages were `displayCreateContact canceled.` and `displayUpdateContactById canceled.`.

The search finds the calls and the checks for the old messages:

```bash
grep -rnE "Contacts\.(pickContact|pickContacts|displayCreateContact|displayUpdateContactById)\(|(displayCreateContact|displayUpdateContactById) canceled" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

At each call, replace a check for an empty list or for an old message with a check for the error code:

```ts
import { Contacts, ErrorCode } from '@capawesome-team/capacitor-contacts';

try {
  const { contacts } = await Contacts.pickContacts();
} catch (error) {
  if (error.code === ErrorCode.UserCanceled) {
    // The user closed the picker.
  }
}
```

## `@capawesome-team/capacitor-document-scanner`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `playServicesMlkitDocumentScannerVersion` (`com.google.android.gms:play-services-mlkit-document-scanner`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### `isAvailable()`

On Web, `isAvailable()` now resolves with `isAvailable: false`. Before, it rejected with `UNIMPLEMENTED`. If your app catches this error, you can remove that code.

```bash
grep -rnE "DocumentScanner\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Document scanner not available

On iOS, `scanDocument(...)` now rejects with the error code `UNAVAILABLE` if the device cannot scan documents. Before, it rejected with an error message and no error code. Handle `UNAVAILABLE` where you handle the other errors of `scanDocument(...)`.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "DocumentScanner\.scanDocument\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-file-manager`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `error.data.code` removed

Errors no longer repeat the error code in `error.data.code`. This applies to the Web and to `readFileAsBlob(...)` on Android and iOS. Read the code from `error.code`.

The search finds every read of `data.code`. Change only the hits that handle an error of this plugin:

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const code = error.data?.code;
+ const code = error.code;
```

### Error code

On Web, the following methods now reject with `UNIMPLEMENTED` instead of `UNAVAILABLE`: `getFileChecksum(...)`, `getPersistedDirectories()`, `persistDirectoryAccess(...)` and `releaseDirectoryAccess(...)`. If your app checks for `UNAVAILABLE` on these methods, check for `UNIMPLEMENTED` instead.

```bash
grep -rnE "FileManager\.(getFileChecksum|getPersistedDirectories|persistDirectoryAccess|releaseDirectoryAccess)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- if (error.code === 'UNAVAILABLE') {
+ if (error.code === 'UNIMPLEMENTED') {
```

On Web, the following methods now reject with `UNAVAILABLE` when the browser does not support the origin private file system: `appendFile(...)`, `clearCache()`, `clearDirectory(...)`, `copyDirectory(...)`, `copyFile(...)`, `createDirectory(...)`, `deleteDirectory(...)`, `deleteFile(...)`, `exists(...)`, `getAppStorageInfo()`, `getDirectorySize(...)`, `getMetadata(...)`, `moveDirectory(...)`, `moveFile(...)`, `readDirectory(...)`, `readFile(...)`, `readFileAsBlob(...)`, `truncateFile(...)` and `writeFile(...)`. `getAppStorageInfo()` and `getDeviceStorageInfo()` also reject with `UNAVAILABLE` when the browser cannot estimate the storage. Before, these methods rejected with a browser error. If your app handles this case, check for `UNAVAILABLE` instead.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "FileManager\.(appendFile|clearCache|clearDirectory|copyDirectory|copyFile|createDirectory|deleteDirectory|deleteFile|exists|getAppStorageInfo|getDeviceStorageInfo|getDirectorySize|getMetadata|moveDirectory|moveFile|readDirectory|readFile|readFileAsBlob|truncateFile|writeFile)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-file-transfer`

**Version:** `0.3` (Capacitor 8: `0.2`)

### OkHttp

On Android, OkHttp has been updated to version `5.5.1`. If another library in your app uses OkHttp 4, Gradle now picks version `5.5.1` for it as well. See the [change log](https://github.com/square/okhttp/blob/master/CHANGELOG.md) for the changes of the library. Tell the user to test the Android features of the other libraries that use OkHttp.

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

The search finds every read of `data.code`. Change only the hits that handle an error of this plugin:

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const code = error.data?.code;
+ const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `okhttpVersion` (`com.squareup.okhttp3:okhttp`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Error code

On Web, the following methods now reject with `UNIMPLEMENTED` instead of `UNAVAILABLE`: `pauseTransferById(...)`, `resumeTransferById(...)`, `startDownload(...)` and `startUpload(...)`. If your app checks for `UNAVAILABLE` on these methods, check for `UNIMPLEMENTED` instead.

On Web, `setConfig(...)` now rejects with `UNIMPLEMENTED`. Before, it resolved without doing anything. Call it on Android and iOS only.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "FileTransfer\.(pauseTransferById|resumeTransferById|startDownload|startUpload|setConfig)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- if (error.code === 'UNAVAILABLE') {
+ if (error.code === 'UNIMPLEMENTED') {
```

## `@capawesome-team/capacitor-geocoder`

**Version:** `9` (Capacitor 8: `8`)

### Geocoder not available

On Android, `geocode(...)` and `geodecode(...)` now reject with the error code `UNAVAILABLE` if the device has no geocoder service. Before, they rejected with an error message and no error code. This plugin has no `isAvailable()` method, so handle `UNAVAILABLE` where you call these methods.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Geocoder\.(geocode|geodecode)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-geofences`

**Version:** `0.4` (Capacitor 8: `0.3`)

### Variables

- On Android, the `androidxWorkVersion` variable has been updated to `2.12.0`.

This is the new default. If `android/variables.gradle` sets the variable, the app keeps its own version:

```bash
grep -n "androidxWorkVersion" android/variables.gradle
```

No hit means that the app uses the new default. For a hit, tell the user which version the app sets.

### Android Gradle variables

The plugin no longer reads `playServicesLocationVersion` (`com.google.android.gms:play-services-location`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### `notifications` option

The `notification` option of the `Geofence` interface has been replaced by `notifications`, which holds one notification per transition type. This allows a different text for enter and exit and no notification at all for a transition type.

`notification` is a common word. The search finds the `addGeofences(...)` calls and every `notification:` property. Change only a property of a geofence object:

```bash
grep -rnE "addGeofences\(|notification:" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
  await Geofences.addGeofences({
    geofences: [
      {
        latitude: 37.33182,
        longitude: -122.03118,
        radius: 200,
-       notification: { title: 'Welcome', text: 'You have entered the area.' },
+       notifications: {
+         enter: { title: 'Welcome', text: 'You have entered the area.' },
+         exit: { title: 'Goodbye', text: 'You have left the area.' },
+       },
      },
    ],
  });
```

The keys of `notifications` are `enter`, `exit` and `androidDwell`. The old option displayed the same notification for every transition type. Ask the user for the texts, or put the old object under each key that the app needs.

Geofences that were added with the old option keep displaying their notification for every transition type until they are added again.

### Notification replacement

A notification now replaces a displayed notification of the same geofence and transition type instead of being displayed next to it. Set the `id` of a notification to control which notifications replace each other.

### `transitionDetected` event

The `geofenceTransition` event has been renamed to `transitionDetected` and its payload interface from `GeofenceTransitionEvent` to `TransitionDetectedEvent`.

```bash
grep -rnE "geofenceTransition|GeofenceTransitionEvent" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- await Geofences.addListener('geofenceTransition', (event: GeofenceTransitionEvent) => {});
+ await Geofences.addListener('transitionDetected', (event: TransitionDetectedEvent) => {});
```

### Initial enter transition on iOS

On iOS, an enter transition is now triggered immediately if the device is already inside a geofence that was just added, as has always been the case on Android. There is no option to skip only this first transition. `notifyOnEnter: false` turns off every enter transition of the geofence.

### Notifications in the foreground on iOS

On iOS, geofence notifications are now also displayed while the app is in the foreground, as on Android.

### Upload notification on Android 11 and older

On Android 11 and older, every upload now displays a system notification for its duration, because the operating system runs the upload as a foreground service.

## `@capawesome-team/capacitor-health`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android variables

The plugin no longer reads the `kotlinVersion` variable, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it in `android/variables.gradle`. See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### `isAvailable()`

On Web, `isAvailable()` now resolves with `isAvailable: false` and the reason `not-supported`. Before, it rejected with `UNIMPLEMENTED`. If your app catches this error, you can remove that code.

```bash
grep -rnE "Health\.isAvailable\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### Error code

On Android, `installHealthConnect()` now rejects with `UNAVAILABLE` on Android 8, which Health Connect does not support. Before, it opened the Play Store and resolved. Check `isAvailable()` before you call this method.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Health\.installHealthConnect\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-llm`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android variables

The plugin no longer reads the `kotlinVersion` variable, because the Android Gradle Plugin now compiles Kotlin itself. The plugin ignores the variable if the app still sets it in `android/variables.gradle`.

The plugin no longer reads `mlkitGenaiPromptVersion` (`com.google.mlkit:genai-prompt`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md` for both variables.

### Error code

On iOS, on a device that cannot run the model, `generateText(...)` and `streamText(...)` now reject with `UNAVAILABLE` instead of `MODEL_NOT_AVAILABLE`. `cancelGeneration(...)`, `createChat(...)` and `deleteChat(...)` also reject with `UNAVAILABLE` on such a device, where they resolved before. On iOS, `MODEL_NOT_AVAILABLE` now only means that the model is not ready yet. If your app checks for `MODEL_NOT_AVAILABLE` to detect an unsupported iOS device, check for `UNAVAILABLE` instead. `getAvailability()` still resolves with the `device-not-eligible` status.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls and the checks for the old error code:

```bash
grep -rnE "Llm\.(generateText|streamText|cancelGeneration|createChat|deleteChat)\(|MODEL_NOT_AVAILABLE|ErrorCode\.ModelNotAvailable" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Change a check only if it stands for a device that cannot run the model:

```diff
- if (error.code === ErrorCode.ModelNotAvailable) {
+ if (error.code === 'UNAVAILABLE') {
```

## `@capawesome-team/capacitor-media-session`

**Version:** `9` (Capacitor 8: `8`)

### Variables

- On Android, the `androidMediaVersion` variable has been updated to `1.8.0`.

This is the new default. If `android/variables.gradle` sets the variable, the app keeps its own version:

```bash
grep -n "androidMediaVersion" android/variables.gradle
```

No hit means that the app uses the new default. For a hit, tell the user which version the app sets.

### Error code

On Web, the `setSeekOffset(...)` method now rejects with `UNIMPLEMENTED` instead of `UNAVAILABLE`. If your app checks for `UNAVAILABLE` on this method, check for `UNIMPLEMENTED` instead.

On Android, the `setCameraActive(...)` and `setMicrophoneActive(...)` methods now reject with `UNIMPLEMENTED`. Before, they rejected without a code.

On Web, the `setCameraActive(...)` and `setMicrophoneActive(...)` methods now reject with `UNAVAILABLE` when the browser does not support them. Before, they rejected with a browser error. If your app handles this case, check for `UNAVAILABLE` instead.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "MediaSession\.(setSeekOffset|setCameraActive|setMicrophoneActive)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-nfc`

**Version:** `9` (Capacitor 8: `8`)

### `NfcUtils`

`NfcUtils` is now exported as a ready-made object and no longer as a class. Remove `new NfcUtils()` and call the methods on `NfcUtils` directly.

```bash
grep -rnE "NfcUtils" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const utils = new NfcUtils();
- const { record } = utils.createNdefTextRecord({ text: 'Hello' });
+ const { record } = NfcUtils.createNdefTextRecord({ text: 'Hello' });
```

If you used `NfcUtils` as a type, use the `INfcUtils` interface instead. A hit that already calls a method on `NfcUtils` directly needs no change.

### NFC not available

Methods that need the NFC hardware now reject with the error code `UNAVAILABLE` if the device has no NFC. This includes the methods that stop a session, such as `stopScanSession()`, and `isEnabled()`, `checkPermissions()` and `requestPermissions()`. Before, some of them resolved without doing anything, `isEnabled()` returned `false`, `checkPermissions()` and `requestPermissions()` returned `granted` on Android and iOS, and the others rejected with an error message and no error code. On iOS, `startScanSession()` no longer fires the `scanSessionError` event in this case. Use `isAvailable()` to check before you call them: the `nfc` property for all methods, and the `hce` property for `respond(...)` on Android and for the card emulation methods on iOS.

On Android, `getAntennaInfo()` also rejects with `UNAVAILABLE` below Android 14. `isAvailable()` does not show this case. Your app can check the Android version itself. Before, it rejected with an error message and no error code.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls and the listeners for `scanSessionError`:

```bash
grep -rnE "Nfc\.[a-zA-Z]+\(|scanSessionError" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `scanSessionCanceled` event

On iOS, the `scanSessionCanceled` event is now only fired when the user cancels the scan session. Before, it was also fired a moment after the app stopped the session with `stopScanSession(...)`.

If the plugin cannot connect to a tag, it ends the session and now fires the `scanSessionError` event with the message "Could not connect to tag.". Before, it fired `scanSessionCanceled` in this case.

The search finds the listeners for both events:

```bash
grep -rnE "scanSessionCanceled|scanSessionError" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

Check each `scanSessionCanceled` listener. If it does work that must also run after the app stops the session itself, for example hiding a scan screen, do that work after `stopScanSession(...)` resolves:

```diff
 await Nfc.stopScanSession();
+hideScanScreen();
```

If the app has a `scanSessionCanceled` listener and no `scanSessionError` listener, a failed connection to a tag no longer reaches the app. Show this to the user and ask whether the app should handle `scanSessionError` too.

## `@capawesome-team/capacitor-oauth`

**Version:** `0.2` (Capacitor 8: `0.1`)

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS. The `handleRedirectCallback(...)` method still passes the error of the provider in `error.data.code`.

The search finds every read of `data.code`. Change only the hits that handle an error of this plugin. Do not change a read that handles an error of `handleRedirectCallback(...)`:

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const code = error.data?.code;
+ const code = error.code;
```

### Android Gradle variables

The plugin no longer reads `appAuthVersion` (`net.openid:appauth`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

### `postLogoutRedirectUrl` is required

`logout(...)` now requires the `postLogoutRedirectUrl` option on all platforms. A call without it rejects. Before, the option was only required on iOS with `BrowserMode.External`.

```bash
grep -rnE "Oauth\.logout\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
  await Oauth.logout({
    issuerUrl: 'https://accounts.google.com',
    idToken: 'YOUR_ID_TOKEN',
+   postLogoutRedirectUrl: 'com.example.app://oauth/logout',
  });
```

A call that already passes `postLogoutRedirectUrl` needs no change. For every other call, ask the user for the URL. Never make one up. The URL must meet these rules:

- It must be registered as a post-logout redirect URL at the provider.
- On Android and iOS it can be a URL with the custom scheme of your app, for example `com.example.app://oauth/logout`.
- On Android, a custom scheme must be the one that you set as `appAuthRedirectScheme`, and an `https` URL needs an App Links intent filter for its path.
- On the Web, it is a URL of your web app.

### Redirect URLs in the in-app browser on iOS

- An `https` `redirectUrl` or `postLogoutRedirectUrl` in the in-app browser now needs the `webcredentials` associated domain for its host. Without it, `login(...)` and `logout(...)` reject at once with the error code `USER_CANCELED` and no longer open the browser. On iOS below 17.4, they always reject at once. A rejected `logout(...)` does not end the session at the provider. Use `BrowserMode.External` for `https` redirect URLs.
- If the provider redirects to a URL that does not match `redirectUrl`, `login(...)` now rejects. Before, it never settled.

The search finds the redirect URLs of the app. An `https` URL in a call without `browserMode: BrowserMode.External` is affected on iOS. Tell the user about each one:

```bash
grep -rnE "redirectUrl|postLogoutRedirectUrl" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### iOS dependencies

If your app also uses another package that depends on AppAuth 2, Swift Package Manager can no longer resolve your app's dependencies. Update that package to a version that supports AppAuth 3. For example, Google Sign-In supports AppAuth 3 from version 10.0.0.

## `@capawesome-team/capacitor-pedometer`

**Version:** `9` (Capacitor 8: `8`)

### Pedometer not available

All methods except `isAvailable()` now reject with the error code `UNAVAILABLE` if the device cannot count steps. This includes `stopMeasurementUpdates()`, `checkPermissions()` and `requestPermissions()`. Before, they rejected with an error message and no error code, or resolved. On Android, the permission prompt no longer shows in this case. Use `isAvailable()` to check for step counting before you call them.

On iOS, `isAvailable()` no longer rejects if the `NSMotionUsageDescription` key is missing in the `Info.plist` file.

On the Web, `checkPermissions()` and `requestPermissions()` now reject with the error code `UNIMPLEMENTED`. Before, they returned `denied`.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Pedometer\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-purchases`

**Version:** `0.5` (Capacitor 8: `0.4`)

### Google Play Billing Library

On Android, the Google Play Billing Library has been updated to version `9.1.0`. If another library in your app uses an older version of the Google Play Billing Library, Gradle now picks version `9.1.0` for it as well. See the [migration guide](https://developer.android.com/google/play/billing/migrate-gpblv9) for the changes of the library. Tell the user to test the purchase flows on Android.

### Android Gradle variables

The plugin no longer reads `googlePlayBillingVersion` (`com.android.billingclient:billing`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome-team/capacitor-secure-preferences`

**Version:** `0.5` (Capacitor 8: `0.4`)

### Keychain items stay on the device on iOS

Values are now stored with the accessibility `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`. They are no longer restored on another device from a backup, so your app must handle a missing value after the user moves to a new device. Values that an earlier version stored keep their old accessibility (`kSecAttrAccessibleWhenUnlocked`) until they are set again.

The search finds the reads. Check that each one handles a missing value:

```bash
grep -rnE "SecurePreferences\.get\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-share-target`

**Version:** `9` (Capacitor 8: `8`)

### Shared content on iOS

The share extension now passes the shared content to your app through the App Group and no longer in the URL. A share from a share extension that has not been updated is ignored. Update the iOS project in these four steps.

**1. App Groups capability.** The main app target and the share extension target both need the "App Groups" capability with the same App Group, in the format `group.<YOUR_APP_IDENTIFIER>` (for example `group.com.example.app`). It is now required for all shared content and no longer for files only. The capability is added in Xcode under "Signing & Capabilities" for each of the two targets. Ask the user to confirm that both targets have it, or to add it.

**2. `ShareViewController.swift`.** Find the file of the share extension:

```bash
grep -rl "class ShareViewController" ios/App
```

A file that contains `pendingShareFileName` is already the new one. Otherwise note the values of the constants `appGroupIdentifier` and `urlScheme` of the file. If a value is still a placeholder such as `group.<YOUR_APP_IDENTIFIER>`, stop and ask the user for the real value. If the file holds other code of the app than the code of the old README, show it to the user before the replacement, because the replacement removes it. Then replace the whole content of the file with the Swift code for `ShareViewController.swift` from the [Installation](https://capawesome.io/docs/sdks/capacitor/share-target.md#installation) section. After the install of version 9, the same section is in `node_modules/@capawesome-team/capacitor-share-target/README.md` under "Share Extension". Set the two constants to the noted values again.

**3. `iosAppGroupId`.** Set the option in the Capacitor configuration (`capacitor.config.json` or `capacitor.config.ts`). It must be the same value as the `appGroupIdentifier` constant of step 2:

```diff
 {
   "plugins": {
+    "ShareTarget": {
+      "iosAppGroupId": "group.com.example.app"
+    }
   }
 }
```

**4. `handleOpenUrl`.** Remove the `ShareTargetPlugin.handleOpenUrl(...)` calls and the import of the plugin from the `App.swift`, `SceneDelegate.swift` or `AppDelegate.swift` file. The method no longer exists. The plugin receives the URL from Capacitor.

```bash
grep -rnE "ShareTargetPlugin\.handleOpenUrl|import ShareTargetPlugin|import CapawesomeTeamCapacitorShareTarget" ios/App/App
```

Remove every hit, together with its comment and its `for` loop if it has one:

```diff
- import ShareTargetPlugin

  func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
-     // Handle share target URLs
-     let _ = ShareTargetPlugin.handleOpenUrl(url)
-
      return ApplicationDelegateProxy.shared.application(app, open: url, options: options)
  }
```

```diff
  func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
-     // Handle share target URLs
-     for context in URLContexts {
-         let _ = ShareTargetPlugin.handleOpenUrl(context.url)
-     }
-
      SceneDelegateProxy.shared.scene(scene, openURLContexts: URLContexts)
  }
```

### Shared content on the Web

The service worker now passes the shared content to your app through the cache and no longer in the URL. A share from a service worker that has not been updated is ignored.

Find the service worker file of the app (`sw.js` in the setup of the plugin):

```bash
grep -rnE "handleShareTarget" --include="*.js" --include="*.ts" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

A function that contains `capawesome_capacitor_share_target_pending_share` is already the new one. Otherwise replace the whole `handleShareTarget` function with the one from the [Web](https://capawesome.io/docs/sdks/capacitor/share-target.md#web) section. After the install of version 9, the same function is in `node_modules/@capawesome-team/capacitor-share-target/README.md` under "Service Worker". Keep the other functions of the file.

## `@capawesome-team/capacitor-speech-recognition`

**Version:** `9` (Capacitor 8: `8`)

### Error code and `isAvailable()`

On Android, `checkPermissions()`, `getLanguages()`, `isListening()`, `requestPermissions()`, `startListening(...)` and `stopListening(...)` now reject with `UNAVAILABLE` when the device has no speech recognition service. Before, none of them rejected with a code in this case.

On Web, `checkPermissions()`, `isListening()`, `requestPermissions()` and `stopListening(...)` now reject with `UNAVAILABLE` when the browser does not support speech recognition. Before, they resolved.

On Android, `getOnDeviceLanguages()`, `downloadOnDeviceLanguage(...)` and `startListening(...)` with `requireOnDeviceRecognition` now reject with `UNAVAILABLE` when the device does not support on-device speech recognition. On iOS, the same applies to `getOnDeviceLanguages()`, `downloadOnDeviceLanguage(...)` and `startListening(...)` with `useSpeechTranscriber` below iOS 26. Before, these methods rejected without a code.

If your app handles these cases, check for `UNAVAILABLE`. Call `isAvailable()` first to find out whether speech recognition works on the device.

On iOS, `isAvailable()` no longer rejects when the `NSSpeechRecognitionUsageDescription` or `NSMicrophoneUsageDescription` key is missing in the `Info.plist` file. Add both keys before you call the other methods.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "SpeechRecognition\.(checkPermissions|getLanguages|isListening|requestPermissions|startListening|stopListening|getOnDeviceLanguages|downloadOnDeviceLanguage)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-speech-synthesis`

**Version:** `9` (Capacitor 8: `8`)

### Error code

On Web, `pause()` and `resume()` now reject with `UNAVAILABLE` when the browser does not support speech synthesis. Before, they rejected with a browser error. If your app handles this case, check for `UNAVAILABLE` instead.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "SpeechSynthesis\.(pause|resume)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-sqlite`

**Version:** `0.6` (Capacitor 8: `0.5`)

### Android Gradle variables

The plugin no longer reads `netZeteticSqlcipherVersion` (`net.zetetic:sqlcipher-android`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### CocoaPods

The plugin supports Swift Package Manager only. See "CocoaPods" in `upgrade-v8-to-v9-plugins.md`.

The `CapawesomeTeamCapacitorSqlite/Plain` and `CapawesomeTeamCapacitorSqlite/SQLCipher` pods no longer exist. With Swift Package Manager, the plugin uses the system SQLite by default. So the `Plain` pod needs no replacement. If you used the `SQLCipher` pod, enable the `SQLCipher` package trait instead.

Find out which pod the app used. The project uses Swift Package Manager at this point, so the `Podfile` is gone. Read its last version from git with the two commands under "The old `Podfile`" in Part 4 of `upgrade-v8-to-v9-plugins.md`. If the Capacitor configuration already has the `SQLCipher` trait for this plugin, there is nothing to do.

If git never had the file, search the web code instead. An app that passes an `encryptionKey` to `open(...)` uses encryption and needs the trait:

```bash
grep -rnE "encryptionKey|changeEncryptionKey" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

To enable the trait, add the following to `capacitor.config.json` (or `capacitor.config.ts`). Package traits require the `swiftToolsVersion` from the example. The `SQLCipher` trait cannot be combined with the `BundledSQLite` trait:

```diff
 {
   "experimental": {
     "ios": {
       "spm": {
+        "swiftToolsVersion": "6.1",
+        "packageTraits": {
+          "@capawesome-team/capacitor-sqlite": ["SQLCipher"]
+        }
       }
     }
   }
 }
```

See the [Swift Package Manager](https://capawesome.io/docs/sdks/capacitor/sqlite.md#swift-package-manager) section for the setup.

### SQLite libraries

The SQLite libraries have been updated. `SQLite.swift` on iOS goes from `0.15.5` to `0.17.0`. SQLCipher goes to `4.21.0` on Android and iOS. Existing encrypted databases can still be opened.

### Bundled SQLite (Android)

The bundled SQLite on Android now comes from [AndroidX SQLite](https://developer.android.com/jetpack/androidx/releases/sqlite) (`androidx.sqlite:sqlite-bundled`) instead of [requery/sqlite-android](https://github.com/requery/sqlite-android), which is no longer updated. If you never set the `capawesomeCapacitorSqliteIncludeRequery` variable, nothing changes for you.

If you did, rename the variable in `android/variables.gradle`. The build fails as long as the old variable is set. The `requeryVersion` variable is no longer read. Remove it:

```bash
grep -nE "capawesomeCapacitorSqliteIncludeRequery|requeryVersion" android/variables.gradle
```

```diff
 ext {
-  capawesomeCapacitorSqliteIncludeRequery = true
+  capawesomeCapacitorSqliteIncludeBundledSqlite = true
-  requeryVersion = '3.49.0'
 }
```

You can also remove the JitPack repository from `android/build.gradle`, unless something else in your app still needs it. Ask the user before you remove it:

```bash
grep -n "jitpack.io" android/build.gradle
```

```diff
 allprojects {
     repositories {
         google()
         mavenCentral()
-        maven { url 'https://jitpack.io' }
     }
 }
```

The version of the library is set by the `androidxSqliteVersion` variable.

Existing database files can still be opened, and the `androidExtensions` option of `open(...)` still loads your extension libraries. The following has changed for an app that had the old variable set. Add this list to the list "test by hand" of the procedure, also when the rename above was the only code change:

- The SQLite version goes from `3.49.0` to `3.50.1`.
- The `LOCALIZED` collation is no longer available, and new databases no longer get an `android_metadata` table.
- `beginTransaction(...)` rejects if a transaction is already active on the database, as on iOS, Web and Electron. Previously nested calls were counted.
- `execute(...)` and `query(...)` reject `values` of an unsupported type. Previously `execute(...)` bound them as `NULL`.
- If an extension library is missing, `open(...)` rejects with the message of the system linker.
- `open(...)` rejects if `androidExtensions` lists the same library more than once, for example with two entry points.
- Messages of SQLite errors have another format, e.g. `Error code: 1, message: no such table: users`. The `data.sqliteCode` property is unchanged.
- New database files use a page size of 4096 bytes instead of 1024 and the `DELETE` journal mode instead of `TRUNCATE`.

### Variables

- On Android, the `androidxSqliteVersion` variable has been updated to `2.7.1`.
- On Android, the `androidxSqliteFrameworkAndroidVersion` variable has been updated to `2.7.1`.

These are the new defaults. If `android/variables.gradle` sets one of the variables, the app keeps its own version:

```bash
grep -nE "androidxSqliteVersion|androidxSqliteFrameworkAndroidVersion" android/variables.gradle
```

No hit means that the app uses the new defaults. For a hit, tell the user which version the app sets.

### Error code

On iOS, `changeEncryptionKey(...)` no longer rejects with `UNIMPLEMENTED` when an option is missing or the database is not found. It now rejects with the message of the error and without a code, as on Android. These errors are mistakes in the call. If your app checks for `UNIMPLEMENTED` on this method, remove that check.

```bash
grep -rnE "changeEncryptionKey\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

### `changeEncryptionKey(...)` without SQLCipher (Android)

On Android, `changeEncryptionKey(...)` now rejects if SQLCipher is not included, as on iOS. Previously the call resolved without changing anything.

### SQLCipher without the variable (Android)

On Android, the plugin now uses SQLCipher only if the `capawesomeCapacitorSqliteIncludeSqlcipher` variable is set to `true`. Previously it also used SQLCipher if your app added the `net.zetetic:sqlcipher-android` library in another way.

The search finds the library and the variable in the Gradle files of the app:

```bash
grep -rnE "sqlcipher-android|capawesomeCapacitorSqliteIncludeSqlcipher" --include="*.gradle" --include="*.kts" --exclude-dir=build android
```

If the app adds the library and does not set the variable, set the variable in `android/variables.gradle`:

```diff
 ext {
+  capawesomeCapacitorSqliteIncludeSqlcipher = true
 }
```

Otherwise the plugin uses the system SQLite, and `open(...)` rejects if an `encryptionKey` is passed.

## `@capawesome-team/capacitor-vault`

**Version:** `0.3` (Capacitor 8: `0.2`)

### Variables

- On Android, the `androidxBiometricVersion` variable has been updated to `1.4.0`.
- On Android, the `androidxLifecycleProcessVersion` variable has been updated to `2.11.1`.

These are the new defaults. If `android/variables.gradle` sets one of the variables, the app keeps its own version:

```bash
grep -nE "androidxBiometricVersion|androidxLifecycleProcessVersion" android/variables.gradle
```

No hit means that the app uses the new defaults. For a hit, tell the user which version the app sets.

### `error.data.code` removed

Errors that the plugin rejects on the Web no longer repeat the error code in `error.data.code`. Read the code from `error.code`, as on Android and iOS.

The search finds every read of `data.code`. Change only the hits that handle an error of this plugin:

```bash
grep -rnE "data\??\.code" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

```diff
- const code = error.data?.code;
+ const code = error.code;
```

### `invalidateOnBiometricEnrollment` with `BIOMETRIC_OR_DEVICE_PASSCODE` vaults

This entry only matters if the search finds a hit:

```bash
grep -rnE "invalidateOnBiometricEnrollment" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

For a `BIOMETRIC_OR_DEVICE_PASSCODE` vault that is created with `invalidateOnBiometricEnrollment: true`, the plugin now checks before every `unlock(...)` whether the device's biometric set has changed. After a change, `unlock(...)` rejects with the `KEY_INVALIDATED` error code on Android and iOS, whichever way the user would authenticate. The app must call `destroy()` and initialize the vault again.

Such a vault can only be created while a biometric is enrolled, which must be a Strong biometric on Android. Otherwise, `initialize(...)` now rejects with the `AUTHENTICATOR_UNAVAILABLE` error code. On a device without an enrolled biometric, create the vault without the option or with another vault type.

This applies to vaults created with version 0.3.0 or later. To apply it to an older vault, the vault must be destroyed and created again. Never add code that destroys an existing vault. `destroy()` deletes all stored values. Tell the user about this point and let the user decide.

## `@capawesome-team/capacitor-watch`

**Version:** `0.2` (Capacitor 8: `0.1`)

### Android Gradle variables

The plugin no longer reads `playServicesWearableVersion` (`com.google.android.gms:play-services-wearable`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

## `@capawesome-team/capacitor-wifi`

**Version:** `9` (Capacitor 8: `8`)

### Wi-Fi not available

On Android, all methods now reject with the error code `UNAVAILABLE` if the device has no Wi-Fi. Before, `checkPermissions()` and `requestPermissions()` resolved, and the other methods rejected with an error message and no error code. This plugin has no `isAvailable()` method, so handle `UNAVAILABLE` where you call these methods.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Wifi\.[a-zA-Z]+\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## `@capawesome-team/capacitor-zip`

**Version:** `9` (Capacitor 8: `8`)

### Android Gradle variables

The plugin no longer reads `zip4jVersion` (`net.lingala.zip4j:zip4j`). See "Removed Gradle variables" in `upgrade-v8-to-v9-plugins.md`.

### Error code

On Web, `zip(...)` and `unzip(...)` now reject with `UNIMPLEMENTED`. Before, they rejected without a code. If your app catches this error on Web, you can check for `UNIMPLEMENTED`.

See "Error codes" in `upgrade-v8-to-v9-plugins.md`. The search finds the calls:

```bash
grep -rnE "Zip\.(zip|unzip)\(" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.vue" --include="*.svelte" --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=www --exclude-dir=build --exclude-dir=ios --exclude-dir=android .
```

## Plugins without a breaking change of their own

- `@capawesome-team/capacitor-calendar` (version `0.2`)
- `@capawesome-team/capacitor-file-compressor` (version `9`)
- `@capawesome-team/capacitor-printer` (version `9`)
- `@capawesome-team/capacitor-zeroconf` (version `0.2`)
