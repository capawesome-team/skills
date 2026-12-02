---
name: ionic-react
description: "Guides the agent through Ionic Framework development with React — project structure, React-specific Ionic components, IonReactRouter and navigation patterns with React Router 6 (Ionic 9) and React Router 5 (Ionic 8 and older), Ionic lifecycle hooks (useIonViewWillEnter, useIonViewDidEnter, useIonViewWillLeave, useIonViewDidLeave), overlay hooks, state management integration, and React-specific best practices for Ionic apps. Do not use for plain Capacitor React apps without Ionic (use capacitor-react), Ionic with Angular or Vue, creating a new Ionic app (use ionic-app-creation), upgrading Ionic to a newer version (use ionic-app-upgrades), or general Ionic component usage without React-specific context (use ionic-app-development)."
license: MIT
compatibility: "Requires Node.js and npm. Xcode on macOS is required for iOS and Android Studio for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/ionic-react
---

# Ionic React

Develop Ionic Framework apps with React — project structure, IonReactRouter, React-specific components, lifecycle hooks, state management, and best practices.

## Prerequisites

1. **Ionic Framework 9** with `@ionic/react`. This is the current major version, and all examples use it. Ionic 7 and 8 projects differ in routing, see the table below.
2. **React 18 or 19** and **React Router 6** for Ionic 9. React Router must be 6.4.0 or later in the 6 line. React Router 7 is not supported.
3. **TypeScript 5.4 or later** for Ionic 9, if the project uses TypeScript.
4. Node.js and npm installed.
5. For **iOS**: Xcode installed.
6. For **Android**: Android Studio installed.

## Differences by Ionic Version

Read the major version of `@ionic/react` in `package.json` before writing code.

| Topic | Ionic 9 | Ionic 7 and 8 |
| ----- | ------- | ------------- |
| React | 18 or 19 | 17 or later |
| React Router | 6, not 7 (`react-router@6`, `react-router-dom@6`) | 5 (`react-router@5`, `react-router-dom@5`) |
| Route | `<Route path="/home" element={<Home />} />` | `<Route exact path="/home" component={Home} />` |
| Redirect | `<Route path="/" element={<Navigate to="/home" replace />} />` | `<Redirect exact from="/" to="/home" />` |
| Route with tabs or a nested outlet | Path ends with `/*` | Plain path |
| Picker overlay | Removed. Use the inline `IonPicker` in an `IonModal`. | `useIonPicker` hook |
| `useIonModal`, `useIonPopover` | Props are type checked against the component | Props are `any` |

To move a project from Ionic 8 to 9, use the **`ionic-app-upgrades`** skill.

## Agent Behavior

- **Auto-detect before asking.** Check the project for `package.json` dependencies (`@ionic/react`, `@ionic/react-router`, `react`, `@capacitor/core`), platforms (`android/`, `ios/`), build tools, and TypeScript usage. Only ask the user when something cannot be detected.
- **Guide step-by-step.** Walk the user through the process one step at a time. Never present multiple unrelated questions at once.
- **Adapt to the project.** Detect the existing code style (TypeScript vs. JavaScript, state management library, routing setup) and generate code that matches.

## Procedures

### Step 1: Analyze the Project

Auto-detect the following by reading project files:

1. **Ionic version**: Read `@ionic/react` version from `package.json`.

   ```bash
   grep -E '"@ionic/react"|"@ionic/react-router"|"react"|"react-router"|"react-router-dom"' package.json
   ```

2. **React version**: Read `react` version from `package.json`.
3. **Capacitor version**: Read `@capacitor/core` version from `package.json` (if present).
4. **TypeScript**: Check if `tsconfig.json` exists and if `.tsx` files are used.
5. **Router**: Check if `@ionic/react-router` and `react-router-dom` are in `package.json`, and read the major version of `react-router-dom` (6 or 5).
6. **State management**: Check `package.json` for `redux`, `@reduxjs/toolkit`, `zustand`, `jotai`, `@tanstack/react-query`, or similar.
7. **Platforms**: Check which directories exist (`android/`, `ios/`).
8. **Build tool**: Check for `vite.config.ts`, `angular.json`, `webpack.config.js`, etc.

### Step 2: Project Structure

A standard Ionic React project follows this structure:

```
project-root/
├── android/                  # Android native project (Capacitor)
├── ios/                      # iOS native project (Capacitor)
├── public/
├── src/
│   ├── components/           # Reusable UI components
│   ├── hooks/                # Custom React hooks
│   ├── pages/                # Page components (one per route)
│   ├── services/             # Service modules for API and native calls
│   ├── context/              # React context providers
│   ├── theme/
│   │   └── variables.css     # Ionic CSS custom properties
│   ├── App.tsx               # Root component with setupIonicReact(), the Ionic CSS imports and IonReactRouter
│   └── main.tsx              # Entry point that renders <App />
├── capacitor.config.ts       # Capacitor configuration
├── ionic.config.json         # Ionic CLI configuration
├── package.json
├── tsconfig.json
└── vite.config.ts            # Or other bundler config
```

If the project does not follow this structure, adapt all guidance to the project's actual directory layout. Do **not** restructure the project unless the user explicitly asks.

### Step 3: App Initialization

The app must call `setupIonicReact()` before it uses any Ionic React component. This function initializes the Ionic Framework for React. An Ionic starter calls it at the top level of `src/App.tsx`, after the imports and before the `App` component is defined.

Verify that `src/App.tsx` (or the entry file `src/main.tsx` / `src/index.tsx`) contains:

```typescript
import { setupIonicReact } from '@ionic/react';

/* Core CSS required for Ionic components to work properly */
import '@ionic/react/css/core.css';

/* Basic CSS for apps built with Ionic */
import '@ionic/react/css/normalize.css';
import '@ionic/react/css/structure.css';
import '@ionic/react/css/typography.css';

setupIonicReact();
```

Find the call with `grep -rn "setupIonicReact" src/`.

`setupIonicReact()` accepts an optional configuration object for global settings:

```typescript
setupIonicReact({
  mode: 'ios',          // Force iOS mode on all platforms ('ios' | 'md')
  rippleEffect: false,  // Disable Material Design ripple effect
  animated: true,       // Enable/disable all animations
});
```

If `setupIonicReact()` is missing or called after rendering, Ionic components will not function correctly.

The config option `swipeBackEnabled` is read once when an `IonRouterOutlet` mounts (Ionic 9). To switch the swipe back gesture at runtime, set the `swipeGesture` prop on `IonRouterOutlet` instead.

### Step 4: Routing and Navigation

Read `references/routing.md` for complete routing patterns including:
- `IonReactRouter` setup
- `IonRouterOutlet` page management
- Nested routes and the `ionPage` prop
- Tab-based navigation with `IonTabs`
- Side menu navigation with `IonMenu`
- Programmatic navigation with `useIonRouter`
- Route guards and route parameters
- The React Router 5 syntax for Ionic 8 and older

Key principles for Ionic 9 (React Router 6):
1. **Use `IonReactRouter`** instead of React Router's `BrowserRouter`. It is required for Ionic page transitions.
2. **Use `IonRouterOutlet`** to contain routes. It manages the page stack and transition animations. It must contain only `Route` elements.
3. **Pass the page as JSX to the `element` prop of `Route`**: `<Route path="/home" element={<Home />} />`. The props `component`, `render` and `exact` do not exist in React Router 6.
4. **Redirect with `Navigate`**: `<Route path="/" element={<Navigate to="/home" replace />} />`.
5. **Add `/*` to the path of a route that renders tabs or a nested `IonRouterOutlet`**: `<Route path="/tabs/*" element={<Tabs />} />`.
6. **Use `useIonRouter`** for programmatic navigation — it provides Ionic-aware navigation with transition animations. Go back with `router.goBack()`, never with `navigate(-1)`.

In a project on Ionic 8 or older (React Router 5), pass the `component` prop to `Route` instead and do not use `render` or `children` inside `IonRouterOutlet`.

### Step 5: Ionic Lifecycle Hooks

Read `references/lifecycle.md` for detailed lifecycle hook usage.

Ionic React pages stay mounted in the DOM after navigation. Standard React `useEffect` only fires on initial mount, not on every page visit. Use Ionic lifecycle hooks for per-visit logic:

| Hook                    | Use for                                                |
| ----------------------- | ------------------------------------------------------ |
| `useIonViewWillEnter`   | Refresh data before the page becomes visible           |
| `useIonViewDidEnter`    | Start animations or focus inputs after page is visible |
| `useIonViewWillLeave`   | Pause media, save draft state                          |
| `useIonViewDidLeave`    | Cleanup after page is fully hidden                     |

These hooks only work in components that:
- Are rendered as the `element` of a `Route` inside `IonRouterOutlet` (the `component` in React Router 5).
- Render `IonPage` as their root element.

### Step 6: React-Specific Ionic Hooks

Read `references/hooks.md` for all available hooks and usage examples.

Ionic React provides hooks for presenting overlays and controlling navigation without managing state manually:

| Hook                | Purpose                              |
| ------------------- | ------------------------------------ |
| `useIonAlert`       | Present alert dialogs                |
| `useIonToast`       | Show toast notifications             |
| `useIonActionSheet` | Present action sheets                |
| `useIonLoading`     | Show/dismiss loading indicators      |
| `useIonModal`       | Present modals programmatically      |
| `useIonPopover`     | Present popovers programmatically    |
| `useIonRouter`      | Navigate with Ionic animations       |

The hook `useIonPicker` is removed in Ionic 9 together with the overlay picker. Use the inline `IonPicker` inside an `IonModal`. See `references/hooks.md`.

### Step 7: React-Specific Component Patterns

Read `references/components.md` for detailed component patterns including:
- Page structure with `IonPage`
- Inline overlays (modals, popovers) with `isOpen` binding
- Pull-to-refresh with `IonRefresher`
- Infinite scroll with `IonInfiniteScroll`
- Forms with Ionic input components

Key principles:
1. **Every page must render `IonPage` as root.** This is required for transitions and lifecycle hooks.
2. **Use `onIonInput` for text inputs** and `onIonChange` for select, toggle, checkbox, and range components.
3. **Access values via `e.detail.value`** (or `e.detail.checked` for toggles/checkboxes).
4. **Use inline overlays with `isOpen`** for simpler state management, or use overlay hooks (`useIonModal`, `useIonAlert`, etc.) for imperative usage.

### Step 8: State Management

Read `references/state-management.md` for patterns with React Context, Redux Toolkit, Zustand, and TanStack Query.

Key principles:
1. **Page caching affects state.** Since Ionic keeps pages mounted, state persists across navigations. Use `useIonViewWillEnter` to refresh stale data.
2. **Place providers outside `IonReactRouter`.** Context providers, Redux `Provider`, and `QueryClientProvider` should wrap the router so all pages have access.
3. **Do not add a state library unless needed.** For simple apps, React Context and `useState`/`useReducer` are sufficient.

### Step 9: Build and Run

After implementing changes, build the web app and run it on a device or emulator. `npx cap run` syncs the project first. Without `--target` it asks in the terminal which device to use, so list the devices first and pass an ID:

```bash
npm run build
npx cap run android --list
npx cap run android --target <DEVICE_ID>
npx cap run ios --list
npx cap run ios --target <DEVICE_ID>
```

For development in the browser with live reload, start the dev server. The command does not exit, so run it in the background. `--no-open` stops it from opening a browser window:

```bash
ionic serve --no-open
```

For native development with live reload, pass the device and the IP address of the development machine. Without them the command asks in the terminal. It does not exit either, so run it in the background:

```bash
ionic cap run android --livereload --external --target=<DEVICE_ID> --public-host=<LAN_IP>
ionic cap run ios --livereload --external --target=<DEVICE_ID> --public-host=<LAN_IP>
```

`<LAN_IP>` is the IP address of the development machine in the local network, for example the output of `ipconfig getifaddr en0` on macOS. The device must be in the same network.

## Error Handling

- **Ionic lifecycle hooks not firing**: Verify that the component renders `IonPage` as its root element and is the `element` of a `Route` inside `IonRouterOutlet` (the `component` in React Router 5). Lifecycle hooks do not fire in child components.
- **Page transitions not animating**: Ensure `IonReactRouter` is used instead of `BrowserRouter`. Ensure every page renders `IonPage` as its root. In React Router 5, ensure routes use the `component` prop, not `render` or `children`.
- **`'Redirect' is not exported from 'react-router-dom'`, or `useHistory` is not exported**: The project is on React Router 6 (Ionic 9), and the code uses the React Router 5 API. Use `Navigate` and `useNavigate` / `useIonRouter`. See `references/routing.md`.
- **A page inside tabs or a nested outlet stays blank (Ionic 9)**: The parent route misses the `/*` suffix, or the nested `IonRouterOutlet` misses the `ionPage` prop.
- **Type error on `useIonModal` or `useIonPopover` (Ionic 9)**: The second argument does not match the props of the component. See `references/hooks.md`.
- **`useIonPicker` is not exported (Ionic 9)**: The hook is removed. Use the inline `IonPicker` inside an `IonModal`.
- **Stale data after navigating back**: Ionic keeps pages mounted in the DOM. Use `useIonViewWillEnter` to refresh data on every page visit instead of `useEffect` with `[]`.
- **Tab bar disappears on sub-page**: All routes (including detail routes) must be inside the `IonRouterOutlet` within `IonTabs`. Do not nest a separate `IonRouterOutlet` inside a tab page.
- **`setupIonicReact` errors or components not rendering**: Ensure `setupIonicReact()` is called at the top level of `src/App.tsx` (or in the entry file before the app renders). Ensure all Ionic CSS files are imported (see Ionic CSS imports in `src/App.tsx` or `src/main.tsx`).
- **`IonBackButton` not appearing**: `IonBackButton` only renders when there is navigation history. Set the `defaultHref` prop to provide a fallback route when the page is accessed directly.
- **Form input values not updating**: Use `onIonInput` for `IonInput`/`IonTextarea` (not `onChange`). Use `onIonChange` for `IonSelect`, `IonToggle`, `IonCheckbox`, `IonRange`. Access values via `e.detail.value`.
- **Modal or popover content not styled**: Ensure the overlay content is wrapped in `IonContent`. For modals, include `IonHeader` with `IonToolbar` if a toolbar is needed.
- **React strict mode double-mounting**: In development, React 18 strict mode mounts components twice. This can cause duplicate Ionic event listeners. Ensure cleanup functions properly remove listeners.
- **`useIonRouter` returns undefined**: The hook must be used inside a component that is a descendant of `IonReactRouter`. Verify the component tree includes `IonReactRouter` as an ancestor.
- **CSS custom properties not applying**: Ensure Ionic CSS files are imported in the correct order in `src/App.tsx` or `src/main.tsx`. The theme `variables.css` file must be imported after the core Ionic CSS.

## Related Skills

- **`ionic-app-development`** — General Ionic development covering components, theming, and CLI usage.
- **`ionic-app-creation`** — Create a new Ionic app from scratch.
- **`capacitor-react`** — Capacitor-specific React patterns for accessing native device features (without Ionic Framework).
- **`ionic-app-upgrades`** — Upgrade Ionic Framework to a newer version.
- **`capacitor-plugins`** — Install, configure, and use Capacitor plugins from official and community sources.
