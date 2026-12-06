# Publishing a Capacitor Plugin

## Pre-Publish Checklist

Before publishing, verify the following:

1. **Build succeeds**: Run `npm run build` and confirm no errors.
2. **All platforms verify**: Run `npm run verify` and confirm iOS, Android, and web all pass.
3. **Linting passes**: Run `npm run lint` and fix any issues.
4. **Documentation is generated**: Run `npm run docgen` to update the README API section.
5. **`package.json` is correct**:
   - `name` — the npm package name.
   - `version` — follows [semantic versioning](https://semver.org/).
   - `description` — clear one-line description.
   - `main` — points to `dist/plugin.cjs.js`.
   - `module` — points to `dist/esm/index.js`.
   - `types` — points to `dist/esm/index.d.ts`.
   - `files`: includes everything an app needs to build the plugin. In a generated plugin these are `android/src/main/`, `android/build.gradle`, `dist/`, `ios/Sources`, `ios/Tests`, `Package.swift`, and the `.podspec`. `Package.swift` must be listed. Without it, apps that use Swift Package Manager cannot use the plugin. A generated Capacitor 9 plugin also lists `android/proguard-rules.pro`. If `android/build.gradle` has the line `consumerProguardFiles "proguard-rules.pro"`, this file must be listed, so that the R8 rules of the plugin reach the apps.
   - `peerDependencies`: `@capacitor/core` allows the supported Capacitor major version (e.g., `>=9.0.0` for a Capacitor 9 plugin, `>=8.0.0` for a Capacitor 8 plugin).
   - `capacitor.ios.src` and `capacitor.android.src` — point to the native source directories.
   - `repository`, `author`, `license` — are set correctly.
6. **`Package.swift` names the Capacitor repository**: In a Capacitor 9 plugin, the file must contain the entry for `https://github.com/ionic-team/capacitor.git`. A sync of a test app replaces it with a local path. If the entry is gone, put it back as described in the section "Put the Capacitor Entry Back in `Package.swift`" of `scaffolding.md`.
7. **README**: contains usage instructions, installation steps, and the generated API docs.
8. **CHANGELOG**: documents changes for the version being published.

## `package.json` Capacitor Fields

The `capacitor` field in `package.json` tells the Capacitor CLI where to find native source:

```json
{
  "capacitor": {
    "ios": {
      "src": "ios"
    },
    "android": {
      "src": "android"
    }
  }
}
```

## Publishing to npm

Publishing is an outbound action that cannot be undone. Ask the user for confirmation before running `npm publish`. The user must be logged in to npm (`npm whoami` prints the user name). Do not ask for an npm token or password in the chat. If npm asks for a one-time password, stop and ask the user to run `npm publish` in their own terminal.

```bash
npm publish
```

For scoped packages that should be public:

```bash
npm publish --access public
```

`npm publish` runs the `prepublishOnly` script first, which builds the web code (`npm run build`). The native code is published as source files.

To see which files the package will contain without publishing, run:

```bash
npm pack --dry-run
```

Check that the list contains `Package.swift`, the `.podspec`, the `dist/` folder and the native source folders, and that it does not contain the `example-app` folder. In a plugin with `consumerProguardFiles "proguard-rules.pro"` in `android/build.gradle`, the list must also contain `android/proguard-rules.pro`.

## Publishing Options

| Option | Description |
| --- | --- |
| **Public npm registry** | Default. Accessible to all. |
| **Private npm registry** | For internal/enterprise plugins. Configure `.npmrc`. |
| **GitHub Packages** | Publish to GitHub's npm registry. |
| **Local linking** | Use `npm install ../path/to/plugin` for internal use without publishing. |

## Version Management

Follow semantic versioning:

- **Patch** (`1.0.1`): Bug fixes, no API changes.
- **Minor** (`1.1.0`): New features, backward-compatible.
- **Major** (`2.0.0`): Breaking changes.

Bump the version before publishing:

```bash
npm version patch   # 1.0.0 -> 1.0.1
npm version minor   # 1.0.0 -> 1.1.0
npm version major   # 1.0.0 -> 2.0.0
```

## Capacitor Community Organization

For plugins that benefit the broader community, consider contributing to the [Capacitor Community](https://github.com/capacitor-community) GitHub organization. This provides:

- Shared maintenance across multiple contributors.
- Discoverability through the organization.
- Standardized tooling and CI pipelines.

## Post-Publish Verification

After publishing, verify the package installs correctly in a fresh Capacitor app:

```bash
npm install <plugin-package-name>
npx cap sync
```
