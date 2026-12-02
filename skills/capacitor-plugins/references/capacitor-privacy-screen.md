# Privacy Screen

Prevents sensitive app information from appearing in app switchers/recent apps.

**Package:** `@capacitor/privacy-screen`

**Platforms:** Android, iOS (no Web)
**Documentation:** https://capacitorjs.com/docs/apis/privacy-screen

## Installation

```bash
npm install @capacitor/privacy-screen@2
npx cap sync
```

This installs version 2, the version for Capacitor 8. Read the Capacitor major of the project from `@capacitor/core` in `package.json`. Use `@1` for Capacitor 7. Without a version, npm installs version 3, which fails in a Capacitor 8 project.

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
