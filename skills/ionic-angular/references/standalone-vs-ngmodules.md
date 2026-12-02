# Standalone vs. NgModules

Ionic Angular has two ways to use components: standalone components (Ionic 7.5+) and the `IonicModule` approach. Standalone is the recommended way. The `IonicModule` approach is **deprecated in Ionic 9** and will be removed in a future major version. It still works in Ionic 9.

## Import Paths by Ionic Version

| What | Ionic 9 | Ionic 7.5 to 8 |
| ---- | ------- | -------------- |
| Standalone components, `provideIonicAngular`, controllers, `Platform`, types | `@ionic/angular` | `@ionic/angular/standalone` |
| `IonicModule` and everything else in an app that uses `IonicModule` | `@ionic/angular/lazy` | `@ionic/angular` |

The examples below use the Ionic 9 paths. For an Ionic 7.5 to 8 project, apply the right column.

## Detection

Check the project to determine which approach is in use:

1. Search for the Ionic setup call:

   ```bash
   grep -rnE "provideIonicAngular|IonicModule" src/
   ```

   - `provideIonicAngular(` indicates **standalone components**.
   - `IonicModule.forRoot(` indicates the **`IonicModule` approach**.
2. Read `src/main.ts`:
   - `bootstrapApplication(...)` indicates a standalone Angular app.
   - `platformBrowserDynamic().bootstrapModule(...)` indicates an NgModule Angular app.

The Angular architecture and the Ionic approach are two separate choices. An NgModule based Angular app can use Ionic standalone components.

## Standalone Components

### Setup in a Standalone Angular App

`src/main.ts` of an Ionic starter:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { RouteReuseStrategy, provideRouter } from '@angular/router';
import { IonicRouteStrategy, provideIonicAngular } from '@ionic/angular';

import { routes } from './app/app.routes';
import { AppComponent } from './app/app.component';

bootstrapApplication(AppComponent, {
  providers: [
    { provide: RouteReuseStrategy, useClass: IonicRouteStrategy },
    provideIonicAngular({}),
    provideRouter(routes),
  ],
});
```

A project made with the Angular CLI keeps the providers in `src/app/app.config.ts` instead:

```typescript
import { ApplicationConfig } from '@angular/core';
import { RouteReuseStrategy, provideRouter } from '@angular/router';
import { IonicRouteStrategy, provideIonicAngular } from '@ionic/angular';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: RouteReuseStrategy, useClass: IonicRouteStrategy },
    provideIonicAngular({}),
    provideRouter(routes),
  ],
};
```

`provideIonicAngular({})` must always be called, even without custom configuration. It accepts an `IonicConfig` object for customization, for example `provideIonicAngular({ mode: 'ios' })`.

### Setup in an NgModule Angular App

Provide Ionic in the `providers` array of `src/app/app.module.ts` and import each Ionic component into the module that declares the component using it:

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { RouteReuseStrategy } from '@angular/router';
import { IonApp, IonRouterOutlet, IonicRouteStrategy, provideIonicAngular } from '@ionic/angular';

import { AppComponent } from './app.component';
import { AppRoutingModule } from './app-routing.module';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, AppRoutingModule, IonApp, IonRouterOutlet],
  providers: [provideIonicAngular(), { provide: RouteReuseStrategy, useClass: IonicRouteStrategy }],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

### Component Imports

Each component must import the Ionic components it uses and list them in `imports`:

```typescript
import { Component } from '@angular/core';
import {
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButton,
  IonList,
  IonItem,
  IonLabel,
} from '@ionic/angular';

@Component({
  selector: 'app-home',
  template: `
    <ion-header>
      <ion-toolbar>
        <ion-title>Home</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content>
      <ion-list>
        <ion-item>
          <ion-label>Item 1</ion-label>
        </ion-item>
      </ion-list>
      <ion-button (click)="doSomething()">Click Me</ion-button>
    </ion-content>
  `,
  standalone: true,
  imports: [IonHeader, IonToolbar, IonTitle, IonContent, IonButton, IonList, IonItem, IonLabel],
})
export class HomePage {
  doSomething() {}
}
```

`standalone: true` is the default since Angular 19 and can be left out there. Angular 18 needs it.

### Icon Registration

Icons must be registered with `addIcons()` from `ionicons`:

```typescript
import { Component } from '@angular/core';
import { IonIcon } from '@ionic/angular';
import { addIcons } from 'ionicons';
import { homeOutline, settingsOutline, personOutline } from 'ionicons/icons';

@Component({
  selector: 'app-menu',
  template: `
    <ion-icon name="home-outline"></ion-icon>
    <ion-icon name="settings-outline"></ion-icon>
  `,
  standalone: true,
  imports: [IonIcon],
})
export class MenuComponent {
  constructor() {
    addIcons({ homeOutline, settingsOutline, personOutline });
  }
}
```

The icon names in the template use kebab-case (`home-outline`), while the import names use camelCase (`homeOutline`). With Ionicons 7.2 or newer, `addIcons()` maps them automatically. With older Ionicons, pass the name: `addIcons({ 'home-outline': homeOutline })`.

Icons can also be registered once in `src/app/app.component.ts`. Then every component can use them by name, but they are all loaded when the app starts.

### Router Link Directives

To use `routerLink`, `routerDirection` or `routerAction` on Ionic components, import `RouterLink` from `@angular/router` **and** `IonRouterLink` from Ionic. For `<a>` elements import `IonRouterLinkWithHref` instead of `IonRouterLink`:

```typescript
import { Component } from '@angular/core';
import { RouterLink } from '@angular/router';
import { IonButton, IonRouterLink } from '@ionic/angular';

@Component({
  selector: 'app-home',
  template: `<ion-button routerLink="/foo" routerDirection="root">Go to Foo Page</ion-button>`,
  standalone: true,
  imports: [IonButton, RouterLink, IonRouterLink],
})
export class HomePage {}
```

### Controller Imports

Controllers (`ModalController`, `ActionSheetController`, `AlertController`, `LoadingController`, `PopoverController`, `ToastController`) are imported from the same path as the components:

```typescript
import { ModalController } from '@ionic/angular';
```

There is no `PickerController` in Ionic 9. The overlay picker is removed. Use the inline `<ion-picker>` inside an `<ion-modal>`.

### Advantages

- Enables tree-shaking: the final bundle only includes Ionic components actually used.
- Supports Angular's ESBuild-based builder for faster builds.
- Aligns with Angular's recommended architecture (Angular 17+).

### Limits

- Every Ionic component must be imported where it is used.
- Ionic ships its standalone components from one entry point. Bundlers cannot split that entry point across chunks, so the imported Ionic components land in the main bundle and not in the chunk of the route that uses them. Unused components are still removed.

## IonicModule Approach (Deprecated in Ionic 9)

### Setup

`src/main.ts`:

```typescript
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic().bootstrapModule(AppModule);
```

`src/app/app.module.ts`:

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { IonicModule } from '@ionic/angular/lazy';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, IonicModule.forRoot(), AppRoutingModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

`IonicModule.forRoot()` registers all Ionic components globally. They are loaded lazily at runtime. No per-component imports needed.

In Ionic 7.5 to 8, the import is `import { IonicModule } from '@ionic/angular';`.

### Page Modules

Each lazy-loaded page has its own module:

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { IonicModule } from '@ionic/angular/lazy';
import { FormsModule } from '@angular/forms';
import { HomePage } from './home.page';
import { HomePageRoutingModule } from './home-routing.module';

@NgModule({
  imports: [CommonModule, FormsModule, IonicModule, HomePageRoutingModule],
  declarations: [HomePage],
})
export class HomePageModule {}
```

### Advantages

- No manual per-component imports; all Ionic components are available everywhere.

### Disadvantages

- Deprecated in Ionic 9.
- No tree-shaking for Ionic components. The compiler does not know which components are needed, so the bundle can be much larger.
- Incompatible with ESBuild.
- More boilerplate (module files for every page).

## Migrating from IonicModule to Standalone Components

The migration must be done for the whole app at once. The two approaches cannot be used at the same time.

Ionic has an experimental codemod for this, `npx @ionic/angular-standalone-codemods`. It asks questions in the terminal, so do not run it unattended. Apply the steps below by hand, or ask the user to run the codemod and review its changes. The steps use the Ionic 9 paths.

1. Make sure Ionicons is version 7.2 or later. The short `addIcons()` form needs it. Check which version the project and `@ionic/core` use:

   ```bash
   npm ls ionicons
   ```

   If `ionicons` is not a direct dependency or is older than 7.2, install the major version that `@ionic/core` uses. For Ionic 9 that is Ionicons 8. Do not use `ionicons@latest`:

   ```bash
   npm install ionicons@8
   ```

2. Replace `IonicModule.forRoot()` with `provideIonicAngular()`. Pass the same config object.

   In a standalone Angular app (`src/main.ts`):

   ```diff
   -import { IonicModule, IonicRouteStrategy } from '@ionic/angular/lazy';
   +import { provideIonicAngular, IonicRouteStrategy } from '@ionic/angular';

    bootstrapApplication(AppComponent, {
      providers: [
        { provide: RouteReuseStrategy, useClass: IonicRouteStrategy },
   -    importProvidersFrom(IonicModule.forRoot({ mode: 'ios' })),
   +    provideIonicAngular({ mode: 'ios' }),
        provideRouter(routes),
      ],
    });
   ```

   In an NgModule Angular app (`src/app/app.module.ts`):

   ```diff
   -import { IonicModule, IonicRouteStrategy } from '@ionic/angular/lazy';
   +import { provideIonicAngular, IonicRouteStrategy, IonApp, IonRouterOutlet } from '@ionic/angular';

    @NgModule({
      declarations: [AppComponent],
   -  imports: [BrowserModule, IonicModule.forRoot({ mode: 'ios' }), AppRoutingModule],
   +  imports: [BrowserModule, AppRoutingModule, IonApp, IonRouterOutlet],
      providers: [
        { provide: RouteReuseStrategy, useClass: IonicRouteStrategy },
   +    provideIonicAngular({ mode: 'ios' }),
      ],
      bootstrap: [AppComponent],
    })
    export class AppModule {}
   ```

3. Remove **all** other references to `IonicModule`:

   ```bash
   grep -rn "IonicModule" src/
   ```

4. Change **all** imports from `@ionic/angular/lazy` to `@ionic/angular`:

   ```diff
   -import { Platform } from '@ionic/angular/lazy';
   +import { Platform } from '@ionic/angular';
   ```

5. Import each Ionic component where it is used. In a standalone Angular component add it to the `imports` array of the component. In an NgModule app add it to the `imports` array of the module that declares the component.

   ```diff
    import { Component } from '@angular/core';
   +import { IonApp, IonRouterOutlet } from '@ionic/angular';

    @Component({
      selector: 'app-root',
      templateUrl: 'app.component.html',
      standalone: true,
   +  imports: [IonApp, IonRouterOutlet],
    })
    export class AppComponent {}
   ```

6. Register every icon that a template uses with `addIcons()`, and import `IonIcon`. See "Icon Registration" above.

7. Remove this block from `angular.json` if present. It can appear more than once:

   ```diff
   -{
   -  "glob": "**/*.svg",
   -  "input": "node_modules/ionicons/dist/ionicons/svg",
   -  "output": "./svg"
   -}
   ```

8. Wherever a template uses `routerLink`, `routerDirection` or `routerAction` on an Ionic component, import `IonRouterLink` (`IonRouterLinkWithHref` for `<a>` elements). See "Router Link Directives" above.

After migration, verify:

```bash
grep -rnE "IonicModule|@ionic/angular/lazy" src/
npm run build
```

The `grep` command must print nothing, and the build must finish without errors.
