# PostHog

Unofficial Capacitor plugin for PostHog analytics. Supports event capture, user identification, feature flags, session replay, and more.

**Package:** `@capawesome/capacitor-posthog`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/posthog.md

## Installation

```bash
npm install @capawesome/capacitor-posthog@9 posthog-js@1
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

Keep the version of `posthog-js`. The plugin only accepts version 1 (`^1.306.2`).

### Android Variables

Defined in `android/variables.gradle`:

- `$androidxCoreVersion` version of `androidx.core:core` (default: `1.19.1`)

### iOS

This plugin supports Swift Package Manager only. It does not support CocoaPods. If `ios/App/Podfile` exists, the project must move to Swift Package Manager first. Use the skill `capacitor-app-spm-migration` for that, then install this plugin.

## Configuration

The Capacitor configuration only works on Android and iOS. On the Web, call `Posthog.setup()` at runtime instead (see Usage).

Configure via `capacitor.config.ts`:

```typescript
/// <reference types="@capawesome/capacitor-posthog" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    Posthog: {
      apiKey: 'YOUR_API_KEY',
      apiHost: 'https://eu.i.posthog.com',
    },
  },
};

export default config;
```

Or via `capacitor.config.json`:

```json
{
  "plugins": {
    "Posthog": {
      "apiKey": "YOUR_API_KEY",
      "apiHost": "https://eu.i.posthog.com"
    }
  }
}
```

Key configuration options:

| Property | Default | Description |
|---|---|---|
| `apiKey` | - | PostHog project API key |
| `apiHost` | `https://us.i.posthog.com` | API host or reverse proxy URL |
| `uiHost` | - | PostHog UI host (Web only, for reverse proxy setups) |
| `enableSessionReplay` | `false` | Enable session recording |
| `sessionReplayConfig` | - | Session recording options, such as `maskAllTextInputs`, `maskAllImages`, `captureNetworkTelemetry` |
| `captureApplicationLifecycleEvents` | `true` | Capture application lifecycle events |
| `autoCaptureExceptions` | `false` | Capture unhandled exceptions automatically |

Alternatively, call `Posthog.setup()` at runtime instead of using Capacitor config. Never do both.

## Usage

### Setup (runtime)

```typescript
import { Posthog } from '@capawesome/capacitor-posthog';

await Posthog.setup({
  apiKey: 'YOUR_API_KEY',
  apiHost: 'https://eu.i.posthog.com',
});
```

### Capture an event

```typescript
import { Posthog } from '@capawesome/capacitor-posthog';

await Posthog.capture({
  event: 'button_clicked',
  properties: { page: 'home' },
});
```

### Identify a user

```typescript
import { Posthog } from '@capawesome/capacitor-posthog';

await Posthog.identify({
  distinctId: 'user-123',
  userProperties: { plan: 'premium' },
});
```

### Feature flags

```typescript
import { Posthog } from '@capawesome/capacitor-posthog';

const { enabled } = await Posthog.isFeatureEnabled({ key: 'new-feature' });
const { value } = await Posthog.getFeatureFlag({ key: 'new-feature' });
await Posthog.reloadFeatureFlags();
```

### Reset user

```typescript
import { Posthog } from '@capawesome/capacitor-posthog';

await Posthog.reset();
```

## Notes

- If using Capacitor config for setup, do not call `setup()` at runtime. Without Capacitor config, call `setup()` before any other method.
- `captureException({ message, name, stacktrace, properties })` reports a handled exception.
- Other methods: `alias()`, `group()`, `register()` / `unregister()` (super properties), `setPersonProperties()`, `getDistinctId()`, `getSessionId()`, `getFeatureFlagPayload()`, `optIn()` / `optOut()` / `isOptOut()`, `startSessionRecording()` / `stopSessionRecording()`.
- `register()` rejects with the message `value must be provided.` if the `value` is `null` or missing. Use `unregister()` to remove a super property.
- `flush()` is only available on Android and iOS.
- `screen()` is only available on Android and iOS.
- For reverse proxy setups, set `apiHost` to the proxy URL and `uiHost` to the PostHog app host. `uiHost` is Web-only.
- On Android and iOS, events are sent to the path `/i/v1/analytics/events` with the project token in an `Authorization: Bearer <token>` header. If `apiHost` points to a reverse proxy or a self-hosted PostHog instance, it must serve this path and pass the `Authorization` header and all `PostHog-*` headers through unchanged.
- `host` is a deprecated alias for `apiHost`.
- Session replay supports configuration for masking text inputs, images, and capturing network telemetry.
- On Android and iOS, session replay records screenshots. The web view is masked as a whole while `maskAllTextInputs` or `maskAllImages` is enabled, which is the default.
- `getFeatureFlagPayload()` returns `null` for a payload that is not valid JSON.
- This project is not affiliated with PostHog, Inc.
