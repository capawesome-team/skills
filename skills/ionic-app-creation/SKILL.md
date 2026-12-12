---
name: ionic-app-creation
description: "Guides the agent through creating a new Ionic app using the Ionic CLI. Covers project scaffolding with ionic start in a form that asks no terminal questions, framework selection (Angular, React, Vue), template selection (blank, tabs, sidemenu, list), Capacitor integration, and optional Tailwind CSS setup. After app creation with Capacitor integration, delegates to the capacitor-app-creation skill for further Capacitor setup. Do not use for existing Ionic projects, migrating Ionic apps, upgrading Capacitor versions, or non-Ionic mobile frameworks."
license: MIT
compatibility: "Requires Node.js 24+ and npm. The Ionic CLI is installed as part of the procedure. Xcode 27+ on macOS is required for iOS and Android Studio 2026.1.4+ for Android."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/ionic-app-creation
---

# Ionic App Creation

Create a new Ionic app using the Ionic CLI — project scaffolding, framework integration (Angular, React, Vue), Capacitor integration, and Tailwind CSS setup.

## Prerequisites

1. **Node.js 24 or later** installed. Capacitor 9 needs it. Verify with `node --version`.
2. **Ionic CLI** installed globally (`npm install -g @ionic/cli`). If not installed, install it as part of the procedure.
3. For **iOS development**: Xcode 27 or later installed.
4. For **Android development**: Android Studio 2026.1.4 or later installed.

This skill creates the app with Capacitor 9. Create a Capacitor 8 app only if the user asks for one. Step 3 says what changes then.

## Agent Behavior

- **Ask before creating.** Before running `ionic start`, gather all configuration choices from the user. Present available options clearly and wait for confirmation.
- **One decision at a time.** When a step requires user input, ask that single question, wait for the answer, then continue.
- **Present clear options.** Provide concrete choices (e.g., "Which framework: Angular, React, or Vue?") instead of open-ended questions.
- **Guide step-by-step.** Walk the user through the process one step at a time. Never present multiple unrelated questions at once.
- **Never let the CLI ask.** `ionic start` without all arguments asks questions in the terminal, and an agent can hang there. Always pass the name, the template, `--type`, `--capacitor`, `--package-id` and `--no-interactive` as shown in Step 3.

## Procedures

### Step 1: Verify the Ionic CLI

Check if the Ionic CLI is installed:

```bash
ionic --version
```

If the command fails or is not found, install it:

```bash
npm install -g @ionic/cli
```

If the user has the legacy `ionic` package installed, uninstall it first:

```bash
npm uninstall -g ionic
npm install -g @ionic/cli
```

The version of the Ionic CLI is not related to the version of Ionic Framework. A new project gets the current Ionic Framework version, which is Ionic 9.

### Step 2: Gather Project Configuration

Before creating the app, ask the user the following questions **one at a time**. Present the available options and defaults for each.

#### 2.1: Project Name

Ask the user for the project name. This determines the directory name and the project identifier.

- Example: `my-app`

#### 2.2: Framework

Ask the user which JavaScript framework to use:

| `--type` value        | Framework                                                    |
| --------------------- | ------------------------------------------------------------ |
| `angular-standalone`  | Angular with standalone components (recommended for Angular) |
| `angular`             | Angular with NgModules (`IonicModule`). Deprecated in Ionic 9. |
| `react`               | React                                                        |
| `vue`                 | Vue                                                          |

Default: `angular-standalone`.

For Angular, always use `angular-standalone`. `--type=angular --no-interactive` creates an NgModules app without a question, and the NgModules approach with `IonicModule` is deprecated since Ionic 9. Only if the user insists on NgModules, tell them that it is deprecated and then use `--type=angular` in the command of Step 3. Without `--no-interactive`, `--type=angular` makes the CLI ask in the terminal whether to use Standalone or NgModules.

If `--type` is left out, the CLI uses `angular`. Never leave it out.

#### 2.3: Starter Template

Ask the user which starter template to use:

| Template   | Description                          |
| ---------- | ------------------------------------ |
| `blank`    | An empty project with a single page  |
| `tabs`     | A tabs-based layout                  |
| `sidemenu` | A side menu-based layout             |
| `list`     | A starting project with a list       |

To see all available templates of all project types, run:

```bash
ionic start --list
```

Default: `blank`.

#### 2.4: Capacitor Integration

Do not ask the user whether Capacitor should be integrated. The question has no effect. `ionic start` adds Capacitor in any case: always for React and Vue, and for Angular unless `--cordova` is passed. Always pass `--capacitor` together with `--package-id=<id>`.

#### 2.5: Package ID

Ask the user for the bundle identifier in reverse-DNS notation:

- `--package-id=<id>` — e.g., `com.example.myapp`

This sets the app's bundle ID for both iOS and Android. Without `--package-id` the app gets the placeholder ID `io.ionic.starter`, so always pass it.

#### 2.6: Additional Options

Inform the user about these additional flags and ask if any should be applied:

| Flag               | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| `--no-deps`        | Skip installing npm dependencies after project creation      |
| `--no-git`         | Do not initialize a Git repository                           |
| `--project-id=<slug>` | Custom slug for directory name and package name          |

Default: None of these flags are applied.

Do not pass `--link` or `--id`. They connect the new app to Ionic Appflow. Ionic stopped selling Appflow to new customers in February 2025, and the service ends on December 31, 2027. For cloud builds and live updates use the **`capawesome-cloud`** skill, and for an app that already uses Appflow use the **`ionic-appflow-migration`** skill.

### Step 3: Create the App

Assemble the `ionic start` command from the collected configuration and run it. `--no-interactive` turns off all terminal prompts:

```bash
ionic start <name> <template> --type=<framework> --capacitor --package-id=<package-id> --no-interactive
```

Example:

```bash
ionic start my-app blank --type=angular-standalone --capacitor --package-id=com.example.myapp --no-interactive
```

Always pass `--capacitor --package-id=<package-id>`. Never leave them out.

Wait for the command to complete. The Ionic CLI creates the directory `<name>`, scaffolds the project and installs the dependencies.

Change into the project directory. All later commands run there:

```bash
cd <name>
```

#### Pin the Capacitor Version

Check whether the new project uses Capacitor:

```bash
grep '"@capacitor/' package.json
```

If the output is empty, skip this part.

`ionic start` installs the Capacitor packages with the npm tag `latest`, and it has no option for the version. The tag `latest` can point to a newer major version than this skill covers, so always pin the version. Pin the packages now, before a native platform is added:

```bash
npm install @capacitor/core@9 @capacitor/app@9 @capacitor/haptics@9 @capacitor/keyboard@9 @capacitor/status-bar@9
npm install -D @capacitor/cli@9
```

This installs version 9 of each package, the version for Capacitor 9. For a Capacitor 8 app, replace every `@9` with `@8`. Leave out a plugin that the `grep` output does not list. Then check the result:

```bash
npm ls @capacitor/core @capacitor/cli
```

Both versions must start with `9.`. For a Capacitor 8 app they must start with `8.`.

### Step 4: Verify the Project

Build the web app:

```bash
ionic build
```

If the build finishes without errors, the project was created successfully.

To show the app to the user, start the development server. This command does not exit. Run it in the background and stop it after the check, or ask the user to run it:

```bash
ionic serve --no-open
```

The server listens on `http://localhost:8100`.

### Step 5: Set Up Tailwind CSS (Optional)

Ask the user if they want to add Tailwind CSS to the project.

If yes, read `references/tailwind-css-setup.md` and apply the Tailwind CSS configuration for the user's chosen framework.

### Step 6: Continue with Capacitor Setup

Inform the user that the basic Ionic app with Capacitor has been created. The `ionic start --capacitor` command already installs `@capacitor/core`, `@capacitor/cli`, and creates `capacitor.config.ts`. Switch to the **`capacitor-app-creation`** skill and continue from **Step 5** (Build the Web App) onward to add native platforms, sync, run the app, and configure optional integrations (live updates, CI/CD). Install every further `@capacitor/*` package in the major version that was pinned in Step 3, for example `npm install @capacitor/android@9`. The major version is the one of `@capacitor/core` in `package.json`.

## Error Handling

- **`ionic: command not found`**: The Ionic CLI is not installed globally. Run `npm install -g @ionic/cli`.
- **Permission errors during global install**: The user may need to configure npm for elevated privilege-free global installs, or use `sudo npm install -g @ionic/cli`.
- **`ionic start` fails with network error**: Check internet connectivity. The CLI downloads the starter template during project creation.
- **`ionic start` fails with "directory already exists"**: A directory with the chosen project name already exists. Either choose a different name or delete the existing directory.
- **`ionic start` stops and waits for input**: An argument or `--no-interactive` is missing. Stop the command and run it again in the form of Step 3.
- **The new Angular app has `app.module.ts` and uses `IonicModule`**: The app was created with `--type=angular` or without `--type`. That gives an NgModules app without a question. Create the app again with `--type=angular-standalone` under a new name, or ask the user to remove the directory first.
- **`ionic start` stops with `[fatal] The Capacitor CLI requires NodeJS`**: `ionic start` installs the Capacitor CLI with the npm tag `latest` and runs it before Step 3 can pin the version. That version needs a newer Node.js than the installed one. Capacitor 9 needs Node.js 24 or later. Tell the user which Node.js version the message asks for. After the update, run `ionic start` again with a new project name, or ask the user to remove the half-created directory first.
- **`npm install` fails with `ERESOLVE` while pinning Capacitor**: A `@capacitor/*` package of `package.json` is missing in the command of Step 3. Add it with the same version as the other packages (`@9`, or `@8` for a Capacitor 8 app) and run the command again.
- **`ionic serve` fails with port conflict**: Another process is using port 8100. Stop the conflicting process or run `ionic serve --no-open --port=<other-port>`.
- **Dependency installation fails**: Run `npm install` manually in the project directory. If it still fails, check for Node.js version incompatibilities.
- **Template not found**: Run `ionic start --list` to view all available templates for the selected framework. The user may have misspelled the template name.

## Related Skills

- **`capacitor-app-creation`** — Continue Capacitor setup after Ionic app creation (adding platforms, live updates, CI/CD).
- **`ionic-app-development`** — General Ionic development guidance.
- **`ionic-angular`** — Angular-specific Ionic patterns.
- **`ionic-react`** — React-specific Ionic patterns.
- **`ionic-vue`** — Vue-specific Ionic patterns.
- **`capawesome-cloud`** — Set up live updates, native builds, and app store publishing with Capawesome Cloud.
- **`ionic-appflow-migration`**: Move an app that uses Ionic Appflow to Capawesome Cloud.
