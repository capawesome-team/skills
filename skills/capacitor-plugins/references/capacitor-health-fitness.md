# Health Fitness

Access Android Health Connect and Apple HealthKit data for health and fitness apps.

**Package:** `@capacitor/health-fitness`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/health-fitness

## Installation

```bash
npm install @capacitor/health-fitness@2
npx cap sync
```

This installs version 2, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/health-fitness@2` |
| 8 | `@capacitor/health-fitness@1` |

The plugin has no version for Capacitor 7 or 6.

## Configuration

### iOS

Add to `ios/App/App/Info.plist`. If the `UIBackgroundModes` key exists already, add only the two strings to its array:

```xml
<key>NSHealthShareUsageDescription</key>
<string>App needs to share health data</string>
<key>NSHealthUpdateUsageDescription</key>
<string>App needs to use health data</string>
<key>UIBackgroundModes</key>
<array>
  <string>fetch</string>
  <string>processing</string>
</array>
<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
  <string>com.outsystems.health.default</string>
</array>
```

`NSHealthShareUsageDescription` is the message for read access, `NSHealthUpdateUsageDescription` the message for write access. `UIBackgroundModes` and `BGTaskSchedulerPermittedIdentifiers` are needed for the background jobs of `setBackgroundJob()`.

The app also needs the **HealthKit** capability. Add its entitlements by the rule in [ios-entitlements.md](ios-entitlements.md):

```xml
<key>com.apple.developer.healthkit</key>
<true/>
<key>com.apple.developer.healthkit.access</key>
<array/>
<key>com.apple.developer.healthkit.background-delivery</key>
<true/>
<key>com.apple.developer.healthkit.recalibrate-estimates</key>
<true/>
```

`com.apple.developer.healthkit` is required for any HealthKit access. `background-delivery` is needed for the background jobs. `recalibrate-estimates` is needed to read or write the estimate variables, for example `WALKING_SPEED`. The entitlements must be set for Debug and Release.

### Android

The plugin ships a hook that runs on every `npx cap sync`. It writes the Health Connect permissions into `android/app/src/main/AndroidManifest.xml`. Do not add these permissions by hand. Configure them in a file that the hook reads, and create this file before the sync.

Create `android/healthfitness.config.json` (next to `android/app/`). Declare only the variables that the app uses. Ask the user for the URL of the privacy policy:

```json
{
  "permissions": {
    "STEPS": "Read",
    "HEART_RATE": "Read",
    "WEIGHT": "ReadWrite"
  },
  "privacyPolicyUrl": "https://example.com/privacy-policy"
}
```

- `permissions`: one entry per variable with the value `Read`, `Write` or `ReadWrite`. Variables: `HEART_RATE`, `STEPS`, `WEIGHT`, `HEIGHT`, `CALORIES_BURNED`, `SLEEP`, `BLOOD_PRESSURE`, `BLOOD_GLUCOSE`, `BODY_FAT_PERCENTAGE`, `BASAL_METABOLIC_RATE`, `WALKING_SPEED`, `DISTANCE`, `OXYGEN_SATURATION`, `BODY_TEMPERATURE`.
- `groupPermissions`: the same values for the groups `ALL_VARIABLES`, `FITNESS_VARIABLES`, `HEALTH_VARIABLES` and `PROFILE_VARIABLES`.
- `privacyPolicyUrl`: Health Connect requires a privacy policy. `requestHealthPermissions()` rejects without one. It must be a public `https://` URL, not a file in the app.
- `disableBackgroundJobs` (default `false`): `true` leaves out the permissions that `setBackgroundJob()` needs, such as `READ_HEALTH_DATA_IN_BACKGROUND`, `POST_NOTIFICATIONS`, `ACTIVITY_RECOGNITION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_HEALTH`, `HIGH_SAMPLING_RATE_SENSORS` and `SCHEDULE_EXACT_ALARM`.
- `disableReadHealthDataHistory` (default `false`): `true` leaves out `READ_HEALTH_DATA_HISTORY`, which lets the app read data older than 30 days before the first grant.
- `backgroundNotificationTitle` and `backgroundNotificationDescription`: the texts of the notification of a background job. The hook writes defaults into `android/app/src/main/res/values/strings.xml` if they are missing.

Without the file, or without any permission key in it, the hook declares every Health Connect permission. The app then declares more permissions than it needs.

## Usage

Many option values are JSON-encoded strings, not objects. `results` is a JSON-encoded string too.

### Request permissions

Call this before any other method.

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

await HealthFitness.requestHealthPermissions({
  customPermissions: '[]',
  allVariables: JSON.stringify({ IsActive: true, AccessType: 'READWRITE' }),
  fitnessVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
  healthVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
  profileVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
  workoutVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
});
```

### Query data

Read one variable over a date range, grouped by a time unit. This example reads the daily step totals of the last 7 days:

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

// The native date parser only accepts "yyyy-MM-dd'T'HH:mm:ssZ", without milliseconds.
const isoDate = (d: Date) => d.toISOString().split('.')[0] + 'Z';
const sevenDaysAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
const tomorrow = new Date(Date.now() + 24 * 60 * 60 * 1000);

const { results } = await HealthFitness.getData({
  parameters: JSON.stringify({
    Variable: 'STEPS',
    StartDate: isoDate(sevenDaysAgo),
    EndDate: isoDate(tomorrow),
    TimeUnit: 'DAY',
    OperationType: 'SUM',
    TimeUnitLength: 1,
    AdvancedQueryReturnType: 'ALL_DATA',
    AdvancedQueryResultType: 'RAW_DATA',
  }),
});

console.log(JSON.parse(results ?? '[]'));
```

### Write data and read the last value

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

await HealthFitness.writeData({ variable: 'WEIGHT', value: 75 });

const { results } = await HealthFitness.getLastRecord({ variable: 'STEPS' });
```

## Notes

- In `requestHealthPermissions()`, `AccessType` is `READ`, `WRITE` or `READWRITE`. In `android/healthfitness.config.json` the values are `Read`, `Write` and `ReadWrite`. The two spellings differ on purpose.
- Variable groups: fitness (`STEPS`, `CALORIES_BURNED`, `DISTANCE`, `WALKING_SPEED`), health (`HEART_RATE`, `SLEEP`, `BLOOD_PRESSURE`, `BLOOD_GLUCOSE`, `OXYGEN_SATURATION`, `BODY_TEMPERATURE`), profile (`WEIGHT`, `HEIGHT`, `BODY_FAT_PERCENTAGE`, `BASAL_METABOLIC_RATE`) and workout (iOS only).
- `allVariables` with `IsActive: true` requests every variable. `customPermissions` requests single variables, for example `'[{"Variable":"STEPS","AccessType":"READ"}]'`.
- `writeData()` accepts only the profile variables on Android. On iOS it accepts most variables, but not category-based ones such as `SLEEP`.
- `getWorkoutData()` is iOS only. On Android it rejects with `UNIMPLEMENTED`.
- `disconnectFromHealthConnect()` and `openHealthConnect()` are Android only.
- Background jobs watch one variable and show a local notification when a condition is met: `setBackgroundJob()`, `listBackgroundJobs()`, `updateBackgroundJob()` and `deleteBackgroundJob({ id })`. The documentation page shows the parameters.
- On Android, `getData()` with the `TimeUnit` `MILLISECONDS` or `SECONDS` runs with `MINUTE` and returns a `warning` with the code `OS-PLUG-HLFT-0405`.
- No Web support.
