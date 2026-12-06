# iOS Package Managers

Capacitor supports two dependency managers for iOS: Swift Package Manager (SPM) and CocoaPods. A project uses exactly one of them.

| | SPM | CocoaPods |
| --- | --- | --- |
| Default for new iOS projects | Capacitor 8 and 9 | Capacitor 7 and earlier |
| Available since | Capacitor 6 | Always |
| Marker file | `ios/App/CapApp-SPM/Package.swift` | `ios/App/Podfile` |
| Project to open | `ios/App/App.xcodeproj` | `ios/App/App.xcworkspace` |
| Extra tooling | None | CocoaPods (Ruby) |

## Detect the Package Manager

```bash
ls ios/App/CapApp-SPM/Package.swift
ls ios/App/Podfile
```

- The first file exists: the project uses SPM.
- The second file exists: the project uses CocoaPods.

## Swift Package Manager (SPM)

SPM is Apple's package manager and is integrated into Xcode. It is the default for new projects since Capacitor 8 and the recommended dependency manager.

### How It Works

A Capacitor SPM project contains a base package, `ios/App/CapApp-SPM`, that references all dependencies of the project. The Capacitor CLI modifies this package when plugins are synced. **Do not edit the contents of `ios/App/CapApp-SPM/`.** The CLI can and will change them.

Where Capacitor itself comes from depends on the Capacitor version. Read it from `@capacitor/core` in `package.json`:

- **Capacitor 9**: `ios/App/CapApp-SPM/Package.swift` points at `node_modules/@capacitor/ios`, and Xcode builds Capacitor from source. Run `npm install` and then `npx cap sync ios` before Xcode resolves the packages. A CI pipeline needs the same two steps before `xcodebuild`. The project has no `ios/debug.xcconfig` and no `CAPACITOR_DEBUG` key in `Info.plist`.
- **Capacitor 8**: `Package.swift` downloads Capacitor as a prebuilt package from `https://github.com/ionic-team/capacitor-swift-pm.git`.

### Create an SPM Project

```bash
npm install @capacitor/ios@9
npx cap add ios
```

This installs version 9, the version for Capacitor 9. The major version of `@capacitor/ios` must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

On Capacitor 8 and 9, `npx cap add ios` creates an SPM project. On Capacitor 6 and 7, pass the option explicitly: `npx cap add ios --packagemanager SPM`.

### Adding Dependencies with SPM

Capacitor plugins that support SPM are added when running `npx cap sync`:

```bash
npm install @capacitor/app@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. The plugin major must match the Capacitor major of the project (`@capacitor/core` in `package.json`). Use `@8` for Capacitor 8, `@7` for Capacitor 7 and `@6` for Capacitor 6.

If a plugin does not support SPM, `npx cap sync` shows a warning about the incompatible plugin.

Options for single packages are set in the Capacitor configuration file under `experimental.ios.spm` (`swiftToolsVersion`, `packageTraits`, `packageOptions`). See `references/app-configuration.md`. Add them only when a plugin's documentation asks for them.

### Advantages

- No additional tooling required (built into Xcode).
- No `Podfile` or `Podfile.lock` to maintain.
- No `pod install` step required.

### Limitations

- Not all Capacitor plugins support SPM yet. Check the plugin's documentation.
- Some third-party native SDKs only distribute via CocoaPods.

## CocoaPods

CocoaPods was the default iOS dependency manager in Capacitor 7 and earlier. Capacitor 8 and 9 still support it.

Two things speak against CocoaPods for a new project:

- The Capacitor documentation says that CocoaPods Trunk is expected to become read-only on December 2, 2026. It recommends a move to SPM.
- Some plugins support only SPM. Version 9 of the `@capacitor-firebase/*` plugins has no CocoaPods support, because Firebase no longer publishes its Apple SDKs to CocoaPods as of version 13.

### Create a CocoaPods Project With Capacitor 8 or 9

```bash
npm install @capacitor/ios@9
npx cap add ios --packagemanager CocoaPods
```

The example is for Capacitor 9. Use `@capacitor/ios@8` in a Capacitor 8 project.

### Installation

Check whether CocoaPods is installed with `pod --version`. If it is missing, ask the user before installing software on the machine. The Capacitor documentation gives two ways:

```bash
brew install cocoapods
```

Or with Ruby Gem:

```bash
sudo gem install cocoapods
```

### Adding Dependencies with CocoaPods

Dependencies are declared in `ios/App/Podfile`. Capacitor plugins are added automatically when running `npx cap sync`.

After any manual change to `Podfile`:

```bash
cd ios/App && pod install
```

Always open the `.xcworkspace` file (not `.xcodeproj`) when using CocoaPods:

```bash
npx cap open ios
# This opens the .xcworkspace automatically
```

In CI, use `npx cap sync ios --deployment`. It keeps `Podfile.lock` and runs `pod install --deployment`.

### Common Issues

- **`pod install` fails with version conflicts**: Run `pod repo update` to refresh the local spec repository, then retry.
- **`pod install` hangs**: The CDN source may be slow. Add `source 'https://cdn.cocoapods.org/'` at the top of the `Podfile`.
- **Missing pods after `npx cap sync`**: Run `cd ios/App && pod install` manually.

## Migrating from CocoaPods to SPM

Use the **`capacitor-app-spm-migration`** skill. It performs the migration step by step without the interactive `npx cap spm-migration-assistant` command.

Background from the Capacitor documentation:

- If the Xcode project was never changed by hand, the simplest way is to delete the `ios` directory and run `npx cap add ios --packagemanager SPM`.
- `npx cap spm-migration-assistant` runs `pod deintegrate`, deletes the `Podfile`, `App.xcworkspace` and `Podfile.lock`, creates the `CapApp-SPM` directory and generates a `Package.swift` from the plugins. In Capacitor 8 it also adds a `debug.xcconfig`, and two manual steps in Xcode are still required after it. In Capacitor 9 there is no `debug.xcconfig`, and one manual step in Xcode is still required.

Requirements for migration:
- All Capacitor plugins used in the project must support SPM.
- Third-party native SDKs must be available via SPM.

If any dependency does not support SPM, continue using CocoaPods.

A project must migrate when a plugin supports only SPM. This is the case for version 9 of the `@capacitor-firebase/*` plugins. An app on CocoaPods cannot use them. Move the iOS project to SPM first, then install or update these plugins.

## Checking Plugin SPM Support

To verify whether a plugin supports SPM, check for a `Package.swift` file in the root of the plugin package:

```bash
ls node_modules/<plugin-package>/Package.swift
```

Plugins distributed via the `@capacitor/*`, `@capawesome/*`, `@capawesome-team/*`, and `@capacitor-firebase/*` namespaces generally support SPM for their latest major versions.

Version 9 of the `@capacitor-firebase/*` plugins supports only SPM. Their packages have a `Package.swift` and no `.podspec` file.

For adding SPM support to custom Capacitor plugins, use the `capacitor-plugin-spm-support` skill.

## SPM Troubleshooting

- **Package resolution fails after adding plugins**: Ask the user to reset the package caches in Xcode (File > Packages > Reset Package Caches). Then run `npx cap sync ios`.
- **Package resolution fails after the update to Capacitor 9**: Capacitor 9 builds from `node_modules/@capacitor/ios`. Run `npm install`, then `npx cap sync ios`. If it still fails, ask the user to reset the package caches in Xcode.
- **Package identity collision or target name conflict between two plugins**: Use `packageOptions` with `symlink: true` or `moduleAliases` for the plugin, as its documentation describes. This needs Capacitor CLI 8.4.0 or later.
- **Capacitor 9: the iOS build stops because of a `symlink` entry in `packageOptions`**: In a Capacitor 9 project the `symlink` option needs Capacitor CLI 9.1.0 or later. Read the installed version from `version` in `node_modules/@capacitor/cli/package.json` and update the package if it is 9.0.0. Also remove every `symlink` entry that the plugin no longer asks for. Version 9 of the `@capacitor-firebase/*` plugins asks for it only for `@capacitor-firebase/app-check`, and for `@capacitor-firebase/app` when `@capacitor/app` is installed too.

See `references/troubleshooting-ios.md` for more.
