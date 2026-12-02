# Ferrostar Navigation

Unofficial Capacitor plugin for headless turn-by-turn navigation based on the [Ferrostar](https://github.com/stadiamaps/ferrostar) core. The app brings the route and the map. The plugin tracks the user along the route and reports the current instruction, the distances, the remaining time and the snapped location. It can speak the instructions and keep navigating in the background.

**Package:** `@capawesome/capacitor-ferrostar-navigation`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/ferrostar-navigation/

## Installation

On iOS the plugin supports only Swift Package Manager (SPM), because the Ferrostar core is only distributed that way. Check before the install:

- If `ios/App/CapApp-SPM/Package.swift` exists, the project uses SPM. Go on.
- If `ios/App/Podfile` exists, the project uses CocoaPods. Migrate it to SPM first, for example with the `capacitor-app-spm-migration` skill. Do not install the plugin before that.

```bash
npm install @capawesome/capacitor-ferrostar-navigation
npx cap sync
```

## Configuration

### Android

#### Minimum SDK Version

The Ferrostar core requires Android 7.1 (API level 25) or higher. If `minSdkVersion` in `android/variables.gradle` is lower than `25`, raise it:

```diff
 ext {
-    minSdkVersion = 24
+    minSdkVersion = 25
 }
```

#### Desugaring

The Ferrostar core uses the `java.time` API, which needs Android 8.0 (API level 26). If `minSdkVersion` is lower than `26`, enable Java 8+ API desugaring in `android/app/build.gradle`. Add the lines to the existing `android` and `dependencies` blocks:

```groovy
android {
    compileOptions {
        coreLibraryDesugaringEnabled true
    }
}

dependencies {
    coreLibraryDesugaring "com.android.tools:desugar_jdk_libs:2.1.5"
}
```

#### Permissions

Add **before or after** the `application` tag in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Only if the navigation must continue while the app is in the background (`continueInBackground: true`), also add:

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
```

And add this service **inside** the `application` tag:

```xml
<service android:name="com.stadiamaps.ferrostar.core.service.FerrostarForegroundService" android:foregroundServiceType="location" />
```

An app that declares `FOREGROUND_SERVICE_LOCATION` must complete the foreground service declaration in the Google Play Console. Tell the user. The plugin already declares the notification permission for the foreground service.

#### Variables

Optionally defined in `android/variables.gradle` to resolve dependency conflicts:

- `$ferrostarVersion` version of `com.stadiamaps.ferrostar:core` (default: `0.59.0`)

### iOS

#### Minimum Deployment Target

The Ferrostar core requires iOS 16 or higher. Replace **all** occurrences of a lower value in `ios/App/App.xcodeproj/project.pbxproj`. Leave a value of `16.0` or higher as it is:

```diff
-IPHONEOS_DEPLOYMENT_TARGET = 15.0;
+IPHONEOS_DEPLOYMENT_TARGET = 16.0;
```

#### Privacy Descriptions

Add to `ios/App/App/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>The app needs your location to provide turn-by-turn navigation.</string>
```

#### Background Mode

Only if the navigation must continue while the app is in the background (`continueInBackground: true`). Add to `ios/App/App/Info.plist`. If the `UIBackgroundModes` key exists already, add only the `location` string to its array:

```xml
<key>UIBackgroundModes</key>
<array>
  <string>location</string>
</array>
```

## Usage

### Start the navigation

Fetch a route from a routing server in the OSRM format and pass the raw response to the plugin. The plugin uses the first route of the response.

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const startNavigation = async () => {
  const response = await fetch(
    'https://graphhopper.com/api/1/navigate?point=48.1351,11.582&point=48.1374,11.5755&profile=car&key=YOUR_API_KEY',
  );
  await FerrostarNavigation.startNavigation({
    osrmResponseJson: await response.text(),
    voiceLanguage: 'en-US',
  });
};
```

### Listen for state changes

The `navigationStateChanged` event is emitted on every location update. It holds everything that a navigation UI needs.

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const addListeners = async () => {
  await FerrostarNavigation.addListener('navigationStateChanged', event => {
    console.log('Status:', event.status);
    console.log('Instruction:', event.instruction?.text);
    console.log('Next maneuver in:', event.distanceToNextManeuverMeters, 'm');
    console.log('Remaining:', event.distanceRemainingMeters, 'm');
    console.log('Location:', event.location);
  });
  await FerrostarNavigation.addListener('navigationCompleted', () => {
    console.log('You have arrived.');
  });
};
```

### Handle route deviations

The plugin does not fetch routes. When the user leaves the route, fetch a new route from the current location and replace the route of the running session.

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const addListener = async () => {
  await FerrostarNavigation.addListener('routeDeviationDetected', async event => {
    const { latitude, longitude } = event.location;
    const response = await fetch(
      `https://graphhopper.com/api/1/navigate?point=${latitude},${longitude}&point=48.1374,11.5755&profile=car&key=YOUR_API_KEY`,
    );
    await FerrostarNavigation.replaceRoute({
      osrmResponseJson: await response.text(),
    });
  });
};
```

### Simulate the location

Simulate the user location along the route to test without moving.

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const startSimulatedNavigation = async (osrmResponseJson: string) => {
  await FerrostarNavigation.startNavigation({
    osrmResponseJson,
    simulateLocation: true,
    simulationSpeedMultiplier: 4,
  });
};
```

### Control the voice guidance

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const muteVoice = async () => {
  await FerrostarNavigation.muteVoice();
};

const unmuteVoice = async () => {
  await FerrostarNavigation.unmuteVoice();
};
```

### Continue in the background

Needs the background configuration above. On Android, a persistent notification is shown.

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const startBackgroundNavigation = async (osrmResponseJson: string) => {
  await FerrostarNavigation.startNavigation({
    osrmResponseJson,
    continueInBackground: true,
    androidNotification: {
      title: 'Navigation',
    },
  });
};
```

### Stop the navigation

```typescript
import { FerrostarNavigation } from '@capawesome/capacitor-ferrostar-navigation';

const stopNavigation = async () => {
  await FerrostarNavigation.stopNavigation();
};
```

## Notes

- The plugin is headless. It has no map and no UI. Combine it with a map plugin, for example `@capawesome/capacitor-maplibre` (see `references/capawesome-maplibre.md`), and move the map with the `location` of the `navigationStateChanged` event.
- The plugin never calls a routing server. The app fetches the first route and every new route. Any service that returns the OSRM format works, for example OSRM, Valhalla with `format=osrm`, Stadia Maps, the GraphHopper `/navigate` endpoint and Mapbox Directions. Request the response with `steps` and with banner and voice instructions.
- `polylinePrecision` (default `6`) must fit the route geometry. Use `6` for Valhalla, Stadia Maps, GraphHopper and Mapbox (`polyline6`) and `5` for the classic OSRM `polyline` format. `replaceRoute()` takes the option too.
- `startNavigation()` stops a running session first. It requests the location permission by itself if the location is not simulated. On Android it also requests it if `continueInBackground` is `true`.
- With `continueInBackground: true`, start the session while the app is in the foreground. Otherwise the call is rejected.
- `androidNotification` takes `title`, `text`, `icon` (name of a drawable resource), `color` (hex string) and `channelName` (default `'Navigation'`). Android only.
- `NavigationStateChangedEvent` holds `status`, `instruction` (`text`, `secondaryText`, `maneuverType`, `maneuverModifier`), `distanceToNextManeuverMeters`, `distanceRemainingMeters`, `durationRemainingSeconds`, `distanceTraveledMeters`, `location`, `isOffRoute` and `spokenInstructionText`. Most values are `null` while no session is running.
- `NavigationStatus` is `Idle`, `Navigating` or `Complete`. `CourseFiltering` is `SnapToRoute` (default) or `Raw`.
- `routeDeviationThresholdMeters` (default `50`) is the distance from the route line above which the user counts as off route. `0` disables the tracking. `routeDeviationDetected` is emitted once per deviation.
- Voice guidance uses the text-to-speech engine of the device. `speakInstructions` (default `true`) turns it on, `voiceLanguage` takes a BCP 47 language tag, `muteVoice: true` starts the session muted. The mute state lasts until the session is stopped.
- `simulationSpeedMultiplier` is an integer and is only used with `simulateLocation: true`.
- Further distance options of `startNavigation()` with their defaults in meters: `waypointAdvanceDistanceMeters` (`100`), `stepAdvanceEntryDistanceMeters` (`30`), `stepAdvanceExitDistanceMeters` (`5`), `arrivalStepAdvanceDistanceMeters` (`10`).
- No Web support. All methods are only available on Android and iOS.
