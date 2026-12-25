# Firebase Performance

Unofficial Capacitor plugin for Firebase Performance Monitoring. Custom traces with metrics and attributes.

**Package:** `@capacitor-firebase/performance`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/performance-monitoring.md

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/performance@9 firebase@13
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). In a Capacitor 8 project, run `npm install @capacitor-firebase/performance@8 firebase@12`. In a Capacitor 7 or 6 project, use `@7` or `@6` with `firebase@11`.

## Configuration

### Android

Add the Performance Monitoring Gradle plugin. Follow [Add the Performance Monitoring plugin to your app](https://firebase.google.com/docs/perf-mon/get-started-android#add-perfmon-plugin). It adds a `com.google.firebase:perf-plugin` classpath line to `android/build.gradle` and applies the plugin `com.google.firebase.firebase-perf` in `android/app/build.gradle`. Take the plugin version from that page.

Optional. To change the version of `com.google.firebase:firebase-perf`: with version 9, see "Version of an Android library" in [Firebase SDK Setup](firebase-sdk-setup.md). With version 8, set `firebasePerfVersion` in `android/variables.gradle` (default: `22.0.4`).

### iOS

Version 9 supports Swift Package Manager (SPM) only. The check is in [Firebase SDK Setup](firebase-sdk-setup.md) under "iOS dependency manager".

#### Swift Package Manager

- **Version 9:** the plugin needs no `packageOptions` entry. If `capacitor.config.json` (or `capacitor.config.ts`) has a `symlink` entry for `@capacitor-firebase/performance` under `experimental.ios.spm.packageOptions`, remove it. With Capacitor CLI 9.0.0 the entry stops the iOS build.
- **Version 8:** only if `ios/App/CapApp-SPM/Package.swift` exists. Add the `symlink` entry for `@capacitor-firebase/performance`. "Swift Package Manager options" in [Firebase SDK Setup](firebase-sdk-setup.md) shows the entry.

## Usage

```typescript
import { FirebasePerformance } from '@capacitor-firebase/performance';

await FirebasePerformance.startTrace({ traceName: 'test_trace' });
await FirebasePerformance.incrementMetric({
  traceName: 'test_trace',
  metricName: 'item_cache_hit',
  incrementBy: 1,
});
await FirebasePerformance.putAttribute({
  traceName: 'test_trace',
  attribute: 'user_id',
  value: '123',
});
await FirebasePerformance.stopTrace({ traceName: 'test_trace' });

await FirebasePerformance.setEnabled({ enabled: true });
const { enabled } = await FirebasePerformance.isEnabled();
```

## Notes

- Trace name: no leading/trailing whitespace, no leading underscore, max 100 characters.
- With version 9 on Android and iOS, `startTrace()` rejects with `traceName is invalid.` for a trace name that is empty, longer than 100 characters or starts with an underscore. With version 8 the call resolved and no trace was recorded. On Android, a later call for such a trace, for example `stopTrace()`, now rejects with `No trace was found with the provided traceName.`, as on iOS.
- `putMetric()` sets a metric and `getMetric()` reads it. Metric values are floored to the nearest integer.
- `getAttribute()`, `getAttributes()` and `removeAttribute()` read and remove trace attributes.
- Read the result of `getAttributes()` from the key `attributes`. Version 9 no longer returns the old key `result` on Android and iOS.
- `getAttribute()` with version 9 returns `value: null` on every platform for an attribute that is not set. With version 8, `value` was missing on Android.
- `incrementMetric()` with version 9: on Android, a whole number above `2147483647` or below `-2147483648` as `incrementBy` changes the metric by that number, as on iOS and Web. With version 8, Android ignored such a number and the metric grew by `1`.
- `record()` is Web only.
- `setEnabled()` takes effect on the next app start.
