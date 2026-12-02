# Tailwind CSS Setup for Ionic Apps

Set up Tailwind CSS v4 in an Ionic project. The installation steps differ based on the framework and build tool.

## Detect the Build Tool

Before proceeding, determine which build tool the project uses by checking the project root:

| File               | Build Tool | Frameworks              |
| ------------------ | ---------- | ----------------------- |
| `vite.config.ts`   | Vite       | React, Vue              |
| `angular.json`     | Angular CLI| Angular, Angular Standalone |

## Option A: Vite-Based Projects (React, Vue)

### A.1: Install Dependencies

```bash
npm install tailwindcss @tailwindcss/vite
```

### A.2: Configure the Vite Plugin

Open the `vite.config.ts` file in the project root and add the Tailwind CSS plugin:

```diff
+ import tailwindcss from '@tailwindcss/vite';
  import { defineConfig } from 'vite';
  // ... other imports

  export default defineConfig({
    plugins: [
+     tailwindcss(),
      // ... existing plugins
    ],
  });
```

Add the `tailwindcss()` call **before** other plugins in the `plugins` array.

### A.3: Import Tailwind CSS

Add the Tailwind CSS import to the **main CSS file** of the project. The location depends on the framework:

- **React**: `src/theme/variables.css` or `src/index.css`
- **Vue**: `src/theme/variables.css`

Add this line at the **top** of the file:

```diff
+ @import "tailwindcss";

  /* Existing CSS content below */
```

## Option B: Angular CLI Projects (Angular, Angular Standalone)

### B.1: Install Dependencies

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

### B.2: Create PostCSS Config

Create a `.postcssrc.json` file in the project root:

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

The Angular CLI reads only `.postcssrc.json` or `postcss.config.json`. It ignores JavaScript config files such as `postcss.config.js` and `postcss.config.mjs`. Then Tailwind does not run, and the build still succeeds. If one of the two JSON files already exists, add the plugin there and do not create a second file.

### B.3: Import Tailwind CSS

An Ionic Angular project uses Sass. Tailwind must be loaded with `@use` there, not with `@import`. Add this as the **first line** of `src/global.scss` (or of `src/styles.scss` if `global.scss` does not exist):

```diff
+ @use "tailwindcss";

  /* Existing content below */
```

If the main stylesheet is a plain CSS file (`src/global.css` or `src/styles.css`), add `@import "tailwindcss";` as the first line instead.

## Verify the Setup

After completing the setup, add a Tailwind utility class to any element:

```html
<p class="text-3xl font-bold text-blue-500">Tailwind CSS is working!</p>
```

Build the app:

```bash
ionic build
```

The build must finish without errors. This alone proves nothing, because the app also builds when Tailwind does not run. Check that the class is in the built CSS.

Angular (output folder `www/`):

```bash
grep -rl --include='*.css' '\.text-3xl' www/
```

React and Vue (output folder `dist/`):

```bash
grep -rl --include='*.css' '\.text-3xl' dist/
```

The command must print at least one CSS file. If the project builds into another folder, use the `webDir` value of `capacitor.config.ts`. If the command prints nothing, Tailwind did not run:

- Angular: check that the config file is named `.postcssrc.json` or `postcss.config.json` (Step B.2) and that `src/global.scss` starts with `@use "tailwindcss";` (Step B.3).
- React and Vue: check that `tailwindcss()` is in the `plugins` array of `vite.config.ts` (Step A.2) and that the main CSS file starts with `@import "tailwindcss";` (Step A.3).

To look at the result in the browser, run `ionic serve --no-open` in the background (the command does not exit) and open `http://localhost:8100`. The text must appear large, bold, and blue. Remove the test markup after verification.
