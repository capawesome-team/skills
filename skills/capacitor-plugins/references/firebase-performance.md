# Firebase Performance

Unofficial Capacitor plugin for Firebase Performance Monitoring. Custom traces with metrics and attributes.

**Package:** `@capacitor-firebase/performance`

**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/firebase/performance-monitoring/

## Prerequisites

Complete the [Firebase SDK Setup](firebase-sdk-setup.md) for each target platform before proceeding.

## Installation

```bash
npm install @capacitor-firebase/performance firebase@12
npx cap sync
```

## Configuration

### Android

Add the Performance Monitoring Gradle plugin. Follow [Add the Performance Monitoring plugin to your app](https://firebase.google.com/docs/perf-mon/get-started-android#add-perfmon-plugin). It adds a `com.google.firebase:perf-plugin` classpath line to `android/build.gradle` and applies the plugin `com.google.firebase.firebase-perf` in `android/app/build.gradle`. Take the plugin version from that page.

Optional. To change the version of `com.google.firebase:firebase-perf`, set `firebasePerfVersion` in `android/variables.gradle` (default: `22.0.4`).

### iOS

#### Swift Package Manager

Only if `ios/App/CapApp-SPM/Package.swift` exists. Add this entry to `capacitor.config.json` (or `capacitor.config.ts`). It avoids a SwiftPM package identity collision. Keep the `packageOptions` entries of other plugins.

```json
{
  "experimental": {
    "ios": {
      "spm": {
        "packageOptions": {
          "@capacitor-firebase/performance": {
            "symlink": true
          }
        }
      }
    }
  }
}
```

`packageOptions` requires Capacitor CLI 8.4.0 or newer.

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
- `putMetric()` sets a metric and `getMetric()` reads it. Metric values are floored to the nearest integer.
- `getAttribute()`, `getAttributes()` and `removeAttribute()` read and remove trace attributes.
- `record()` is Web only.
- `setEnabled()` takes effect on the next app start.
