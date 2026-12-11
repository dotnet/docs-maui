---
title: "Meet Google Play code optimization requirements"
description: "Prepare .NET MAUI Android apps on .NET 10 and .NET 11 for Google Play DEX code optimization requirements and understand possible enforcement actions."
ms.date: 12/10/2026
ai-usage: ai-generated
---

# Meet Google Play code optimization requirements

Starting February 15, 2027, Google Play requires apps and games above specific DEX code sizes to meet [code optimization, shrinking, and obfuscation thresholds](https://support.google.com/googleplay/android-developer/answer/18852573#Dex). The requirements apply across all Android form factors.

> [!IMPORTANT]
> Google's requirements and enforcement guidance are in preview. Check the policy and your Play Console notices before release. Google Play has separate requirements for memory and bitmap usage.

## Determine whether your app is in scope

Use the DEX code size reported for your uploaded Android App Bundle (AAB) in Google Play Console's **App bundle explorer**. Don't use the total AAB size or the size of your managed .NET assemblies.

The requirement applies to apps with more than 10 MB of DEX code and games with more than 50 MB. Google uses the category in your Play Console store settings.

Each applicable metric must reach at least 25%. Google evaluates the scores that are available for the bundle. Optimization and shrinking scores aren't available for every build.

## Understand the consequences of noncompliance

Google's [product requirements enforcement guidance](https://support.google.com/googleplay/android-developer/answer/18948494) lists the following possible actions:

| Action | Effect |
|---|---|
| Play Console warnings | Google identifies the requirement your app doesn't meet. |
| Limited visibility | Google restricts discovery, but users can still access your store listing through a direct link. |
| Limited regions | Your app is available for download only in certain regions. In other regions, existing users can continue to use an installed app but no longer receive updates. |
| Update limits | Google limits how often you can submit updates for review. These limits can include production, store listings, open testing, and preregistration. |
| Paused acquisitions | New users temporarily can't install your app. |
| Rejection | A submitted app or update isn't published. If an update is rejected, the previously published version remains available. |
| Removal from Google Play | Your app and its previous versions are no longer available for download. |

Google can apply one or more actions. The guidance doesn't assign a specific action to a specific DEX score or promise that a warning always comes first. Google states that it sends an email with details of the action and instructions to address or appeal it.

## Choose settings for your .NET version

::: moniker range="<net-maui-10.0"

To use the R8 settings in this guide, upgrade to .NET 10 with .NET for Android 36.1.118 or later, or to .NET 11. Earlier versions don't support private-member obfuscation through `AndroidR8ObfuscationMode`.

::: moniker-end

::: moniker range=">=net-maui-10.0"

Enable R8 for Android Release builds. R8 processes the bytecode that goes into DEX files, including code from Java and Kotlin libraries. It doesn't process managed .NET assemblies, so managed trimming and ahead-of-time (AOT) compilation don't satisfy the DEX requirements.

### Stay on .NET 10

Use .NET for Android 36.1.118 or later. Run `dotnet workload list` in your project directory to check the Android workload version. Use the latest servicing release: [36.1.135](https://github.com/dotnet/android/releases/tag/36.1.135) includes a fix to preserve bound Java fields.

On .NET 10, the default obfuscation mode is `disabled`. Add this property group to your app's `.csproj` file to enable R8 and private-member obfuscation:

```xml
<PropertyGroup Condition="$(TargetFramework.Contains('-android')) and '$(Configuration)' == 'Release'">
  <AndroidLinkTool>r8</AndroidLinkTool>
  <AndroidR8ObfuscationMode>private-members</AndroidR8ObfuscationMode>
</PropertyGroup>
```

The condition limits the settings to Android Release builds in a multi-targeted .NET MAUI project.

Keep managed trimming enabled in Release builds on .NET 10. If you set `PublishTrimmed` to `false`, the build can report `XA4304` and R8 can remove Java types that managed bindings need.

### Use .NET 11

On .NET 11, enable R8 in your app's `.csproj` file:

```xml
<PropertyGroup Condition="$(TargetFramework.Contains('-android')) and '$(Configuration)' == 'Release'">
  <AndroidLinkTool>r8</AndroidLinkTool>
</PropertyGroup>
```

With R8 enabled, .NET 11 defaults to `private-members`. If your project or build pipeline sets `AndroidR8ObfuscationMode` to `disabled`, remove that override or change it to `private-members`.

If you set `PublishTrimmed` to `false`, use [.NET for Android 37.2.65](https://github.com/dotnet/android/releases/tag/37.2.65) or later to generate the required keep rules without managed trimming.

### Preserve Java interoperability

The `private-members` mode preserves Java class and interface names and public and protected member names for Java Native Interface (JNI) interoperability. R8 can rename private and package-private Java members and optimize Java code. Generated keep rules also preserve bound Java fields accessed from managed code.

Test Java libraries that use reflection or find members by name. If a library needs a specific name to remain unchanged, supply a targeted keep rule through a [`ProguardConfiguration` build item](/dotnet/android/building-apps/build-items#proguardconfiguration). With `AndroidLinkTool` set to `r8`, don't set `EnableProguard`.

Use `disabled` only if you need the earlier R8 behavior: it still shrinks unused code but turns off optimization and obfuscation in the default configuration.

For property details, see [`AndroidLinkTool`](/dotnet/android/building-apps/build-properties#androidlinktool) and [`AndroidR8ObfuscationMode`](/dotnet/android/building-apps/build-properties#androidr8obfuscationmode).

::: moniker-end

## Verify the bundle before release

Enabling R8 and private-member obfuscation doesn't guarantee that your app meets Google's thresholds. Keep rules and dependencies affect the amount of code available for optimization, shrinking, and obfuscation.

1. Publish and sign an Android Release AAB with the same settings and pipeline you use for distribution. For instructions, see [Publish using the command line](publish-cli.md) or [Publish for Google Play distribution](publish-google-play.md).
1. Test the Release app on Android devices. Exercise startup and features that use Java libraries, reflection, or bindings.
1. Upload the signed AAB to Google Play Console, then select that version in **App bundle explorer**.
1. Check its DEX code size to determine whether the size threshold applies.
1. If your app is in scope, confirm that each available optimization, shrinking, and obfuscation metric is at least 25%.
1. Resolve any Play Console notices before you release the bundle.

A 25% shrinking score measures the code eligible for shrinking, not a 25% reduction in bundle size.

## Address scores below the thresholds

Check the uploaded bundle's build settings and look for broad keep rules in your app or its libraries. Narrow app-specific rules without removing rules that JNI or reflection needs. Update dependencies or report broad library rules to the maintainer. Rebuild, test the affected features, and check the new bundle in Play Console.

Google recommends the [R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer) to identify keep rules that limit scores. Its documentation includes Android Gradle Plugin commands; those commands don't apply directly to a .NET MAUI project.

Google allows other tools if they meet the thresholds.
