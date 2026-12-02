---
name: ionic-app-upgrades
description: "Guides the agent through upgrading an Ionic Framework app to a newer major version. Supports upgrades from Ionic 4 through 9, including multi-version jumps. Covers the automated Ionic migration tool for Ionic 9, framework-specific steps for Angular, React, and Vue (including the moves to React Router 6 and Vue Router 5), component breaking changes, CSS changes, and browser support changes. Do not use for Capacitor version upgrades (use capacitor-app-upgrades instead), for plugin library upgrades, or for non-Ionic UI frameworks."
license: MIT
compatibility: "Requires Node.js and npm."
metadata:
  author: capawesome-team
  source: https://github.com/capawesome-team/skills/tree/main/skills/ionic-app-upgrades
---

# Ionic App Upgrade

Upgrade an Ionic Framework app to a newer major version (4 to 5, 5 to 6, 6 to 7, 7 to 8, or 8 to 9). The current major version is Ionic 9.

## Prerequisites

Each Ionic version needs a minimum version of the JavaScript framework. Upgrade the framework first if it is too old.

| Target Version | Angular  | React    | Vue     | Other                                                                    |
| -------------- | -------- | -------- | ------- | ------------------------------------------------------------------------ |
| 5              | 8.2+     | 16+      | N/A     |                                                                          |
| 6              | 12+      | 17+      | 3.0.6+  | Vue Router 4                                                             |
| 7              | 14+      | 17+      | 3.0.6+  | RxJS 7.5.0+ for Angular                                                  |
| 8              | 16+      | 17+      | 3.0.6+  |                                                                          |
| 9              | 18 to 22 | 18 or 19 | 3.5+    | React Router 6 (6.4.0 or later, not 7), Vue Router 5, TypeScript 5.4+, Capacitor 7+, iOS 16+ |

## Procedures

### Step 1: Detect Current Version

Read the Ionic package and its version from `package.json` (`dependencies` or `devDependencies`):

```bash
grep -E '"@ionic/(angular|react|vue|core)"' package.json
```

The package name gives the framework: `@ionic/angular` (Angular), `@ionic/react` (React), `@ionic/vue` (Vue), or only `@ionic/core` (Core). The version gives the current major version.

Ask the user for the target version. Default to the latest (9) if not specified.

### Step 2: Execute Upgrade

For each major version jump between the current and target version, apply the corresponding upgrade guide **sequentially**:

| Current to Target | Reference                            |
| ----------------- | ------------------------------------ |
| 4 to 5            | `references/upgrade-v4-to-v5.md`     |
| 5 to 6            | `references/upgrade-v5-to-v6.md`     |
| 6 to 7            | `references/upgrade-v6-to-v7.md`     |
| 7 to 8            | `references/upgrade-v7-to-v8.md`     |
| 8 to 9            | `references/upgrade-v8-to-v9.md`     |

Only the step from 8 to 9 has an automated migration tool (`npx @ionic/migrate`). `references/upgrade-v8-to-v9.md` runs it first and then lists the manual steps. All older steps are manual.

For multi-version jumps (e.g., 6 to 9), apply each upgrade in order:
1. Read and apply `references/upgrade-v6-to-v7.md`
2. Build the project (`npm run build`), fix any errors, and verify the app runs
3. Read and apply `references/upgrade-v7-to-v8.md`
4. Build the project (`npm run build`), fix any errors, and verify the app runs
5. Read and apply `references/upgrade-v8-to-v9.md`
6. Build the project (`npm run build`), fix any errors, and verify the app runs

Do **not** skip intermediate versions.

Every install command in the reference files pins the major version (for example `@ionic/angular@8`). Never replace the pin with `@latest` in an intermediate step. `@latest` installs Ionic 9.

### Step 3: Final Verification

After completing all upgrade steps:

```bash
npm run build
```

If the project uses Capacitor, also run:

```bash
npx cap sync
```

## Error Handling

* If `npm run build` fails after an upgrade step, check the compiler errors. Most errors are caused by removed component properties, renamed CSS variables, or changed event handler signatures documented in the reference files.
* If `npm install` fails with a peer dependency conflict, the JavaScript framework or router is too old for the target Ionic version. Check the Prerequisites table and upgrade it first.
* If Jest or unit tests fail, check the `transformIgnorePatterns` configuration — Ionic 6+ ships as ES Modules and requires Babel/Jest configuration updates.
* If CSS styles break after upgrade, check for removed CSS Shadow Parts and renamed CSS variables in the reference file for that version.
* If a multi-version upgrade fails mid-way, fix the current version step before proceeding to the next.
* If `npx @ionic/migrate` refuses to run, the working tree is dirty or the project is not a Git repository. Ask the user to commit or stash the changes first.
* If the project also uses Capacitor and platform builds fail, the Capacitor version may also need upgrading — use the `capacitor-app-upgrades` skill. Ionic 9 needs Capacitor 7 or later.

## Related Skills

- **`capacitor-app-upgrades`** — If Capacitor also needs upgrading alongside Ionic, use this skill for the Capacitor-specific upgrade steps.
- **`ionic-app-development`** — General Ionic development guidance.
- **`ionic-angular`**: Angular patterns for Ionic 9, such as the new import paths and zoneless change detection.
- **`ionic-react`**: React patterns for Ionic 9, such as routing with React Router 6.
- **`ionic-vue`**: Vue patterns for Ionic 9.
- **`capacitor-plugins`** — For installing or reconfiguring plugins after the app upgrade.
