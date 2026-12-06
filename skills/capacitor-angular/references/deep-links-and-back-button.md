# Deep Links and Android Back Button in Angular

Both patterns use a root service with a listener of the `@capacitor/app` plugin. Install the plugin if `@capacitor/app` is not in `package.json`:

```bash
npm install @capacitor/app@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Do not use the `latest` tag and do not leave the version out.

## Deep Link Routing

Handle deep links by mapping Capacitor's `App.addListener('appUrlOpen', ...)` event to Angular Router navigation.

Create `src/app/services/deep-link.service.ts`:

```typescript
import { Injectable, NgZone, inject } from '@angular/core';
import { Router } from '@angular/router';
import { App } from '@capacitor/app';

@Injectable({
  providedIn: 'root',
})
export class DeepLinkService {
  private ngZone = inject(NgZone);
  private router = inject(Router);

  constructor() {
    this.initDeepLinkListener();
  }

  private async initDeepLinkListener() {
    await App.addListener('appUrlOpen', (event) => {
      this.ngZone.run(() => {
        const url = new URL(event.url);
        const path = url.pathname;

        // Navigate to the route matching the deep link path.
        // Adjust the path parsing logic to match the app's URL scheme.
        if (path) {
          this.router.navigateByUrl(path);
        }
      });
    });
  }
}
```

Keep the `NgZone.run()` call around the navigation. In a zone-based app, a navigation that starts outside the zone logs the warning "Navigation triggered outside Angular zone". In a zoneless app the call just runs the function.

The URL scheme or the universal links must also be configured in the native projects: `android/app/src/main/AndroidManifest.xml` for Android, `ios/App/App/Info.plist` and the associated domains entitlement for iOS.

## Back Button Handling (Android)

Handle the Android hardware back button using `App.addListener('backButton', ...)`.

Create `src/app/services/back-button.service.ts`:

```typescript
import { Injectable, NgZone, inject } from '@angular/core';
import { Location } from '@angular/common';
import { App } from '@capacitor/app';
import { Capacitor } from '@capacitor/core';

@Injectable({
  providedIn: 'root',
})
export class BackButtonService {
  private ngZone = inject(NgZone);
  private location = inject(Location);

  constructor() {
    if (Capacitor.getPlatform() === 'android') {
      this.initBackButtonListener();
    }
  }

  private async initBackButtonListener() {
    await App.addListener('backButton', ({ canGoBack }) => {
      this.ngZone.run(() => {
        if (canGoBack) {
          this.location.back();
        } else {
          App.exitApp();
        }
      });
    });
  }
}
```

Always check `canGoBack` before calling `App.exitApp()`. Only exit when there is no navigation history.

## Initialize the Services at App Startup

A root service is only created when something injects it. Inject both services at app startup. In a standalone app, add them to the initializer in `src/app/app.config.ts`:

```typescript
import { ApplicationConfig, inject, provideAppInitializer } from '@angular/core';
import { BackButtonService } from './services/back-button.service';
import { DeepLinkService } from './services/deep-link.service';

export const appConfig: ApplicationConfig = {
  providers: [
    provideAppInitializer(() => {
      inject(DeepLinkService);
      inject(BackButtonService);
    }),
  ],
};
```

Keep the providers that the file already has, and add `provideAppInitializer(...)` to the list. The router provider (`provideRouter(...)`) must be in the same list.

In an NgModule app, inject both services in the root component. On Angular 16, 17 or 18, use the `APP_INITIALIZER` token as shown in `older-angular-versions.md`.
