# Upgrade: Ionic 8 to 9

Source: [Updating from Ionic 8 to 9](https://ionicframework.com/docs/updating/9-0) and the [Ionic 9 breaking changes](https://github.com/ionic-team/ionic-framework/blob/main/BREAKING.md#version-9x).

## Step 1: Check the Requirements

Ionic 9 needs these minimum versions. Read the installed versions from `package.json` and upgrade what is too old before installing Ionic 9.

| Package or platform | Ionic 9 needs |
| --- | --- |
| Angular | 18 to 22 (16 and 17 are no longer supported) |
| React and React DOM | 18 or 19 (17 is no longer supported) |
| React Router (`react-router`, `react-router-dom`) | 6.4.0 or later in the 6 line. React Router 5 is no longer supported. React Router 7 is not supported. |
| Vue | 3.5.0 or later |
| Vue Router | 5 (5.0.0 or later). Vue Router 4 is no longer supported. |
| TypeScript | 5.4 or later. Angular 21 needs 5.9 or later. Angular 22 needs 6.0 or later. |
| Node.js | Angular 22 needs `^22.22.3 \|\| ^24.15.0 \|\| ^26.0.0`. Angular 18 to 21 are unaffected. |
| Capacitor | 7 or later |
| iOS | 16 or later |
| Android | 5.1 or later with Chromium 89 or later |

If `@capacitor/core` is older than 7, upgrade Capacitor first with the `capacitor-app-upgrades` skill. On Capacitor 2, `isPlatform('capacitor')`, `isPlatform('hybrid')` and `getPlatforms()` report `web` in Ionic 9.

## Step 2: Run the Automated Migration

Ionic ships a migration tool. It reads the framework and the version from `package.json`, applies the changes that are safe, raises the `@ionic/*` versions, formats the changed files with the Prettier of the project, and reinstalls the dependencies. Then it prints a checklist of the changes that need manual work, each with file and line number.

1. The tool refuses to run on a dirty working tree or outside a Git repository. Check that this command prints nothing:

   ```bash
   git status --porcelain
   ```

   If it prints files, ask the user to commit or stash them first. Do not pass `--force` without asking.

2. Preview the changes:

   ```bash
   npx --yes @ionic/migrate --dry-run
   ```

3. Apply the changes:

   ```bash
   npx --yes @ionic/migrate
   ```

4. Work through the printed checklist with Steps 3 to 6 of this file. Each step names what to search for.

Options of the tool:

| Option | Effect |
| --- | --- |
| `--dry-run` | Reports what would change and writes nothing. |
| `--check` | Reports only and exits with a non-zero code if a migration is still pending. Use it in CI. |
| `--experimental` | Also runs experimental migrations. Review their changes. |
| `--force` | Writes even if the working tree is dirty or the project is not a Git repository. |
| `--no-format` | Skips the Prettier pass. |
| `--no-install` | Skips the dependency reinstall. |

The tool runs once per major upgrade. After it raised the `@ionic/*` versions, a second run detects Ionic 9 and does nothing.

If the tool cannot run, do Steps 3 to 6 by hand.

## Step 3: Update the Framework Dependencies

Skip the install commands of this step if the migration tool already raised the versions. Still apply the code changes.

### Angular

1. Update Angular to a version from 18 to 22 with the [Angular Update Guide](https://angular.dev/update-guide).

2. Install Ionic 9:

   ```bash
   npm install @ionic/angular@9
   ```

   If the project uses `@ionic/angular-server`:

   ```bash
   npm install @ionic/angular-server@9
   ```

   If the project uses `@ionic/angular-toolkit`, install the release that fits the Angular version of the project. Never use `@ionic/angular-toolkit@latest`. It only fits Angular 21 and 22:

   | Angular (`@angular/core`) | Command |
   | --- | --- |
   | 18 | `npm install @ionic/angular-toolkit@12.1` |
   | 19 | `npm install @ionic/angular-toolkit@12.2` |
   | 20 | `npm install @ionic/angular-toolkit@12.3` |
   | 21 or 22 | `npm install @ionic/angular-toolkit@13` |

3. Change the import paths. Standalone components are now the default entry point. Find out which build the app uses:

   ```bash
   grep -rn "IonicModule" src/
   ```

   - **No match (standalone build):** replace every import from `@ionic/angular/standalone` with `@ionic/angular`. Leave existing imports from `@ionic/angular` unchanged.

     ```diff
     -import { IonButton, IonContent, provideIonicAngular } from '@ionic/angular/standalone';
     +import { IonButton, IonContent, provideIonicAngular } from '@ionic/angular';
     ```

   - **Match (lazy build with `IonicModule`):** replace every import from `@ionic/angular` with `@ionic/angular/lazy`.

     ```diff
     -import { IonicModule, Platform } from '@ionic/angular';
     +import { IonicModule, Platform } from '@ionic/angular/lazy';
     ```

   Verify. The first command must print nothing in every app. The second command must print nothing in a lazy build:

   ```bash
   grep -rn "@ionic/angular/standalone" src/
   grep -rnE "from '@ionic/angular'" src/
   ```

4. `IonicModule` is deprecated in Ionic 9 and will be removed in a future major version. It still works, so no change is required now. To move away from it, replace `IonicModule.forRoot(config)` in the `imports` array with `provideIonicAngular(config)` in the `providers` array and import each Ionic component where it is used. See [Migrating from Modules to Standalone](https://ionicframework.com/docs/angular/build-options#migrating-from-modules-to-standalone).

5. Remove the `~` prefix from **all** `@ionic/angular` CSS imports, for example in `src/global.scss`:

   ```diff
   -@import '~@ionic/angular/css/core.css';
   +@import '@ionic/angular/css/core.css';
   ```

6. If `tsconfig.json` sets `"moduleResolution": "node"`, imports from subpaths such as `@ionic/angular/lazy` can fail. Change it:

   ```diff
   -"moduleResolution": "node",
   +"moduleResolution": "bundler",
   ```

7. Decide on change detection. This only matters on Angular 21 or later, where zoneless is the default. Angular 18 to 20 keep Zone.js and need no change.

   - **Keep Zone.js on Angular 21 or later.** Add the provider and load `zone.js`.

     Standalone bootstrap in `src/main.ts`:

     ```diff
      import { bootstrapApplication } from '@angular/platform-browser';
     +import { provideZoneChangeDetection } from '@angular/core';

      bootstrapApplication(AppComponent, {
        providers: [
     +    provideZoneChangeDetection(),
          // ...other providers
        ],
      });
     ```

     NgModule bootstrap in `src/main.ts`. Angular does not allow this provider in the `providers` array of an NgModule:

     ```diff
      import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
     +import { provideZoneChangeDetection } from '@angular/core';

      platformBrowserDynamic()
     -  .bootstrapModule(AppModule)
     +  .bootstrapModule(AppModule, {
     +    applicationProviders: [provideZoneChangeDetection()],
     +  })
        .catch((err) => console.error(err));
     ```

     Then make sure `zone.js` is loaded. If `angular.json` lists polyfills as an array, it must contain `"zone.js"`. If the project uses `src/polyfills.ts`, it must contain `import 'zone.js';`.

   - **Go zoneless.** Without Zone.js, Angular does not render again after an asynchronous callback that it did not wrap. Find every place that sets a component field after `await` of an overlay result, in `setTimeout`, in an RxJS subscription, or in a `Platform` event. Set the state through a signal or call `ChangeDetectorRef.markForCheck()` there. Template event bindings, `@HostListener`, reactive forms, the `async` pipe and Ionic lifecycle hooks that set state synchronously need no change. See [Zoneless Change Detection](https://ionicframework.com/docs/angular/zoneless).

8. On Angular 22, a component without a declared strategy uses `OnPush`. Run `ng update` when moving to Angular 22. It migrates existing components to eager change detection and keeps the old behavior. For new code, set state in Ionic lifecycle hooks through a signal:

   ```diff
   +import { signal } from '@angular/core';
   +
   -entered = 0;
   -
   -ionViewWillEnter() {
   -  this.entered++;
   -}
   +entered = signal(0);
   +
   +ionViewWillEnter() {
   +  this.entered.update((count) => count + 1);
   +}
   ```

### React

1. Ionic 9 needs React 18 or 19. Read the `react` version in `package.json`. If it is 18 or 19, keep it and skip this step. If it is older, install React 18, which is the smallest step. Never use `react@latest`:

   ```bash
   npm install react@18 react-dom@18
   ```

   If the project uses TypeScript, install the matching types with `npm install -D @types/react@18 @types/react-dom@18`. React 19 is supported too. To go to React 19, write `19` instead of `18` in both commands.

2. Install Ionic 9 and React Router 6:

   ```bash
   npm install @ionic/react@9 @ionic/react-router@9
   npm install react-router@6 react-router-dom@6
   ```

3. React Router 6 ships its own types. Remove the old type packages if `package.json` lists them:

   ```bash
   npm uninstall @types/react-router @types/react-router-dom
   ```

4. Rewrite the routes. Apply each change to **all** occurrences. Find them with:

   ```bash
   grep -rnE "component=|render=|<Redirect|<IonRedirect|exact|useHistory|RouteComponentProps|createBrowserHistory|createMemoryHistory" src/
   ```

   `component`, `render` and route children become `element`. `exact` is removed, because routes match exactly by default:

   ```diff
   -<Route path="/home" component={Home} exact />
   +<Route path="/home" element={<Home />} />
   ```

   ```diff
   -<Route path="/foo" render={(props) => <Foo {...props} />} />
   +<Route path="/foo" element={<Foo />} />
   ```

   ```diff
   -<Route path="/">
   -  <Home />
   -</Route>
   +<Route path="/" element={<Home />} />
   ```

   `Redirect` becomes `Navigate` inside a route:

   ```diff
   -import { Redirect } from 'react-router-dom';
   +import { Navigate } from 'react-router-dom';

   -<Redirect exact from="/" to="/home" />
   +<Route path="/" element={<Navigate to="/home" replace />} />
   ```

   `IonRedirect` is removed:

   ```diff
   -import { IonRedirect } from '@ionic/react';
   -<IonRedirect path="/old" to="/new" exact />
   +import { Navigate } from 'react-router-dom';
   +<Route path="/old" element={<Navigate to="/new" replace />} />
   ```

   A route that renders nested routes or a child `IonRouterOutlet` needs a `/*` suffix:

   ```diff
   -<Route path="/tabs" element={<Tabs />} />
   +<Route path="/tabs/*" element={<Tabs />} />
   ```

   Regex constraints in path parameters are no longer supported:

   ```diff
   -<Route path="/:tab(sessions)" component={SessionsPage} />
   -<Route path="/:tab(sessions)/:id" component={SessionDetail} />
   +<Route path="/sessions" element={<SessionsPage />} />
   +<Route path="/sessions/:id" element={<SessionDetail />} />
   ```

   `IonRoute` follows the same rules:

   ```diff
   -<IonRoute path="/foo" exact render={(props) => <Foo {...props} />} />
   +<IonRoute path="/foo" element={<Foo />} />
   ```

5. Replace `RouteComponentProps` and its `history`, `location` and `match` props with hooks:

   ```diff
   -import { RouteComponentProps } from 'react-router-dom';
   +import { useParams } from 'react-router-dom';

   -const MyComponent: React.FC<RouteComponentProps<{ id: string }>> = ({ match }) => {
   -  const id = match.params.id;
   +const MyComponent: React.FC = () => {
   +  const { id } = useParams<{ id: string }>();
   ```

   | Old | New |
   | --- | --- |
   | `match.params` | `useParams()` from `react-router-dom` |
   | `location` | `useLocation()` from `react-router-dom` |
   | `history.push('/path')` | `navigate('/path')` with `const navigate = useNavigate()` |
   | `history.replace('/path')` | `navigate('/path', { replace: true })` |
   | `history.goBack()` | `router.goBack()` with `const router = useIonRouter()` from `@ionic/react` |

6. Replace `useHistory`:

   ```diff
   -import { useHistory } from 'react-router-dom';
   +import { useNavigate } from 'react-router-dom';
   +import { useIonRouter } from '@ionic/react';

   -const history = useHistory();
   +const navigate = useNavigate();
   +const router = useIonRouter();

   -history.push('/path');
   +navigate('/path');

   -history.replace('/path');
   +navigate('/path', { replace: true });

   -history.goBack();
   +router.goBack();
   ```

7. Remove the `history` prop from `IonReactRouter`, `IonReactHashRouter` and `IonReactMemoryRouter`:

   ```diff
   -import { createBrowserHistory } from 'history';
   -const history = createBrowserHistory();
   -<IonReactRouter history={history}>
   +<IonReactRouter>
   ```

   For `IonReactMemoryRouter`, which tests often use:

   ```diff
   -import { createMemoryHistory } from 'history';
   -const history = createMemoryHistory({ initialEntries: ['/start'] });
   -<IonReactMemoryRouter history={history}>
   +<IonReactMemoryRouter initialEntries={['/start']}>
   ```

8. Fix the typed overlay hooks. `useIonModal` and `useIonPopover` now check `componentProps` against the props of the component. Wrong props are a compile error, and `componentProps` is required when the component has required props:

   ```tsx
   const Modal: React.FC<{ title: string }> = ({ title }) => <div>{title}</div>;

   // Error: componentProps is required because 'title' is required
   useIonModal(Modal);

   // Error: 'subtitle' does not exist on the props of the component
   useIonModal(Modal, { title: 'Hello', subtitle: 'Nope' });

   // Correct
   const [present, dismiss] = useIonModal(Modal, { title: 'Hello' });
   ```

   A component defined inline needs typed props:

   ```diff
   -const [present, dismiss] = useIonModal(({ name }) => <div>Hello {name}.</div>, { name: 'Dave' });
   +const [present, dismiss] = useIonModal(({ name }: { name: string }) => <div>Hello {name}.</div>, { name: 'Dave' });
   ```

   Components typed as `FC<any>` need no change. To set the props type by hand, pass it as a type argument: `useIonModal<Props>(Component, props)`.

More details on React Router: [React Router v6 Upgrade Guide](https://reactrouter.com/6.28.0/upgrading/v5).

### Vue

1. Update Vue to 3.5 or later. `vue@3` installs the newest Vue 3 release:

   ```bash
   npm install vue@3
   ```

2. Install Ionic 9 and Vue Router 5:

   ```bash
   npm install @ionic/vue@9 @ionic/vue-router@9
   npm install vue-router@5
   ```

   Vue Router 5 has no runtime breaking changes for Vue Router 4 code. Routes, navigation guards and `IonRouterOutlet` need no code change.

3. Vue Router 5 prints a deprecation warning when a navigation guard calls `next()`. Return a value instead. Find the guards with:

   ```bash
   grep -rnE "beforeRouteLeave|beforeRouteEnter|beforeRouteUpdate|beforeEach|onBeforeRouteLeave|onBeforeRouteUpdate" src/
   ```

   ```diff
    // Composition API
    onBeforeRouteLeave((to, from) => {
   -  if (!confirm('Leave?')) return next(false);
   -  next();
   +  if (!confirm('Leave?')) return false;
   +  return true;
    });
   ```

   ```diff
    // Options API
   -beforeRouteLeave(to, from, next) {
   -  if (!confirm('Leave?')) return next(false);
   -  next();
   +beforeRouteLeave(to, from) {
   +  if (!confirm('Leave?')) return false;
   +  return true;
    }
   ```

More details: [Vue Router v4-to-v5 migration guide](https://router.vuejs.org/guide/migration/v4-to-v5.html).

### Core (Vanilla JS)

```bash
npm install @ionic/core@9
```

The `package.json` of `@ionic/core` now has an `exports` field. Imports from paths that it does not list fail under Node ESM, webpack 5, and TypeScript `moduleResolution` `"bundler"`, `"node16"` or `"nodenext"`. Use only these entry points:

| Subpath | Use |
| --- | --- |
| `@ionic/core` | Root entry, controllers, animation builders |
| `@ionic/core/components` | Custom element constructors and shared utilities |
| `@ionic/core/components/ion-*.js` | Custom element constructor of one component |
| `@ionic/core/loader` | `defineCustomElements` lazy loader |
| `@ionic/core/hydrate` | SSR hydration entry |
| `@ionic/core/css/*.css` | Global stylesheets and palettes |

## Step 4: Update Browser Support

If the project has a `browserslist` or `.browserslistrc` file, replace its content with:

```
Chrome >=89
ChromeAndroid >=89
Firefox >=75
Edge >=89
Safari >=16
iOS >=16
```

## Step 5: Update Component Changes

For each component, search the project and apply the change to **all** occurrences.

### Img

`ion-img` is deprecated and will be removed in Ionic 10. Replace it with a native `<img>`. `loading="lazy"` gives lazy loading. `decoding="async"` matches the decoding that `ion-img` used:

```diff
-<ion-img src="/assets/image.png" alt="Description"></ion-img>
+<img src="/assets/image.png" alt="Description" loading="lazy" decoding="async" />
```

| `ion-img` event | Replacement on `<img>` |
| --- | --- |
| `ionImgWillLoad` | None. Use an `IntersectionObserver` to know when the image comes into view. |
| `ionImgDidLoad` | `load` |
| `ionError` | `error` |

The native `load` and `error` events do not bubble. Listen on each `<img>`, or use the capture phase: `parent.addEventListener('load', handler, true)`.

The `image` shadow part is gone with the component. Style the element directly:

```diff
-ion-img::part(image) {
+img {
   border-radius: 8px;
 }
```

### Input and Searchbar

The `autocorrect` property of `ion-input` and `ion-searchbar` is now a `boolean` with the default `false`. It was `'on' | 'off'` before. As an attribute, every value except the string `"false"` now means `true`, so `autocorrect="off"` **enables** autocorrect.

```bash
grep -rn "autocorrect" src/
```

- To keep autocorrect off, remove the attribute:

  ```diff
  -<ion-input autocorrect="off"></ion-input>
  +<ion-input></ion-input>
  ```

- To turn it on, bind the property: `[autocorrect]="true"` (Angular), `autocorrect={true}` (React), `:autocorrect="true"` (Vue).

### Input, Select and Textarea: Floating Labels and Internal Structure

Floating labels no longer float because the control has slotted content. They float only when the control has focus or a value. With a floating label, the placeholder of `ion-select` is only visible while the select has focus.

The internal structure changed. Update custom CSS that targets it:

```diff
-ion-input .input-wrapper .native-wrapper { }
+ion-input .input-control .native-wrapper { }

-ion-input .input-wrapper .native-wrapper [slot="start"] { }
+ion-input .input-start [slot="start"] { }

-ion-input .input-wrapper .native-wrapper .input-clear-icon { }
+ion-input .input-end .input-clear-icon { }

-ion-input .input-wrapper .native-wrapper [slot="end"] { }
+ion-input .input-end [slot="end"] { }
```

```diff
-ion-textarea .textarea-wrapper-inner .native-wrapper { }
+ion-textarea .textarea-control .native-wrapper { }

-ion-textarea .start-slot-wrapper [slot="start"] { }
+ion-textarea .textarea-start [slot="start"] { }

-ion-textarea .end-slot-wrapper [slot="end"] { }
+ion-textarea .textarea-end [slot="end"] { }
```

For `ion-select`, the shadow part `inner` is removed. The new parts are `start`, `control` and `end`. The parts `label`, `container` and `icon` keep their names but moved inside the shadow DOM:

```bash
grep -rn "ion-select::part(inner)" src/
```

Move styles from `::part(inner)` to `::part(start)`, `::part(control)` or `::part(end)`.

### Legacy Picker

`ion-picker-legacy` and `ion-picker-legacy-column` are removed. So are `pickerController`, the Angular `PickerController`, the React hook `useIonPicker`, and the types `PickerOptions`, `PickerButton`, `PickerColumn` and `PickerColumnOption`.

```bash
grep -rnE "ion-picker-legacy|IonPickerLegacy|pickerController|PickerController|useIonPicker|PickerOptions|PickerButton|PickerColumnOption" src/
```

Replace them with the inline `ion-picker`, `ion-picker-column` and `ion-picker-column-option` components. The inline picker is not an overlay. To keep the old experience, put it into an `ion-modal`:

```html
<ion-button id="open-picker">Open</ion-button>
<ion-modal trigger="open-picker">
  <ion-toolbar>
    <ion-buttons slot="end">
      <ion-button>Done</ion-button>
    </ion-buttons>
  </ion-toolbar>
  <ion-picker>
    <ion-picker-column value="red">
      <ion-picker-column-option value="red">Red</ion-picker-column-option>
      <ion-picker-column-option value="blue">Blue</ion-picker-column-option>
    </ion-picker-column>
  </ion-picker>
</ion-modal>
```

Read the value from the `ionChange` event of `ion-picker-column`. See [Picker in Modal](https://ionicframework.com/docs/api/picker#picker-in-modal).

### Modal

The default of `handleBehavior` changed from `"none"` to `"cycle"`. The handle of a sheet modal can now get focus, and a click or key press moves the sheet to the next breakpoint. To get the old behavior back:

```diff
-<ion-modal [breakpoints]="[0, 0.5, 1]" [initialBreakpoint]="0.5">
+<ion-modal [breakpoints]="[0, 0.5, 1]" [initialBreakpoint]="0.5" handleBehavior="none">
```

### Nav

`ion-nav` no longer works together with `ion-router`. This only affects vanilla JavaScript projects that placed an `ion-nav` inside an `ion-router`. `ion-nav` alone, driven by `root`, `push`, `pop`, `setRoot` and `ion-nav-link`, is unchanged.

- The router no longer drives an `ion-nav`.
- Navigation in an `ion-nav` no longer changes the URL and no longer runs router guards.
- `setRouteId()`, `getRouteId()` and the nav option `updateURL` are removed.

For URL based routing, keep the `ion-route` definitions and swap the outlet:

```diff
 <ion-router>
   <ion-route url="/" component="page-one"></ion-route>
   <ion-route url="/page-two" component="page-two"></ion-route>
 </ion-router>

-<ion-nav></ion-nav>
+<ion-router-outlet></ion-router-outlet>
```

### Router Outlet

`ion-router-outlet` has a new property `swipeGesture`. It controls the swipe back gesture of one outlet. The default is `true` in `ios` mode and `false` in `md` mode.

In React and Vue, the config option `swipeBackEnabled` is now read once when the outlet mounts. Setting it once at startup still works. If the app changes it at runtime, use the property:

```diff
-setupIonicReact({ swipeBackEnabled: someCondition });
+<IonRouterOutlet swipeGesture={someCondition} />
```

```diff
-createApp(App).use(IonicVue, { swipeBackEnabled: someCondition })
+<ion-router-outlet :swipe-gesture="someCondition" />
```

### Select

- `ionChange` now fires only when the value really changes. With the `alert` and `action-sheet` interfaces it fired on every confirm before. Code that used `ionChange` to notice that the overlay closed must listen to `ionDismiss` instead.
- With `interface="action-sheet"`, the button of the selected option no longer has the role `selected`. Code that read `role` from the `onDidDismiss` result of the action sheet must listen to `ionChange` of `ion-select` instead.

### Textarea

In `md` mode the minimum height of `ion-textarea` is now `72px`. `rows="1"` and `rows="2"` both render at `72px`. To get a smaller height back, use a selector that is more specific than a bare `ion-textarea`:

```css
ion-textarea.custom {
  min-height: 44px;
}
```

## Step 6: Build and Test

```bash
npm run build
```

Fix every TypeScript and template error with the changes above. If the project uses Capacitor, run `npx cap sync` afterwards.

## Error Handling

* `Cannot find module '@ionic/angular/standalone'`: the path no longer exists. Import from `@ionic/angular`.
* `Module '"@ionic/angular"' has no exported member 'IonicModule'`: the app uses `IonicModule`, and its imports still point to `@ionic/angular`. In Ionic 9 that path is the standalone entry point. Change the imports to `@ionic/angular/lazy`.
* `Cannot find module '@ionic/angular/lazy'`: set `"moduleResolution": "bundler"` in `tsconfig.json`.
* Angular views do not update after `await modal.onWillDismiss()`, `setTimeout` or a subscription: the app runs zoneless. Use a signal or `ChangeDetectorRef.markForCheck()`, or keep Zone.js as shown in Step 3.
* `'Redirect' is not exported from 'react-router-dom'`, or `useHistory` is not exported: the code still uses the React Router 5 API. Apply Step 3 for React.
* A React page inside tabs or a nested outlet stays blank: the parent route misses the `/*` suffix.
* Type errors on `useIonModal` or `useIonPopover`: the props do not match the component. See Step 3 for React.
* `ion-picker-legacy` renders nothing, or `pickerController` is undefined: the legacy picker is removed. See Step 5.
* Autocorrect is on although the template says `autocorrect="off"`: remove the attribute. See Step 5.
* `isPlatform('hybrid')` is `false` in a native app: the app runs on Capacitor 2. Upgrade Capacitor to 7 or later.
