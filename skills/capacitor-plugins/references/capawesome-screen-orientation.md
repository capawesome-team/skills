# Screen Orientation

Capacitor plugin to lock/unlock the screen orientation. Supports orientation detection and change event listeners.

**Package:** `@capawesome/capacitor-screen-orientation`
**Platforms:** Android, iOS, Web
**Documentation:** https://capawesome.io/docs/sdks/capacitor/screen-orientation.md

## Installation

```bash
npm install @capawesome/capacitor-screen-orientation@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### iOS

#### AppDelegate Setup

In `ios/App/App/AppDelegate.swift`, import the plugin and return `ScreenOrientation.getSupportedInterfaceOrientations()` from the `application(_:supportedInterfaceOrientationsFor:)` method of the `AppDelegate` class:

```diff
+ import ScreenOrientationPlugin

class AppDelegate: NSObject, UIApplicationDelegate {

    func application(_ application: UIApplication, supportedInterfaceOrientationsFor window: UIWindow?) -> UIInterfaceOrientationMask {
-       ApplicationDelegateProxy.shared.application(application, supportedInterfaceOrientationsFor: window)
+       ScreenOrientation.getSupportedInterfaceOrientations()
    }
```

If the class has no `application(_:supportedInterfaceOrientationsFor:)` method, add the whole method with the `+` line as its body.

If `ios/App/Podfile` exists, the project still uses CocoaPods instead of Swift Package Manager (SPM). Then import `CapawesomeCapacitorScreenOrientation` rather than `ScreenOrientationPlugin`:

```diff
+ import CapawesomeCapacitorScreenOrientation
```

#### iPad Orientation Lock

On iPad, add to `ios/App/App/Info.plist`:

```xml
<key>UIRequiresFullScreen</key>
<true/>
```

## Usage

### Lock orientation

```typescript
import { ScreenOrientation, OrientationType } from '@capawesome/capacitor-screen-orientation';

await ScreenOrientation.lock({ type: OrientationType.LANDSCAPE });
```

### Unlock orientation

```typescript
import { ScreenOrientation } from '@capawesome/capacitor-screen-orientation';

await ScreenOrientation.unlock();
```

### Get current orientation

```typescript
import { ScreenOrientation } from '@capawesome/capacitor-screen-orientation';

const { type } = await ScreenOrientation.getCurrentOrientation();
console.log('Current orientation:', type);
```

### Listen for orientation changes

```typescript
import { ScreenOrientation } from '@capawesome/capacitor-screen-orientation';

await ScreenOrientation.addListener('screenOrientationChange', (change) => {
  console.log('Orientation changed to:', change.type);
});

// Later:
await ScreenOrientation.removeAllListeners();
```

## Orientation Types

| `OrientationType` member | Value | Description |
|---|---|---|
| `LANDSCAPE` | `landscape` | Either landscape-primary or landscape-secondary |
| `LANDSCAPE_PRIMARY` | `landscape-primary` | Primary landscape mode |
| `LANDSCAPE_SECONDARY` | `landscape-secondary` | Secondary landscape mode |
| `PORTRAIT` | `portrait` | Either portrait-primary or portrait-secondary |
| `PORTRAIT_PRIMARY` | `portrait-primary` | Primary portrait mode |
| `PORTRAIT_SECONDARY` | `portrait-secondary` | Secondary portrait mode |

## Notes

- On iOS, the `AppDelegate.swift` modification is required for orientation locking to work.
- On iPad, `UIRequiresFullScreen` must be set to `true` in `Info.plist` for orientation locking.
- No additional Android configuration is needed.
- On iOS, the system can refuse the new orientation. `lock()` resolves anyway.
- On Web, `lock()` and `unlock()` reject with the code `UNAVAILABLE` if the browser does not have these methods.
