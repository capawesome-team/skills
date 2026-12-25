# Environments

Environment variables customize builds by providing configuration values, secrets, and tool versions. There are four kinds:

- **Default variables**: set by Capawesome Cloud for every build. They cannot be overridden.
- **Reserved variables**: names with a fixed meaning, such as `JAVA_VERSION`. Set them to change the build.
- **Custom environments**: named sets of variables and secrets of an app (for example `development`, `staging`, `production`).
- **Ad hoc variables**: variables for one build only.

## Contents

- Default Variables
- Reserved Variables
- Custom Environments
- Ad Hoc Variables
- Reserved Names

## Default Variables

Automatically set for every build. Cannot be overridden.

| Name                    | Type      | Description                                          |
| ----------------------- | --------- | ---------------------------------------------------- |
| `CAPAWESOME_CLOUD`      | `boolean` | Always `true`. Identifies Capawesome Cloud as the CI provider. |
| `CI`                    | `boolean` | Always `true` in CI builds.                          |
| `CI_APP_ID`             | `string`  | The app ID.                                          |
| `CI_BUILD_ID`           | `string`  | Unique build identifier.                             |
| `CI_BUILD_NUMBER`       | `string`  | Sequential build number (auto-increments).           |
| `CI_BUILD_TYPE`         | `string`  | Build type the build was started with (e.g., `debug` or `app-store`). Empty for web builds. |
| `CI_GIT_COMMIT_SHA`     | `string`  | SHA hash of the Git commit.                          |
| `CI_GIT_COMMIT_MESSAGE` | `string`  | Commit message.                                      |
| `CI_GIT_REFERENCE`      | `string`  | Git branch or tag name.                              |
| `CI_GIT_USERNAME`       | `string`  | Username for Git access to the linked repository. Not set when the repository needs no credentials. |
| `CI_GIT_PASSWORD`       | `string`  | Password or token for Git access to the linked repository. Masked in build logs. Not set when the repository needs no credentials. |
| `CI_PLATFORM`           | `string`  | Target platform (`ios`, `android`, or `web`).        |

Set for the `postBuild` build hook only (see `build-configuration.md`). A variable is not set when the build has no such file.

| Name          | Type     | Description                                                                 |
| ------------- | -------- | --------------------------------------------------------------------------- |
| `CI_IPA_PATH` | `string` | Path of the IPA file of an iOS build.                                       |
| `CI_APK_PATH` | `string` | Path of the APK file of an Android build. With several application modules, the first one in the order mobile, watch, TV, automotive. |
| `CI_AAB_PATH` | `string` | Path of the AAB file of an Android build. With several application modules, the first one in the order mobile, watch, TV, automotive. |

## Reserved Variables

Can be set to customize build behavior.

| Name                           | Type     | Description                                                                |
| ------------------------------ | -------- | -------------------------------------------------------------------------- |
| `ANDROID_BUILD_TYPE`           | `string` | Custom Android build type (e.g., `staging`). Applies to every application module. |
| `ANDROID_FLAVOR`               | `string` | Android product flavor. Applies to every application module.               |
| `ANDROID_MODULES`              | `string` | Comma-separated Gradle project paths of the application modules to collect (e.g., `:app,:wear`). Defaults to every application module. |
| `IOS_PROVISIONING_PROFILE_MAP` | `string` | JSON mapping bundle IDs to target names for multi-target apps.             |
| `IOS_SCHEME`                   | `string` | iOS scheme name.                                                           |
| `NODE_VERSION`                 | `int`    | Node.js major version (e.g., `22`, `24`, or `26`).                         |
| `JAVA_VERSION`                 | `int`    | Java major version (e.g., `17` or `21`).                                   |
| `XCODE_VERSION`                | `int`    | Xcode major version (e.g., `16`, `26`, or `27`).                           |

The versions of Node.js, Java, and Xcode that can be chosen depend on the build stack. Read https://capawesome.io/docs/cloud/native-builds/build-stacks.md.

Other useful variables that tools read on their own: `NODE_OPTIONS` (for example `--max-old-space-size=4096`), `NPM_CONFIG_USERCONFIG` (path of another `.npmrc` file), `GIT_LFS_SKIP_SMUDGE` (`1` skips Git LFS files).

## Custom Environments

An environment holds two kinds of values:

- **Variables**: values that are not secret, such as API endpoints or feature flags.
- **Secrets**: sensitive values such as API keys and tokens. They are encrypted at rest and in transit, and their values are masked in build logs.

Both are read the same way in build scripts, as normal environment variables.

### Create an Environment

```bash
npx @capawesome/cli apps:environments:create --app-id <APP_ID> --name staging --json
```

The output is `{ "id": "<ENVIRONMENT_ID>" }`. The commands below select the environment by `--name`. `--environment-id <ENVIRONMENT_ID>` works too.

### Set Variables

```bash
npx @capawesome/cli apps:environments:set \
  --app-id <APP_ID> \
  --name staging \
  --variable "API_URL=https://api.staging.example.com" \
  --variable "FEATURE_FLAG=true"
```

Bulk import from a file in `.env` format:

```bash
npx @capawesome/cli apps:environments:set \
  --app-id <APP_ID> \
  --name staging \
  --variable-file .env.staging
```

### Set Secrets

Do not pass a secret value on the command line. Ask the user to put the secrets into a file in `.env` format, one `KEY=value` per line, for example `.env.secrets`. Do not read or print this file. Make sure Git ignores it:

```diff
+.env.secrets
```

Then import the file:

```bash
npx @capawesome/cli apps:environments:set \
  --app-id <APP_ID> \
  --name staging \
  --secret-file .env.secrets
```

The option `--secret "KEY=value"` exists too. Use it only with a reference to an environment variable, for example `--secret "API_KEY=$API_KEY"`.

Masking in build logs is best effort. A value that the build changes or encodes, for example with base64, is not recognized. Use credentials with the smallest rights that the build needs.

### Unset Variables and Secrets

```bash
npx @capawesome/cli apps:environments:unset \
  --app-id <APP_ID> \
  --name staging \
  --variable API_URL \
  --secret API_KEY
```

### List and Read Environments

```bash
npx @capawesome/cli apps:environments:list --app-id <APP_ID> --json
npx @capawesome/cli apps:environments:get --app-id <APP_ID> --name staging --json
```

### Use an Environment in a Build

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref <GIT_REF> --environment staging --detached --json --yes
```

The same option exists on `apps:liveupdates:create`, `apps:automations:create`, and `apps:automations:update`.

### Set the Default Environment

The default environment of an app is preselected for every new build. An empty string clears it:

```bash
npx @capawesome/cli apps:update --app-id <APP_ID> --environment staging
```

In CLI builds and in automations still pass `--environment` when the build depends on the environment. Then the build does not depend on the default.

### Delete an Environment

Ask the user first.

```bash
npx @capawesome/cli apps:environments:delete --app-id <APP_ID> --name staging --yes
```

## Ad Hoc Variables

Variables for a single build. They are not stored.

Useful for:
- Troubleshooting (e.g., testing a different `NODE_VERSION`)
- Overriding native configuration values for a single build

```bash
npx @capawesome/cli apps:builds:create --app-id <APP_ID> --platform android --type debug --git-ref <GIT_REF> --variable JAVA_VERSION=21 --detached --json --yes
```

Repeat `--variable` for more variables, or pass a file in `.env` format with `--variable-file <FILE>`. Both options also exist on `apps:liveupdates:create`.

**Warning:** Ad hoc variables are **not encrypted** and may appear in build logs. Do not use them for secrets. Use environment secrets instead.

## Reserved Names

The variable name `CI` and any name starting with `CI_` are reserved and cannot be overridden by custom or ad hoc environments.
