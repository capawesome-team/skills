# NFC

Capacitor plugin for NFC tag reading, writing, and emulation. Supports NDEF, Host Card Emulation (HCE), and raw command handling.

**Package:** `@capawesome-team/capacitor-nfc`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/nfc/
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-nfc
npx cap sync
```

## Configuration

### Android

#### Features

Add to `android/app/src/main/AndroidManifest.xml` before or after the `application` tag:

```xml
<uses-feature android:name="android.hardware.nfc" android:required="true" />
```

Set `android:required` to `false` if the app can function without NFC.

#### HCE Service

To use Host Card Emulation, add the following service **inside** the `application` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<service android:name=".MyHostApduService" android:exported="true"
         android:permission="android.permission.BIND_NFC_SERVICE">
    <intent-filter>
        <action android:name="android.nfc.cardemulation.action.HOST_APDU_SERVICE"/>
    </intent-filter>
    <meta-data android:name="android.nfc.cardemulation.host_apdu_service"
               android:resource="@xml/apduservice"/>
</service>
```

Create `android/app/src/main/res/xml/apduservice.xml`. This example declares one AID group with two proprietary AIDs:

```xml
<host-apdu-service xmlns:android="http://schemas.android.com/apk/res/android"
           android:description="@string/servicedesc"
           android:requireDeviceUnlock="false">
    <aid-group android:description="@string/aiddescription"
               android:category="other">
        <aid-filter android:name="F0010203040506"/>
        <aid-filter android:name="F0394148148100"/>
    </aid-group>
</host-apdu-service>
```

The file references the string resources `servicedesc` and `aiddescription`. Add both to `android/app/src/main/res/values/strings.xml`. More details: https://developer.android.com/develop/connectivity/nfc/hce#manifest-declaration

#### Launch the app from an NFC tag (optional)

This needs an intent filter in `android/app/src/main/AndroidManifest.xml`. See https://developer.android.com/guide/topics/connectivity/nfc/nfc#dispatching.

#### Proguard

If using Proguard, add to `android/app/proguard-rules.pro`:

```
-keep class io.capawesome.capacitorjs.plugins.** { *; }
```

### iOS

#### Entitlements

The app needs the **Near Field Communication Tag Reading** capability. Add its entitlement by the rule in [ios-entitlements.md](ios-entitlements.md). The entitlements file must contain this key with both values:

```xml
<key>com.apple.developer.nfc.readersession.formats</key>
<array>
    <string>NDEF</string>
    <string>TAG</string>
</array>
```

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NFCReaderUsageDescription</key>
<string>The app enables the reading and writing of various NFC tags.</string>
```

#### Launch the app from an NFC tag (optional)

The tag needs a URI record with a universal link or a supported URL scheme. See https://developer.apple.com/documentation/corenfc/adding_support_for_background_tag_reading.

## Usage

### Read an NFC tag

```typescript
import { Nfc } from '@capawesome-team/capacitor-nfc';

const read = async () => {
  return new Promise((resolve) => {
    Nfc.addListener('nfcTagScanned', async (event) => {
      await Nfc.stopScanSession();
      resolve(event.nfcTag);
    });
    Nfc.startScanSession();
  });
};
```

### Write to an NFC tag

```typescript
import { Nfc, NfcUtils } from '@capawesome-team/capacitor-nfc';

const write = async () => {
  return new Promise((resolve) => {
    const utils = new NfcUtils();
    const { record } = utils.createNdefTextRecord({ text: 'Hello NFC' });

    Nfc.addListener('nfcTagScanned', async (event) => {
      await Nfc.write({ message: { records: [record] } });
      await Nfc.stopScanSession();
      resolve();
    });
    Nfc.startScanSession();
  });
};
```

### Check NFC availability and status

```typescript
import { Nfc } from '@capawesome-team/capacitor-nfc';

const { nfc, hce } = await Nfc.isAvailable(); // hce: Host Card Emulation
const { isEnabled } = await Nfc.isEnabled();
```

### Send raw commands

```typescript
import { Capacitor } from '@capacitor/core';
import { Nfc, NfcTagTechType } from '@capawesome-team/capacitor-nfc';

// Call this inside a `nfcTagScanned` handler.
const readSignature = async () => {
  if (Capacitor.getPlatform() === 'android') {
    await Nfc.connect({ techType: NfcTagTechType.NfcA });
    const result = await Nfc.transceive({ data: [60, 0] });
    await Nfc.close();
    return result;
  }
  return Nfc.transceive({ techType: NfcTagTechType.NfcA, data: [60, 0] });
};
```

### Respond to APDU commands (HCE, Android only)

```typescript
import { Nfc } from '@capawesome-team/capacitor-nfc';

await Nfc.addListener('commandReceived', async (event) => {
  const command = event.data;
  const isSelect = command[0] === 0x00 && command[1] === 0xa4;
  // 0x9000 = success, 0x6D00 = instruction not supported
  await Nfc.respond({ data: isSelect ? [0x90, 0x00] : [0x6d, 0x00] });
});
```

## Notes

- Only one scan session can be active at a time. Always call `stopScanSession()` when done.
- `write()`, `makeReadOnly()`, `erase()`, `format()`, and `transceive()` must be called from within a `nfcTagScanned` handler.
- `makeReadOnly()` is permanent and cannot be undone.
- `format()` is only available on Android.
- `transceive()` is only available on Android and iOS. On Android it requires calling `connect()` first and `close()` after. On iOS pass the `techType` to `transceive()` itself.
- On iOS, the scan session displays a system NFC Reader Session alert. Change its text with `setAlertMessage()` (iOS only).
- `isSupported()` is deprecated. Use `isAvailable()` (since 7.2.0).
- `isEnabled()` works on all platforms. On iOS and Web it tells whether NFC reading is available, because there is no global NFC switch.
- `openSettings()`, `getAntennaInfo()`, `respond()` and the events `commandReceived` and `nfcLinkDeactivated` are only available on Android. The event `scanSessionCanceled` is only available on iOS. `scanSessionError` reports a failed session.
- `checkPermissions()` and `requestPermissions()` are only needed on Web. On Android and iOS they always return `granted`.
- The `NfcUtils` class provides helper methods for creating NDEF records (text, URI, etc.).
