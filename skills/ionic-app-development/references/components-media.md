# Media Components

Components for displaying images, icons, and avatars. For plain images use the native `<img>` element. `ion-img` is deprecated.

## ion-avatar

A circular container for images, typically used in list items or cards to display user photos or icons.

### Properties

None.

### CSS Custom Properties

`--border-radius`

Usage:

```html
<ion-item>
  <ion-avatar slot="start">
    <img alt="User avatar" src="https://example.com/avatar.jpg" />
  </ion-avatar>
  <ion-label>User Name</ion-label>
</ion-item>
```

---

## ion-icon

Displays an icon from the Ionicons library or a custom SVG.

### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `color` | `string` | `undefined` | Color from palette. |
| `icon` | `string` | `undefined` | Icon name or SVG path. |
| `ios` | `string` | `undefined` | Icon for iOS mode. |
| `md` | `string` | `undefined` | Icon for MD mode. |
| `mode` | `"ios" \| "md"` | `undefined` | Platform styles. |
| `name` | `string` | `undefined` | Icon name from Ionicons. |
| `size` | `"small" \| "large"` | `undefined` | Icon size. |
| `src` | `string` | `undefined` | Custom SVG source URL. |

### CSS Custom Properties

`--ionicon-stroke-width`

Usage:

```html
<!-- By name (requires ionicons package) -->
<ion-icon name="heart"></ion-icon>
<ion-icon name="heart-outline"></ion-icon>

<!-- Platform-specific -->
<ion-icon ios="heart-outline" md="heart-sharp"></ion-icon>

<!-- Custom SVG -->
<ion-icon src="/assets/my-icon.svg"></ion-icon>
```

Ionicons are automatically included with Ionic Framework. Browse available icons at [ionic.io/ionicons](https://ionic.io/ionicons).

How an icon is referenced depends on the framework:

- **Angular (standalone components):** register the icon with `addIcons({ heart })` from `ionicons` (icon data from `ionicons/icons`), then use `<ion-icon name="heart">`. See the `ionic-angular` skill.
- **React and Vue:** import the icon data from `ionicons/icons` and bind it to the `icon` property: `<IonIcon icon={heart} />` or `<ion-icon :icon="heart" />`. Do not pass the name as a string.
- **Angular with `IonicModule` and vanilla JS:** `<ion-icon name="heart">` works without registration.

`ion-icon` can also show an icon font or inline SVG placed in its default slot. Decorative icons should have `aria-hidden="true"`. An interactive icon needs an `aria-label`.

---

## ion-img (deprecated)

A lazy-loading image component. Only loads the image when it scrolls into the viewport.

**`ion-img` is deprecated in Ionic 9 and will be removed in Ionic 10. Do not use it in new code.** Browsers load images lazily on their own now. Use a native `<img>` with `loading="lazy"`. `decoding="async"` matches the decoding that `ion-img` used:

```diff
-<ion-img src="/assets/image.png" alt="Description"></ion-img>
+<img src="/assets/image.png" alt="Description" loading="lazy" decoding="async" />
```

| `ion-img` | Replacement on `<img>` |
| --- | --- |
| `ionImgWillLoad` event | None. Use an `IntersectionObserver` to know when the image comes into view. |
| `ionImgDidLoad` event | `load` event |
| `ionError` event | `error` event |
| `ion-img::part(image)` selector | `img` selector |

The native `load` and `error` events do not bubble. Listen on each `<img>`, or use the capture phase: `parent.addEventListener('load', handler, true)`.

The API below is for existing code.

### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `alt` | `string` | `undefined` | Alternative text for the image. |
| `src` | `string` | `undefined` | Image URL. |

### Events

| Event | Description |
| --- | --- |
| `ionError` | Image failed to load. |
| `ionImgDidLoad` | Image finished loading. |
| `ionImgWillLoad` | Image src was set, loading started. |

### CSS Shadow Parts

`image`

---

## ion-thumbnail

A square container for images, typically used in list items to display previews.

### Properties

None.

### CSS Custom Properties

`--border-radius`, `--size`

Usage:

```html
<ion-item>
  <ion-thumbnail slot="start">
    <img alt="Product thumbnail" src="https://example.com/thumb.jpg" />
  </ion-thumbnail>
  <ion-label>Product Name</ion-label>
</ion-item>
```
