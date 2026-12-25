# Formbricks

Unofficial Capacitor plugin for Formbricks to run in-app surveys, identify users, and track actions.

**Package:** `@capawesome/capacitor-formbricks`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/formbricks.md

## Installation

```bash
npm install @capawesome/capacitor-formbricks@0.2 @formbricks/js@5
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

`@formbricks/js` is required for the web implementation. Keep its version. The plugin only accepts version 5 (`^5.0.0`).

Requires a [Formbricks](https://formbricks.com/) workspace (cloud or self-hosted). You need the **app URL** of the instance and the **workspace ID**. A self-hosted instance must run Formbricks 5.0.0 or later.

## Configuration

### Android

#### Data Binding

**Required.** The Formbricks Android SDK needs Data Binding enabled in `android/app/build.gradle`:

```groovy
android {
    buildFeatures {
        dataBinding true
    }
}
```

Android builds fail without this.

### iOS

#### Swift Package Manager

This plugin supports Swift Package Manager only. If `ios/App/Podfile` exists, the project uses CocoaPods and must move to Swift Package Manager first with the skill `capacitor-app-spm-migration`.

**Required.** The Capacitor CLI (`@capacitor/cli`) must be version `9.1.1` or later. Older versions cannot resolve the Formbricks iOS SDK. Check the installed version:

```bash
npm ls @capacitor/cli
```

If the version is lower than `9.1.1`, update it with `npm install -D @capacitor/cli@^9.1.1`. Never use `@latest` for this, because the major version of the CLI must stay the same as that of `@capacitor/core`. Then run:

```bash
npx cap sync ios
```

Formbricks names iOS 16.4 as the minimum version for its iOS SDK.

## Usage

### Set up the SDK

```typescript
import { Formbricks } from '@capawesome/capacitor-formbricks';

await Formbricks.setup({
  appUrl: 'https://app.formbricks.com',
  workspaceId: 'YOUR_WORKSPACE_ID',
});
```

### Identify the user and set attributes

```typescript
import { Formbricks } from '@capawesome/capacitor-formbricks';

await Formbricks.setUserId({ userId: 'user-123' });

await Formbricks.setAttribute({ key: 'plan', value: 'pro' });
await Formbricks.setAttributes({
  attributes: { plan: 'pro', tier: 'gold' },
});
```

### Track an action

```typescript
import { Formbricks } from '@capawesome/capacitor-formbricks';

await Formbricks.track({ action: 'button_pressed' });
```

### Set the survey language and log out

```typescript
import { Formbricks } from '@capawesome/capacitor-formbricks';

await Formbricks.setLanguage({ language: 'de' });
await Formbricks.logout();
```

## Notes

- `setup(...)` must be called before every other method.
- `track(...)` only reports an action that *may* trigger a survey. Whether a survey is actually shown depends on the survey configuration in the Formbricks project.
- `appUrl` also accepts the URL of a self-hosted Formbricks instance.
- Attribute values are strings only; use `setAttributes(...)` to set several at once.
- `logout()` logs out the current user and clears all attributes.
- `setLanguage(...)` takes a language code such as `de`.
- The plugin has no listeners and no Capacitor config options.
- This project is not affiliated with Formbricks GmbH.
