# iOS Plugin Implementation

## Architecture

A Capacitor iOS plugin consists of two Swift files:

1. **Implementation class** (e.g., `Example.swift`) — Contains the platform logic. Extends `NSObject`.
2. **Plugin class** (e.g., `ExamplePlugin.swift`) — Bridges JavaScript calls to the implementation class. Extends `CAPPlugin` and conforms to `CAPBridgedPlugin`.

Both files live in `ios/Sources/<ClassName>Plugin/` (in generated plugins) or `ios/Plugin/` (in older plugin structures).

## Implementation Class

The implementation class contains pure iOS logic with no Capacitor dependencies:

```swift
import Foundation

@objc public class Example: NSObject {
    @objc public func echo(_ value: String) -> String {
        print(value)
        return value
    }
}
```

Mark methods and the class with `@objc` so they are visible to the Objective-C runtime, which Capacitor uses internally.

## Plugin Class

The plugin class bridges JavaScript calls to the implementation:

```swift
import Foundation
import Capacitor

@objc(ExamplePlugin)
public class ExamplePlugin: CAPPlugin, CAPBridgedPlugin {
    public let identifier = "ExamplePlugin"
    public let jsName = "Example"
    public let pluginMethods: [CAPPluginMethod] = [
        CAPPluginMethod(name: "echo", returnType: CAPPluginReturnPromise)
    ]
    private let implementation = Example()

    @objc func echo(_ call: CAPPluginCall) {
        let value = call.getString("value") ?? ""
        call.resolve([
            "value": implementation.echo(value)
        ])
    }
}
```

### Required Properties (CAPBridgedPlugin)

| Property | Type | Description |
| --- | --- | --- |
| `identifier` | `String` | The plugin class name as a string (e.g., `"ExamplePlugin"`). |
| `jsName` | `String` | The JavaScript name matching the first argument of `registerPlugin()` in `src/index.ts`. |
| `pluginMethods` | `[CAPPluginMethod]` | Array of all methods exposed to JavaScript. |

### Method Return Types

| Return Type | Constant | Usage |
| --- | --- | --- |
| Promise (resolves with value) | `CAPPluginReturnPromise` | Most common. Method resolves or rejects once. |
| None | `CAPPluginReturnNone` | Fire-and-forget. JavaScript gets no response and cannot await the result. Do not use it for a method that returns `Promise<void>`. Use `CAPPluginReturnPromise` there. |
| Callback (repeated) | `CAPPluginReturnCallback` | Method can send data multiple times (e.g., geolocation watch). |

## Reading Call Data

Access data passed from JavaScript using `CAPPluginCall` convenience methods:

```swift
let value = call.getString("value") ?? ""
let count = call.getInt("count") ?? 0
let rate = call.getFloat("rate") ?? 1.0
let isEnabled = call.getBool("isEnabled") ?? false
let config = call.getObject("config") ?? [:]
let items = call.getArray("items") ?? []
```

All getter methods return optionals. Always provide a default value or handle `nil`.

## Returning Data

### Success

```swift
call.resolve([
    "value": "Hello",
    "count": 42,
    "nested": [
        "id": "abc123"
    ]
])
```

### Void Success

```swift
call.resolve()
```

### Error

```swift
call.reject("Something went wrong")
```

With an error code and underlying error:

```swift
call.reject("File not found", "FILE_NOT_FOUND", error)
```

### Platform Not Supported

```swift
call.unavailable("This feature requires iOS 16.0 or later.")
```

### Not Implemented

```swift
call.unimplemented("This method is not implemented on iOS.")
```

## Events

Emit events to JavaScript listeners:

```swift
self.notifyListeners("statusChange", data: [
    "status": "active"
])
```

The event name must match the `eventName` parameter in the TypeScript `addListener()` method.

## Lifecycle Hooks

Override `load()` to run setup when the plugin is first loaded:

```swift
override public func load() {
    // Register observers, initialize resources, etc.
    NotificationCenter.default.addObserver(
        self,
        selector: #selector(handleOrientationChange),
        name: UIDevice.orientationDidChangeNotification,
        object: nil
    )
}
```

## Presenting Native UI

Access the app's main view controller to present native screens:

```swift
DispatchQueue.main.async {
    self.bridge?.viewController?.present(viewController, animated: true)
}
```

## Reading Plugin Configuration

Access values from the Capacitor config file (`capacitor.config.ts` or `capacitor.config.json`):

```swift
let style = getConfig().getString("style") ?? "light"
let maxRetries = getConfig().getInt("maxRetries", 3)
```

`getString` returns an optional. `getInt`, `getBoolean` and `getDouble` take the default value as the second argument and return a non-optional value.

These correspond to values set under `plugins.<PluginJSName>` in the Capacitor config.

## Best Practices

- **Nullable vs optional properties**: Use `NSNull()` to represent a nullable property with a null value (included in JSON output as `null`). Simply set to `nil` or omit for optional properties (excluded from JSON output entirely).
  ```swift
  // Nullable — value is null but present in output
  result["value"] = value == nil ? NSNull() : value
  // Optional — omitted from output if nil
  result["value"] = value
  ```
- In a plugin with the old structure (the file `ios/Plugin.xcodeproj/project.pbxproj` exists), all new Swift files must be registered in that `project.pbxproj` file. A generated plugin has no Xcode project. There, every Swift file in `ios/Sources/<ClassName>Plugin/` is part of the build without registration.
- If CocoaPods is supported, set `static_framework = true` in the podspec file so the plugin can be used as a static framework.

## Third-Party Dependencies

A generated plugin is both a Swift Package Manager library and a CocoaPods library. Add every third-party iOS dependency to **both** files, with version ranges that match.

### Swift Package Manager

In `Package.swift`, add the package to `dependencies` and the product to the `dependencies` of the target. Example for `FirebaseFirestore` version `11.8.0` or newer, but lower than `12.0.0`, in a plugin for Capacitor 9:

```swift
    dependencies: [
        .package(url: "https://github.com/ionic-team/capacitor.git", from: "9.0.0"),
        .package(url: "https://github.com/firebase/firebase-ios-sdk.git", from: "11.8.0")
    ],
    targets: [
        .target(
            name: "ExamplePlugin",
            dependencies: [
                .product(name: "Capacitor", package: "capacitor"),
                .product(name: "FirebaseFirestore", package: "firebase-ios-sdk")
            ],
            path: "ios/Sources/ExamplePlugin")
    ]
```

A plugin for Capacitor 6, 7 or 8 takes Capacitor from the repository `capacitor-swift-pm`. A generated Capacitor 8 plugin has `.package(url: "https://github.com/ionic-team/capacitor-swift-pm.git", from: "8.0.0")` with the products `.product(name: "Capacitor", package: "capacitor-swift-pm")` and `.product(name: "Cordova", package: "capacitor-swift-pm")`.

Only add the new package and the new product. Do not change the Capacitor entries of an existing `Package.swift` here. Use the `capacitor-plugin-upgrades` skill for that.

If the plugin has no `Package.swift` yet, see the `capacitor-plugin-spm-support` skill.

### CocoaPods

In the `.podspec` file, add the same dependency:

```ruby
s.dependency 'Capacitor'
s.dependency 'FirebaseFirestore', '~> 11.8'
```

## Permissions

If the plugin accesses protected resources (camera, location, contacts, etc.):

1. Document which `Info.plist` keys the app must include (e.g., `NSCameraUsageDescription`).
2. Override the `checkPermissions()` and `requestPermissions()` methods of `CAPPlugin`. Both exist in the base class, so the keyword `override` is required.
3. List both methods in the `pluginMethods` array.

```swift
public let pluginMethods: [CAPPluginMethod] = [
    CAPPluginMethod(name: "checkPermissions", returnType: CAPPluginReturnPromise),
    CAPPluginMethod(name: "requestPermissions", returnType: CAPPluginReturnPromise)
]

@objc override public func checkPermissions(_ call: CAPPluginCall) {
    let status: String
    switch AVCaptureDevice.authorizationStatus(for: .video) {
    case .authorized:
        status = "granted"
    case .restricted, .denied:
        status = "denied"
    case .notDetermined:
        status = "prompt"
    @unknown default:
        status = "prompt"
    }
    call.resolve(["camera": status])
}

@objc override public func requestPermissions(_ call: CAPPluginCall) {
    AVCaptureDevice.requestAccess(for: .video) { [weak self] _ in
        self?.checkPermissions(call)
    }
}
```

Permission statuses must use the strings: `granted`, `denied`, `prompt`, or `prompt-with-rationale`.

## Compatibility Notes

### UIScene Lifecycle (Capacitor 8.5 and Later)

Since Capacitor 8.5, iOS apps use the UIScene lifecycle. Follow these rules in plugin code:

- To react to URL opens, observe the notifications `.capacitorOpenURL` and `.capacitorOpenUniversalLink`. Capacitor posts them on the old and on the new lifecycle with the same payload.
- A Capacitor 9 app starts from a SwiftUI `App` struct in `ios/App/App/App.swift`. URL opens reach the app there, and Capacitor still posts `.capacitorOpenURL` and `.capacitorOpenUniversalLink`. So the rule above also holds in a Capacitor 9 app.
- The notifications `.capacitorSceneWillConnect`, `.capacitorSceneOpenURL` and `.capacitorSceneOpenUniversalLink` exist only in Capacitor 8.5 and later. Do not use them in a plugin that also supports Capacitor 8.0 to 8.4.
- Do not read `UIApplication.shared.applicationState` in scene-aware code. Read the `activationState` of the window scene.
- To present a screen, use `self.bridge?.viewController`. The property `tmpWindow` and the class `TmpViewController` were removed in Capacitor 8.5.

### Removed APIs (Capacitor 9)

Capacitor 9 removed the Swift and Objective-C APIs that were deprecated in earlier major versions. Do not use them in new code. Examples:

| Removed | Use instead |
| --- | --- |
| `bridge?.getWebView()` | `bridge?.webView` |
| `bridge?.presentVC(_:animated:completion:)` | `bridge?.viewController?.present(_:animated:completion:)` |
| `bridge?.getSavedCall(_:)` | `bridge?.savedCall(withID:)` |
| `bridge?.releaseCall(callbackId:)` | `bridge?.releaseCall(withID:)` |
| `call.hasOption(_:)` | Typed accessors such as `call.getString(_:)` |
| `getConfigValue(_:)` | `getConfig()` and its typed accessors |
| `CAPBridge` class | `ApplicationDelegateProxy.shared` and `Notification.Name.capacitor*` constants |

The full list is in the `capacitor-plugin-upgrades` skill (reference `upgrade-v8-to-v9.md`) and in the official guide [Updating plugins to 9.0](https://capacitorjs.com/docs/v9/updating/plugins/9-0#ios).

In Capacitor 9 the Cordova compatibility layer is only part of an app that has a Cordova plugin installed. Do not use its classes in a plugin, and do not list the `Cordova` product in the `Package.swift` of a Capacitor 9 plugin.
