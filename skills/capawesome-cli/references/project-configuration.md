# Project Configuration

How a build on Capawesome Cloud finds the app in the repository, installs its dependencies, builds its web assets and runs build hooks.

Capawesome Cloud reads this configuration when it runs a build. The Capawesome CLI does not read it. It has no effect on `apps:liveupdates:upload`, which uploads web assets that are already built.

## When a Configuration File Is Needed

No file is needed when all four points are true:

1. The app is in the root of the Git repository.
2. The dependencies are installed with npm.
3. The web assets are built with the `build` script or the `capawesome:build` script of `package.json`.
4. The build needs no build hook.

Create `capawesome.config.json` in every other case: a monorepo, an app in a subfolder, pnpm, Yarn, bun, a custom build command or a build hook.

## capawesome.config.json

Create the file in the root of the Git repository. This is also true when the app is in a subfolder.

```json
{
  "$schema": "https://capawesome.io/schemas/capawesome.config.schema.json",
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "baseDir": "apps/my-app",
        "dependencyInstallCommand": "npm ci",
        "webBuildCommand": "npm run build"
      }
    ]
  }
}
```

Replace `<APP_ID>` with the ID of the app in Capawesome Cloud. Get it with `npx @capawesome/cli apps:list --organization-id <ORGANIZATION_ID> --json`.

Commit and push the file. A build from a Git reference uses the file that is pushed to the repository.

## Options

| Option | Required | Description | Default |
| --- | --- | --- | --- |
| `$schema` | No | Address of the JSON Schema of the file. Always write this line. An editor then completes the options and marks an unknown key. A build ignores an unknown key without an error. VS Code loads the schema only after the user trusts the domain `capawesome.io` once. Tell the user to do that when VS Code marks the line as untrusted. | None |
| `cloud.apps` | Yes | Array with one entry per app in the repository. | None |
| `cloud.apps[].appId` | Yes | ID of the app in Capawesome Cloud (UUID). | None |
| `cloud.apps[].baseDir` | No | Folder of the app inside the repository, relative to the repository root. Every command runs from this folder. | Repository root |
| `cloud.apps[].dependencyInstallCommand` | No | Command that installs the dependencies. | `npm ci` when a `package-lock.json` file exists, otherwise `npm install` |
| `cloud.apps[].webBuildCommand` | No | Command that builds the web assets. | `npm run capawesome:build` when `package.json` has that script, otherwise `npm run build` |
| `cloud.apps[].hooks.preBuild` | No | Build hook: command that runs after the dependencies are installed and before the build. | None |
| `cloud.apps[].hooks.postBuild` | No | Build hook: command that runs after the app is built and signed, before the artifacts are stored. | None |

`webBuildCommand` is skipped for a native Android or iOS app. The default install command is skipped for a project without a `package.json`. A custom `dependencyInstallCommand` always runs. The two hooks run for every app type.

Every command runs in a bash shell of its own with `errexit` and `pipefail`. Files a command writes stay for the later steps of the build. Environment variables a command exports do not reach later steps.

## Build Hooks

- The value of a hook is one string that runs as a bash command line. For several steps, add a script file to the repository and call it with `bash <path>`. Start that file with `set -eo pipefail`, because a script file does not get `errexit` and `pipefail` from the hook.
- Write the names exactly as `preBuild` and `postBuild`. A hook with another name is ignored without an error.
- A hook that fails also fails the build.
- Never write into the web assets folder (for example `dist` or `www`) in a `preBuild` hook. Capawesome Cloud skips the web build when that folder already holds files.
- A hook runs on every build of the app. Read `CI_PLATFORM` and `CI_BUILD_TYPE` (for example `debug` or `app-store`, empty for a web build) in the script to limit it to some builds.
- The `postBuild` hook gets `CI_IPA_PATH` for an iOS build and `CI_APK_PATH` and `CI_AAB_PATH` for an Android build. A variable is not set when the build has no such file.

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "hooks": {
          "preBuild": "bash scripts/before-build.sh",
          "postBuild": "bash scripts/after-build.sh"
        }
      }
    ]
  }
}
```

## Web Build Script

Without `webBuildCommand`, Capawesome Cloud picks the script from `package.json` in this order:

1. The `capawesome:build` script, if it exists.
2. The `build` script.
3. If neither exists, the web build fails.

`webBuildCommand` in `capawesome.config.json` wins over both scripts.

To use another build command only on Capawesome Cloud, add a `capawesome:build` script to `package.json`:

```diff
 {
   "scripts": {
-    "build": "ionic build"
+    "build": "ionic build",
+    "capawesome:build": "ionic build --prod"
   }
 }
```

During a build the environment variable `CI_PLATFORM` holds the target platform: `android`, `ios` or `web`. A build script can read it to do different work per platform.

## Examples

### App in a Subfolder

Each entry maps one folder to one app ID. Dependencies are installed and web assets are built inside `baseDir`.

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID_1>",
        "baseDir": "apps/my-app1"
      },
      {
        "appId": "<APP_ID_2>",
        "baseDir": "apps/my-app2"
      }
    ]
  }
}
```

### Monorepo with Shared Dependencies

In a workspace monorepo the dependencies are installed once at the workspace root. Both commands run from `baseDir`, so step up to the root first. Change the number of `../` parts to match the depth of `baseDir`.

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "baseDir": "packages/app1",
        "dependencyInstallCommand": "cd ../.. && npm install",
        "webBuildCommand": "cd ../.. && npm run build --workspace=app1"
      }
    ]
  }
}
```

### pnpm

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "dependencyInstallCommand": "pnpm install --frozen-lockfile",
        "webBuildCommand": "pnpm build"
      }
    ]
  }
}
```

### Yarn

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "dependencyInstallCommand": "yarn install --immutable",
        "webBuildCommand": "yarn build"
      }
    ]
  }
}
```

### bun

```json
{
  "cloud": {
    "apps": [
      {
        "appId": "<APP_ID>",
        "dependencyInstallCommand": "bun install --frozen-lockfile",
        "webBuildCommand": "bun run build"
      }
    ]
  }
}
```

## Package Manager Rules

- The build environment already holds Node.js, npm, pnpm, Yarn and bun. Call the package manager directly.
- Never install a package manager inside `dependencyInstallCommand`. A command such as `npm install -g pnpm` breaks the build with `npm error EEXIST: file already exists`.
- To pin the version of pnpm or Yarn, add the `packageManager` field to `package.json`. Corepack is enabled in the build environment and uses that version:

```diff
 {
+  "packageManager": "pnpm@9.12.0",
   "scripts": {
     "build": "ionic build"
   }
 }
```

## Error Handling

- **The build does not use the settings of the file:** Check four points. The file is named `capawesome.config.json` and is in the root of the Git repository. The file is valid JSON. `appId` is the ID of the app that is built. The file is committed and pushed.
- **The build runs in the wrong folder:** Check that `baseDir` is written relative to the repository root, for example `apps/my-app`.
- **The web build fails with a missing script:** `package.json` has neither a `build` script nor a `capawesome:build` script. Add one, or set `webBuildCommand`.
- **`npm error EEXIST` during the install step:** `dependencyInstallCommand` installs a package manager that exists already. Remove that part of the command.

More details: `https://capawesome.io/docs/cloud/native-builds/configuration.md`.
