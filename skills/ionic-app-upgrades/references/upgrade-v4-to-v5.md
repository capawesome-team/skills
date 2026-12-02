# Upgrade: Ionic 4 to 5

Source: [Updating from Ionic 4 to 5](https://ionicframework.com/docs/updating/5-0) and the [Ionic 5 breaking changes](https://github.com/ionic-team/ionic-framework/blob/main/BREAKING_ARCHIVE/v5.md).

Update the app to the latest Ionic 4 release first and fix the deprecation warnings that Ionic 4 prints in the browser console. They name most of the changes below.

## Step 1: Update Framework Dependencies

Determine the framework in use and install the correct packages.

### Angular

```bash
npm install @ionic/angular@v5-lts @ionic/angular-toolkit@4.0.0 --save
```

### React

```bash
npm install @ionic/react@v5-lts @ionic/react-router@v5-lts ionicons@5.5.3
```

### Core (Stencil / Vanilla JS)

```bash
npm install @ionic/core@v5-lts --save
```

## Step 2: Update Ionicons

Ionic 5 ships with Ionicons 5. Every icon was redrawn and now has three variants: filled (`heart`), outline (`heart-outline`) and sharp (`heart-sharp`). Icons no longer switch automatically with the platform.

- Replace **all** icon names with the `md-` or `ios-` prefix by a name without prefix and pick the variant by hand.
- To show different icons per platform, set both the `ios` and the `md` property:

```diff
-<ion-icon name="ios-heart"></ion-icon>
+<ion-icon ios="heart-outline" md="heart-sharp"></ion-icon>
```

Check each icon name against the [Ionicons changelog](https://github.com/ionic-team/ionicons/blob/master/CHANGELOG.md).

## Step 3: Update CSS

### CSS Utility Attributes

The CSS utility attributes are removed. Use the classes with the `ion-` prefix instead. Apply this to **all** templates:

```diff
-<ion-header text-center></ion-header>
-<ion-content padding></ion-content>
-<ion-label text-wrap></ion-label>
-<ion-item wrap></ion-item>
+<ion-header class="ion-text-center"></ion-header>
+<ion-content class="ion-padding"></ion-content>
+<ion-label class="ion-text-wrap"></ion-label>
+<ion-item class="ion-wrap"></ion-item>
```

The full list of classes is in the [CSS utilities documentation](https://ionicframework.com/docs/layout/css-utilities).

### Display Classes

The `.ion-hide-{breakpoint}-down` classes now use the minimum width of the breakpoint. The `.ion-hide-{breakpoint}-up` classes are unchanged.

| Class Name          | Ionic 4                      | Ionic 5                      |
| ------------------- | ---------------------------- | ---------------------------- |
| `.ion-hide-down`    | `@media (max-width: 575px)`  | all screen sizes             |
| `.ion-hide-sm-down` | `@media (max-width: 767px)`  | `@media (max-width: 576px)`  |
| `.ion-hide-md-down` | `@media (max-width: 991px)`  | `@media (max-width: 768px)`  |
| `.ion-hide-lg-down` | `@media (max-width: 1199px)` | `@media (max-width: 992px)`  |
| `.ion-hide-xl-down` | all screen sizes             | `@media (max-width: 1200px)` |

### Activated, Focused and Hover States

- The class `.activated` that Ionic adds to clickable components is renamed to `.ion-activated`. Rename it in **all** custom CSS.
- Action Sheet, Back Button, Button, FAB Button, Item, Menu Button, Segment Button and Tab Button have new variables `--background-activated-opacity`, `--background-focused-opacity` and `--background-hover-opacity`. Set the state color without an alpha value and control the opacity with the new variable:

```diff
 ion-button {
-  --background-hover: rgba(255, 0, 0, 0.08);
+  --background-hover: red;
+  --background-hover-opacity: 0.08;
 }
```

### Global CSS Variables

| Old variable                         | Status  | New variable                               |
| ------------------------------------ | ------- | ------------------------------------------ |
| `--ion-toolbar-color-unchecked`      | renamed | `--ion-toolbar-segment-color`              |
| `--ion-toolbar-color-checked`        | renamed | `--ion-toolbar-segment-color-checked`      |
| `--ion-toolbar-background-unchecked` | renamed | `--ion-toolbar-segment-background`         |
| `--ion-toolbar-background-checked`   | renamed | `--ion-toolbar-segment-background-checked` |
| `--ion-tab-bar-color-activated`      | renamed | `--ion-tab-bar-color-selected`             |
|                                      | added   | `--ion-toolbar-segment-indicator-color`    |
| `--ion-toolbar-color-activated`      | removed |                                            |
| `--ion-item-background-activated`    | removed |                                            |
| `--ion-item-background-focused`      | removed |                                            |
| `--ion-item-background-hover`        | removed |                                            |

### Distributed Sass

The `scss` files are removed from `dist/`. Remove imports of Ionic Sass files and theme with CSS variables instead.

### Colors

The default colors changed. `primary`, `light` and `dark` stayed the same. The contrast color of `warning` is now `#000`. This only matters if the app relies on the defaults and does not override them.

## Step 4: Update Component API Changes

### Action Sheet

The CSS variables for the button states have the `button` prefix now:

| Old                      | New                             |
| ------------------------ | ------------------------------- |
| `--background-activated` | `--button-background-activated` |
| `--background-selected`  | `--button-background-selected`  |

### Anchor

`ion-anchor` is renamed to `ion-router-link`. Use it only in vanilla and Stencil JavaScript projects. Angular projects use `<a>` with `routerLink`.

```diff
-<ion-anchor href="/page">Page</ion-anchor>
+<ion-router-link href="/page">Page</ion-router-link>
```

### Back Button, Card and Split Pane

`ion-back-button`, `ion-card` and `ion-split-pane` now use shadow DOM. Custom CSS that targets their inner elements no longer applies. Use the CSS variables of the component instead.

### Controllers (Vanilla JS only)

The controller elements (`ion-action-sheet-controller`, `ion-alert-controller`, `ion-loading-controller`, `ion-menu-controller`, `ion-modal-controller`, `ion-picker-controller`, `ion-popover-controller`, `ion-toast-controller`) are removed. Import the controllers from `@ionic/core`. Angular and React projects are not affected.

```diff
-<ion-loading-controller></ion-loading-controller>
-
-<script>
-  const loadingController = document.querySelector('ion-loading-controller');
-</script>
+<script type="module">
+  import { loadingController } from '@ionic/core';
+  window.loadingController = loadingController;
+</script>
```

### Events (Angular)

The `Events` service of `@ionic/angular` is removed. Replace it with RxJS observables, for example a `Subject` in an injectable service.

### Header and Footer

The `no-border` attribute is removed. Use the `ion-no-border` class:

```diff
-<ion-header no-border>
+<ion-header class="ion-no-border">
```

### List Header

Wrap text inside `ion-list-header` in an `ion-label`. The list header also has a new design with larger, bolder text, and a button inside it defaults to `fill="clear"` and `size="small"`.

```diff
 <ion-list-header>
-  New This Week
+  <ion-label>New This Week</ion-label>
   <ion-button>See All</ion-button>
 </ion-list-header>
```

### Menu

- The `side` values `left` and `right` are removed. Use `start` and `end`.
- The `main` attribute is removed. Set `contentId` (Angular, React) or `content-id` (vanilla JS, Vue) on the menu and the same `id` on the content element:

```diff
-<ion-menu>...</ion-menu>
-<ion-content main>...</ion-content>
+<ion-menu content-id="main">...</ion-menu>
+<ion-content id="main">...</ion-content>
```

- In Angular, `MenuController.swipeEnable()` is removed. Use `swipeGesture()`.
- In `ios` mode the menu type now defaults to `"overlay"`.

### Mode

`mode` now cascades from a parent component to its children. A `mode` on the parent is enough, for example on `ion-segment` for all its buttons. If a child must not follow the parent, set a different `mode` on the child.

### Nav Link

`ion-nav-push`, `ion-nav-back` and `ion-nav-set-root` are removed. Use `ion-nav-link` with `router-direction`:

```diff
-<ion-nav-push component="page-two">...</ion-nav-push>
+<ion-nav-link router-direction="forward" component="page-two">...</ion-nav-link>
```

`router-direction` accepts `"forward"`, `"back"` and `"root"`.

### Radio

- `ion-radio` must be inside an `ion-radio-group`, even if there is only one.
- The `checked` property is removed. Set `value` on the `ion-radio-group`.
- `ion-radio` no longer emits `ionSelect`. Listen to `ionChange` on the `ion-radio-group`.

```diff
-<ion-radio-group>
-  <ion-radio>One</ion-radio>
-  <ion-radio checked>Two</ion-radio>
-</ion-radio-group>
+<ion-radio-group value="two">
+  <ion-radio value="one">One</ion-radio>
+  <ion-radio value="two">Two</ion-radio>
+</ion-radio-group>
```

### Searchbar

`show-cancel-button` no longer accepts a boolean. Valid values are `"never"`, `"focus"` and `"always"`:

```diff
-<ion-searchbar show-cancel-button></ion-searchbar>
-<ion-searchbar show-cancel-button="true"></ion-searchbar>
-<ion-searchbar show-cancel-button="false"></ion-searchbar>
+<ion-searchbar show-cancel-button="focus"></ion-searchbar>
+<ion-searchbar show-cancel-button="focus"></ion-searchbar>
+<ion-searchbar show-cancel-button="never"></ion-searchbar>
```

`inputmode` now defaults to `undefined`. Set `inputmode="search"` to get the old behavior.

### Segment and Segment Button

- `ion-segment` no longer emits `ionSelect`. Listen to `ionChange`.
- The `checked` property of `ion-segment-button` is removed. Set `value` on the `ion-segment`:

```diff
-<ion-segment>
-  <ion-segment-button>One</ion-segment-button>
-  <ion-segment-button checked>Two</ion-segment-button>
-</ion-segment>
+<ion-segment value="two">
+  <ion-segment-button value="one">One</ion-segment-button>
+  <ion-segment-button value="two">Two</ion-segment-button>
+</ion-segment>
```

- `--indicator-color-checked` is removed. `--indicator-color` now applies to the checked button.
- Set the variables `--background`, `--background-checked`, `--background-hover`, `--color`, `--color-checked` and `--color-hover` on `ion-segment-button`. They are not inherited from `ion-segment`.
- Removed variables: `--color-checked-disabled`, `--background-disabled`, `--color-disabled`, `--background-activated`, `--color-activated`.

### Select Option

The `selected` property is removed. Set `value` on the `ion-select`:

```diff
-<ion-select>
-  <ion-select-option>One</ion-select-option>
-  <ion-select-option selected>Two</ion-select-option>
-</ion-select>
+<ion-select value="two">
+  <ion-select-option value="one">One</ion-select-option>
+  <ion-select-option value="two">Two</ion-select-option>
+</ion-select>
```

### Skeleton Text

The `width` property is removed. Use CSS:

```diff
-<ion-skeleton-text width="60%"></ion-skeleton-text>
+<ion-skeleton-text style="width: 60%"></ion-skeleton-text>
```

### Split Pane

The `main` attribute is removed. Set `contentId` (Angular, React) or `content-id` (vanilla JS, Vue) on the split pane and the same `id` on the main element:

```diff
-<ion-split-pane>
-  ...
-  <div main>...</div>
-</ion-split-pane>
+<ion-split-pane content-id="main">
+  ...
+  <div id="main">...</div>
+</ion-split-pane>
```

### Toast

The `showCloseButton` and `closeButtonText` properties are removed. Use the `buttons` array with `role: 'cancel'`:

```diff
 const toast = await toastController.create({
   message: 'Your settings have been saved.',
-  showCloseButton: true,
-  closeButtonText: 'Close'
+  buttons: [{ text: 'Close', role: 'cancel' }]
 });
```

## Step 5: Build and Test

```bash
npm run build
```

Fix any TypeScript or template errors caused by the changes above.

## Error Handling

* If Ionicons do not render, the icon names still use the `md-` or `ios-` prefix. Use names without prefix as described in Step 2.
* If padding or text alignment is lost, the templates still use CSS utility attributes such as `padding` or `text-center`. Replace them with the `ion-` classes from Step 3.
* If `showCancelButton` on `ion-searchbar` causes a type error, change the value from a boolean to a string (`"focus"`, `"never"`, or `"always"`).
* If a menu or split pane does not find its content, the `main` attribute is still in use. Set `contentId` and a matching `id`.
* If a radio, segment button or select option is no longer preselected, the removed `checked` or `selected` property is still in use. Set `value` on the parent component.
* If `Events` cannot be imported from `@ionic/angular`, the service is removed. Use RxJS observables.
