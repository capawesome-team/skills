# Privacy Screen

Prevents sensitive app information from appearing in app switchers/recent apps.

**Package:** `@capacitor/privacy-screen`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/privacy-screen

## Installation

```bash
npm install @capacitor/privacy-screen@3
npx cap sync
```

This installs version 3, the version for Capacitor 9. The plugin has its own version numbers. Read the Capacitor major of the project from `@capacitor/core` in `package.json` and install the package of this table:

| Capacitor | Install |
| --- | --- |
| 9 | `@capacitor/privacy-screen@3` |
| 8 | `@capacitor/privacy-screen@2` |
| 7 | `@capacitor/privacy-screen@1` |

The plugin has no version for Capacitor 6.

## Usage

```typescript
import { PrivacyScreen } from '@capacitor/privacy-screen';

await PrivacyScreen.enable({
  android: { dimBackground: true, privacyModeOnActivityHidden: 'splash' },
  ios: { blurEffect: 'dark' },
});

const { enabled } = await PrivacyScreen.isEnabled();
await PrivacyScreen.disable();
```

## Notes

- `enable()` works without options and uses the default settings.
- Android options: `dimBackground` (boolean), `preventScreenshots` (boolean), `privacyModeOnActivityHidden` ('none'|'dim'|'splash').
- iOS options: `blurEffect` ('none'|'light'|'dark').
- On Android, the enabled privacy screen sets `FLAG_SECURE` on the window. This also blocks screenshots and screen recordings.
- To protect single screens, call `enable()` when the screen is entered and `disable()` when it is left, also on back navigation.
