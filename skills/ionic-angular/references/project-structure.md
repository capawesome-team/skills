# Ionic Angular Project Structure

Standard directory layout and key files for an Ionic Angular application.

## Directory Layout

### Standalone Architecture (Angular 17+)

```
my-app/
├── android/                          # Android native project (if added)
├── ios/                              # iOS native project (if added)
├── src/
│   ├── app/
│   │   ├── app.component.ts          # Root component
│   │   ├── app.component.html        # Root template (contains <ion-app> and <ion-router-outlet>)
│   │   ├── app.config.ts             # Only in projects made with the Angular CLI: providers (provideIonicAngular, provideRouter)
│   │   ├── app.routes.ts             # Root route definitions
│   │   ├── home/
│   │   │   ├── home.page.ts          # Page component (standalone)
│   │   │   ├── home.page.html        # Page template
│   │   │   ├── home.page.scss        # Page styles
│   │   │   └── home.page.spec.ts     # Page unit tests
│   │   ├── services/
│   │   │   └── data.service.ts       # Injectable services
│   │   ├── guards/
│   │   │   └── auth.guard.ts         # Route guards
│   │   └── shared/
│   │       └── components/           # Shared standalone components
│   ├── assets/                       # Static assets (images, fonts, icons)
│   ├── environments/
│   │   ├── environment.ts            # Development environment config
│   │   └── environment.prod.ts       # Production environment config
│   ├── global.scss                   # Global styles and Ionic theme variables
│   ├── index.html                    # Main HTML entry point
│   ├── main.ts                       # App bootstrap (bootstrapApplication). An Ionic starter lists the providers here.
│   └── theme/
│       └── variables.scss            # Ionic CSS custom properties (colors, fonts)
├── angular.json                      # Angular CLI workspace config
├── capacitor.config.ts               # Capacitor configuration (or .json)
├── ionic.config.json                 # Ionic CLI configuration
├── package.json
└── tsconfig.json
```

### NgModule Architecture

```
my-app/
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.module.ts             # Root NgModule (imports IonicModule.forRoot())
│   │   ├── app-routing.module.ts     # Root routing module
│   │   ├── home/
│   │   │   ├── home.page.ts          # Page component (declared in module)
│   │   │   ├── home.page.html
│   │   │   ├── home.page.scss
│   │   │   ├── home.page.spec.ts
│   │   │   ├── home.module.ts        # Page module (imports IonicModule)
│   │   │   └── home-routing.module.ts # Page routing module
│   │   └── ...
│   └── ...
└── ...
```

Key difference: NgModule projects have `app.module.ts`, `app-routing.module.ts`, and per-page `*.module.ts` + `*-routing.module.ts` files.

To find the file that sets up Ionic in any project, run:

```bash
grep -rnE "provideIonicAngular|IonicModule.forRoot" src/
```

In Ionic 9, `IonicModule` is deprecated and is imported from `@ionic/angular/lazy`. In Ionic 7.5 to 8 it is imported from `@ionic/angular`.

New projects from the Ionic CLI on Ionic 9 also contain `vitest.config.mts` and `src/test-setup.ts` for unit tests and `playwright.config.ts` for end-to-end tests. See `references/testing.md`.

## Key Files

### `ionic.config.json`

Ionic CLI configuration. Contains the app name, integration type, and project type. For Angular projects the type is `angular` or `angular-standalone`:

```json
{
  "name": "my-app",
  "integrations": {
    "capacitor": {}
  },
  "type": "angular-standalone"
}
```

### `src/global.scss`

Imports Ionic core styles and optional utility classes. This file is referenced in `angular.json` under `styles`:

```scss
/* Core Ionic styles */
@import "@ionic/angular/css/core.css";

/* Basic CSS for Ionic apps */
@import "@ionic/angular/css/normalize.css";
@import "@ionic/angular/css/structure.css";
@import "@ionic/angular/css/typography.css";
@import "@ionic/angular/css/display.css";

/* Optional CSS utilities from Ionic */
@import "@ionic/angular/css/padding.css";
@import "@ionic/angular/css/float-elements.css";
@import "@ionic/angular/css/text-alignment.css";
@import "@ionic/angular/css/text-transformation.css";
@import "@ionic/angular/css/flex-utils.css";

/* Dark palette. Pick one of dark.system.css, dark.always.css, dark.class.css */
@import "@ionic/angular/css/palettes/dark.system.css";
```

`core.css` is required. `normalize.css`, `structure.css` and `typography.css` are recommended. The other files are optional utilities.

The imports must not have a `~` prefix. Angular's current build pipeline does not support it:

```diff
-@import "~@ionic/angular/css/core.css";
+@import "@ionic/angular/css/core.css";
```

In `angular.json`, list `src/global.scss` before `src/theme/variables.scss` in the `styles` array, so that the theme overrides apply:

```json
"styles": ["src/global.scss", "src/theme/variables.scss"]
```

### `src/theme/variables.scss`

Holds the custom theme of the app. Since Ionic 8, the default color palette comes with `core.css`. Do not copy the default colors into this file. Define only the values that the app changes:

```scss
:root {
  --ion-color-secondary: #006600;
  --ion-color-secondary-rgb: 0, 102, 0;
  --ion-color-secondary-contrast: #ffffff;
  --ion-color-secondary-contrast-rgb: 255, 255, 255;
  --ion-color-secondary-shade: #005a00;
  --ion-color-secondary-tint: #1a751a;
}
```

A color needs all six variables. Set global values on `:root`, not on `body`, because the dark palette is applied to `:root`.

### `src/index.html`

Must contain `<app-root>` for Angular bootstrap. Ionic adds meta tags for viewport and status bar:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>My App</title>
    <meta name="viewport" content="viewport-fit=cover, width=device-width, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <meta name="color-scheme" content="light dark" />
    <meta name="format-detection" content="telephone=no" />
    <link rel="icon" type="image/png" href="assets/icon/favicon.png" />
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <app-root></app-root>
  </body>
</html>
```

The `viewport-fit=cover` value is required for proper safe-area handling on iOS (notch, home indicator).

## Generating Pages and Components

Use the Ionic CLI to generate pages and components that follow the project's architecture:

```bash
# Generate a new page
ionic generate page my-page

# Generate a new component
ionic generate component my-component

# Generate a new service
ionic generate service services/my-service

# Generate a new guard
ionic generate guard guards/auth
```

`ionic generate` uses the Angular CLI schematics of the project. Always pass the type and the name. Without them the command asks in the terminal. `ionic generate page` also adds a route to `app.routes.ts`. To see what a command would create without writing files, add `--dry-run`.

The Ionic CLI detects whether the project uses standalone or NgModule and generates the appropriate files.
