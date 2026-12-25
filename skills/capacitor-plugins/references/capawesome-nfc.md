# NFC

Capacitor plugin for NFC tag reading, writing, and emulation. Supports NDEF, Host Card Emulation (HCE), and raw command handling.

**Package:** `@capawesome-team/capacitor-nfc`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/nfc.md
**Availability:** [Premium SDK](https://capawesome.io/sdks/). Needs a Capawesome Cloud plan and a license key.

## Installation

The registry and the license key are set up in Step 4 of `SKILL.md`. Then install the package:

```bash
npm install @capawesome-team/capacitor-nfc@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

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
<service android:name="io.capawesome.capacitorjs.plugins.nfc.NfcHostApduService" android:exported="true"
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

#### Host Card Emulation (HCE, optional)

Host Card Emulation on iOS is experimental and can change in a minor release. It needs iOS 17.4 or later and an entitlement that Apple must approve. The Account Holder of the Apple Developer Program membership requests it with the HCE Entitlement Request Form: https://developer.apple.com/contact/request/hce-entitlement/. Apple limits the entitlement to organizations and users in the European Economic Area.

After Apple has granted the entitlement, add these keys to `ios/App/App/App.entitlements` by the rule in [ios-entitlements.md](ios-entitlements.md). Replace the value with the AIDs that are registered with Apple. Each AID must be a hexadecimal string with an even number of 10 to 32 digits:

```xml
<key>com.apple.developer.nfc.hce</key>
<true/>
<key>com.apple.developer.nfc.hce.iso7816.select-identifier-prefixes</key>
<array>
    <string>F0010203040506</string>
</array>
```

Call `startEmulation(...)` only if the app has these entitlements. Without them the app ends. The app also ends if an AID is not valid.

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
    const { record } = NfcUtils.createNdefTextRecord({ text: 'Hello NFC' });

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

### Respond to APDU commands (HCE, Android and iOS)

On Android, Host Card Emulation runs through the registered service. On iOS, start an emulation session with `startEmulation(...)` and stop it with `stopEmulation()`.

```typescript
import { Capacitor } from '@capacitor/core';
import { Nfc } from '@capawesome-team/capacitor-nfc';

await Nfc.addListener('commandReceived', async (event) => {
  const command = event.data;
  const isSelect = command[0] === 0x00 && command[1] === 0xa4;
  // 0x9000 = success, 0x6D00 = instruction not supported
  await Nfc.respond({ data: isSelect ? [0x90, 0x00] : [0x6d, 0x00] });
});

// iOS only. Call this only if the app has the HCE entitlements.
if (Capacitor.getPlatform() === 'ios') {
  await Nfc.startEmulation({ alertMessage: 'Keep your iPhone near the reader.' });
}

// Later, on iOS only:
if (Capacitor.getPlatform() === 'ios') {
  await Nfc.stopEmulation();
}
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
- `openSettings()` and `getAntennaInfo()` are only available on Android. `respond()` and the events `commandReceived` and `nfcLinkDeactivated` are only available on Android and iOS. The event `scanSessionCanceled` is only available on iOS. It fires only when the user cancels the scan session, not when the app stops the session with `stopScanSession()`. `scanSessionError` reports a failed session, for example when the plugin cannot connect to a tag.
- `startEmulation()`, `stopEmulation()` and the event `emulationFailed` are only available on iOS and are experimental. On iOS, card emulation only supports ISO 7816-4 commands over ISO 14443-4. An emulation lasts up to 60 seconds. After that, call `startEmulation()` again.
- `checkPermissions()` and `requestPermissions()` are only needed on Web. On Android and iOS they return `granted` on a device with NFC.
- On a device without NFC, the methods that need the NFC hardware reject with the error code `UNAVAILABLE`. This includes `stopScanSession()`, `isEnabled()`, `checkPermissions()` and `requestPermissions()`. Call `isAvailable()` first. Check the `nfc` property for all methods. Check the `hce` property for `respond()` on Android and for `startEmulation()` and `stopEmulation()` on iOS.
- On Android, `getAntennaInfo()` rejects with `UNAVAILABLE` below Android 14. `isAvailable()` does not show this case.
- `NfcUtils` is a ready-made object with helper methods for creating NDEF records (text, URI, etc.). Call the methods on `NfcUtils` directly, for example `NfcUtils.createNdefTextRecord(...)`. Its type is the `INfcUtils` interface.
