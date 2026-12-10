---
title: "Add iOS Live Activities to a .NET MAUI app"
description: Learn how to start, update, and end an iOS Live Activity from a .NET MAUI app by using a Swift bridge for ActivityKit and a WidgetKit extension built in Xcode.
ms.topic: how-to
ms.date: 12/08/2026
ai-usage: ai-assisted
no-loc: [ "ActivityKit", "WidgetKit", "SwiftUI", "Live Activity", "Live Activities", "Dynamic Island", "xcframework", "appex" ]
---

# Add iOS Live Activities to a .NET MAUI app

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/platformintegration-live-activity)

A Live Activity shows up-to-date information from your app on the iPhone Lock Screen and in the Dynamic Island. For example, a Live Activity can show the progress of a delivery or the score of a game. For more information, see [Displaying live data with Live Activities](https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities) on developer.apple.com.

:::image type="content" source="media/live-activities/lock-screen.png" alt-text="A Live Activity on the iOS Lock Screen that shows Order #1 and a progress bar at 40 percent.":::

Live Activities are built with two Apple frameworks that you can't call directly from C#:

- **ActivityKit** starts, updates, and ends a Live Activity. Its API is Swift-only, because `Activity` is a generic Swift type.
- **WidgetKit** and **SwiftUI** draw the Live Activity. The UI must live in a widget extension, which is a separate app extension (`.appex`) bundle inside your app.

To use Live Activities from a .NET MAUI app, you add two native pieces that you build with Xcode:

- A small Swift framework that calls ActivityKit and exports C functions. Your C# code calls these functions with P/Invoke. In this article, the framework is named `LiveActivityBridge`.
- A widget extension, written in SwiftUI, that renders the Live Activity. In this article, the extension is named `LiveActivityWidgetExtension`.

Both pieces use the same Swift type to describe the Live Activity's data. Your .NET MAUI app never talks to the widget extension directly. It asks ActivityKit to start or update a Live Activity, and iOS runs the widget extension to draw it.

This article follows the [.NET MAUI Live Activity sample](https://github.com/dotnet/maui-samples/tree/main/11.0/PlatformIntegration/LiveActivityDemo). The sample includes a prebuilt copy of the Swift framework and a simulator build of the widget extension, so you can run it in the iOS simulator without building any Swift code. Xcode must still be installed, because the .NET build uses its SDK and tools. The sample doesn't include a device build of the widget extension, because that build must be signed with your own team. Without it, the sample runs on a device, but no Live Activity appears. To run the sample on a device, change the bundle identifiers of both targets in the sample's Xcode project, and the `ApplicationId` in its project file, to an app ID that your team owns. Then build the extension for devices as described in [Build the widget extension](#build-the-widget-extension). To use Live Activities in your own app, build both pieces as described in the following sections.

## Prerequisites

- A Mac with the Xcode version that your .NET for iOS workload requires. For more information, see [Release versions](https://github.com/dotnet/maui/wiki/Release-Versions). You use Xcode to create and build the Swift code. The .NET build also uses the Xcode SDK.
- A .NET MAUI app with a minimum iOS version of 16.1 or later. ActivityKit and Live Activities require iOS 16.1.
- To see the Dynamic Island, an iPhone or iPhone simulator that has a Dynamic Island, such as iPhone 14 Pro, iPhone 15, or a later model. On other iPhones, the Live Activity appears on the Lock Screen and in banners.
- To run the app on a device, an Apple Developer account, and app IDs and provisioning profiles for both the app and the widget extension. For more information, see [Device provisioning for iOS](device-provisioning/index.md). To test in the simulator only, you don't need these.

## How the pieces fit together

The following steps describe what happens when your app starts a Live Activity:

1. The C# code calls an exported C function, such as `LA_Start`, in the Swift framework.
1. The Swift function calls `Activity.request` to start a Live Activity. It passes the Live Activity's fixed attributes and its first content state.
1. iOS runs the widget extension, which draws the Live Activity on the Lock Screen and in the Dynamic Island.
1. When the C# code calls `LA_Update` or `LA_End`, the Swift framework finds the running Live Activity and updates or ends it. iOS redraws the widget with the new state.

The finished app bundle contains the following native pieces:

```text
YourApp.app/
  Frameworks/
    LiveActivityBridge.framework       <- from the xcframework, called with P/Invoke
  PlugIns/
    LiveActivityWidgetExtension.appex  <- the widget extension that draws the UI
```

The widget extension also links against `LiveActivityBridge.framework`, because it needs the same attributes type. When you build the extension as described in this article, it doesn't contain its own copy of the framework. At run time, it loads the framework from the app's `Frameworks` folder.

The sample keeps the Swift code next to the .NET MAUI project, in the following layout. You can use the same layout in your own solution:

```text
LiveActivityDemo/                 <- the .NET MAUI project
native/
  LiveActivityBridge/             <- Swift package for the bridge
    Package.swift
    Sources/
      LiveActivityBridge/
        Bridge.swift
        DemoAttributes.swift
  LiveActivityAppHost/            <- Xcode project that builds the widget extension
    LiveActivityAppHost.xcodeproj
    LiveActivityWidget/
      LiveActivityWidget.swift
      LiveActivityWidgetBundle.swift
      Info.plist
```

## Create the Swift bridge

Create a Swift package that defines the Live Activity's data and exports C functions that start, update, and end it. Create the `native/LiveActivityBridge` folder and its `Sources/LiveActivityBridge` subfolder, and then add the following files.

1. Create a `Package.swift` file that builds a dynamic library:

    ```swift
    // swift-tools-version: 5.10
    import PackageDescription

    let package = Package(
        name: "LiveActivityBridge",
        platforms: [.iOS(.v16)],   // ⬅️ was .v16_1 (invalid in SPM)
        products: [
            .library(name: "LiveActivityBridge", type: .dynamic, targets: ["LiveActivityBridge"])
        ],
        targets: [
            .target(
                name: "LiveActivityBridge",
                path: "Sources"
            )
        ]
    )
    ```

    The `.iOS` platform enumeration doesn't have a `.v16_1` case, so the package targets iOS 16. Each function checks for iOS 16.1 at run time. You can also specify the version as a string, for example `.iOS("16.1")`.

1. In `Sources/LiveActivityBridge/DemoAttributes.swift`, define a type that conforms to `ActivityAttributes`. The attributes are fixed for the lifetime of a Live Activity. The nested `ContentState` type holds the data that changes:

    ```swift
    import Foundation
    import ActivityKit

    public struct DemoAttributes: ActivityAttributes {
        public struct ContentState: Codable, Hashable {
            public var title: String
            public var progress: Double
            public init(title: String, progress: Double) {
                self.title = title
                self.progress = progress
            }
        }
        public var orderId: String
        public init(orderId: String) {
            self.orderId = orderId
        }
    }
    ```

    The type, its properties, and its initializers must be `public` so that the widget extension can use them.

1. In `Sources/LiveActivityBridge/Bridge.swift`, add the functions that C# calls. The `@_cdecl` attribute exports each function with a C name, so that you can call it with P/Invoke:

    ```swift
    import Foundation
    import ActivityKit

    private let kLAIdKey = "LiveActivityBridge.currentActivityId"

    @_cdecl("LA_Start")
    public func LA_Start(_ orderIdPtr: UnsafePointer<CChar>, _ titlePtr: UnsafePointer<CChar>, _ progress: Double) -> Bool {
        if #available(iOS 16.1, *) {
            guard ActivityAuthorizationInfo().areActivitiesEnabled else { return false }
            let orderId = String(cString: orderIdPtr)
            let title = String(cString: titlePtr)
            let attrs = DemoAttributes(orderId: orderId)
            let state = DemoAttributes.ContentState(title: title, progress: progress)
            do {
                let activity = try Activity.request(attributes: attrs, contentState: state, pushType: nil)
                UserDefaults.standard.set(activity.id, forKey: kLAIdKey)
                return true
            } catch {
                NSLog("LA_Start error: \(error)")
                return false
            }
        } else {
            return false
        }
    }

    @_cdecl("LA_Update")
    public func LA_Update(_ titlePtr: UnsafePointer<CChar>, _ progress: Double) -> Bool {
        if #available(iOS 16.1, *) {
            let title = String(cString: titlePtr)
            let id = UserDefaults.standard.string(forKey: kLAIdKey)
            let activity = Activity<DemoAttributes>.activities.first { $0.id == id }
            guard let activity else { return false }
            let state = DemoAttributes.ContentState(title: title, progress: progress)
            Task { await activity.update(using: state) }
            return true
        } else {
            return false
        }
    }

    @_cdecl("LA_End")
    public func LA_End() -> Bool {
        if #available(iOS 16.1, *) {
            let id = UserDefaults.standard.string(forKey: kLAIdKey)
            let activity = Activity<DemoAttributes>.activities.first { $0.id == id }
            guard let activity else { return false }
            Task { await activity.end(dismissalPolicy: .immediate) }
            UserDefaults.standard.removeObject(forKey: kLAIdKey)
            return true
        } else {
            return false
        }
    }
    ```

    `LA_Start` returns `false` if the user turned off Live Activities for the app, or if ActivityKit can't start the Live Activity. The bridge stores the ID of the Live Activity it started, so that `LA_Update` and `LA_End` can find it later. `LA_Update` and `LA_End` return `true` when they find the Live Activity. The update or end request itself runs asynchronously.

    > [!TIP]
    > These functions use the ActivityKit APIs that are available in iOS 16.1. In iOS 16.2 and later, Apple recommends the overloads that take an `ActivityContent` value, such as `Activity.request(attributes:content:pushType:)`. If your app's minimum version is iOS 16.2 or later, use those overloads instead.

### Build the xcframework

Build the package for devices and for the simulator, and combine the results into an xcframework. Run the following commands from the `LiveActivityBridge` package folder:

```zsh
xcodebuild archive -scheme LiveActivityBridge -destination "generic/platform=iOS" \
  -archivePath build/ios.xcarchive SKIP_INSTALL=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES

xcodebuild archive -scheme LiveActivityBridge -destination "generic/platform=iOS Simulator" \
  -archivePath build/sim.xcarchive SKIP_INSTALL=NO BUILD_LIBRARY_FOR_DISTRIBUTION=YES

rm -rf build/LiveActivityBridge.xcframework
xcodebuild -create-xcframework \
  -framework build/ios.xcarchive/Products/usr/local/lib/LiveActivityBridge.framework \
  -framework build/sim.xcarchive/Products/usr/local/lib/LiveActivityBridge.framework \
  -output build/LiveActivityBridge.xcframework
```

Copy `build/LiveActivityBridge.xcframework` to the `Platforms/iOS` folder of your .NET MAUI project.

When you change `Bridge.swift`, rebuild and copy the xcframework. When you change `DemoAttributes.swift`, rebuild and copy both the xcframework and the widget extension, because both use the attributes type.

## Create the widget extension

A widget extension must be part of an Xcode app project, so create a small Xcode app that hosts it. You only use this Xcode app to build the extension. You don't ship it.

1. In Xcode, select **File > New > Project**, select the **iOS** > **App** template, and then select **Next**. Name the project, for example `LiveActivityAppHost`. Keep **SwiftUI** as the interface and **Swift** as the language, and save the project in the `native` folder.
1. Select **File > New > Target**, select the **Widget Extension** template, and then select **Next**.
1. Name the extension `LiveActivityWidget`, and select **Include Live Activity**. You don't need the other options. Select **Finish**. If Xcode asks whether to activate the new scheme, select **Activate**. Xcode creates a target named `LiveActivityWidgetExtension`, which builds `LiveActivityWidgetExtension.appex`.
1. Select the `LiveActivityAppHost` app target, and on the **General** tab, set **Bundle Identifier** to your .NET MAUI app's identifier. Your app's identifier is the value of the `ApplicationId` property in its project file, for example `com.companyname.myapp`. When you build the widget extension, Xcode also builds this host app, and the build fails if the extension's identifier doesn't start with the host app's identifier.
1. Select the `LiveActivityWidgetExtension` target, and on the **General** tab:
    - Set **Bundle Identifier** to your .NET MAUI app's identifier, followed by a period and a suffix. For example, if your app's `ApplicationId` is `com.companyname.myapp`, use `com.companyname.myapp.LiveActivityWidget`. If the extension's bundle identifier doesn't start with the .NET MAUI app's identifier, the .NET MAUI app fails to install.
    - Set **Minimum Deployments** to the same iOS version as your app's `SupportedOSPlatformVersion`, for example 16.1. If the extension requires a newer iOS version than the app, the Live Activity doesn't appear on older versions of iOS.
1. Add the Swift package to the extension. Select **File > Add Package Dependencies**, select **Add Local**, and select the `native/LiveActivityBridge` folder. Add the `LiveActivityBridge` library to the `LiveActivityWidgetExtension` target.
1. In the `LiveActivityWidget` folder, replace the contents of `LiveActivityWidgetBundle.swift` and `LiveActivityWidget.swift` with the code that follows. Delete the other Swift files that Xcode generated, such as `LiveActivityWidgetLiveActivity.swift`, `LiveActivityWidgetControl.swift`, and `AppIntent.swift`. They define their own attributes type and widgets that you don't need, and some of them require a newer iOS version than 16.1. Keep `Info.plist` and the asset catalog.

The sample's widget extension has two Swift files. `LiveActivityWidgetBundle.swift` is the extension's entry point:

```swift
import SwiftUI
import WidgetKit

@main
struct LiveActivityWidgetBundle: WidgetBundle {
    var body: some Widget {
        LiveActivityWidget()
    }
}
```

`LiveActivityWidget.swift` imports `LiveActivityBridge` to use the same `DemoAttributes` type as the bridge. It describes the Lock Screen view, and the expanded, compact, and minimal views in the Dynamic Island:

```swift
import ActivityKit
import SwiftUI
import WidgetKit
import LiveActivityBridge

struct LiveActivityWidget: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: DemoAttributes.self) { context in
            VStack(alignment: .leading) {
                Text("Order: \(context.attributes.orderId)").bold()
                Text(context.state.title)
                ProgressView(value: min(max(context.state.progress, 0.0), 1.0))
            }
            .padding()
            .activityBackgroundTint(Color.black.opacity(0.7))
            .activitySystemActionForegroundColor(.white)
        } dynamicIsland: { context in
            DynamicIsland {
                DynamicIslandExpandedRegion(.center) {
                    VStack {
                        Text(context.state.title)
                        ProgressView(value: min(max(context.state.progress, 0.0), 1.0))
                    }
                }
                DynamicIslandExpandedRegion(.trailing) {
                    Text(String(format: "%.0f%%", context.state.progress * 100))
                }
            } compactLeading: {
                Text(String(format: "%.0f%%", context.state.progress * 100))
            } compactTrailing: {
                Image(systemName: "bolt.fill")
            } minimal: {
                Image(systemName: "bolt.fill")
            }
        }
    }
}
```

The extension's `Info.plist` file identifies it as a WidgetKit extension. Xcode generates this file for you:

```xml
<key>NSExtension</key>
<dict>
    <key>NSExtensionPointIdentifier</key>
    <string>com.apple.widgetkit-extension</string>
</dict>
```

### Build the widget extension

Build the extension in the Release configuration, once for the simulator and once for devices. Run the following commands from the folder that contains the Xcode project:

```zsh
xcodebuild build -project LiveActivityAppHost.xcodeproj -scheme LiveActivityWidgetExtension \
  -configuration Release -destination "generic/platform=iOS Simulator" -derivedDataPath build/DerivedData
```

The command creates `build/DerivedData/Build/Products/Release-iphonesimulator/LiveActivityWidgetExtension.appex`.

To run the app on a device, also build the extension for devices. The device build must be signed with your team. Because the build also builds the host app, select your team on the **Signing & Capabilities** tab of both the `LiveActivityAppHost` and `LiveActivityWidgetExtension` targets in Xcode. Then run the following command. The `-allowProvisioningUpdates` option lets Xcode create the provisioning profiles with the Apple account that you're signed in with:

```zsh
xcodebuild build -project LiveActivityAppHost.xcodeproj -scheme LiveActivityWidgetExtension \
  -configuration Release -destination "generic/platform=iOS" -derivedDataPath build/DerivedData \
  -allowProvisioningUpdates
```

The command creates `build/DerivedData/Build/Products/Release-iphoneos/LiveActivityWidgetExtension.appex`.

Simulator and device builds of an extension aren't interchangeable. Copy each `.appex` folder to your .NET MAUI project:

| Build | Copy to |
| --- | --- |
| Simulator | `Platforms/iOS/PlugIns/iphonesimulator/LiveActivityWidgetExtension.appex` |
| Device | `Platforms/iOS/PlugIns/LiveActivityWidgetExtension.appex` |

When you change the widget code, rebuild and copy the extension.

## Configure the .NET MAUI project

Add the xcframework and the widget extension to your .NET MAUI app, and declare that the app supports Live Activities.

1. In your project file, set the minimum iOS version to 16.1 or later:

    ```xml
    <SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">16.1</SupportedOSPlatformVersion>
    ```

1. Link the xcframework with a `NativeReference` item. The build links the framework and copies it to the `Frameworks` folder of the app bundle:

    ```xml
    <ItemGroup Condition="'$(TargetFramework)' == 'net11.0-ios' AND Exists('Platforms/iOS/LiveActivityBridge.xcframework')">
        <NativeReference Include="Platforms/iOS/LiveActivityBridge.xcframework">
            <Kind>Framework</Kind>
            <ForceLoad>true</ForceLoad>
        </NativeReference>
    </ItemGroup>
    ```

    If your app targets a different version of .NET, change `net11.0-ios` to your iOS target framework.

1. Copy the widget extension into the `PlugIns` folder of the app bundle. Add `BundleResource` items that pick the simulator or device build of the extension based on the runtime identifier:

    ```xml
    <ItemGroup Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">
        <!-- Bundle the .appex widget -->
        <!-- Use the simulator-specific PlugIns directory when targeting an iOS simulator runtime -->
        <BundleResource Include="Platforms/iOS/PlugIns/iphonesimulator/**" Condition="$([System.String]::Copy('$(RuntimeIdentifier)').StartsWith('iossimulator'))" LogicalName="PlugIns/%(RecursiveDir)%(Filename)%(Extension)" />
        <!-- For device (or unspecified) iOS builds fall back to the generic PlugIns directory -->
        <BundleResource Include="Platforms/iOS/PlugIns/**" Exclude="Platforms/iOS/PlugIns/iphonesimulator/**" Condition="!$([System.String]::Copy('$(RuntimeIdentifier)').StartsWith('iossimulator'))" LogicalName="PlugIns/%(RecursiveDir)%(Filename)%(Extension)" />
    </ItemGroup>
    ```

    The iOS condition on the `ItemGroup` keeps the extension out of Mac Catalyst builds. The `Exclude` attribute keeps the simulator build of the extension out of device builds.

    `BundleResource` copies the extension exactly as Xcode signed it, and the .NET build doesn't sign it again. For App Store or ad hoc distribution, sign the device build of the extension with a distribution provisioning profile in Xcode before you copy it.

    > [!TIP]
    > Instead of copying the extension into your project, you can use an `AdditionalAppExtensions` item that points to the Xcode build output folder. The .NET build then copies the simulator or device build of the extension and signs it with your app. Use either `BundleResource` or `AdditionalAppExtensions`, not both. For more information, see [AdditionalAppExtensions](/dotnet/ios/building-apps/build-items#additionalappextensions).

1. In `Platforms/iOS/Info.plist`, add the `NSSupportsLiveActivities` key:

    ```xml
    <key>NSSupportsLiveActivities</key>
    <true/>
    ```

    For more information, see [NSSupportsLiveActivities](https://developer.apple.com/documentation/bundleresources/information-property-list/nssupportsliveactivities) on developer.apple.com. The sample also sets the optional `NSSupportsLiveActivitiesFrequentUpdates` key to `true`. This key only affects Live Activities that you update with push notifications.

Live Activities that your app starts and updates locally don't need an entitlement, and they don't need an app group. You only need an app group if your widget extension reads data that your app writes, such as shared files or `UserDefaults` values. For more information about adding capabilities, see [Capabilities](capabilities.md).

## Start, update, and end a Live Activity

In your C# code, declare the exported functions with `DllImport`. Use `__Internal` as the library name, because the xcframework is linked into the app. The sample puts the declarations in an `ActivityKitBridge` class, and only compiles them for iOS:

```csharp
internal static class ActivityKitBridge
{
#if IOS
    [DllImport("__Internal", EntryPoint = "LA_Start")]
    [return: MarshalAs(UnmanagedType.I1)]
    private static extern bool _Start(
        [MarshalAs(UnmanagedType.LPUTF8Str)] string orderId,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string title,
        double progress);

    [DllImport("__Internal", EntryPoint = "LA_Update")]
    [return: MarshalAs(UnmanagedType.I1)]
    private static extern bool _Update(
        [MarshalAs(UnmanagedType.LPUTF8Str)] string title,
        double progress);

    [DllImport("__Internal", EntryPoint = "LA_End")]
    [return: MarshalAs(UnmanagedType.I1)]
    private static extern bool _End();

    public static bool Start(string orderId, string title, double progress) => _Start(orderId, title, progress);
    public static bool Update(string title, double progress) => _Update(title, progress);
    public static bool End() => _End();
#else
    public static bool Start(string orderId, string title, double progress) => false;
    public static bool Update(string title, double progress) => false;
    public static bool End() => false;
#endif
}
```

The marshaling attributes match the Swift signatures:

- `UnmanagedType.LPUTF8Str` passes each C# string as a null-terminated UTF-8 string, which Swift reads as `UnsafePointer<CChar>`.
- `UnmanagedType.I1` reads the Swift `Bool` return value as a 1-byte value.
- `double` maps to the Swift `Double` type.

Add `using System.Runtime.InteropServices;` to the file. You can put the `ActivityKitBridge` class in its own file, or in the same file as the page that uses it.

Then call the bridge from your app. To try it, add a <xref:Microsoft.Maui.Controls.Label> named `StatusTxt` and three <xref:Microsoft.Maui.Controls.Button> objects to a page, and add an `int _tick = 0;` field to the page class. Add the following XAML to your page. Each button's `Clicked` event uses one of the event handlers that follow:

```xaml
<Label x:Name="StatusTxt" Text="Ready" />
<Button Text="Start" Clicked="StartBtn_Clicked" />
<Button Text="Update" Clicked="UpdateBtn_Clicked" />
<Button Text="End" Clicked="EndBtn_Clicked" />
```

The sample's event handlers call the bridge, and show the result in `StatusTxt`:

```csharp
private void StartBtn_Clicked(object sender, EventArgs e)
{
#if IOS
    // End the Live Activity from the last Start, so tapping Start again doesn't add a second one.
    ActivityKitBridge.End();
    // Start shows 10%, so the first Update moves to 20%.
    _tick = 1;
    bool ok = ActivityKitBridge.Start("#1", "Preparing order…", 0.1);
    StatusTxt.Text = ok ? "Started" : "Start failed";
#else
    StatusTxt.Text = "iOS only";
#endif
}

private void UpdateBtn_Clicked(object sender, EventArgs e)
{
#if IOS
    _tick = Math.Min(10, _tick + 1);
    var progress = _tick / 10.0;
    bool ok = ActivityKitBridge.Update($"Progress: {progress:P0}", progress);
    StatusTxt.Text = ok ? $"Updated to {progress:P0}" : "Update failed";
#else
    StatusTxt.Text = "iOS only";
#endif
}

private void EndBtn_Clicked(object sender, EventArgs e)
{
#if IOS
    bool ok = ActivityKitBridge.End();
    StatusTxt.Text = ok ? "Ended" : "End failed";
    _tick = 0;
#else
    StatusTxt.Text = "iOS only";
#endif
}
```

`Start` passes a progress value of 0.1, and each `Update` increases the progress by 10 percent, up to 100 percent. `End` ends the Live Activity and resets the counter. If no Live Activity is running, for example after you select **End**, `Update` and `End` return `false`, and the page shows a failure message.

Each time you call `ActivityKitBridge.Start`, ActivityKit starts a new Live Activity. The bridge only remembers the most recent one, so `Update` and `End` don't affect Live Activities that you started earlier. That's why the `Start` handler calls `ActivityKitBridge.End` first, to end the Live Activity from the previous `Start`. The handler ignores the result, which is `false` if no Live Activity is running. Because `End` ends the Live Activity asynchronously, the old Live Activity might still be visible for a moment after the new one starts.

## Test the Live Activity

1. Build and run the app on an iOS simulator that has a Dynamic Island, such as an iPhone 17 Pro simulator:

    ```zsh
    dotnet build -t:Run -f net11.0-ios -r iossimulator-arm64
    ```

    Replace `net11.0-ios` with your app's iOS target framework. On a Mac with an Intel processor, use `iossimulator-x64`. To choose a specific simulator, see [Launch the app on a specific simulator](cli.md#launch-the-app-on-a-specific-simulator).

1. Select **Start**, and then select **Update** a few times.
1. Go to the Home Screen. The Live Activity appears in the Dynamic Island:

    :::image type="content" source="media/live-activities/dynamic-island-compact.png" alt-text="The compact Dynamic Island showing 40 percent on the left and a bolt icon on the right.":::

    Touch and hold the Dynamic Island to see the expanded view:

    :::image type="content" source="media/live-activities/dynamic-island-expanded.png" alt-text="The expanded Dynamic Island showing the text Progress: 40% and a progress bar.":::

    The Live Activity might take a few seconds to appear the first time.

1. Lock the screen. For example, in the Simulator app, select **Device > Lock**. The Live Activity appears on the Lock Screen. The first time a Live Activity appears on the Lock Screen, iOS asks whether to allow Live Activities from the app. Select **Allow**.

    :::image type="content" source="media/live-activities/lock-screen.png" alt-text="The Live Activity on the Lock Screen showing Order #1, Progress: 40%, and a progress bar.":::

1. Unlock the simulator, return to the app, and end the Live Activity. The Live Activity disappears from the Dynamic Island and the Lock Screen.

To confirm that the app contains the native pieces, open the app bundle in the build output folder, for example `bin/Debug/net11.0-ios/iossimulator-arm64/YourApp.app`. Check that it contains `Frameworks/LiveActivityBridge.framework` and `PlugIns/LiveActivityWidgetExtension.appex`.

To run the app on a device, copy the device build of the extension, which Xcode signed with your team, to `Platforms/iOS/PlugIns`. The .NET build signs the app, but not the extension. For more information, see [Launch the app on a device](cli.md#launch-the-app-on-a-device).

## Update a Live Activity with push notifications

The sample updates its Live Activity from the app while the app runs. To update a Live Activity when your app isn't running, your server can send ActivityKit push notifications through the Apple Push Notification service (APNs). The sample doesn't implement push updates. To add them:

- Add the Push Notifications capability to your app. For more information, see [Capabilities](capabilities.md).
- In the Swift bridge, pass `pushType: .token` when you start the Live Activity, and observe the Live Activity's `pushTokenUpdates` sequence. Pass each token to your C# code, for example through a callback, and send it to your server.
- From your server, send ActivityKit push notifications to APNs with each token.
- If you update the Live Activity often, add the `NSSupportsLiveActivitiesFrequentUpdates` key to your app's `Info.plist` file, and set it to `true`.

For more information, see [Starting and updating Live Activities with ActivityKit push notifications](https://developer.apple.com/documentation/activitykit/starting-and-updating-live-activities-with-activitykit-push-notifications) on developer.apple.com. For information about push notifications in .NET MAUI apps, see [Push notifications](~/data-cloud/push-notifications.md).

## Troubleshoot

| Problem | Possible cause and solution |
| --- | --- |
| `Start` returns `false`. | Live Activities are turned off for the app, or the app's `Info.plist` file doesn't contain `NSSupportsLiveActivities`. On the device or simulator, check **Settings** > *your app* > **Live Activities**. Also check the console log for the `LA_Start error` message. |
| `Start` returns `true`, but no Live Activity appears. | The app bundle doesn't contain the widget extension, or the extension's minimum iOS version is higher than the iOS version you're running. Check the `PlugIns` folder of the app bundle, and the extension's minimum deployment version. The first time, the Live Activity might also take a few seconds to appear. |
| The app fails to install. | The extension's bundle identifier doesn't start with the app's bundle identifier followed by a period. Change the extension's bundle identifier in Xcode, and rebuild the extension. |
| The Live Activity appears on the simulator, but not on a device, or the reverse. | Simulator and device builds of the extension aren't interchangeable. Copy the right build of the extension to each `PlugIns` folder. |
| The Live Activity appears, but it's empty or doesn't update. | The attributes type in the widget extension doesn't match the type in the bridge, for example because it has a different name or different `ContentState` properties. To avoid this problem, define the attributes type once, in the Swift package, and import the package in the widget extension. |
| The build reports an undefined symbol, or the app throws `EntryPointNotFoundException`. | The xcframework isn't linked, or a C function name doesn't match. Check the `NativeReference` item and its condition, and make sure that each `EntryPoint` value matches the name in the `@_cdecl` attribute. |
| Several Live Activities appear. | Your app called `Start` more than once without calling `End`. The bridge only tracks the most recent Live Activity. End the current Live Activity before you start another one, as the sample's `Start` handler does. |

## See also

- [.NET MAUI Live Activity sample](https://github.com/dotnet/maui-samples/tree/main/11.0/PlatformIntegration/LiveActivityDemo)
- [ActivityKit](https://developer.apple.com/documentation/activitykit) on developer.apple.com
- [Human Interface Guidelines: Live Activities](https://developer.apple.com/design/human-interface-guidelines/live-activities) on developer.apple.com
- [Invoke platform code](~/platform-integration/invoke-platform-code.md)
- [Information property list](~/macios/info-plist.md)
