---
name: capacitor-angular
description: "Guides the agent through Angular-specific patterns for Capacitor app development. Covers project structure, adding Capacitor to Angular projects, using Capacitor plugins in Angular services and components, change detection for plugin event listeners with signals in zoneless and zone-based apps (NgZone integration), lifecycle hook patterns, dependency injection, routing with deep links, live reload, and platform detection. Do not use for creating a new Capacitor app from scratch, upgrading Capacitor versions, installing specific plugins, Ionic Framework setup, or non-Angular frameworks."
license: MIT
compatibility: "Requires Node.js, npm, and the Angular CLI as a dev dependency of the project. Xcode on macOS is required for iOS and Android Studio for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/capacitor-angular
---

# Capacitor with Angular

Angular-specific patterns and best practices for Capacitor app development — project structure, services, lifecycle hooks, change detection, and plugin usage.

## Prerequisites

1. **Capacitor 6, 7, 8, or 9** app with Angular 16+. The current major version is Angular 22.
2. Node.js and npm installed, in the versions that the Capacitor and Angular versions of the project need. Capacitor 9 needs Node.js 24 or later.
3. The Angular CLI as a dev dependency of the project (`@angular/cli` in `package.json`). Run it with `npx ng`. A global install is not needed.
4. For iOS: Xcode installed. Capacitor 9 needs Xcode 27 or later.
5. For Android: Android Studio installed. Capacitor 9 needs Android Studio 2026.1.4 or later.

The code examples in this skill use the APIs of Angular 19 and later: standalone components without the `standalone` flag, the `@if` block, signals, and `provideAppInitializer`. For a project on Angular 16, 17 or 18, read `references/older-angular-versions.md` and adapt the examples.

## Agent Behavior

- **Auto-detect before asking.** Check the project for `angular.json`, `package.json`, `capacitor.config.ts` or `capacitor.config.json`, and existing directory structure. Only ask the user when something cannot be detected.
- **Guide step-by-step.** Walk the user through the process one step at a time.
- **Adapt to project style.** Detect whether the project uses standalone components or NgModule-based architecture and adapt code examples accordingly. Follow the file names of the project. Angular 20 and later generate `app.ts` and `app.html`. Older versions generate `app.component.ts` and `app.component.html`.

## Procedures

### Step 1: Analyze the Project

Auto-detect the following by reading project files:

1. **Angular version**: Read `@angular/core` version from `package.json`.
2. **Capacitor version**: Read `@capacitor/core` version from `package.json`. If not present, Capacitor has not been added yet — proceed to Step 2.
3. **Architecture style**: Check `src/main.ts` for `bootstrapApplication` (standalone) vs. `platformBrowserDynamic().bootstrapModule` (NgModule). Check `angular.json` for further confirmation.
4. **Change detection mode**: The app is **zone-based** if `zone.js` is listed in the `polyfills` array of the `build` target in `angular.json`, or if the providers contain `provideZoneChangeDetection()`. Otherwise it is **zoneless**. Zoneless is the default since Angular 21. On Angular 20 it needs `provideZonelessChangeDetection()` in the providers.
5. **Platforms**: Check which directories exist (`android/`, `ios/`).
6. **Capacitor config format**: Check for `capacitor.config.ts` (TypeScript) or `capacitor.config.json` (JSON).
7. **Build output directory**: Read `outputPath` from `angular.json` under `projects > <project-name> > architect > build > options > outputPath`. If the option is missing, the default is `dist/<project-name>`. With the `application` builder (`@angular/build:application` or `@angular-devkit/build-angular:application`) the web files are in the subfolder `browser`. This is needed for Capacitor's `webDir` setting.

### Step 2: Add Capacitor to an Angular Project

Skip if `@capacitor/core` is already in `package.json`.

1. Install Capacitor core and CLI in version 9:

   ```bash
   npm install @capacitor/core@9
   npm install -D @capacitor/cli@9
   ```

   This installs Capacitor 9. Capacitor 9 needs Node.js 24 or later. Check with `node --version` before the install and tell the user if Node.js is older. Always name the major version. Do not use the `latest` tag and do not leave the version out. Both can install a newer major version than this skill covers. If the user asks for an older version, use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

2. Initialize Capacitor. Pass the app name, the app ID and the web directory. Without them the CLI asks for them in the terminal. Ask the user for the app name and the app ID (reverse-domain format, e.g. `com.example.app`):

   ```bash
   npx cap init "<appName>" <appId> --web-dir dist/<project-name>/browser
   ```

   Use the Angular build output path detected in Step 1 as the web directory. For Angular 17+ with the application builder, this is typically `dist/<project-name>/browser`. For older Angular versions, it is typically `dist/<project-name>`.

3. Verify the `webDir` value in the generated `capacitor.config.ts` or `capacitor.config.json` matches the Angular build output path. If incorrect, update it:

   **`capacitor.config.ts`:**
   ```typescript
   import type { CapacitorConfig } from '@capacitor/cli';

   const config: CapacitorConfig = {
     appId: 'com.example.app',
     appName: 'my-app',
     webDir: 'dist/my-app/browser',
   };

   export default config;
   ```

   **`capacitor.config.json`:**
   ```json
   {
     "appId": "com.example.app",
     "appName": "my-app",
     "webDir": "dist/my-app/browser"
   }
   ```

4. Build the Angular app and add platforms:

   ```bash
   npx ng build
   npm install @capacitor/android@9 @capacitor/ios@9
   npx cap add android
   npx cap add ios
   npx cap sync
   ```

   The platform packages must have the major version of `@capacitor/core` in `package.json`. Use `@8`, `@7` or `@6` if the project has an older Capacitor version.

   Capacitor needs static web files with an `index.html` in the web directory. If the project uses server-side rendering (`@angular/ssr` in `package.json`), check that the file `dist/<project-name>/browser/index.html` exists after the build. If it does not exist, tell the user that the app must be built as a client-side app for Capacitor.

### Step 3: Project Structure

A Capacitor Angular project has this structure:

```
my-app/
├── android/                  # Android native project
├── ios/                      # iOS native project
├── src/
│   ├── app/
│   │   ├── app.ts            # Root component (app.component.ts before Angular 20)
│   │   ├── app.config.ts     # Standalone: app configuration
│   │   ├── app.module.ts     # NgModule: root module
│   │   ├── app.routes.ts     # Routing configuration
│   │   └── services/         # Angular services for Capacitor plugins
│   ├── index.html
│   └── main.ts
├── angular.json
├── capacitor.config.ts       # or capacitor.config.json
├── package.json
└── tsconfig.json
```

Key points:
- The `android/` and `ios/` directories contain native projects and should be committed to version control.
- The `src/` directory contains the Angular app, which is the web layer of the Capacitor app.
- Capacitor plugins are called from Angular services or components inside `src/app/`.

### Step 4: Using Capacitor Plugins in Angular

Capacitor plugins are plain TypeScript APIs. Import and call them directly in Angular components or services.

Install an official `@capacitor/*` plugin with the major version in the command, for example `npm install @capacitor/geolocation@9` in a Capacitor 9 project. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6. Do not use the `latest` tag and do not leave the version out. Both can install a plugin for a newer Capacitor major version than the project has. A few official plugins have their own version numbers, for example `@capacitor/barcode-scanner`. Take their version from the reference of the plugin in the `capacitor-plugins` skill. Then run `npx cap sync`.

Store every value that a template shows in a **signal**. A plugin call is asynchronous. In a zoneless app, a plain class property that is set after an `await` does not update the template.

#### Direct Usage in a Component

```typescript
import { Component, signal } from '@angular/core';
import { Geolocation } from '@capacitor/geolocation';

@Component({
  selector: 'app-location',
  template: `
    <div>
      <p>Latitude: {{ latitude() }}</p>
      <p>Longitude: {{ longitude() }}</p>
      <button (click)="getCurrentPosition()">Get Location</button>
    </div>
  `,
})
export class LocationComponent {
  readonly latitude = signal<number | null>(null);
  readonly longitude = signal<number | null>(null);

  async getCurrentPosition() {
    const position = await Geolocation.getCurrentPosition();
    this.latitude.set(position.coords.latitude);
    this.longitude.set(position.coords.longitude);
  }
}
```

#### Wrapping Plugins in Angular Services (Recommended)

Wrapping Capacitor plugins in Angular services provides dependency injection, testability, and a single place to handle platform differences:

```typescript
import { Injectable } from '@angular/core';
import { Camera } from '@capacitor/camera';
import type { MediaResult } from '@capacitor/camera';
import { Capacitor } from '@capacitor/core';

@Injectable({
  providedIn: 'root',
})
export class CameraService {
  async takePhoto(): Promise<MediaResult> {
    return Camera.takePhoto({ quality: 90 });
  }

  async pickFromGallery(): Promise<MediaResult | undefined> {
    const { results } = await Camera.chooseFromGallery({ quality: 90 });
    return results[0];
  }

  isNativePlatform(): boolean {
    return Capacitor.isNativePlatform();
  }
}
```

`Camera.takePhoto()` and `Camera.chooseFromGallery()` need `@capacitor/camera` 8.1.0 or later. This version deprecated `Camera.getPhoto()` and `Camera.pickImages()`. If the project has an older version of the plugin, use `Camera.getPhoto({ quality: 90, resultType: CameraResultType.Uri, source: CameraSource.Camera })`, which returns a `Photo`.

Use the service in a component:

```typescript
import { Component, inject, signal } from '@angular/core';
import { CameraService } from '../services/camera.service';

@Component({
  selector: 'app-photo',
  template: `
    <button (click)="takePhoto()">Take Photo</button>
    @if (photoUrl(); as url) {
      <img [src]="url" alt="Captured photo" />
    }
  `,
})
export class PhotoComponent {
  private cameraService = inject(CameraService);
  readonly photoUrl = signal<string | null>(null);

  async takePhoto() {
    const photo = await this.cameraService.takePhoto();
    this.photoUrl.set(photo.webPath ?? null);
  }
}
```

### Step 5: Change Detection for Plugin Event Listeners

Capacitor calls the callback of a plugin event listener from native code. The callback runs **outside** Angular's `NgZone`. Angular does not notice a plain class property that the callback changes, and the template does not update.

**Rule:** Store state that a plugin listener changes in a signal, and update the signal inside `NgZone.run()`. The two parts cover the two change detection modes:

- In a **zoneless** app, a signal that a template reads tells Angular to update the view. `NgZone.run()` does not trigger change detection there. It only runs the function.
- In a **zone-based** app, `NgZone.run()` brings the callback back into Angular's zone, and Angular runs change detection when the callback ends.

Code that uses both is correct in both modes and keeps working when the app moves from zone-based to zoneless.

```typescript
import { Component, NgZone, OnDestroy, OnInit, inject, signal } from '@angular/core';
import { Network } from '@capacitor/network';
import type { PluginListenerHandle } from '@capacitor/core';

@Component({
  selector: 'app-network',
  template: `<p>Status: {{ networkStatus() }}</p>`,
})
export class NetworkComponent implements OnInit, OnDestroy {
  private ngZone = inject(NgZone);
  readonly networkStatus = signal('Unknown');
  private listenerHandle: PluginListenerHandle | null = null;

  async ngOnInit() {
    const status = await Network.getStatus();
    this.networkStatus.set(status.connected ? 'Online' : 'Offline');

    this.listenerHandle = await Network.addListener('networkStatusChange', (status) => {
      this.ngZone.run(() => {
        this.networkStatus.set(status.connected ? 'Online' : 'Offline');
      });
    });
  }

  async ngOnDestroy() {
    await this.listenerHandle?.remove();
  }
}
```

If existing code keeps the state in a plain class property, choose by the change detection mode from Step 1:

| Mode | What to do in the listener callback |
| ---- | ----------------------------------- |
| Zoneless | Change the property to a signal. If the property cannot be changed, inject `ChangeDetectorRef` and call `markForCheck()` after the update. |
| Zone-based | Wrap the update in `NgZone.run()`: `this.ngZone.run(() => { this.networkStatus = 'Online'; });`. |

In a zoneless app, the `NgZone.run()` wrapper can be left out. Existing `NgZone.run()` calls do not need to be removed when an app moves to zoneless.

### Step 6: Lifecycle Hook Patterns

Use Angular lifecycle hooks to manage Capacitor plugin listeners. Register listeners in `ngOnInit` and remove them in `ngOnDestroy` to prevent memory leaks.

#### Service-Based Listener Management

For app-wide listeners (e.g., network status, app state), use a service initialized at app startup:

```typescript
import { Injectable, NgZone, OnDestroy, inject, signal } from '@angular/core';
import { App } from '@capacitor/app';
import type { PluginListenerHandle } from '@capacitor/core';

@Injectable({
  providedIn: 'root',
})
export class AppStateService implements OnDestroy {
  private ngZone = inject(NgZone);
  private listenerHandle: PluginListenerHandle | null = null;

  private readonly isActiveState = signal(true);
  readonly isActive = this.isActiveState.asReadonly();

  constructor() {
    this.initListener();
  }

  private async initListener() {
    this.listenerHandle = await App.addListener('appStateChange', (state) => {
      this.ngZone.run(() => {
        this.isActiveState.set(state.isActive);
      });
    });
  }

  async ngOnDestroy() {
    await this.listenerHandle?.remove();
  }
}
```

Initialize the service at app startup to ensure it runs immediately. In **standalone** apps, use `provideAppInitializer` or inject it in the root component. In **NgModule** apps, inject it in `AppComponent`:

**Standalone (`app.config.ts`):**

```typescript
import { ApplicationConfig, inject, provideAppInitializer } from '@angular/core';
import { AppStateService } from './services/app-state.service';

export const appConfig: ApplicationConfig = {
  providers: [
    provideAppInitializer(() => {
      inject(AppStateService);
    }),
  ],
};
```

`provideAppInitializer` exists since Angular 19. The token `APP_INITIALIZER` is deprecated since Angular 19. Do not use it in new code.

**NgModule (`app.component.ts`):**

```typescript
import { Component, inject } from '@angular/core';
import { AppStateService } from './services/app-state.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  standalone: false,
})
export class AppComponent {
  private appStateService = inject(AppStateService);
}
```

### Step 7: Platform Detection

Use `Capacitor.isNativePlatform()` and `Capacitor.getPlatform()` to conditionally run native-only code:

```typescript
import { Injectable } from '@angular/core';
import { Capacitor } from '@capacitor/core';

@Injectable({
  providedIn: 'root',
})
export class PlatformService {
  isNative(): boolean {
    return Capacitor.isNativePlatform();
  }

  getPlatform(): 'web' | 'ios' | 'android' {
    return Capacitor.getPlatform() as 'web' | 'ios' | 'android';
  }

  isIos(): boolean {
    return Capacitor.getPlatform() === 'ios';
  }

  isAndroid(): boolean {
    return Capacitor.getPlatform() === 'android';
  }

  isWeb(): boolean {
    return Capacitor.getPlatform() === 'web';
  }
}
```

Use it in components to show/hide native-only features:

```typescript
import { Component, inject } from '@angular/core';
import { PlatformService } from '../services/platform.service';

@Component({
  selector: 'app-settings',
  template: `
    @if (platformService.isNative()) {
      <button (click)="openNativeSettings()">Open Device Settings</button>
    }
  `,
})
export class SettingsComponent {
  platformService = inject(PlatformService);

  openNativeSettings() {
    // Native-only logic
  }
}
```

### Step 8: Deep Link Routing

Handle deep links by mapping Capacitor's `App.addListener('appUrlOpen', ...)` event to Angular Router navigation. Read `references/deep-links-and-back-button.md` for the service (`DeepLinkService`) and for how to initialize it at app startup.

Keep the navigation inside `NgZone.run()`, as the reference shows.

### Step 9: Back Button Handling (Android)

Handle the Android hardware back button using `App.addListener('backButton', ...)`. Read `references/deep-links-and-back-button.md` for the service (`BackButtonService`).

Check `canGoBack` before calling `App.exitApp()`.

### Step 10: Build and Sync Workflow

After making changes to the Angular app, build and sync to native platforms:

```bash
npx ng build
npx cap sync
```

To run on a device or emulator, list the targets first and pass one ID. Without `--target` the CLI asks for a device in the terminal when more than one is available:

```bash
npx cap run android --list
npx cap run android --target <android-target-id>
npx cap run ios --list
npx cap run ios --target <ios-target-id>
```

To open the native IDE for advanced configuration or debugging:

```bash
npx cap open android
npx cap open ios
```

#### Live Reload

The Capacitor CLI does not start the Angular dev server. Start it first and bind it to all network interfaces. The command keeps running, so start it in a second terminal or as a background process:

```bash
npx ng serve --host 0.0.0.0 --port 4200
```

Find the IP address of the computer in the local network (macOS: `ipconfig getifaddr en0`, Windows: `ipconfig`). The device must be in the same network. Then run the app with the address of the dev server. The options depend on the Capacitor major version of the project (`@capacitor/core` in `package.json`).

With a live reload option, `npx cap run` does not exit after the app has started. It prints `Press Ctrl+C to quit.` and waits, so it blocks the shell. Start it as a background process. Stop it with Ctrl+C (the `SIGINT` signal) after this line was printed. Only then does the CLI remove the dev server URL from the copied configuration file of the native project (`android/app/src/main/assets/capacitor.config.json` or `ios/App/App/capacitor.config.json`). If the process was ended in any other way, the URL stays in that file as `server.url`. Then run `npx cap sync <platform>` or `npx cap copy <platform>`, which write the file again.

In a Capacitor 9 project, pass the URL of the dev server with `--url`:

```bash
npx cap run android --url http://<ip-address>:4200 --target <android-target-id>
npx cap run ios --url http://<ip-address>:4200 --target <ios-target-id>
```

On a device with Android 17, the CLI then also grants the app the local network permission that live reload needs.

In a Capacitor 6, 7 or 8 project, pass the host and the port:

```bash
npx cap run android --live-reload --host <ip-address> --port 4200 --target <android-target-id>
npx cap run ios --live-reload --host <ip-address> --port 4200 --target <ios-target-id>
```

Capacitor 9 removed the options `--live-reload`, `--host`, `--port` and `--https`. Capacitor 8 and older do not have `--url`. The options `--livereload` and `--external` belong to the Ionic CLI (`ionic cap run`). The Capacitor CLI does not have them.

## Error Handling

- **UI not updating from plugin listeners**: In a zone-based app, wrap the listener callback body in `NgZone.run(() => { ... })`. In a zoneless app, change the state from a plain class property to a signal (Step 5). This is the most common Angular-specific issue with Capacitor.
- **UI not updating after an awaited plugin call**: The app is zoneless and the value is a plain class property. Change it to a signal (Step 4).
- **`webDir` mismatch**: If `npx cap sync` copies the wrong files, verify that `webDir` in `capacitor.config.ts` or `capacitor.config.json` matches the Angular build output path. For Angular 17+ with the application builder, the path is `dist/<project-name>/browser`. For older Angular versions, it is `dist/<project-name>`.
- **Plugin not found at runtime**: Run `npx cap sync` after installing any new plugin. Verify the plugin appears in `package.json` dependencies.
- **Memory leaks from listeners**: Always remove plugin listeners in `ngOnDestroy`. Store the `PluginListenerHandle` returned by `addListener` and call `handle.remove()` on destroy.
- **Deep links not working**: Verify the app URL scheme / universal links are configured in the native projects (`android/app/src/main/AndroidManifest.xml` for Android, `ios/App/App/Info.plist` and associated domain entitlement for iOS). Verify `DeepLinkService` is initialized at app startup. In a Capacitor 9 project, links reach the app through `.onOpenURL` and `.onContinueUserActivity` in `ios/App/App/App.swift`. If `ios/App/App/SceneDelegate.swift` implements `scene(_:openURLContexts:)` or `scene(_:continue:)`, the links do not reach the listener. Move the code of these methods into `App.swift` as the `capacitor-app-upgrades` skill describes.
- **Back button closes app unexpectedly**: Ensure the back button listener checks `canGoBack` before calling `App.exitApp()`. Only exit when there is no navigation history.
- **Build output empty after `npx ng build`**: Verify the `outputPath` in `angular.json` is correct. For Angular 17+, the default changed to `dist/<project-name>/browser` with the application builder.
- **`npx cap run` fails with an unknown option `--livereload` or `--external`**: These are options of the Ionic CLI. Use the commands in the Live Reload section of Step 10.
- **`npx cap run` fails with an unknown option `--live-reload`, `--host`, `--port` or `--url`**: The command does not fit the Capacitor version of the project. Capacitor 9 has only `--url`. Capacitor 6, 7 and 8 have `--live-reload`, `--host` and `--port`. Read the major version of `@capacitor/core` in `package.json` and use the matching commands of the Live Reload section.
- **Live reload shows `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING` on Android 17**: A Capacitor 9 app targets Android 17 and needs the permission `ACCESS_LOCAL_NETWORK` to load the dev server from the local network. Start the app with `npx cap run android --url <dev-server-url> --target <android-target-id>`, as the Live Reload section shows for Capacitor 9. The CLI then adds the permission for this build and grants it with `adb`. It does not change `android/app/src/main/AndroidManifest.xml`. The error stays if the app is started in another way, for example from Android Studio with `server.url` in the Capacitor config file.
- **`Camera.takePhoto is not a function`**: The installed `@capacitor/camera` is older than 8.1.0. In a Capacitor 9 project, update the plugin with `npm install @capacitor/camera@9` and run `npx cap sync`. In a Capacitor 8 project, use `@capacitor/camera@8`. In a Capacitor 6 or 7 project, use `Camera.getPhoto()`.

## Related Skills

- **`capacitor-app-creation`** — Create a new Capacitor app from scratch.
- **`capacitor-app-development`** — General Capacitor development guidance not specific to Angular.
- **`capacitor-plugins`** — Install and configure Capacitor plugins from official and community sources.
- **`capacitor-react`** — React-specific patterns and best practices for Capacitor app development.
- **`capacitor-vue`**: Vue-specific patterns and best practices for Capacitor app development.
- **`ionic-angular`** — Ionic Framework with Angular (UI components, navigation, theming on top of Capacitor).
- **`capacitor-app-upgrades`** — Upgrade a Capacitor app to a newer major version.
