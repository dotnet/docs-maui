---
title: "Use .NET code from Swift and Objective-C apps"
description: Learn how to build a .NET library for iOS, tvOS, Mac Catalyst, or macOS as a native framework (a native host) that Swift and Objective-C apps in Xcode can use.
ms.date: 12/14/2026
ai-usage: ai-assisted
no-loc: [ "xcframework", "NativeAOT", "Embed & Sign", "Do Not Embed" ]
---

# Use .NET code from Swift and Objective-C apps

A *native host* is a .NET library for iOS, tvOS, Mac Catalyst, or macOS that's built as a native Apple framework (`.framework`) or XCFramework (`.xcframework`). Swift and Objective-C apps in Xcode can link the framework and call your C# code without using .NET directly.

The framework is self-contained: it contains your compiled C# code, the code from any referenced projects and NuGet packages, and the .NET runtime. Your code is compiled ahead of time to native code with NativeAOT, so you don't need to install or ship anything else.

The framework exposes two kinds of API to Swift and Objective-C:

- Public static C# methods with the `[UnmanagedCallersOnly]` attribute become C functions.
- Public C# classes that derive from `NSObject` become Objective-C classes.

Use a native host when you want to:

- Ship existing C# code as a native SDK that other developers use from Swift or Objective-C.
- Add .NET code to an existing Swift or Objective-C app, or to an app extension (for example a widget) created in Xcode.

> [!NOTE]
> Native hosts require .NET 12 and are in preview. Names, defaults, and behavior might change before the final release.

.NET for Android has a similar feature with matching names (`AndroidNativeHost` and `BuildAndroidNativeHost`). For more information, see [dotnet/android#13787](https://github.com/dotnet/android/issues/13787).

For a complete example, see the [native host sample](https://github.com/dotnet/macios-samples) in the dotnet/macios-samples repository.
<!-- TODO: link directly to the native host sample once it's merged. -->

## Requirements and limitations

- You must build on a Mac. Building remotely from Windows isn't supported.
- The framework is always built with NativeAOT. Mono and CoreCLR aren't supported, and your code must be compatible with trimming and NativeAOT. For more information, see [Native AOT deployment on iOS and Mac Catalyst](../deployment/nativeaot.md).
- Only the `trimmable-static` registrar is supported. This is the default registrar for NativeAOT, so you don't need to set it.
- The output is always a dynamic framework or XCFramework. Static libraries and static frameworks aren't supported.
- The C# project must be a library project. It can't be an app extension project, but apps and app extensions that you create in Xcode can use the framework.
- A process can load only one .NET runtime. An app can't use two native hosts, or combine a native host with other .NET code built with the .NET for iOS, tvOS, Mac Catalyst, or macOS SDKs.
- Managed debugging isn't supported, because the code is compiled with NativeAOT. You can debug the native code in Xcode.
- There's no Xcode build integration yet. Build the framework with the .NET CLI, and then add the prebuilt framework to your Xcode project.
- Release isn't the default configuration yet. Pass `-c Release` when you build the framework you ship.

## Create the project

Start from a class library project for the platform you want to target, and set the `AppleNativeHost` property to `true`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net12.0-ios</TargetFramework>
    <OutputType>Library</OutputType>
    <AppleNativeHost>true</AppleNativeHost>
    <ApplicationId>com.example.mylibrary</ApplicationId>
    <SupportedOSPlatformVersion>16.0</SupportedOSPlatformVersion>
    <Nullable>enable</Nullable>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>
</Project>
```

Use `net12.0-tvos`, `net12.0-maccatalyst`, or `net12.0-macos` for the other platforms. To build one XCFramework for several platforms, see [Build for several platforms](#build-for-several-platforms).

The properties do the following:

- `ApplicationId` is required. It becomes the framework's bundle identifier (`CFBundleIdentifier`).
- `SupportedOSPlatformVersion` sets the oldest OS version the framework supports. Set it: if you don't, it defaults to the newest OS version the SDK supports, and apps that support older OS versions can't use the framework.
- `Nullable` makes the generated Objective-C header use the nullability of your C# code. Without it, Swift sees every object as optional.
- `GenerateDocumentationFile` copies the `<summary>` of your XML documentation comments into the generated header.
- `AllowUnsafeBlocks` is only needed if your exported methods use pointers or function pointers.

You can create the project with `dotnet new ioslib` (or `tvoslib`, `maccatalystlib`, or `macoslib`), and then add the properties above.

## Build the framework

Run the `BuildAppleNativeHost` target:

```dotnetcli
dotnet build -t:BuildAppleNativeHost -c Release
```

The normal `Build` and `Publish` targets only build the managed assembly, not the framework.

By default, the target builds for the following runtime identifiers and combines them into an XCFramework:

| Platform     | Runtime identifiers                 | XCFramework slices                   |
|--------------|-------------------------------------|--------------------------------------|
| iOS          | `ios-arm64;iossimulator-arm64`      | `ios-arm64`, `ios-arm64-simulator`   |
| tvOS         | `tvos-arm64;tvossimulator-arm64`    | `tvos-arm64`, `tvos-arm64-simulator` |
| Mac Catalyst | `maccatalyst-arm64;maccatalyst-x64` | `ios-arm64_x86_64-maccatalyst`       |
| macOS        | `osx-arm64;osx-x64`                 | `macos-arm64_x86_64`                 |

The result is in the output directory, for example `bin/Release/net12.0-ios/MyLibrary.xcframework`. It includes the debug symbols (`.dSYM`) for each slice.

The build also writes a `host-manifest.json` file in the same directory. It describes the framework for tools: the module name, the bundle identifier, the runtime (`NativeAOT`), and for each platform the Apple SDK version, the minimum OS version, and the runtime identifiers. It also lists the files the app must embed:

```json
{
  "formatVersion": 1,
  "moduleName": "MyLibrary",
  "bundleIdentifier": "com.example.mylibrary",
  "runtime": "NativeAOT",
  "abiVersion": 1,
  "platforms": [
    {
      "platform": "iOS",
      "sdkVersion": "27.2",
      "minimumOSVersion": "16.0",
      "runtimeIdentifiers": [ "ios-arm64", "iossimulator-arm64" ]
    }
  ],
  "filesToEmbed": [ "MyLibrary.xcframework" ]
}
```

To build for other runtime identifiers, set `RuntimeIdentifiers`. For example, to add x64 simulators:

```dotnetcli
dotnet build -t:BuildAppleNativeHost -c Release -p:RuntimeIdentifiers="ios-arm64;iossimulator-arm64;iossimulator-x64"
```

To build a plain `.framework` for a single runtime identifier, set `RuntimeIdentifier`. This is faster and useful during development:

```dotnetcli
dotnet build -t:BuildAppleNativeHost -c Release -p:RuntimeIdentifier=iossimulator-arm64
```

The framework and its `.dSYM` are then in a subdirectory named after the runtime identifier, for example `bin/Release/net12.0-ios/iossimulator-arm64/MyLibrary.framework`, together with `host-manifest.json`.

### Build for several platforms

To build one XCFramework that supports several platforms, set `TargetFrameworks` instead of `TargetFramework`:

```xml
<PropertyGroup>
  <TargetFrameworks>net12.0-ios;net12.0-maccatalyst;net12.0-macos</TargetFrameworks>
  <OutputType>Library</OutputType>
  <AppleNativeHost>true</AppleNativeHost>
  <ApplicationId>com.example.mylibrary</ApplicationId>
  <SupportedOSPlatformVersion Condition="'$(TargetPlatformIdentifier)' == 'ios'">16.0</SupportedOSPlatformVersion>
  <SupportedOSPlatformVersion Condition="'$(TargetPlatformIdentifier)' == 'maccatalyst'">16.0</SupportedOSPlatformVersion>
  <SupportedOSPlatformVersion Condition="'$(TargetPlatformIdentifier)' == 'macos'">13.0</SupportedOSPlatformVersion>
</PropertyGroup>
```

When you build without `-f`, the target builds every Apple platform target framework, and puts all the slices in a single XCFramework in `bin/Release/MyLibrary.xcframework` (without a target framework subdirectory). Other target frameworks, such as `net12.0-android`, are ignored. To build for one platform only, pass the target framework:

```dotnetcli
dotnet build -t:BuildAppleNativeHost -c Release -f net12.0-ios
```

### Build properties

The following MSBuild properties customize the output:

| Property                           | Default                                                                                                                                                                      | Description                                                                                                                                          |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `AppleNativeHost`                  | `false`                                                                                                                                                                      | Set to `true` to build the project as a native host.                                                                                                 |
| `AppleNativeHostModuleName`        | `AssemblyName`, with characters that aren't valid in a C identifier replaced with `_`                                                                                        | The name of the framework, its binary, its umbrella header, and its Clang and Swift module.                                                          |
| `AppleNativeHostOutputPath`        | `bin/<configuration>/<target framework>/`, with a `<runtime identifier>/` subdirectory for a single runtime identifier, or `bin/<configuration>/` for a multi-targeted build | The directory where the framework or XCFramework, and `host-manifest.json`, are created.                                                             |
| `AppleNativeHostCreateXcFramework` | `true` when building for more than one runtime identifier, otherwise `false`                                                                                                 | Whether to create an XCFramework or a framework. A framework can only contain a single platform variant (for example only device or only simulator). |

The build signs the framework with the signing identity in the `CodesignKey` property. If `CodesignKey` isn't set, the framework is signed ad hoc. Xcode signs the framework again when the app embeds it.

The target also adds the framework or XCFramework to the `ApplicationArtifact` item group, so tools can find it with the `GetApplicationArtifacts` target. The `PlatformName` metadata lists the platforms in it, separated by semicolons.

For more information, see [Build targets](/dotnet/ios/building-apps/build-targets#buildapplenativehost) and [Build properties](/dotnet/ios/building-apps/build-properties#applenativehost).

### Framework layout

On iOS and tvOS, the framework has a flat layout:

```text
MyLibrary.framework/
  MyLibrary                     # the binary
  Info.plist
  PrivacyInfo.xcprivacy
  Headers/
    MyLibrary.h                 # the generated umbrella header
    dotnet_host.h               # the API to start .NET
  Modules/
    module.modulemap
    MyLibrary.swiftmodule/      # the Swift API to start .NET
  ...                           # your resources
```

On macOS and Mac Catalyst, the framework uses the versioned layout, with the binary in `Versions/A`, and `Info.plist`, `PrivacyInfo.xcprivacy`, and your resources in `Versions/A/Resources`.

## Expose functions and classes

Only public API in your project and in projects it references (with `ProjectReference`) is exposed. API in NuGet packages isn't exposed, but your code can use it.

### C functions

Public static methods with the `[UnmanagedCallersOnly]` attribute and an `EntryPoint` become C functions with that name. The declaring type must be public too. Nested types work if every containing type is public:

```csharp
using System.Runtime.InteropServices;

namespace MyLibrary;

public static class Exports {
    /// <summary>Adds two numbers.</summary>
    [UnmanagedCallersOnly (EntryPoint = "mylib_add")]
    public static int Add (int a, int b)
    {
        return a + b;
    }
}
```

The generated header, `MyLibrary.h`, declares the function:

```c
/// Adds two numbers.
int32_t mylib_add (int32_t a, int32_t b);
```

The `EntryPoint` value is a global C symbol, so use a prefix that's unlikely to clash with other code in the app. Methods that aren't public still work inside your library (for example as callbacks you pass to native code), but they aren't exported.

`[UnmanagedCallersOnly]` methods can only use blittable types. The header maps them like this:

| C#                                   | C                                                                                                                      |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| `sbyte`, `short`, `int`, `long`      | `int8_t`, `int16_t`, `int32_t`, `int64_t`                                                                              |
| `byte`, `ushort`, `uint`, `ulong`    | `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`                                                                          |
| `float`, `double`                    | `float`, `double`                                                                                                      |
| `IntPtr`, `nint`                     | `void * _Nullable`                                                                                                     |
| `UIntPtr`, `nuint`                   | `uintptr_t`                                                                                                            |
| `T*`                                 | `T * _Nullable` (with `T` mapped), or `const T * _Nullable` for parameters with the `[In]` attribute                   |
| `delegate* unmanaged<...>`           | A function pointer `typedef` named after the method and the parameter, for example `MyLibrary_InvokeCallback_callback` |
| An enum                              | A `CF_ENUM` with the values, for example `MyLibrary_Color` and `MyLibrary_Color_Red`                                   |
| An enum with the `[Flags]` attribute | A `CF_OPTIONS` with the values                                                                                         |
| A struct with sequential layout      | A C `struct` with the same fields, for example `MyLibrary_Point`                                                       |
| `void` (return type)                 | `void`                                                                                                                 |

`nint` and `IntPtr` are the same type in compiled code, so both map to `void *`. Use `long` if you want an integer type in C.

Pointers are always nullable. Swift imports `CF_ENUM` types as Swift enums, and `CF_OPTIONS` types as option sets. Swift removes the type name prefix from the members and makes the first letter lowercase, so the C# member `Color.Red` becomes `.red` in Swift.

Struct and enum names are prefixed with the module name and an underscore. Nested type names are joined with underscores.

If the project has `GenerateDocumentationFile` set to `true`, the `<summary>` of the XML documentation comments for functions, structs, enums, and their members is copied into the header.

If a method uses a type that can't be represented in C (for example a struct with explicit layout), the method is still exported, but it's left out of the header, and the build shows warning MT2581.

### Strings and memory

`[UnmanagedCallersOnly]` methods can't take or return `string`. Pass UTF-8 strings as pointers instead. To return a string or other memory to native code, allocate it with `Marshal.StringToCoTaskMemUTF8`, `Marshal.AllocCoTaskMem`, or `NativeMemory.Alloc`:

```csharp
[UnmanagedCallersOnly (EntryPoint = "mylib_greet")]
public static IntPtr Greet (IntPtr name)
{
    var str = Marshal.PtrToStringUTF8 (name);
    return Marshal.StringToCoTaskMemUTF8 ($"Hello, {str}!");
}
```

The caller must free the returned memory with `dotnet_host_free`:

```objc
char *greeting = (char *) mylib_greet ((void *) "World");
NSLog (@"%s", greeting);
dotnet_host_free (greeting);
```

```swift
let result = "World".withCString { mylib_greet (UnsafeMutableRawPointer (mutating: $0)) }
if let result {
    let greeting = String (cString: result.assumingMemoryBound (to: CChar.self))
    dotnet_host_free (result)
    print (greeting)
}
```

If your API passes many strings, expose an `NSObject` subclass instead. Objective-C classes use `NSString`, and .NET converts it for you.

### Objective-C classes

Public classes that derive from `NSObject` become Objective-C classes. Use the `[Register]` attribute to choose the Objective-C name, and `[Export]` to expose methods and properties:

```csharp
using Foundation;

namespace MyLibrary;

/// <summary>Greets people.</summary>
[Register ("MLGreeter")]
public class Greeter : NSObject {
    /// <summary>Returns a greeting.</summary>
    [Export ("greet:")]
    public string Greet (string name)
    {
        return $"Hello, {name}!";
    }

    [Export ("greetOrNull:")]
    public string? GreetOrNull (string? name)
    {
        return name is null ? null : Greet (name);
    }

    [Export ("count")]
    public nint Count { get; set; }

    [Export ("names")]
    public string [] Names { get; set; } = [];
}
```

The generated header declares the class:

```objc
NS_ASSUME_NONNULL_BEGIN

/// Greets people.
__attribute__((objc_subclassing_restricted))
@interface MLGreeter : NSObject
@property (nonatomic, assign) NSInteger count;
@property (nonatomic, strong) NSArray<NSString *> * names;
/// Returns a greeting.
-(NSString *)greet:(NSString *)name;
-(NSString * _Nullable)greetOrNull:(NSString * _Nullable)name;
-(instancetype) init;
@end

NS_ASSUME_NONNULL_END
```

The header only declares the members you declare in C#, with the same parameter names. The types follow the existing rules for Objective-C classes in .NET: for example `nint` and `nuint` become `NSInteger` and `NSUInteger`, `string` becomes `NSString`, and arrays become typed `NSArray`s.

Nullability comes from the nullable annotations in your C# code. In code without nullable annotations (without `#nullable enable` or `<Nullable>enable</Nullable>`), every object is nullable, so Swift sees optionals.

Objective-C class names are global in a process, so use a prefix (like `MLGreeter` above) that doesn't clash with classes in the app.

Exposed classes can't be subclassed from Swift or Objective-C. Code that subclasses them fails to compile.

Public `NSObject` subclasses in referenced projects are exposed too. The header imports the system frameworks that the declarations need.

### Exceptions

An unhandled exception that escapes an `[UnmanagedCallersOnly]` method crashes the process. Catch all exceptions in these methods, and report errors to the caller in another way, for example with a return code.

## Use the framework from Xcode

1. Drag the `.xcframework` (or `.framework`) into your Xcode project.
1. In the app target's **General** tab, under **Frameworks, Libraries, and Embedded Content**, set the framework to **Embed & Sign**.
1. Start .NET when the app launches, as described in the next sections.

### Start .NET

Before you call any exported function, or use any exported class, call `dotnet_host_initialize` (or `DotNetHost.initialize` in Swift) to start .NET:

- Call it on the main thread. On any other thread, the call fails and .NET doesn't start.
- Call it once. Calling it again after a successful start does nothing. If the start failed, calling it again returns the same error. You can't retry a failed start.
- Don't use anything else from the framework until the call succeeds. The framework doesn't check for this, and the app most likely crashes.

After .NET has started, you can call exported functions and use exported classes from any thread. .NET keeps running until the process exits. You can't stop it.

#### Swift

Import the framework's module, and call `DotNetHost.initialize ()`. It's isolated to the main actor (`@MainActor`), and throws a `DotNetHostError` if .NET can't be started:

```swift
import SwiftUI
import MyLibrary

@main
struct MyApp: App {
    init () {
        do {
            try DotNetHost.initialize ()
        } catch {
            fatalError ("Failed to start .NET: \(error)")
        }
    }

    var body: some Scene {
        WindowGroup {
            Text ("1 + 2 = \(mylib_add (1, 2))")
            Text (MLGreeter ().greet ("Swift"))
        }
    }
}
```

`DotNetHostError` has a `status` property with the status code, and a `message` property with a description of the failure. `DotNetHost.isInitialized` returns whether .NET has started, and `DotNetHost.lastError` returns a description of the last failure. Swift code can't call the C functions to start .NET (`dotnet_host_initialize` and the related functions); use `DotNetHost` instead.

`App.init` and the methods of an app delegate already run on the main actor. Top-level code in a `main.swift` file doesn't, so wrap the call in `MainActor.assumeIsolated`:

```swift
import MyLibrary

MainActor.assumeIsolated {
    do {
        try DotNetHost.initialize ()
    } catch {
        fatalError ("Failed to start .NET: \(error)")
    }
}
```

#### Objective-C

Import the framework's umbrella header, and call `dotnet_host_initialize_default`, which returns a status code:

```objc
#import <MyLibrary/MyLibrary.h>

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    DotNetHostStatus status = dotnet_host_initialize_default ();
    if (status != DotNetHostStatusSuccess) {
        NSLog (@"Failed to start .NET: %s", dotnet_host_get_last_error ());
        return NO;
    }

    NSLog (@"1 + 2 = %i", mylib_add (1, 2));
    MLGreeter *greeter = [[MLGreeter alloc] init];
    NSLog (@"%@", [greeter greet: @"Objective-C"]);
    return YES;
}
```

`dotnet_host_initialize_default ()` is the same as `dotnet_host_initialize (DOTNET_HOST_ABI_VERSION, NULL)`. The API to start .NET is declared in `dotnet_host.h`, which the umbrella header includes:

| Function                         | Description                                                                           |
|----------------------------------|---------------------------------------------------------------------------------------|
| `dotnet_host_initialize_default` | Starts .NET. Returns a `DotNetHostStatus`.                                            |
| `dotnet_host_initialize`         | Starts .NET. Pass `DOTNET_HOST_ABI_VERSION` and `NULL`.                               |
| `dotnet_host_is_initialized`     | Returns `true` if .NET has started.                                                   |
| `dotnet_host_get_last_error`     | Returns a description of the last failure, or `NULL`. Don't free the returned string. |
| `dotnet_host_free`               | Frees memory that .NET code returned to native code.                                  |

`dotnet_host_initialize` returns one of these status codes:

| Status                                 | Meaning                                                                                                    |
|----------------------------------------|------------------------------------------------------------------------------------------------------------|
| `DotNetHostStatusSuccess`              | .NET started, or had already started.                                                                      |
| `DotNetHostStatusAlreadyInitializing`  | .NET is already being started.                                                                             |
| `DotNetHostStatusNotMainThread`        | The function wasn't called on the main thread.                                                             |
| `DotNetHostStatusRuntimeConflict`      | Another .NET runtime is already loaded in the process.                                                     |
| `DotNetHostStatusAbiMismatch`          | The ABI version isn't supported by this framework.                                                         |
| `DotNetHostStatusPayloadNotFound`      | The payload path wasn't `NULL`.                                                                            |
| `DotNetHostStatusInitializationFailed` | Managed code threw an exception while .NET was starting. `dotnet_host_get_last_error` returns the details. |

### Use the framework from an app extension

The framework is safe to use from app extensions that you create in Xcode, such as widgets, share extensions, or App Intents extensions:

1. Embed the framework in the containing app, as described earlier.
1. Add the framework to the extension target too, and set it to **Do Not Embed**. The extension loads the copy in the app.
1. Call `DotNetHost.initialize ()` (or `dotnet_host_initialize_default ()`) when the extension starts, before you use the framework.

The app and each extension run in separate processes, so each one starts its own copy of .NET. Extensions have tight memory limits, so monitor your extension's memory use.

Don't call APIs that app extensions can't use, such as `UIApplication.SharedApplication`. The build doesn't check for this.

## Resources, Info.plist, and privacy manifest

### Resources

Resources in the project, such as `BundleResource` items, are copied into the framework. `NSBundle.MainBundle` returns the bundle of the app (or extension) that uses the framework, so load your resources from the framework's bundle instead:

```csharp
var bundle = NSBundle.FromClass (new Class (typeof (Greeter)));
var path = bundle.PathForResource ("MyResource", "txt");
```

`Greeter` can be any `NSObject` subclass in your project. Use the same bundle with APIs that load other kinds of resources, for example `UIImage.FromBundle (name, bundle, null)` or `UIStoryboard.FromName (name, bundle)`.

### Info.plist

The framework gets its own `Info.plist`, with the bundle identifier from `ApplicationId`, the version from `ApplicationDisplayVersion` and `ApplicationVersion`, and the minimum OS version from `SupportedOSPlatformVersion` (which defaults to the newest OS version, so set it).

Keys that only apply to apps, such as usage descriptions (`NSCameraUsageDescription` and similar), background modes, and App Transport Security settings, have no effect in a framework. If your code needs them, the app's `Info.plist` must contain them. The same applies to entitlements: a framework can't have any, so the app must have the entitlements your code needs. Document these requirements for the developers who use your framework.

### Privacy manifest

The framework includes a privacy manifest (`PrivacyInfo.xcprivacy`), which declares why .NET uses Apple's required reason APIs. If your code collects data or uses other required reason APIs, add a `PrivacyInfo.xcprivacy` file to the project. The build merges it with the default one: the reasons for the accessed APIs are combined, and your values win for all other keys. For more information, see [Apple privacy manifest](../ios/privacy-manifest.md).

## Native dependencies

If your project references native libraries or frameworks (directly, or through a binding project or NuGet package):

- Static libraries and static frameworks are linked into the native host framework. You don't need to do anything else.
- Dynamic libraries and dynamic frameworks aren't included in the native host framework. The app must embed them in addition to the native host framework. The build lists them in a message:

  > The native host depends on the following frameworks or dynamic libraries, which aren't included in the native host. The app using the native host must embed them: ...

## Troubleshooting

### Build errors and warnings

| Code   | Message                                                                                                                                                               | Solution                                                                                                       |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| MT7284 | The 'BuildAppleNativeHost' target requires the 'AppleNativeHost' property to be set to 'true' in the project file.                                                    | Add `<AppleNativeHost>true</AppleNativeHost>` to the project file.                                             |
| MT7285 | A native host can only be built from a library project, but the project's OutputType is '...'.                                                                        | Set `OutputType` to `Library`.                                                                                 |
| MT7286 | A native host can't be built from an app extension project.                                                                                                           | Remove the `IsAppExtension` property, and use the framework from an app extension created in Xcode.            |
| MT7287 | A native host can only be built on a Mac.                                                                                                                             | Build on a Mac, not remotely from Windows.                                                                     |
| MT7288 | A native host can only be built with NativeAOT.                                                                                                                       | Don't set `PublishAot` to `false`, and don't set `UseMonoRuntime` to `true`.                                   |
| MT7289 | A native host can only be built with the 'trimmable-static' registrar.                                                                                                | Remove the `Registrar` property, or set it to `trimmable-static`.                                              |
| MT7290 | A native host for more than one platform variant (for instance device and simulator) must be created as an xcframework.                                               | Don't set `AppleNativeHostCreateXcFramework` to `false`, or build for a single runtime identifier.             |
| MT7292 | Could not load the privacy manifest '...'.                                                                                                                            | Make sure the project's `PrivacyInfo.xcprivacy` is a valid property list.                                      |
| MT7293 | None of the target frameworks ('...') is an Apple platform target framework, so a native host can't be built.                                                         | Add an Apple platform target framework, such as `net12.0-ios`, to `TargetFrameworks`.                          |
| MT2581 | The method '...' is exported from the native host framework, but it's not declared in the framework's header, because the type '...' can't be used from C. (Warning.) | Change the method to only use types that can be represented in C, or declare the function yourself in the app. |
| MT2582 | The entry point '...' is used by both '...' and '...'. Only '...' is exported from the native host framework. (Warning.)                                              | Give each method a unique `EntryPoint`.                                                                        |

If the bundle identifier is missing, the build fails with "A bundle identifier is required." Set the `ApplicationId` property.

For more information about these errors and warnings, see the [error reference](https://github.com/dotnet/macios/blob/main/docs/website/mtouch-errors.md#MT7284).

### The app crashes when it calls into the framework

Make sure the app calls `DotNetHost.initialize ()` (or `dotnet_host_initialize_default ()`), and that it succeeds, before it uses anything else from the framework.

If the crash is in your C# code, check for unhandled exceptions in `[UnmanagedCallersOnly]` methods. Use the `.dSYM` that's created with the framework to symbolicate crash reports: native stack frames for C# code show the method names.

### DotNetHostStatusRuntimeConflict when .NET starts

Another .NET runtime is already loaded in the process. This happens when the app uses two native host frameworks, or a native host with another framework or library built with .NET. An app can use only one .NET runtime.

### DotNetHostStatusInitializationFailed when .NET starts

Managed code threw an exception while .NET was starting, for example in a static constructor. Call `dotnet_host_get_last_error ()` (or read `DotNetHostError.message` in Swift) to get the exception's details.

### DotNetHostStatusNotMainThread when .NET starts

Call `DotNetHost.initialize ()` or `dotnet_host_initialize_default ()` on the main thread, for example in the `init` of your SwiftUI `App`, or in `application:didFinishLaunchingWithOptions:`.

### Resources aren't found

Load resources from the framework's bundle, not from `NSBundle.MainBundle`. For more information, see [Resources](#resources).

### Xcode can't find the module or a function

- Make sure the framework is added to the target under **Frameworks, Libraries, and Embedded Content**.
- Make sure the XCFramework has a slice for the platform and architecture you're building for. For example, the default iOS XCFramework doesn't include x64 simulators.
- Make sure the app's deployment target isn't older than the framework's minimum OS version. The minimum OS version is the `SupportedOSPlatformVersion` property, which defaults to the newest OS version. It's also listed in `host-manifest.json`.
- Check the generated header (`Headers/MyLibrary.h` in the framework) to see what's exported. Only public methods in public types are exported, and the build shows a warning for exported methods that aren't in the header.

## See also

- [Build targets](/dotnet/ios/building-apps/build-targets#buildapplenativehost)
- [Build properties](/dotnet/ios/building-apps/build-properties#applenativehost)
- [Native AOT deployment on iOS and Mac Catalyst](../deployment/nativeaot.md)
- [Apple privacy manifest](../ios/privacy-manifest.md)
