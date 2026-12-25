---
name: ionic-expert
description: "A comprehensive starting point for AI agents to work with the Ionic Framework. Covers core concepts, version requirements and the differences between Ionic 8 and Ionic 9, components, CLI, theming, layout, lifecycle, navigation, and framework-specific patterns for Angular, React, and Vue. Pair with the other Ionic skills in this collection for deeper topic-specific guidance like app creation, framework integration, and upgrades. Do not use for Capacitor plugin APIs, native iOS or Android configuration, or non-Ionic UI frameworks."
license: MIT
compatibility: "Requires Node.js, npm, and the Ionic CLI."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/ionic-expert
---

# Ionic Expert

Comprehensive reference for Ionic Framework development — core concepts, components, theming, lifecycle, navigation, framework-specific patterns (Angular, React, Vue), upgrading, and Capawesome Cloud integration. This file is an overview. Each section names the skill that holds the exact procedure. Read that skill before changing a project.

## MCP Servers

Two hosted MCP servers serve the current documentation, so both are always ahead of the guidance bundled with this skill:

- **[Capawesome MCP server](https://capawesome.io/docs/ai/mcp/capawesome.md)** — the Capawesome plugins, the Capawesome CLI, and Capawesome Cloud.
- **[Ionic Framework MCP server](https://capawesome.io/docs/ai/mcp/ionic-framework.md)** (unofficial) — the Ionic Framework UI components, their API reference, and the official usage examples per framework.

Both expose `search_docs` and `get_doc_page`, so pick the server by topic before calling either.

- **If the MCP tools are available**, call `search_docs` on the server that owns the topic and read the matching page with `get_doc_page` before applying the guidance below. Pass the `version` (`v9` or `v8`) that matches the project. Where the two disagree, follow the documentation.
- **If they are not available**, mention once that the servers can be added with the commands below, then continue with this skill. Never block on it.

```bash
claude mcp add --transport http capawesome "https://mcp.capawesome.io/mcp"
claude mcp add --transport http ionic-framework "https://ionic-framework-mcp.capawesome.io/mcp"
```

Neither server needs an account or a token for documentation. See the `capawesome-mcp` and `ionic-framework-mcp` skills for full setup, including the Capawesome Cloud tools.

## Core Concepts

Ionic Framework is a UI toolkit for building cross-platform apps with web technologies. It provides more than 90 pre-built UI components as Web Components prefixed with `ion-` (e.g., `<ion-button>`, `<ion-content>`).

- **Platform modes**: Components adapt styling to the platform. iOS devices use `ios` mode; Android and all other platforms use `md` (Material Design). The `<html>` element receives a class (`ios` or `md`).
- **Capacitor integration**: Ionic handles the UI; Capacitor handles native device APIs. See the `capacitor-app-development` skill for Capacitor guidance.
- **Framework support**: Ionic integrates with Angular (`@ionic/angular`), React (`@ionic/react`), and Vue (`@ionic/vue`).

## Versions

**Ionic 9 is the current major version.** Ionic 8 projects are still common. Always detect the version first: read the major version of `@ionic/angular`, `@ionic/react`, `@ionic/vue` or `@ionic/core` in `package.json`. Several import paths and APIs differ between 8 and 9, and code for the wrong version does not compile.

Requirements of Ionic 9:

| Area | Ionic 9 |
| ---- | ------- |
| Angular | 18 through 22. Angular 16 and 17 are no longer supported. |
| React | 18 or 19 with **React Router 6** (6.4.0 or later in the 6 line, React Router 7 is not supported) |
| Vue | 3.5+ with **Vue Router 5** |
| TypeScript | 5.4 or later |
| Capacitor | 7 and later |
| Browsers | Chrome 89+, Firefox 75+, Edge 89+, Safari 16+, iOS 16+ |

Differences that change the code an agent writes:

| Topic | Ionic 8 | Ionic 9 |
| ----- | ------- | ------- |
| Angular standalone imports | `@ionic/angular/standalone` | `@ionic/angular` |
| Angular lazy (NgModule) imports, `IonicModule` | `@ionic/angular` | `@ionic/angular/lazy`. `IonicModule` is deprecated. |
| React routes | `<Route path="/home" component={Home} exact />` | `<Route path="/home" element={<Home />} />` |
| React redirects | `<Redirect to="/home" />` | `<Navigate to="/home" replace />` |
| React nested routes | `path="/tabs"` | `path="/tabs/*"` |
| React `useIonPicker`, `pickerController`, `ion-picker-legacy` | Available | Removed. Use `ion-picker` inside an `ion-modal`. |
| `ion-img` | Available | Deprecated. Use `<img loading="lazy" decoding="async">`. |
| `autocorrect` on `ion-input` and `ion-searchbar` | `'on' \| 'off'` | `boolean`. `autocorrect="off"` now turns it on. |
| `handleBehavior` of a sheet `ion-modal` | Default `"none"` | Default `"cycle"` |
| `ionChange` of `ion-select` | Fires on every confirmation with `alert` and `action-sheet` | Fires only when the value changes |
| Swipe back per outlet | `swipeBackEnabled` config | `swipeGesture` property on `ion-router-outlet` |

For the full list, see https://ionicframework.com/docs/updating/9-0.

## Creating a New App

```bash
npm install -g @ionic/cli
ionic start <name> <template> --type=<framework> --capacitor --package-id=<id> --no-interactive
```

Pass the name, the template, `--type` and `--no-interactive`. Without them the CLI asks questions in the terminal. Always pass `--capacitor --package-id=<id>` too: `ionic start` adds Capacitor in any case, and without `--package-id` the app gets the placeholder ID `io.ionic.starter`. Ask the user before installing a global package. `ionic start` installs the Capacitor packages with the npm tag `latest`, and it has no option for the version. The npm tag `latest` of the official Capacitor packages no longer fits a Capacitor 8 project, so always pin the version. Step 3 of the `ionic-app-creation` skill holds the commands that pin Capacitor 8 right after `ionic start`.

| `--type` value       | Framework                       |
| -------------------- | ------------------------------- |
| `angular`            | Angular (NgModules, deprecated) |
| `angular-standalone` | Angular (Standalone Components) |
| `react`              | React                           |
| `vue`                | Vue                             |

Use `angular-standalone` for a new Angular app. The Modules approach with `IonicModule` is deprecated in Ionic 9. `--type=angular --no-interactive` creates an NgModules app without a question, and so does a command without `--type`.

Templates: `blank` (empty project, single page), `tabs` (tab-based layout), `sidemenu` (side menu layout), `list` (starting project with a list).

For details, see [ionic-app-creation](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-creation/SKILL.md).

## Ionic CLI

Run `ionic --help` for the full and always up-to-date command list.

| Command              | Description                                             |
| -------------------- | ------------------------------------------------------- |
| `ionic start`        | Scaffold a new Ionic project.                           |
| `ionic serve --no-open` | Start a local dev server with live reload. Does not exit, so run it in the background. |
| `ionic build`        | Build the web assets. Add `--prod` for the production configuration. |
| `ionic generate <type> <name>` | Angular projects only. Generate pages, components, services. |
| `ionic info`         | Print system/environment info.                          |
| `ionic repair`       | Remove and recreate dependencies and platform files.    |
| `ionic capacitor run <platform> --target=<DEVICE_ID>` (`ionic cap run`) | Build, sync and run on a device. Without `--target` it asks for a device. |

Useful `ionic serve` flags: `--external` (all network interfaces), `--port=<port>`, `--prod`, `--no-open`. Use `--no-open` when an agent starts the server, so no browser window opens.

## Components Overview

Ionic provides more than 90 UI components organized by category. For full API reference (properties, events, methods, slots, CSS custom properties), see the linked reference files or the component page at `https://ionicframework.com/docs/api/<name>`.

### Layout

`ion-app` (root container), `ion-content` (scrollable area), `ion-header`, `ion-footer`, `ion-toolbar`, `ion-title`, `ion-buttons`, `ion-back-button`, `ion-grid`/`ion-row`/`ion-col`, `ion-split-pane`.

Key usage:

```html
<ion-header>
  <ion-toolbar>
    <ion-buttons slot="start">
      <ion-back-button defaultHref="/home"></ion-back-button>
    </ion-buttons>
    <ion-title>Page Title</ion-title>
  </ion-toolbar>
</ion-header>
<ion-content>
  <!-- Scrollable content -->
</ion-content>
```

For details, see [components-layout.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-layout.md).

### Navigation

`ion-tabs`, `ion-tab-bar`, `ion-tab-button`, `ion-menu`, `ion-menu-button`, `ion-menu-toggle`, `ion-router-outlet`, `ion-nav`, `ion-breadcrumbs`.

In Ionic 9, `ion-nav` no longer integrates with `ion-router`. It is a standalone stack that never changes the URL.

For details, see [components-navigation.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-navigation.md).

### Form

`ion-input`, `ion-input-password-toggle`, `ion-input-otp`, `ion-textarea`, `ion-select`/`ion-select-option`, `ion-checkbox`, `ion-toggle`, `ion-radio`/`ion-radio-group`, `ion-range`, `ion-datetime`/`ion-datetime-button`, `ion-picker`/`ion-picker-column`, `ion-searchbar`, `ion-segment`/`ion-segment-button`, `ion-segment-view`/`ion-segment-content`.

Key properties shared by most form components: `label`, `labelPlacement` (`floating`, `stacked`, `fixed`, `start`), `fill` (`outline`, `solid`), `errorText`, `helperText`, `disabled`, `value`, `placeholder`.

Key events:
- `ionInput` — fires on each keystroke (use for `ion-input`/`ion-textarea`).
- `ionChange` — fires when value is committed (use for `ion-select`, `ion-toggle`, `ion-checkbox`, `ion-range`).

```html
<ion-input label="Email" labelPlacement="floating" fill="outline"
           type="email" placeholder="you@example.com"
           errorText="Invalid email" helperText="Enter your email">
</ion-input>

<ion-select label="Country" labelPlacement="floating" fill="outline" interface="popover">
  <ion-select-option value="us">United States</ion-select-option>
  <ion-select-option value="de">Germany</ion-select-option>
</ion-select>
```

In Ionic 9, a floating label only floats when the control is focused or has a value. The internal DOM of `ion-input`, `ion-select` and `ion-textarea` changed, so CSS selectors that target internal wrappers have to be checked after an upgrade.

For details, see [components-form.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-form.md).

### Overlays

`ion-modal`, `ion-alert`, `ion-toast`, `ion-action-sheet`, `ion-loading`, `ion-popover`.

All overlays share: `isOpen` prop for declarative control, `trigger` prop to open from a button ID, `animated`, and lifecycle events (`didPresent`, `didDismiss`, `willPresent`, `willDismiss`). All except `ion-toast` also have `backdropDismiss`. A toast has no backdrop.

**Sheet modal** (bottom sheet):

```html
<ion-modal [isOpen]="isOpen" [breakpoints]="[0, 0.5, 1]" [initialBreakpoint]="0.5" [handle]="true">
  <ion-content>Sheet content</ion-content>
</ion-modal>
```

For details, see [components-overlay.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-overlay.md).

### Data Display, Scroll, Actions & Media

- **Data display**: `ion-list`, `ion-item`, `ion-item-sliding`/`ion-item-options`/`ion-item-option`, `ion-card`/`ion-card-header`/`ion-card-content`, `ion-accordion`/`ion-accordion-group`, `ion-chip`, `ion-badge`, `ion-label`, `ion-note`. See [components-data-display.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-data-display.md).
- **Scroll**: `ion-refresher`/`ion-refresher-content` (pull-to-refresh), `ion-infinite-scroll`/`ion-infinite-scroll-content`, `ion-reorder-group`/`ion-reorder`. See [components-scroll.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-scroll.md).
- **Actions and media**: `ion-button`, `ion-fab`/`ion-fab-button`, `ion-icon`, `ion-avatar`, `ion-thumbnail`, `ion-spinner`, `ion-skeleton-text`, `ion-progress-bar`. See [components-action.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-action.md) and [components-media.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/references/components-media.md).

## Theming

### Colors

Nine default colors: `primary`, `secondary`, `tertiary`, `success`, `warning`, `danger`, `light`, `medium`, `dark`. Apply via the `color` attribute:

```html
<ion-button color="primary">Save</ion-button>
<ion-button color="danger">Delete</ion-button>
```

Customize a color by overriding all six CSS variables in `:root`:

```css
:root {
  --ion-color-primary: #3880ff;
  --ion-color-primary-rgb: 56, 128, 255;
  --ion-color-primary-contrast: #ffffff;
  --ion-color-primary-contrast-rgb: 255, 255, 255;
  --ion-color-primary-shade: #3171e0;
  --ion-color-primary-tint: #4c8dff;
}
```

### Global CSS Variables

Key variables: `--ion-background-color`, `--ion-text-color`, `--ion-font-family`, `--ion-safe-area-top/right/bottom/left`, `--ion-margin`, `--ion-padding`. Ionic components such as `ion-header`, `ion-footer`, `ion-toolbar` and `ion-tab-bar` apply the safe-area insets on their own. Do not add an own inset to them.

### Dark Mode

Three approaches (import from `@ionic/angular/css/`, `@ionic/react/css/`, or `@ionic/vue/css/`):

1. **System preference** (default in new apps): `@import '@ionic/<framework>/css/palettes/dark.system.css';`
2. **Always dark**: `@import '@ionic/<framework>/css/palettes/dark.always.css';`
3. **CSS class toggle**: `@import '@ionic/<framework>/css/palettes/dark.class.css';` then add `.ion-palette-dark` to `<html>`.

In an Angular project, write CSS imports without the `~` prefix: `@import '@ionic/angular/css/core.css';`.

### Platform Styles

Target platform-specific styles in CSS using the mode class on `<html>`. Preview a specific mode in the browser with `http://localhost:8100/?ionic:mode=ios`.

```css
.ios ion-toolbar { --background: #f8f8f8; }
.md ion-toolbar { --background: #ffffff; }
```

## Layout

### Grid System

12-column flexbox grid: `ion-grid`, `ion-row`, `ion-col`. Columns expand evenly unless `size` (1-12) is specified.

| Breakpoint | Min Width | Property Suffix |
| ---------- | --------- | --------------- |
| `xs`       | 0         | `Xs`            |
| `sm`       | 576px     | `Sm`            |
| `md`       | 768px     | `Md`            |
| `lg`       | 992px     | `Lg`            |
| `xl`       | 1200px    | `Xl`            |

### CSS Utility Classes

- **Padding**: `.ion-padding`, `.ion-padding-top/bottom/start/end`, `.ion-padding-vertical/horizontal`, `.ion-no-padding`
- **Margin**: `.ion-margin`, `.ion-margin-top/bottom/start/end`, `.ion-margin-vertical/horizontal`, `.ion-no-margin`
- **Text**: `.ion-text-center`, `.ion-text-start`, `.ion-text-end`, `.ion-text-wrap`, `.ion-text-nowrap`
- **Display**: `.ion-display-none`, `.ion-display-block`, `.ion-display-flex`. The `.ion-hide` classes are deprecated in favor of `.ion-display-none`.
- **Flex**: `.ion-justify-content-center`, `.ion-align-items-center`, `.ion-flex-row`, `.ion-flex-column`, `.ion-flex-wrap`

Text, float and display classes have responsive variants with the breakpoint in the name: `.ion-text-md-center` applies at 768px and wider.

## Page Lifecycle

Ionic provides four lifecycle hooks that fire during page transitions. These exist because `ion-router-outlet` **caches pages in the DOM** — framework-native lifecycle hooks (`ngOnInit`, `useEffect`, `onMounted`) only fire once on first creation, not on every page visit.

| Hook                 | Fires When                       | Use For                                |
| -------------------- | -------------------------------- | -------------------------------------- |
| `ionViewWillEnter`   | Page about to enter (pre-animation)  | Refresh data on every visit            |
| `ionViewDidEnter`    | Page fully entered (post-animation)  | Start animations, focus inputs         |
| `ionViewWillLeave`   | Page about to leave (pre-animation)  | Save state, pause subscriptions        |
| `ionViewDidLeave`    | Page fully left (post-animation)     | Clean up off-screen resources          |

**Critical rules**:
- Only fire on components directly mapped to a route via `ion-router-outlet`.
- Child components do not receive these events.
- The component must use the framework-specific page wrapper (see framework sections below).

## Framework-Specific Patterns

### Angular

For full details, see [ionic-angular](https://github.com/capawesome-team/skills/blob/main/skills/ionic-angular/SKILL.md).

**Detect architecture**: Check `src/main.ts` for `bootstrapApplication` (standalone) vs `platformBrowserDynamic().bootstrapModule` (NgModule).

| Aspect            | Standalone                                     | NgModule (lazy build)                      |
| ----------------- | ---------------------------------------------- | ------------------------------------------ |
| Ionic setup       | `provideIonicAngular({})` in the app providers | `IonicModule.forRoot()` in `app.module.ts` (deprecated in Ionic 9) |
| Component imports | Each component, from `@ionic/angular` in Ionic 9 and from `@ionic/angular/standalone` in Ionic 8 | `IonicModule` provides all globally. Import it from `@ionic/angular/lazy` in Ionic 9 and from `@ionic/angular` in Ionic 8. |
| Lazy loading      | `loadComponent` in routes                      | `loadChildren` in routes                   |
| Icons             | `addIcons()` from `ionicons` required           | Automatic                                  |

Never mix the two import paths in one app. The standalone and the lazy build of Ionic cannot be used at the same time.

**Navigation**: Use `NavController` for animated navigation (`navigateForward`, `navigateBack`, `navigateRoot`, `back`). Use `routerLink` with `routerDirection` in templates. In a standalone component, import `IonRouterLink` (or `IonRouterLinkWithHref` for `<a>` elements) next to `RouterLink`.

**Lifecycle**: Implement interfaces `ViewWillEnter`, `ViewDidEnter`, `ViewWillLeave`, `ViewDidLeave`:

```typescript
// Ionic 9. In an Ionic 8 standalone app, import from '@ionic/angular/standalone'.
import { ViewWillEnter } from '@ionic/angular';

@Component({ /* ... */ })
export class HomePage implements ViewWillEnter {
  ionViewWillEnter() {
    this.loadData(); // Runs on every page visit
  }
}
```

**Change detection**: Angular 21 made zoneless change detection the default, and Ionic 9 supports it. Without Zone.js, state that is changed in an async callback (an overlay result, `setTimeout`, an RxJS subscription) does not re-render on its own. On Angular 22, where `OnPush` is the default, this also holds for a plain field that is set in a lifecycle hook. Use a signal or call `ChangeDetectorRef.markForCheck()`.

For navigation details, see [angular/navigation.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-angular/references/navigation.md). For lifecycle details, see [angular/lifecycle.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-angular/references/lifecycle.md).

### React

For full details, see [ionic-react](https://github.com/capawesome-team/skills/blob/main/skills/ionic-react/SKILL.md).

**Key setup differences**:
- Call `setupIonicReact()` before rendering.
- Use `IonReactRouter` (from `@ionic/react-router`) instead of `BrowserRouter`.
- Use `IonRouterOutlet` to contain routes. In Ionic 9 (React Router 6), pass the page with the `element` prop: `<Route path="/home" element={<Home />} />`. In Ionic 8 (React Router 5), use the `component` prop.
- In Ionic 9, a route with nested routes or a child `IonRouterOutlet` needs the `/*` suffix: `<Route path="/tabs/*" element={<Tabs />} />`.
- **Every page must render `IonPage` as root** — required for transitions and lifecycle hooks.

**Navigation**: Use `useIonRouter` hook for programmatic navigation:

```typescript
import { useIonRouter } from '@ionic/react';

const router = useIonRouter();
router.push('/detail/123', 'forward', 'push');
router.goBack();
```

In Ionic 9, `useHistory` no longer exists. Use `useNavigate` of React Router or `useIonRouter`. Route parameters come from `useParams`, not from props.

**Lifecycle hooks** (from `@ionic/react`):

```typescript
import { useIonViewWillEnter } from '@ionic/react';

useIonViewWillEnter(() => {
  fetchData(); // Runs on every page visit
});
```

**Overlay hooks**: `useIonAlert`, `useIonToast`, `useIonActionSheet`, `useIonLoading`, `useIonModal`, `useIonPopover`. `useIonPicker` exists in Ionic 8 only. In Ionic 9, `useIonModal` and `useIonPopover` check `componentProps` against the props of the component.

**Form events**: Use `onIonInput` for `IonInput`/`IonTextarea`, `onIonChange` for `IonSelect`/`IonToggle`/`IonCheckbox`/`IonRange`. Access values via `e.detail.value`.

For routing details, see [react/routing.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-react/references/routing.md). For hooks, see [react/hooks.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-react/references/hooks.md).

### Vue

For full details, see [ionic-vue](https://github.com/capawesome-team/skills/blob/main/skills/ionic-vue/SKILL.md).

**Key setup differences**:
- Install `IonicVue` plugin in `src/main.ts`: `createApp(App).use(IonicVue).use(router)`.
- Import `createRouter` and `createWebHistory` from `@ionic/vue-router` (not from `vue-router`).
- **Every page must use `IonPage` as root template element** — without it, transitions and lifecycle hooks silently fail.
- Import all Ionic components from `@ionic/vue`.
- Listen to Ionic events in templates with `@ionChange` or `@ion-change`. In JavaScript (`addEventListener`), write event names in kebab-case.
- Import icons as SVG references from `ionicons/icons` and bind them with `:icon`. Never pass the icon name as a string.

**Navigation**: Use `useIonRouter` composable:

```vue
<script setup lang="ts">
import { useIonRouter } from '@ionic/vue';

const ionRouter = useIonRouter();
ionRouter.push('/detail/123');
ionRouter.back();
</script>
```

Declarative: `<ion-button router-link="/detail" router-direction="forward">Go</ion-button>`

**Lifecycle hooks** (from `@ionic/vue`):

```vue
<script setup lang="ts">
import { onIonViewWillEnter } from '@ionic/vue';

onIonViewWillEnter(() => {
  fetchData(); // Runs on every page visit
});
</script>
```

**Composables**: `useIonRouter()` (`push`, `replace`, `back`, `forward`, `navigate`, `canGoBack`), `useBackButton(priority, handler)`, `useKeyboard()`, `isPlatform(name)`, `getPlatforms()`.

In Ionic 9 with Vue Router 5, return a value from navigation guards. Calling `next()` prints a deprecation warning.

**Access Web Component methods via `$el`**: `contentRef.value.$el.scrollToBottom(300)`.

For navigation details, see [vue/navigation.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-vue/references/navigation.md). For composables, see [vue/composables.md](https://github.com/capawesome-team/skills/blob/main/skills/ionic-vue/references/composables.md).

## Navigation Patterns

### Tab Navigation

Each framework uses `ion-tabs` with `ion-tab-bar` and child routes per tab. Each tab maintains its own navigation stack.

**Rules**:
- The `tab` attribute on `ion-tab-button` must match the child route path.
- Never navigate between tabs programmatically — only the tab bar buttons should switch tabs.
- For shared views across tabs, use `ion-modal` instead of cross-tab routing.

### Side Menu

Use `ion-menu` with `contentId` matching the `id` on `ion-router-outlet`. Wrap menu items in `ion-menu-toggle` to auto-close after selection. Use `routerDirection="root"` for top-level menu navigation.

### Linear vs. Non-Linear Routing

- **Linear**: Sequential forward/back navigation (list -> detail -> edit). Back button returns to the previous page. Use it for simple page flows.
- **Non-linear**: Multiple independent stacks (tabs). Back navigation stays within the current tab's stack. Use it for tabs or split-pane layouts.

## Upgrading

Each major version jump must be applied one after the other — do not skip intermediate versions. For the step from Ionic 8 to Ionic 9, the official guide is https://ionicframework.com/docs/updating/9-0. Ionic ships a migration tool for it. It refuses to run on a dirty Git working tree, so commit first. Preview the changes before applying them:

```bash
npx --yes @ionic/migrate --dry-run
```

Run it without `--dry-run` only after the user agrees. It rewrites files in place, bumps the `@ionic/*` versions and reinstalls dependencies. It prints a checklist of the changes that need manual work.

For the upgrade guides of the older versions, see [ionic-app-upgrades](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-upgrades/SKILL.md).

## Capacitor Integration

Ionic apps use Capacitor for native device features (camera, filesystem, push notifications, etc.). Ionic 9 officially supports Capacitor 7 and later. The standard workflow:

```bash
npm run build
npx cap sync
npx cap run android --target <DEVICE_ID>
npx cap run ios --target <DEVICE_ID>
```

Get the device ID from `npx cap run android --list` or `npx cap run ios --list`. Without `--target` the command asks for a device in the terminal.

For live reload on a device, run `ionic cap run android --livereload --external --target=<DEVICE_ID> --public-host=<LAN_IP>` (or `ios`) in the background. It does not exit. `<LAN_IP>` is the IP address of the development machine in the local network. Without `--target` and `--public-host` the command asks in the terminal.

For Capacitor guidance, see the `capacitor-app-development` skill.

## Capawesome Cloud

[Capawesome Cloud](https://capawesome.io/cloud/) is a mobile DevOps platform for Ionic and Capacitor apps:

- **Live Updates**: Ship over-the-air updates to the web layer without an app store review.
- **Native Builds**: Build iOS and Android apps in the cloud, no Mac required.
- **App Store Publishing**: Submit builds to TestFlight and Google Play.
- **Automations**: Trigger builds, submissions and Live Updates from Git events such as a branch push or a new tag.
- **Premium SDKs**: Capacitor plugins such as Biometrics, SQLite and NFC, included in the plans.

See https://capawesome.io/pricing/ for the plans. For setup, see the `capawesome-cloud` skill.

**Ionic Appflow**: Ionic stopped selling Appflow to new customers in February 2025, and the service ends on December 31, 2027. The official Ionic documentation still mentions Appflow. Do not set up a new project on it. For an existing Appflow project, use the `ionic-appflow-migration` skill. For the discontinued Ionic Enterprise plugins (Auth Connect, Identity Vault, Secure Storage), use the `ionic-enterprise-sdk-migration` skill.

## Common Troubleshooting

- **`ionic: command not found`**: The Ionic CLI is not installed. Ask the user, then run `npm install -g @ionic/cli`.
- **Components not rendering**: Verify Ionic CSS files are imported in the global stylesheet. For standalone Angular, verify each component is imported from `@ionic/angular` (Ionic 9) or `@ionic/angular/standalone` (Ionic 8).
- **Angular: an import from a subpath such as `@ionic/angular/lazy` fails to resolve**: The project uses the classic TypeScript `moduleResolution: "node"`. Set `moduleResolution` to `"bundler"` in `tsconfig.json`.
- **Angular: the view does not update after an async callback**: The app runs without Zone.js. Use a signal or `ChangeDetectorRef.markForCheck()`.
- **`ionViewWillEnter` not firing**: The component must be directly routed via `ion-router-outlet`. Child components do not receive lifecycle events. For React/Vue, verify `IonPage` is the root element.
- **Page data not refreshing on back navigation**: Use Ionic lifecycle hooks (`ionViewWillEnter`) instead of framework-native lifecycle hooks (`ngOnInit`, `useEffect`, `onMounted`). Ionic caches pages in the DOM.
- **Page transitions not animating**: Use the framework's Ionic router integration (`NavController` for Angular, `IonReactRouter` for React, `createRouter` from `@ionic/vue-router` for Vue). Standard framework routers do not trigger Ionic animations.
- **CSS custom properties not applying**: Ionic components use Shadow DOM. Use documented CSS custom properties (`--background`, `--color`) instead of targeting internal elements.
- **Icons not showing (Angular standalone)**: Call `addIcons()` from `ionicons` with the required icons and import `IonIcon`.
- **`Failed to resolve component: ion-*` (Vue)**: The Ionic component is not imported. Add the import from `@ionic/vue`.
- **Tab bar disappears on sub-page (React)**: All routes (including detail routes) must be inside the `IonRouterOutlet` within `IonTabs`.
- **React route does not match after an upgrade to Ionic 9**: A route with child routes needs the `/*` suffix, and the `exact` prop no longer exists.
- **Form input values not updating (React)**: Use `onIonInput` for `IonInput`/`IonTextarea`, not `onChange`. Access values via `e.detail.value`.
- **Slot attribute deprecation warning (Vue)**: Ionic uses Web Component slots. Disable the ESLint rule: `'vue/no-deprecated-slot-attribute': 'off'`.
- **Blank white screen in a native build (Vue with Vite)**: A custom `base` in the Vite config breaks the asset paths in a native build. Set `base` to `'/'` or remove it, then run `npx cap copy`.

## Related Skills

- **[`ionic-app-creation`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-creation/SKILL.md)** — Create a new Ionic app from scratch.
- **[`ionic-app-development`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-development/SKILL.md)** — General Ionic development, full component API reference.
- **[`ionic-angular`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-angular/SKILL.md)** — Angular-specific patterns (standalone vs NgModule, navigation, forms, testing).
- **[`ionic-react`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-react/SKILL.md)** — React-specific patterns (IonReactRouter, hooks, state management).
- **[`ionic-vue`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-vue/SKILL.md)** — Vue-specific patterns (composables, navigation, IonPage requirement).
- **[`ionic-app-upgrades`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-app-upgrades/SKILL.md)** — Upgrade Ionic to a newer major version.
- **[`ionic-appflow-migration`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-appflow-migration/SKILL.md)**: Move a project from Ionic Appflow to Capawesome Cloud.
- **[`ionic-enterprise-sdk-migration`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-enterprise-sdk-migration/SKILL.md)**: Replace the discontinued Ionic Enterprise plugins.
- **[`capacitor-app-development`](https://github.com/capawesome-team/skills/blob/main/skills/capacitor-app-development/SKILL.md)** — General Capacitor development.
- **[`capawesome-cloud`](https://github.com/capawesome-team/skills/blob/main/skills/capawesome-cloud/SKILL.md)**: Live updates, native builds, app store publishing, and automations.
- **[`capawesome-mcp`](https://github.com/capawesome-team/skills/blob/main/skills/capawesome-mcp/SKILL.md)** — Connect an MCP client to the hosted Capawesome MCP server for always-current documentation and Capawesome Cloud management.
- **[`ionic-framework-mcp`](https://github.com/capawesome-team/skills/blob/main/skills/ionic-framework-mcp/SKILL.md)** — Connect an MCP client to the hosted Ionic Framework MCP server for the current component API reference and usage examples.
