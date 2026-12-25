# CI/CD Integration

Run the Capawesome CLI without a human: in a CI/CD pipeline or in a script.

## Step 1: Decide Between an Automation and a Pipeline

Capawesome Cloud can start a build by itself when a branch or a tag is pushed. This is an **automation**. It needs no pipeline file and no stored token.

| Goal | Use |
| --- | --- |
| Build the app when a branch or a tag is pushed. Deploy the result to a channel or a store after the build. | An automation. Go to Step 2. |
| Run other steps before the build, such as tests. | A pipeline. Go to Step 3. |
| Build the web assets in the pipeline and upload them as a live update. | A pipeline. Go to Step 3. |
| Start a build by hand, on a schedule or from another event. | A pipeline. Go to Step 3. |
| The Git host is not connected to Capawesome Cloud. | A pipeline. Go to Step 3. |

If the user asks for "a build when I push" and names no pipeline, use an automation.

## Step 2: Create an Automation

1. Connect the Git repository to the app. Run this inside the repository. Skip it if the app is already connected.

   ```bash
   npx @capawesome/cli apps:link --app-id <APP_ID>
   ```

2. Create the automation. This example builds an Android debug app for every push to a branch that matches `release/*`:

   ```bash
   npx @capawesome/cli apps:automations:create --app-id <APP_ID> --name "Android debug on release branch" --platform android --type debug --trigger-type branch --trigger-pattern "release/*" --json
   ```

3. Check the result:

   ```bash
   npx @capawesome/cli apps:automations:list --app-id <APP_ID> --json
   ```

Add `--certificate`, `--environment`, `--destination` (Android and iOS) or `--channel` (Web) to sign and deploy the build. Read the section `apps:automations:create` in `commands.md` for every option and for the pattern rules.

A push whose latest commit message holds `[skip ci]`, `[ci skip]`, `[skip capawesome]` or `[capawesome skip]` starts no build.

Stop here if an automation covers the goal.

## Step 3: Authenticate the Pipeline

1. Tell the user to create an API token at `https://console.cloud.capawesome.io/settings/tokens`. The token is shown only once. Never ask the user to paste it into the chat.
2. Tell the user to store the token as a secret named `CAPAWESOME_TOKEN` in the CI/CD platform.
3. Expose the secret to the job as the environment variable `CAPAWESOME_TOKEN`. The CLI reads this variable by itself. No `login` step is needed.

Facts about the token:

- The CLI also reads `CAPAWESOME_CLOUD_TOKEN`. If both variables are set, `CAPAWESOME_CLOUD_TOKEN` wins.
- `npx @capawesome/cli login --token "$CAPAWESOME_TOKEN"` works too. It saves the token on the runner for the commands that follow.
- A token acts as the account that created it. Use one token per pipeline, so that one token can be revoked without breaking the others.
- If the organization uses network restrictions, the IP ranges of the CI runner must be allowed. Otherwise every call is blocked.

Check the token in the pipeline with:

```bash
npx @capawesome/cli whoami
```

## Step 4: Write Commands That Never Wait for Input

A pipeline has no terminal, and most CI/CD platforms also set the environment variable `CI`. The CLI then never asks a question. A missing required value ends the command with exit code 1.

Apply these rules:

- Pass every required value as an option. Take the form from the code block of the command in `commands.md`.
- Add `--yes` where the command has it.
- Pin the CLI version, so that a new release does not change the pipeline: `npx @capawesome/cli@4.30.0 <command>`.
- Never write a secret value into the pipeline file. Read it from a secret of the CI/CD platform.

| Option | Use |
| --- | --- |
| `--yes`, `-y` | Skip confirmation questions and optional questions. |
| `--json` | Print machine-readable output. |
| `--detached` | Do not wait for the build or the deployment (`apps:builds:create`, `apps:deployments:create`). |
| `--failure-summary` | Print an AI summary of the failure when a build or a deployment fails. |
| `--ignore-errors` | Exit with code 0 when a channel cannot be created because it exists already (`apps:channels:create` only). |

## Step 5: Pick the Example That Fits

### Build a Native App and Wait for the Result

The command waits for the build and exits with code 1 when the build fails. The pipeline then fails too.

```bash
npx @capawesome/cli@4.30.0 apps:builds:create \
  --app-id <APP_ID> \
  --platform android \
  --type release \
  --git-ref main \
  --certificate "<CERTIFICATE_NAME>" \
  --yes
```

### Build and Submit to a Store

`--destination` deploys the build to the destination after the build succeeds. It cannot be combined with `--detached`.

```bash
npx @capawesome/cli@4.30.0 apps:builds:create \
  --app-id <APP_ID> \
  --platform ios \
  --type app-store \
  --git-ref main \
  --certificate "<CERTIFICATE_NAME>" \
  --destination "<DESTINATION_NAME>" \
  --yes
```

### Start a Build Without Waiting

With `--detached` the command exits with code 0 as soon as the build is queued. The exit code says nothing about the result of the build.

```bash
npx @capawesome/cli@4.30.0 apps:builds:create \
  --app-id <APP_ID> \
  --platform android \
  --type release \
  --git-ref main \
  --detached \
  --json \
  --yes
```

To learn the result, ask for the build until its state is final. The state is in `job.status`, not at the top level.

```bash
while true
do
  STATUS=$(npx @capawesome/cli@4.30.0 apps:builds:get --app-id <APP_ID> --build-id "$BUILD_ID" --json | jq -r '.job.status')
  if [ "$STATUS" = "succeeded" ]
  then
    echo "Build succeeded"
    break
  fi
  if [ "$STATUS" = "failed" ] || [ "$STATUS" = "canceled" ] || [ "$STATUS" = "rejected" ] || [ "$STATUS" = "timed_out" ]
  then
    echo "Build $STATUS"
    exit 1
  fi
  sleep 10
done
```

The states `queued`, `pending` and `in_progress` mean that the build is not finished.

### Read the Build ID from the JSON Output

`apps:builds:create` prints progress lines first and the JSON object last. Keep everything from the first line that starts with `{`.

```bash
set -o pipefail
OUTPUT=$(mktemp)
npx @capawesome/cli@4.30.0 apps:builds:create \
  --app-id <APP_ID> \
  --platform android \
  --type release \
  --git-ref main \
  --json \
  --yes | tee "$OUTPUT"
BUILD_ID=$(sed -n '/^{/,$p' "$OUTPUT" | jq -r '.id')
rm "$OUTPUT"
```

`set -o pipefail` keeps the exit code of the CLI. Without it the pipe into `tee` hides a failed build.

Use the build ID in the next command:

```bash
npx @capawesome/cli@4.30.0 apps:builds:download --app-id <APP_ID> --build-id "$BUILD_ID" --apk ./app-release.apk
```

### Upload a Live Update

Build the web assets in the pipeline, then upload them. `--ignore-errors` lets the first command pass when the channel exists already.

```bash
npm ci
npm run build
npx @capawesome/cli@4.30.0 apps:channels:create --app-id <APP_ID> --name production --ignore-errors
npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --path dist --channel production --yes
```

Replace `dist` with the folder of the built web assets.

### Build a Live Update on Capawesome Cloud

Capawesome Cloud checks out the Git reference, builds the web assets and deploys them to the channel. This uses build minutes.

```bash
npx @capawesome/cli@4.30.0 apps:builds:create \
  --app-id <APP_ID> \
  --platform web \
  --git-ref main \
  --channel production \
  --yes
```

## GitHub Actions

Store the token as a repository secret named `CAPAWESOME_TOKEN`. Store nothing else. The app ID is not a secret.

### Live Update with the CLI

Create `.github/workflows/deploy-live-update.yml`:

```yaml
name: Deploy Live Update
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      CAPAWESOME_TOKEN: ${{ secrets.CAPAWESOME_TOKEN }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: npm ci
      - run: npm run build
      - run: npx @capawesome/cli@4.30.0 apps:channels:create --app-id <APP_ID> --name production --ignore-errors
      - run: npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --path dist --channel production --git-ref ${{ github.sha }} --yes
```

### Native Build with the CLI

The build runs on Capawesome Cloud, so the workflow needs no checkout. Create `.github/workflows/native-build.yml`:

```yaml
name: Native Build
on:
  workflow_dispatch:
    inputs:
      platform:
        description: "Platform (android, ios or web)"
        required: true
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      CAPAWESOME_TOKEN: ${{ secrets.CAPAWESOME_TOKEN }}
    steps:
      - run: |
          npx @capawesome/cli@4.30.0 apps:builds:create \
            --app-id <APP_ID> \
            --platform ${{ inputs.platform }} \
            --git-ref ${{ github.sha }} \
            --yes
```

Without `--type` the build type is `debug` for Android and `simulator` for iOS. Add `--type`, `--certificate` and `--environment` for a signed build.

### Official Actions

Capawesome publishes two GitHub Actions that wrap the same commands.

Live update. The action creates the channel if it does not exist:

```yaml
      - uses: capawesome-team/cloud-live-update-action@v0.1.0
        with:
          appId: "<APP_ID>"
          channel: production
          path: dist
          gitRef: ${{ github.sha }}
          token: ${{ secrets.CAPAWESOME_TOKEN }}
```

Native build:

```yaml
      - uses: capawesome-team/cloud-build-action@v0.1.4
        with:
          appId: "<APP_ID>"
          platform: android
          gitRef: ${{ github.sha }}
          token: ${{ secrets.CAPAWESOME_TOKEN }}
```

Read the README of each action for all inputs: `https://github.com/capawesome-team/cloud-live-update-action` and `https://github.com/capawesome-team/cloud-build-action`.

## Other CI/CD Platforms

The commands are the same on every platform. Only the way a secret becomes the environment variable `CAPAWESOME_TOKEN` differs. Ready-made pipeline files:

| Platform | Native builds | Live updates |
| --- | --- | --- |
| GitLab CI/CD | `https://capawesome.io/docs/cloud/native-builds/integrations/gitlab-ci.md` | `https://capawesome.io/docs/cloud/live-updates/integrations/gitlab-ci.md` |
| Bitbucket Pipelines | `https://capawesome.io/docs/cloud/native-builds/integrations/bitbucket-pipelines.md` | `https://capawesome.io/docs/cloud/live-updates/integrations/bitbucket-pipelines.md` |
| Azure DevOps | `https://capawesome.io/docs/cloud/native-builds/integrations/azure-devops.md` | `https://capawesome.io/docs/cloud/live-updates/integrations/azure-devops.md` |

The pipeline needs Node.js 20 or later.

## Network and Reporting

- **Proxy:** The CLI uses `HTTPS_PROXY` (or `https_proxy`) for `https://` requests and `HTTP_PROXY` (or `http_proxy`) for `http://` requests. Example: `export HTTPS_PROXY=http://proxy.example.com:8080`.
- **Retries:** The CLI retries a request that fails with a network error, a rate limit or a `5xx` response.
- **Crash reports:** The CLI sends a crash report when a command fails with an unexpected error. Set `CAPAWESOME_TELEMETRY_DISABLED=1` to turn this off.

## Error Handling

- **`You must be logged in to run this command.`:** The job has no token. Check that the secret exists and that it is exposed as `CAPAWESOME_TOKEN` in the job that runs the CLI.
- **`Invalid token.` or `Token is invalid. Please sign in again.`:** The token was revoked or is wrong. Tell the user to create a new token and to update the secret.
- **`You must provide ... when running in non-interactive environment.`:** A required option is missing. Add the option that the error names.
- **The pipeline passes although the build failed:** The command ran with `--detached`, or its output was piped without `set -o pipefail`. Remove `--detached`, or ask for the build state as shown above.
- **Every call is rejected from the runner but works locally:** The organization may use network restrictions. Tell the user to allow the IP ranges of the runner in the organization settings.
- **A pipeline that worked starts to fail after a CLI release:** The CLI version is not pinned. Use `npx @capawesome/cli@<version>`.
