# App Shortcuts

Manage app shortcuts and quick actions on Android and iOS.

**Package:** `@capawesome/capacitor-app-shortcuts`
**Platforms:** Android, iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/app-shortcuts.md

## Installation

```bash
npm install @capawesome/capacitor-app-shortcuts@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### Static shortcuts via config

In `capacitor.config.json`:

```json
{
  "plugins": {
    "AppShortcuts": {
      "shortcuts": [{ "id": "feedback", "title": "Feedback" }]
    }
  }
}
```

### iOS

#### Scene Delegate

Pass the shortcut that the user tapped to the plugin. Add the import and both methods to `ios/App/App/SceneDelegate.swift`:

```diff
+ import AppShortcutsPlugin

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
+    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
+        if let shortcutItem = connectionOptions.shortcutItem {
+            AppShortcutsPlugin.handleShortcutItem(shortcutItem)
+        }
+    }
+
+    func windowScene(_ windowScene: UIWindowScene, performActionFor shortcutItem: UIApplicationShortcutItem, completionHandler: @escaping (Bool) -> Void) {
+        AppShortcutsPlugin.handleShortcutItem(shortcutItem)
+        completionHandler(true)
+    }
}
```

If the class already has one of the two methods, add only the lines with `AppShortcutsPlugin.handleShortcutItem(shortcutItem)` to the existing method.

**CocoaPods.** If the project uses CocoaPods (`ios/App/Podfile` exists) instead of Swift Package Manager, import `CapawesomeCapacitorAppShortcuts` in place of `AppShortcutsPlugin`:

```diff
+ import CapawesomeCapacitorAppShortcuts
```

## Usage

### Set shortcuts

```typescript
import { AppShortcuts } from '@capawesome/capacitor-app-shortcuts';

await AppShortcuts.set({
  shortcuts: [
    { id: 'feedback', title: 'Feedback', description: 'Send us your feedback' },
    { id: 'rate', title: 'Rate', description: 'Rate our app' },
  ],
});
```

### Get shortcuts

```typescript
import { AppShortcuts } from '@capawesome/capacitor-app-shortcuts';

const { shortcuts } = await AppShortcuts.get();
```

### Clear all shortcuts

```typescript
import { AppShortcuts } from '@capawesome/capacitor-app-shortcuts';

await AppShortcuts.clear();
```

### Listen for shortcut clicks

```typescript
import { AppShortcuts } from '@capawesome/capacitor-app-shortcuts';

await AppShortcuts.addListener('click', (event) => {
  console.log('Shortcut clicked:', event.shortcutId);
});
```

## Notes

- On iOS, the `click` event needs the `SceneDelegate.swift` changes above. With them, the event also arrives when a shortcut starts the app.
- The `shortcuts` config option is only available on Android and iOS.
- On iOS, the `icon` and `description` must be used together on each shortcut.
- `icon` supports platform-specific values:
  - Android: drawable resource name (e.g., `"alert_dark_frame"`), R.drawable integer, or base64 image string.
  - iOS: `UIApplicationShortcutIcon.IconType` integer, SF Symbol name (e.g., `"star.fill"`), or asset catalogue image name.
- Use `androidIcon` and `iosIcon` for platform-specific icon overrides.
