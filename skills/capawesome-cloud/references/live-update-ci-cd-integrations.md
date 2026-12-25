# CI/CD Integrations for Live Updates

Publish live updates from a pipeline outside of Capawesome Cloud: GitHub Actions, GitLab CI/CD, Azure DevOps, or Bitbucket Pipelines.

## Check First: Is an Automation Enough?

If the user only wants a live update on every push to a branch, an automation does it without a pipeline file and without a stored token. Read "Publish a Live Update Automatically" in `automations.md`.

Use an external pipeline when the web build must run on the CI runner, when the upload is one step of an existing pipeline, or when the repository has no Git connection that supports webhooks.

## Shape of Every Pipeline

1. **Token**: The user creates an API token at https://console.cloud.capawesome.io/settings/tokens and stores it as a secret of the CI service with the name `CAPAWESOME_TOKEN`. The token is shown only once. Never write it into a file of the repository.
2. **Authentication**: The CLI reads the environment variables `CAPAWESOME_CLOUD_TOKEN` and `CAPAWESOME_TOKEN`. Expose the secret as `CAPAWESOME_TOKEN` in the job. No `login` step is needed then. The form `npx @capawesome/cli login --token "$CAPAWESOME_TOKEN"` also works.
3. **Channel**: `apps:channels:create --ignore-errors` creates the channel at the first run and exits with `0` when it already exists.
4. **Upload**: `apps:liveupdates:upload` with `--app-id`, `--path`, `--channel`, and `--yes`. A pipeline has no terminal, so a missing `--app-id` or `--path` ends the command with an error.
5. **Version**: Pin the CLI version, for example `npx @capawesome/cli@4.30.0`, so that runs are reproducible.

Replace `<APP_ID>` in the examples with the app ID. The app ID is not a secret. Replace `dist` with the web assets folder of the project (`webDir` in the Capacitor config).

The pipelines below target a **Capacitor** project (web assets built with `npm run build`). For a **Cordova** project, replace the build step with `npx cordova prepare` and upload from the Cordova web assets directory (typically `www`):

```bash
npx cordova prepare
npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --channel <CHANNEL> --path www --yes
```

With versioned channels the channel name holds the native version name (`production-<VERSION_NAME>`). Pass the channel as an input of the pipeline, as the examples do, or compute it in a step.

## GitHub Actions

### Official Action

The action [`capawesome-team/cloud-live-update-action`](https://github.com/capawesome-team/cloud-live-update-action) wraps the upload in one step and creates the channel if it does not exist yet. Check its releases for the newest version tag and pin it. Read its README for all inputs, among them `privateKey` and `rolloutPercentage`.

```yaml
# .github/workflows/deploy-live-update.yml
name: Deploy Live Update

on:
  workflow_dispatch:
    inputs:
      channel:
        description: "Channel to deploy to"
        required: true
        default: "default"

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - uses: capawesome-team/cloud-live-update-action@v0.1.0
        with:
          appId: "<APP_ID>"
          channel: ${{ inputs.channel }}
          path: dist
          gitRef: ${{ github.sha }}
          token: ${{ secrets.CAPAWESOME_TOKEN }}
```

### CLI

```yaml
# .github/workflows/deploy-live-update.yml
name: Deploy Live Update

on:
  workflow_dispatch:
    inputs:
      channel:
        description: "Channel to deploy to"
        required: true
        default: "default"

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      CAPAWESOME_TOKEN: ${{ secrets.CAPAWESOME_TOKEN }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - run: |
          npx @capawesome/cli@4.30.0 apps:channels:create \
            --app-id <APP_ID> \
            --name ${{ inputs.channel }} \
            --ignore-errors
      - run: |
          npx @capawesome/cli@4.30.0 apps:liveupdates:upload \
            --app-id <APP_ID> \
            --channel ${{ inputs.channel }} \
            --path dist \
            --git-ref ${{ github.sha }} \
            --yes
```

To publish on every push to a branch, replace the `on` block with `on: { push: { branches: [main] } }` and use a fixed channel name.

## GitLab CI/CD

Store `CAPAWESOME_TOKEN` as a masked CI/CD variable. GitLab passes it to the job as an environment variable.

```yaml
# .gitlab-ci.yml
deploy-live-update:
  image: node:20
  stage: deploy
  rules:
    - when: manual
  variables:
    CHANNEL:
      value: "default"
      description: "Channel to deploy to"
  script:
    - npm ci
    - npm run build
    - npx @capawesome/cli@4.30.0 apps:channels:create --app-id <APP_ID> --name $CHANNEL --ignore-errors
    - npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --channel $CHANNEL --path dist --git-ref $CI_COMMIT_SHA --yes
```

## Azure DevOps

Store `CAPAWESOME_TOKEN` as a secret pipeline variable. Azure DevOps does not pass secret variables to scripts on its own, so map it with `env`.

```yaml
# azure-pipelines.yml
trigger: none

pool:
  vmImage: "ubuntu-latest"

parameters:
  - name: channel
    displayName: "Channel"
    type: string
    default: "default"

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: "20.x"
  - script: npm ci
  - script: npm run build
  - script: npx @capawesome/cli@4.30.0 apps:channels:create --app-id <APP_ID> --name ${{ parameters.channel }} --ignore-errors
    env:
      CAPAWESOME_TOKEN: $(CAPAWESOME_TOKEN)
  - script: npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --channel ${{ parameters.channel }} --path dist --git-ref $(Build.SourceVersion) --yes
    env:
      CAPAWESOME_TOKEN: $(CAPAWESOME_TOKEN)
```

## Bitbucket Pipelines

Store `CAPAWESOME_TOKEN` as a secured repository variable. Bitbucket passes it to the step as an environment variable.

```yaml
# bitbucket-pipelines.yml
pipelines:
  custom:
    deploy-live-update:
      - variables:
          - name: CHANNEL
            default: "default"
      - step:
          name: Deploy Live Update
          image: node:20
          script:
            - npm ci
            - npm run build
            - npx @capawesome/cli@4.30.0 apps:channels:create --app-id <APP_ID> --name $CHANNEL --ignore-errors
            - npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --channel $CHANNEL --path dist --git-ref $BITBUCKET_COMMIT --yes
```

## Variants

### Sign the Bundle

Store the private key as a secret of the CI service, for example `CAPAWESOME_PRIVATE_KEY`, and expose it to the upload step as an environment variable. `--private-key` accepts the key content or a path to a `.pem` file:

```bash
npx @capawesome/cli@4.30.0 apps:liveupdates:upload --app-id <APP_ID> --channel <CHANNEL> --path dist --private-key "$CAPAWESOME_PRIVATE_KEY" --yes
```

### Build the Web Assets in the Cloud

Let Capawesome Cloud build the web assets instead of the runner. The job then needs no checkout, no `npm ci`, and no `npm run build`. This uses build minutes and needs a connected Git repository:

```bash
npx @capawesome/cli@4.30.0 apps:liveupdates:create --app-id <APP_ID> --git-ref <GIT_SHA> --channel <CHANNEL> --yes
```

### Roll Out Gradually

Add `--rollout-percentage 10` to the upload. Raise it later with `apps:liveupdates:rollout --app-id <APP_ID> --channel <CHANNEL> --percentage 50`.

Public documentation: https://capawesome.io/docs/cloud/live-updates/integrations.md
