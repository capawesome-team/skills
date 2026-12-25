# Grafana Faro

Unofficial Capacitor plugin for [Grafana Faro](https://grafana.com/oss/faro/) frontend observability. Capture logs, events, errors, measurements, and native crashes, with user/session/view metadata across Android, iOS, and Web.

**Package:** `@capawesome/capacitor-grafana-faro`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/grafana-faro.md

> **Experimental:** This plugin is in early development and its API may change.

## Installation

```bash
npm install @capawesome/capacitor-grafana-faro@0.2 @grafana/faro-web-sdk
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

`@grafana/faro-web-sdk` is the peer dependency for the web implementation. The plugin accepts version `2.0.0` or later.

## Configuration

### iOS

Native crash reporting uses PLCrashReporter. PLCrashReporter installs global crash handlers. Running this plugin alongside another crash reporter that also installs handlers (e.g. Firebase Crashlytics, Sentry) can cause one or both to lose crash reports. Enable `instrumentations.nativeCrashReporting` only when no other crash reporter is active.

### capacitor.config (optional)

When `url` and `appName` are both set, the native plugin auto-initializes during app startup, so native crash and ANR handlers are installed before any JavaScript code runs. This only applies to Android and iOS. Configure via `capacitor.config.ts`:

```typescript
/// <reference types="@capawesome/capacitor-grafana-faro" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    GrafanaFaro: {
      url: 'https://faro-collector-prod-us-central-0.grafana.net/collect/REPLACE_ME',
      appName: 'my-app',
      appEnvironment: 'production',
      appVersion: '1.0.0',
      appNamespace: 'com.example.app',
      apiKey: 'YOUR_API_KEY',
      instrumentations: {
        nativeCrashReporting: true,
        anrTracking: true,
      },
    },
  },
};

export default config;
```

Alternatively, call `GrafanaFaro.initialize()` at runtime instead of using Capacitor config. Do not do both: after an auto-initialization, `GrafanaFaro.initialize(...)` fails with an `already initialized` error.

## Usage

### Initialize (runtime)

When initializing at runtime, the app metadata is passed as a nested `app` object.

```typescript
import { GrafanaFaro } from '@capawesome/capacitor-grafana-faro';

await GrafanaFaro.initialize({
  app: {
    environment: 'production',
    name: 'my-app',
    version: '1.0.0',
  },
  instrumentations: {
    anrTracking: true,
    console: true,
    errors: true,
    nativeCrashReporting: true,
    performance: true,
    view: true,
    webVitals: true,
  },
  url: 'https://faro-collector-prod-us-central-0.grafana.net/collect/REPLACE_ME',
});
```

### Push logs, events, errors, and measurements

```typescript
import { GrafanaFaro } from '@capawesome/capacitor-grafana-faro';

await GrafanaFaro.pushLog({
  level: 'info',
  message: 'User pressed sign-in button',
});

await GrafanaFaro.pushEvent({
  name: 'sign_in_started',
  attributes: { provider: 'google' },
});

await GrafanaFaro.pushError({
  type: error.name,
  value: error.message,
});

await GrafanaFaro.pushMeasurement({
  type: 'sign_in_duration',
  values: { duration_ms: 320 },
});
```

### User, session, and view metadata

```typescript
import { GrafanaFaro } from '@capawesome/capacitor-grafana-faro';

await GrafanaFaro.setUser({ id: 'user-123', username: 'jane', email: 'jane@example.com' });
await GrafanaFaro.resetUser();

await GrafanaFaro.setSession({ attributes: { plan: 'premium' } });
const { id, attributes } = await GrafanaFaro.getSession();
await GrafanaFaro.resetSession();

await GrafanaFaro.setView({ name: 'SignInView' });
const { name } = await GrafanaFaro.getView();
```

### Pause and resume telemetry

```typescript
import { GrafanaFaro } from '@capawesome/capacitor-grafana-faro';

await GrafanaFaro.pause();
await GrafanaFaro.unpause();
```

## Notes

- Call `initialize()` before any other method (unless auto-initialized via Capacitor config).
- Native crash reporting uses PLCrashReporter on iOS and `ApplicationExitInfo` on Android. ANR detection is Android-only.
- Web auto-instrumentation captures uncaught errors, console output, Core Web Vitals, route changes, and network performance.
- Use `sessionSamplingRate` in the initialize options to control telemetry data volume.
- This project is not affiliated with Grafana Labs.
