---
name: ionic-angular
description: "Guides the agent through Angular-specific patterns for Ionic app development. Covers project structure, standalone vs NgModule architecture detection, the Ionic 9 import paths (@ionic/angular and @ionic/angular/lazy) and the Ionic 8 paths, Angular Router integration with Ionic navigation (tabs, side menu, modals), lazy loading, Ionic page lifecycle hooks, zoneless change detection, reactive forms with Ionic input components, Angular services for state management, route guards, performance optimization, and testing with Vitest and Playwright. Do not use for creating a new Ionic app from scratch, upgrading Ionic versions, general Ionic component usage unrelated to Angular, Capacitor plugin integration, or non-Angular frameworks (React, Vue)."
license: MIT
compatibility: "Requires Node.js, npm, and the Ionic CLI."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/ionic-angular
---

# Ionic Angular

Ionic development with Angular — project structure, Angular-specific components, navigation, lazy loading, forms, and lifecycle integration.

## Prerequisites

1. **Ionic Framework 9** with `@ionic/angular`. This is the current major version, and all examples use it. Ionic 7.5 and 8 projects differ in the import paths, see the table below.
2. **Angular 18 to 22** for Ionic 9. Ionic 8 needs Angular 16 or later.
3. Node.js and npm installed.
4. Ionic CLI installed (`npm install -g @ionic/cli`).

## Import Paths by Ionic Version

Ionic 9 changed where Ionic Angular code is imported from. Read the major version of `@ionic/angular` in `package.json` before writing any import.

| What | Ionic 9 | Ionic 7.5 to 8 |
| ---- | ------- | -------------- |
| Standalone components, `provideIonicAngular`, controllers, `Platform`, `NavController`, types | `@ionic/angular` | `@ionic/angular/standalone` |
| `IonicModule` and everything else in an app that uses `IonicModule` (lazy build) | `@ionic/angular/lazy` | `@ionic/angular` |

All code examples in this skill use the Ionic 9 standalone path `@ionic/angular`. In a project on Ionic 7.5 to 8, write `@ionic/angular/standalone` instead. In a project that uses `IonicModule`, do not import single components at all.

`IonicModule` is deprecated in Ionic 9 and will be removed in a future major version. It still works. Use standalone components for new code. To move a project from Ionic 8 to 9, use the **`ionic-app-upgrades`** skill.

## Agent Behavior

- **Auto-detect architecture and version.** Run the checks of Step 1 before writing code. Adapt all code examples to the detected architecture and Ionic version.
- **Guide step-by-step.** Walk the user through one topic at a time.
- **Adapt imports.** For standalone components, import each Ionic component from the path in the table above and list it in the `imports` array of the component. For apps that use `IonicModule`, import `IonicModule` in the page module.
- **Never mix the two builds.** One app uses either standalone components or `IonicModule`. They are two different builds of Ionic that cannot be used at the same time. In a standalone app, an import from `@ionic/angular/lazy` (Ionic 9) can pull in the lazy build and break tree-shaking.

## Procedures

### Step 1: Analyze the Project

Auto-detect the following by reading project files — do **not** ask the user for information that can be inferred:

1. **Ionic version**: Read `@ionic/angular` version from `package.json`.
2. **Angular version**: Read `@angular/core` version from `package.json`.

   ```bash
   grep -E '"@ionic/angular"|"@angular/core"|"zone.js"' package.json
   ```

3. **Ionic build**: Find out whether the app uses standalone components or `IonicModule`:

   ```bash
   grep -rnE "provideIonicAngular|IonicModule" src/
   ```

   `provideIonicAngular(` means standalone components. `IonicModule.forRoot(` means the lazy build with `IonicModule`.
4. **Angular architecture**: Check `src/main.ts` for `bootstrapApplication` (standalone) or `platformBrowserDynamic().bootstrapModule` (NgModule). An NgModule app can still use Ionic standalone components with `provideIonicAngular()` in the `providers` of `AppModule`.
5. **Change detection**: The app is zoneless if it runs on Angular 21 or later and does not call `provideZoneChangeDetection()`, or if it calls `provideZonelessChangeDetection()`. See `references/lifecycle.md`.
6. **Capacitor**: Check if `@capacitor/core` is in `package.json`. Check for `android/` and `ios/` directories.
7. **Routing**: Check for `src/app/app.routes.ts` (standalone) or `src/app/app-routing.module.ts` (NgModule).
8. **Navigation pattern**: Check `src/app/` for a `tabs/` directory (tab-based) or `ion-menu` usage in templates (side menu).

### Step 2: Understand Project Structure

Read `references/project-structure.md` for the standard Ionic Angular directory layout.

Key points:
- **Standalone projects** call `bootstrapApplication` with `provideIonicAngular()` in `src/main.ts` (Ionic starter) or in `src/app/app.config.ts` (project made with the Angular CLI). Routes are in `app.routes.ts`.
- **NgModule projects** have `app.module.ts`, `app-routing.module.ts`, and per-page `*.module.ts` files.
- Ionic config lives in `ionic.config.json`.
- Theme variables are in `src/theme/variables.scss`.
- Global styles and Ionic CSS imports are in `src/global.scss`.

### Step 3: Understand Architecture Differences

Read `references/standalone-vs-ngmodules.md` for detailed differences.

Summary:

| Aspect            | Standalone                                      | `IonicModule` (deprecated in Ionic 9)        |
| ----------------- | ----------------------------------------------- | -------------------------------------------- |
| Bootstrap         | `bootstrapApplication` in `main.ts`             | `platformBrowserDynamic().bootstrapModule`   |
| Ionic setup       | `provideIonicAngular({})` in the providers      | `IonicModule.forRoot()` in `app.module.ts`   |
| Component imports | Import each Ionic component per file             | `IonicModule` provides all globally          |
| Import source     | `@ionic/angular` (Ionic 8: `@ionic/angular/standalone`) | `@ionic/angular/lazy` (Ionic 8: `@ionic/angular`) |
| Lazy loading      | `loadComponent` in routes                        | `loadChildren` in routes                     |
| Icon registration | `addIcons()` from `ionicons` required            | Automatic                                    |
| Tree-shaking      | Yes                                              | No                                           |

### Step 4: Set Up Navigation

Read `references/navigation.md` for full navigation patterns.

Topics covered:
- **Route configuration** — defining routes with lazy loading for both architectures.
- **Root component layout** — `<ion-app>` with `<ion-router-outlet>`.
- **Template navigation** — `routerLink` with `routerDirection` for transition animations. Standalone components must import both `RouterLink` and `IonRouterLink`.
- **Programmatic navigation** — `NavController` (`navigateForward`, `navigateBack`, `navigateRoot`, `back`).
- **Route parameters** — reading params via `ActivatedRoute`.
- **Tab navigation** — `<ion-tabs>` with child routes per tab.
- **Side menu** — `<ion-menu>` with `<ion-menu-toggle>` and child routes.
- **Route guards** — functional guards (Angular 15.2+) with `CanActivateFn`.
- **Modals** — `ModalController` for overlay navigation with data passing.
- **Linear vs. non-linear routing** — when to use each pattern.

### Step 5: Implement Lifecycle Hooks

Read `references/lifecycle.md` for Ionic page lifecycle hook details and for change detection.

Key rules:
- `ngOnInit` fires **once** (first creation). Use for one-time setup.
- `ionViewWillEnter` fires on **every** page visit. Use for refreshing data.
- `ionViewDidEnter` fires after the transition animation. Use for heavy work that would block animations.
- `ionViewWillLeave` fires before leaving. Use for cleanup, pausing subscriptions.
- `ngOnDestroy` fires when the page is popped from the navigation stack. Use for final cleanup.
- Implement interfaces `ViewWillEnter`, `ViewDidEnter`, `ViewWillLeave`, `ViewDidLeave` from `@ionic/angular`.
- **In a zoneless app, keep page state in signals.** A field that is set after `await`, in `setTimeout` or in a subscription does not update the view. Use `signal()` or call `ChangeDetectorRef.markForCheck()`.

### Step 6: Build Forms

Read `references/forms.md` for form patterns with Ionic components.

Topics covered:
- **Reactive forms** — `FormBuilder`, `FormGroup`, `Validators` with Ionic input components.
- **Template-driven forms** — `[(ngModel)]` with `FormsModule`.
- **Ionic form components** — `ion-input`, `ion-textarea`, `ion-select`, `ion-checkbox`, `ion-toggle`, `ion-radio-group`, `ion-range`, `ion-datetime`.
- **Validation display** — `errorText` and `helperText` on the form control.
- **Label placement** — `labelPlacement` attribute (`floating`, `stacked`, `fixed`).

### Step 7: Manage Services and State

Read `references/services-and-state.md` for service and state management patterns.

Topics covered:
- **Injectable services** — `@Injectable({ providedIn: 'root' })`.
- **HTTP data fetching** — `HttpClient` setup for standalone and NgModule, CRUD service pattern.
- **Reactive state** — `BehaviorSubject` for shared observable state.
- **Angular signals** — `signal()` and `computed()` for reactive state (Angular 16+).
- **Loading indicators** — `LoadingController` for async operations.
- **Error feedback** — `ToastController` for user-facing error/success messages.
- **Environment config** — `environment.ts` / `environment.prod.ts` for API URLs.

### Step 8: Optimize Performance

Read `references/performance.md` for performance optimization techniques.

Topics covered:
- **Lazy loading** — `loadComponent` (standalone) and `loadChildren` (NgModule).
- **trackBy / track** — efficient list rendering with `*ngFor` and `@for`.
- **Virtual scrolling** — Angular CDK `cdk-virtual-scroll-viewport` for large lists.
- **OnPush change detection** — reduce unnecessary re-renders.
- **Preloading strategy** — `PreloadAllModules` for instant subsequent navigation.
- **Skeleton text** — `ion-skeleton-text` for perceived performance during loading.

### Step 9: Write Tests

Read `references/testing.md` for testing patterns.

Topics covered:
- **Test runners**: Vitest and Playwright in new Ionic 9 projects, Jasmine and Karma in older projects.
- **Unit testing pages** — `TestBed` setup for standalone and NgModule pages.
- **Testing services** — basic services and HTTP services with `HttpTestingController`.
- **Mocking dependencies** — `vi.fn()` and `vi.spyOn()` (Vitest) or `jasmine.createSpyObj` (Jasmine).
- **Testing navigation** — mocking `NavController`.
- **Testing guards** — `TestBed.runInInjectionContext` for functional guards.
- **E2E testing** — Playwright.

## Error Handling

- **`Cannot find module '@ionic/angular/standalone'`**: The project is on Ionic 9, where this path no longer exists. Import from `@ionic/angular`.
- **`NullInjectorError: No provider for IonRouterOutlet`**: In standalone apps, verify `provideIonicAngular({})` is in the providers of `bootstrapApplication` (`src/main.ts` or `src/app/app.config.ts`). In NgModule apps, verify `IonicModule.forRoot()` is imported or `provideIonicAngular()` is provided in `app.module.ts`.
- **Ionic components not rendering**: In standalone components, verify each Ionic component is imported from the path for the Ionic version of the project and listed in the `imports` array. In apps with `IonicModule`, verify `IonicModule` is imported in the page module.
- **`Module '"@ionic/angular"' has no exported member 'IonicModule'`**: The project is on Ionic 9 and uses `IonicModule`. In Ionic 9, `@ionic/angular` is the standalone entry point and does not export `IonicModule`. Change the imports of the app to `@ionic/angular/lazy`.
- **Icons not showing (standalone)**: Verify `addIcons()` is called with the required icons from `ionicons/icons`, and `IonIcon` is imported and listed in `imports`.
- **View does not update after a modal closes, a request finishes or a timer fires**: The app is zoneless. Put the state into a signal or call `ChangeDetectorRef.markForCheck()`. See `references/lifecycle.md`.
- **`ionViewWillEnter` not firing**: Verify the component is directly routed via `<ion-router-outlet>`. Child components do not receive Ionic lifecycle events.
- **Page data not refreshing on back navigation**: Use `ionViewWillEnter` instead of `ngOnInit` for data loading. Ionic caches pages in the DOM, so `ngOnInit` only fires once.
- **Form validation errors not displaying**: Use `errorText` on `<ion-input>`. The text shows when the control is invalid and touched.
- **`routerLink` not working on Ionic components**: In standalone components, import `RouterLink` from `@angular/router` in the component's `imports` array.
- **`routerDirection` has no effect**: In standalone components, also import `IonRouterLink` (for Ionic components) or `IonRouterLinkWithHref` (for `<a>` elements) and list it in `imports`.
- **Page transitions not animating**: Use `NavController` from `@ionic/angular` instead of Angular's `Router` for animated navigation. Alternatively, add `routerDirection` to `routerLink` elements.
- **Tab navigation broken**: Verify the `tab` attribute on `<ion-tab-button>` matches the child route `path`. Do not programmatically navigate between tabs.
- **`pickerController` or `PickerController` not found**: The overlay picker is removed in Ionic 9. Use the inline `<ion-picker>` inside an `<ion-modal>`.

## Related Skills

- **`capacitor-angular`** — Capacitor-specific Angular patterns (plugin services, NgZone, deep links, platform detection).
- **`ionic-app-development`** — General Ionic development (components, theming, CLI).
- **`ionic-app-creation`** — Create a new Ionic app from scratch.
- **`ionic-app-upgrades`** — Upgrade Ionic to a newer version, for example from 8 to 9.
