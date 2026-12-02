# Upgrade: Ionic 7 to 8

## Step 1: Update Framework Dependencies

Determine the framework in use and install the correct packages.

### Angular

Ionic 8 requires Angular 16+. Update Angular first using the [Angular Update Guide](https://angular.dev/update-guide), then install Ionic. Pin the major version. `@latest` installs Ionic 9.

```bash
npm install @ionic/angular@8
```

If using `@ionic/angular-server` and `@ionic/angular-toolkit`:

```bash
npm install @ionic/angular-server@8 @ionic/angular-toolkit@11
```

Note: `@ionic/angular-toolkit@11` requires Angular 17 as a minimum. If on Angular 16, use `@ionic/angular-toolkit@10`. If the project is already on a newer Angular, use `@ionic/angular-toolkit@12.1` for Angular 18, `@12.2` for Angular 19 and `@12.3` for Angular 20.

#### Update import for `IonBackButtonDelegate`

```diff
-import { IonBackButtonDelegate } from '@ionic/angular';
+import { IonBackButton } from '@ionic/angular';
```

### React

Ionic 8 requires React 17+. Install Ionic:

```bash
npm install @ionic/react@8 @ionic/react-router@8
```

### Vue

Ionic 8 requires Vue 3.0.6+. Install Ionic:

```bash
npm install @ionic/vue@8 @ionic/vue-router@8
```

### Core (Vanilla JS)

```bash
npm install @ionic/core@8
```

## Step 2: Update Browser Support

Update `browserslist` or `.browserslistrc`:

```
Chrome >=89
ChromeAndroid >=89
Firefox >=75
Edge >=89
Safari >=15
iOS >=15
```

## Step 3: Migrate Form Controls (Required)

Legacy form control syntax has been removed. Migrate **all** instances of `ion-checkbox`, `ion-input`, `ion-radio`, `ion-select`, `ion-textarea`, and `ion-toggle` to the modern syntax.

Remove the `legacy` property from all form control components if present:

```diff
-<ion-input legacy="true" label="Name"></ion-input>
+<ion-input label="Name"></ion-input>
```

Ensure all form controls use the modern label pattern rather than wrapping in `ion-item` with a separate `ion-label`. The pattern depends on the component.

**`ion-input`, `ion-select` and `ion-textarea`** take the label as a property or as a slot:

```diff
-<ion-item>
-  <ion-label>Name</ion-label>
-  <ion-input></ion-input>
-</ion-item>
+<ion-item>
+  <ion-input label="Name"></ion-input>
+</ion-item>
```

Or with the label slot:

```diff
-<ion-item>
-  <ion-label>Name</ion-label>
-  <ion-input></ion-input>
-</ion-item>
+<ion-item>
+  <ion-input>
+    <div slot="label">Name</div>
+  </ion-input>
+</ion-item>
```

Apply this pattern to `ion-input`, `ion-select` and `ion-textarea` only.

**`ion-checkbox`, `ion-radio` and `ion-toggle`** have no `label` property and no `label` slot. Put the label text inside the element:

```diff
-<ion-item>
-  <ion-label>Remember me</ion-label>
-  <ion-checkbox slot="end"></ion-checkbox>
-</ion-item>
+<ion-item>
+  <ion-checkbox>Remember me</ion-checkbox>
+</ion-item>
```

The same holds for `<ion-radio value="a">Option A</ion-radio>` and `<ion-toggle>Notifications</ion-toggle>`. Set the position of the label with `labelPlacement` (`start`, `end`, `fixed` or `stacked`) and the alignment with `justify`.

## Step 4: Update Component Changes

### Input

Remove the `size` and `accept` properties. Use CSS for input width instead of `size`:

```diff
-<ion-input size="20" accept="image/*"></ion-input>
+<ion-input style="width: 200px;"></ion-input>
```

### Item

Remove the following properties and slots from `ion-item`. These have been moved to `ion-input` and `ion-textarea`:

- `counter` property — use `counter` on `ion-input` or `ion-textarea` instead
- `counterFormatter` property — use `counterFormatter` on `ion-input` or `ion-textarea` instead
- `helper` slot — use the `helperText` property on `ion-input` or `ion-textarea` instead
- `error` slot — use the `errorText` property on `ion-input` or `ion-textarea` instead
- `fill` property — use `fill` on `ion-input`, `ion-textarea`, or `ion-select` instead
- `shape` property — use `shape` on `ion-input`, `ion-textarea`, or `ion-select` instead

```diff
-<ion-item fill="outline" shape="round" counter="true">
-  <ion-label>Name</ion-label>
-  <ion-input maxlength="20"></ion-input>
-  <ion-note slot="helper">Enter your name</ion-note>
-  <ion-note slot="error">Name is required</ion-note>
-</ion-item>
+<ion-item>
+  <ion-input
+    label="Name"
+    fill="outline"
+    shape="round"
+    counter="true"
+    maxlength="20"
+    helperText="Enter your name"
+    errorText="Name is required"
+  ></ion-input>
+</ion-item>
```

### Nav

The `getLength()` method now returns `Promise<number>` instead of `number`. Await the call:

```diff
-const length = nav.getLength();
+const length = await nav.getLength();
```

### Picker

The legacy `ion-picker` has been moved to `ion-picker-legacy`. A new inline `ion-picker` component is available.

If using the legacy picker, update the component name. Rename `ion-picker-column` to `ion-picker-legacy-column` in the same way:

```diff
-<ion-picker></ion-picker>
+<ion-picker-legacy></ion-picker-legacy>
```

Only the component names change. Controller-based usage stays as it is: keep the `pickerController` import, the Angular `PickerController` and the React hook `useIonPicker` unchanged.

Note: `ion-picker-legacy` and the picker controller are removed in Ionic 9. If the target version is 9, migrate to the inline `ion-picker` component now. See `references/upgrade-v8-to-v9.md`.

### Toast

Remove `cssClass` from `ToastButton`. Use the `button` CSS Shadow Part instead:

```diff
-const toast = await toastController.create({
-  buttons: [{ text: 'OK', cssClass: 'custom-button' }]
-});
+const toast = await toastController.create({
+  buttons: [{ text: 'OK' }]
+});
```

```css
ion-toast::part(button) {
  /* custom styles here */
}
```

## Step 5: Apply Recommended Changes (Optional)

These changes are recommended but not strictly required:

### Light Palette

Remove default color variables from `src/theme/variables.scss` that duplicate the built-in palette. These are now imported automatically via `core.css`. Keep only custom color overrides.

### Dark Palette

Replace manual dark palette definitions with imported CSS files.

**Angular — in `src/global.scss`:**

```diff
+@import '@ionic/angular/css/palettes/dark.system.css';
```

**React and Vue:** import the same file from `@ionic/react` or `@ionic/vue` where the other Ionic CSS files are imported (`src/App.tsx` or `src/main.ts`):

```diff
+import '@ionic/react/css/palettes/dark.system.css';
```

`dark.system.css` follows the system setting. `dark.always.css` always applies the dark palette. `dark.class.css` applies it when the `<html>` element has the class `ion-palette-dark`.

Update any dark palette selectors from `body` to `:root`:

```diff
-body.dark {
+:root.dark {
   --ion-color-primary: #428cff;
 }
```

### Step Color Tokens

The unified `--ion-color-step-*` tokens have been split into separate background and text tokens:

For background usage, rename `--ion-color-step-[number]` to `--ion-background-color-step-[number]`.

For text usage, rename `--ion-color-step-[number]` to `--ion-text-color-step-[number]` **and subtract the number from 1000**:

```diff
-:root {
-  --ion-color-step-400: #666;
-}
+:root {
+  --ion-text-color-step-600: #666;
+}
```

### Dynamic Font

The `--ion-default-dynamic-font` variable has been replaced with `--ion-dynamic-font`. Dynamic font scaling is enabled by default. To disable:

```css
:root {
  --ion-dynamic-font: initial;
}
```

### Angular CSS Import Order

In `angular.json`, reorder style imports so `global.scss` comes before `variables.scss`:

```diff
 "styles": [
-  "src/theme/variables.scss",
-  "src/global.scss"
+  "src/global.scss",
+  "src/theme/variables.scss"
 ]
```

## Step 6: Build and Test

```bash
npm run build
```

Fix any TypeScript or template errors caused by the changes above.

## Error Handling

* If form controls render incorrectly or show errors about `legacy` property, complete the migration to modern form control syntax as described in Step 3.
* If `ion-item` property errors appear (`fill`, `shape`, `counter`, etc.), move these properties to the inner `ion-input`, `ion-textarea`, or `ion-select` component.
* If `getLength()` returns a Promise unexpectedly, add `await` to the call.
* If `ion-picker` behaves differently, rename to `ion-picker-legacy` to retain old behavior temporarily.
* If dark mode styles break, check that dark palette selectors target `:root` instead of `body`.
* If step color tokens appear wrong, update them to the new split background/text tokens with the 1000-complement calculation for text.
