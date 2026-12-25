# Tab Bar

Display a native tab bar on iOS, on top of the web view. Renders the Liquid Glass tab bar on iOS 26 and the classic tab bar on earlier versions. Supports SF Symbols or asset catalog images as icons, badges and custom colors.

**Package:** `@capawesome/capacitor-tab-bar`
**Platforms:** iOS
**Documentation:** https://capawesome.io/docs/sdks/capacitor/tab-bar.md

> The plugin is only available on iOS. On Android and Web, all methods reject as unimplemented.

## Installation

```bash
npm install @capawesome/capacitor-tab-bar@0.2
npx cap sync
```

This installs version 0.2, the version for Capacitor 9. In a Capacitor 8 project, use `@0.1`. For Capacitor 7 or 6, see the Compatibility table on the Documentation page.

## Configuration

### iOS

The tab bar is placed on top of the web view. The plugin increases the bottom safe area inset of the web view by the height of the tab bar. The web app must meet three requirements so that the tab bar does not cover its content.

1. The `viewport` meta tag in the `index.html` of the web app (for example `src/index.html` or `index.html`) must contain `viewport-fit=cover`. If it is missing, add it to the `content` attribute:

```diff
-<meta name="viewport" content="width=device-width, initial-scale=1.0" />
+<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
```

2. The option `ios.contentInset` in `capacitor.config.ts` or `capacitor.config.json` must be `never`. This is the default, so a missing option is correct. With `always`, the inset is applied twice. If the option has another value, ask the user before changing it.

3. The content must respect the bottom safe area inset, for example:

```css
body {
  padding-bottom: env(safe-area-inset-bottom);
}
```

### capacitor.config (optional)

Set `tabs` in `capacitor.config.ts` to show the tab bar from launch, without waiting for the web app:

```typescript
/// <reference types="@capawesome/capacitor-tab-bar" />

import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    TabBar: {
      tabs: [{ id: 'home', title: 'Home', systemImage: 'house.fill' }],
      selectedTabId: 'home',
      selectedColor: '#007AFF',
      unselectedColor: '#8E8E93',
    },
  },
};

export default config;
```

- `tabs`: the tabs to display at launch. If set, the tab bar is created and visible from launch.
- `selectedTabId`: the ID of the tab to select at launch. Default: the first tab.
- `selectedColor`: hex color of the selected tab. Default: the system default.
- `unselectedColor`: hex color of the unselected tabs. Default: the system default. No effect on iOS 26 and later.

Do not set `tabs` if `package.json` lists `@capacitor/splash-screen`. The tab bar would be displayed on top of the splash screen. Call `setTabs(...)` and `show()` after `SplashScreen.hide()` instead.

## Usage

### Set the tabs and show the tab bar

Each tab uses either an SF Symbol (`systemImage`) or an image from the asset catalog of the app (`image`) as its icon.

```typescript
import { TabBar } from '@capawesome/capacitor-tab-bar';

const showTabBar = async () => {
  await TabBar.setTabs({
    tabs: [
      { id: 'home', title: 'Home', systemImage: 'house.fill' },
      { id: 'search', title: 'Search', systemImage: 'magnifyingglass' },
      { id: 'inbox', title: 'Inbox', systemImage: 'tray.fill', badge: '3' },
      { id: 'profile', title: 'Profile', image: 'profile-icon' },
    ],
    selectedTabId: 'home',
  });
  await TabBar.show();
};

const hideTabBar = async () => {
  await TabBar.hide();
};
```

### Listen for tab selections

```typescript
import { TabBar } from '@capawesome/capacitor-tab-bar';

const addListener = async () => {
  await TabBar.addListener('tabSelected', event => {
    console.log('Tab selected:', event.id);
  });
};
```

### Select a tab programmatically

Use this after a navigation inside the web app.

```typescript
import { TabBar } from '@capawesome/capacitor-tab-bar';

const selectTab = async () => {
  await TabBar.selectTabById({ id: 'search' });
};
```

### Update a badge

Call `setTabs(...)` again with the updated tabs. The selected tab stays selected.

```typescript
import { TabBar } from '@capawesome/capacitor-tab-bar';

const updateBadge = async () => {
  await TabBar.setTabs({
    tabs: [
      { id: 'home', title: 'Home', systemImage: 'house.fill' },
      { id: 'search', title: 'Search', systemImage: 'magnifyingglass' },
      { id: 'inbox', title: 'Inbox', systemImage: 'tray.fill', badge: '4' },
      { id: 'profile', title: 'Profile', image: 'profile-icon' },
    ],
  });
};
```

### Customize the colors

```typescript
import { TabBar } from '@capawesome/capacitor-tab-bar';

const setColors = async () => {
  await TabBar.setColors({
    selectedColor: '#FF2D55',
    unselectedColor: '#8E8E93',
  });
};
```

### Replace the `ion-tab-bar` of Ionic Framework on iOS

Keep the Ionic router for navigation and show the native tab bar in place of the `ion-tab-bar`.

1. Hide the `ion-tab-bar` on iOS:

```css
.plt-ios ion-tab-bar {
  display: none;
}
```

2. Navigate to the tapped tab with the router, and select the native tab when the route changes to another tab. Use the same IDs for the native tabs as for the `tab` property of the `ion-tab-button` elements. Example for Angular. The same approach works with React and Vue:

```html
<ion-tabs (ionTabsDidChange)="handleTabsDidChange($event)">
  <!-- ... -->
</ion-tabs>
```

```typescript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';
import { Capacitor } from '@capacitor/core';
import { TabBar } from '@capawesome/capacitor-tab-bar';

@Component({
  selector: 'app-tabs',
  templateUrl: 'tabs.page.html',
})
export class TabsPage implements OnInit {
  private readonly isIos = Capacitor.getPlatform() === 'ios';

  constructor(private readonly router: Router) {}

  ngOnInit() {
    if (this.isIos) {
      void TabBar.addListener('tabSelected', ({ id }) => {
        void this.router.navigateByUrl(`/tabs/${id}`);
      });
    }
  }

  handleTabsDidChange(event: { tab: string }) {
    if (this.isIos) {
      void TabBar.selectTabById({ id: event.tab });
    }
  }
}
```

3. Pad the content with the bottom safe area inset. It includes the height of the native tab bar:

```css
ion-content {
  --padding-bottom: env(safe-area-inset-bottom);
}
```

## Notes

- Guard every call with `Capacitor.getPlatform() === 'ios'` in an app that also runs on Android or Web.
- `setTabs()` replaces all existing tabs and does not change the visibility of the tab bar. `show()` needs tabs that were set with `setTabs()` or with the `tabs` configuration.
- Each tab needs a unique `id` and exactly one of `systemImage` and `image`. An `image` is rendered as a template image. `badge` is an optional string.
- Without `selectedTabId`, `setTabs()` keeps the selected tab if its ID still exists. Otherwise it selects the first tab.
- The `tabSelected` event is emitted on every tap, also on the tab that is already selected. `selectTabById()` does not emit it.
- `setColors()` resets every color that is not provided to the system default. On iOS 26 and later `unselectedColor` has no effect, because the system sets the color of the unselected tabs on Liquid Glass.
- `hide()` keeps the tabs and resets the bottom safe area inset.
- The plugin supports CocoaPods and Swift Package Manager.
