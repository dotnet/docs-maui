---
title: "XAML compilation"
description: ".NET MAUI XAML is compiled directly into intermediate language (IL) with the XAML compiler (XAMLC)."
ms.date: 12/08/2026
ai-usage: ai-assisted
---

# XAML Processing

::: moniker range="<=net-maui-10.0"

.NET Multi-platform App UI (.NET MAUI) XAML can be processed, and inflated into a tree of objects in different ways explained here. As of .NET 10, default inflation is runtime for debug builds, XamlC (XamlCompilation) for Release. We encourage you to try source generation and use it if it works for you. This will become the future in new projects, then in all projects, soon.

::: moniker-end

::: moniker range=">=net-maui-11.0"

.NET Multi-platform App UI (.NET MAUI) XAML can be processed, and inflated into a tree of objects in different ways explained here. Starting in .NET 11, XAML source generation is the default for Debug and Release builds.

::: moniker-end

## XAML Compilation

XAML is compiled directly into intermediate language (IL) with the XAML compiler (XAMLC). XAML compilation offers a number of benefits:

- It performs compile-time checking of XAML, notifying you of any errors.
- It removes some of the load and instantiation time for XAML elements.
- It helps to reduce the file size of the final assembly by no longer including .xaml files.

::: moniker range="<=net-maui-10.0"

XAML compilation is enabled by default in .NET MAUI apps. For apps built using the debug configuration, XAML compilation provides compile-time validation of XAML, but does not convert the XAML to IL in the assembly. Instead, XAML files are included as embedded resources in the app package, and evaluated at runtime. For apps built using the release configuration, XAML compilation provides compile-time validation of XAML, and converts the XAML to IL that's written to the assembly. However, XAML compilation behavior can be overridden in both configurations with the <xref:Microsoft.Maui.Controls.Xaml.XamlCompilationAttribute> class.

::: moniker-end

::: moniker range=">=net-maui-11.0"

Starting in .NET 11, XAML source generation is the default inflator instead of XAML compilation, and the `XamlC` and `Runtime` inflators are deprecated. For more information, see [Enable Source Generation, and per file settings](#enable-source-generation-and-per-file-settings).

::: moniker-end

> [!IMPORTANT]
> Compiled bindings can be enabled to improve data binding performance in .NET MAUI applications. For more information, see [Compiled Bindings](~/fundamentals/data-binding/compiled-bindings.md).

## XAML Runtime Inflation

XAML can be inflated at Runtime using reflection. It has advantages, like allowing Hot Reload scenario, shortening build times, allow the report of diagnostics to IDE. However typically this method should be avoided because it is also the slowest and syntax errors are only caught at runtime.

::: moniker range=">=net-maui-11.0"

Starting in .NET 11, the `Runtime` inflator is deprecated. For more information, see [Enable Source Generation, and per file settings](#enable-source-generation-and-per-file-settings).

::: moniker-end

## XAML Source Generation

Starting with .NET 10, XAML can be transformed into C# code at compilaiton time. It provides the following benefits:

- Consistency: same generated code used in Debug and Release
- Speed: inflation times on device are 10000% (100 times) faster in Debug, and 25% faster on Release. The volume of allocation is reduced in the same proportion
- Debug: you can see the generated code, you can break and debug it.

::: moniker range="<=net-maui-10.0"

This is the recommended way going further. It will be enabled by default in the future.

::: moniker-end

::: moniker range=">=net-maui-11.0"

Starting in .NET 11, XAML source generation is the default.

::: moniker-end

### Enable Source Generation, and per file settings

We no longer recommend using `[XamlCompilation]` attribute to enable or disable per file compilation.

::: moniker range="<=net-maui-10.0"

You can enable XAML source generation at the project level, by setting the `MauiXamlInflator` value to `SourceGen` in your csproj file as shown here:

```xml
<MauiXamlInflator>SourceGen</MauiXamlInflator>
```

This will use source generation for both Release and Debug configurations, for all files.

You can revert to the default per file (or use wildcards) or force another inflator

```xml
<ItemGroup>
    <MauiXaml Update="MyFile.xaml" Inflator="SourceGen" />        <!-- enable sourcegen on a single file. prefer setting it at project level -->
    <MauiXaml Update="Controls\**.xaml" Inflator="Default" />     <!-- revert to defaults for all XAML in Controls. as of .NET 10, default is XamlC for Release, Runtime for Debug -->
    <MauiXaml Update="Controls\**.xaml" Inflator="Runtime" />     <!-- force runtime inflation. if you have to do this, it probably indicates a bug in both XamlC and sourcegen, please report -->
</ItemGroup>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

Starting in .NET 11, XAML source generation is used for all XAML files in Debug and Release builds by default, so you don't need to set `MauiXamlInflator`. The `XamlC` and `Runtime` inflators are deprecated. If your project sets `MauiXamlInflator` to `XamlC` or `Runtime`, the build reports warning `MAUI1001`. Remove the property to use source generation.

You can still force another inflator for specific files, for example while you report a source generation issue:

```xml
<ItemGroup>
    <MauiXaml Update="Controls\**.xaml" Inflator="XamlC" />       <!-- force XAML compilation -->
    <MauiXaml Update="Controls\**.xaml" Inflator="Runtime" />     <!-- force runtime inflation. if you have to do this, it probably indicates a bug in sourcegen, please report -->
</ItemGroup>
```

::: moniker-end

There other metadata you can set to instruct xaml sourcegenerator

```xml
<ItemGroup>
    <MauiXaml Update="MyFile.xaml" Inflator="SourceGen" NoWarn="0612;0618" />   <!-- prevent the compiler to fail if the xaml use deprecated API -->
</ItemGroup>
```

:::moniker range=">=net-maui-11.0"

For short computed values and event actions, see [C# expressions in XAML](csharp-expressions.md). Expressions require the `SourceGen` inflator, which is the default in .NET 11.

### Inline C# with the `x:Code` directive

When XAML source generation is enabled, which is the default in .NET 11, you can use the `x:Code` directive to embed a small block of C# directly inside a XAML file. The XAML source generator extracts the code and emits it into the generated partial class for the page or view, so the inline members behave exactly as if they were declared in a code-behind file.

`x:Code` also requires `SourceGen` as the file's only XAML inflator. `SourceGen` is the default in .NET 11, so you only need to act if your project or file overrides the inflator.

`x:Code` is intended for short, view-local glue such as a single event handler or a private helper — it lets you keep that code next to the markup it serves without adding a separate code-behind partial. For anything larger, prefer a dedicated code-behind file.

> [!IMPORTANT]
> `x:Code` is a preview feature that requires .NET MAUI 11.0.20 or later. To use it, also set the `EnablePreviewFeatures` MSBuild property to `true` in your project file:
>
> ```xml
> <PropertyGroup>
>   <EnablePreviewFeatures>true</EnablePreviewFeatures>
> </PropertyGroup>
> ```
>
> In .NET MAUI 11.0.0 and 11.0.10, any `x:Code` block causes the XAML source generator to fail with error `MAUIG1001`. To fix the error, update to .NET MAUI 11.0.20 or later. For more information, see [GitHub issue #40328](https://github.com/dotnet/maui/issues/40328).

The `x:Code` element must be a direct child of the root element, and the root element must have an `x:Class` attribute. Wrap the code in a CDATA section so XAML doesn't try to parse it as markup:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="MyApp.MainPage">
    <x:Code>
        <![CDATA[
        using System.Diagnostics;

        void OnButtonClicked(object sender, EventArgs e)
        {
            Debug.WriteLine("Clicked from inline x:Code.");
        }
        ]]>
    </x:Code>

    <Button Text="Click me"
            Clicked="OnButtonClicked" />
</ContentPage>
```

`using` directives in an `x:Code` block are hoisted to the top of the generated file, while everything else is emitted as members of the page's partial class. The source generator reports the following diagnostics when you use `x:Code` incorrectly:

- `MAUIX2012` — the project doesn't set `EnablePreviewFeatures` to `true`.
- `MAUIX2015` — the `x:Code` element isn't a direct child of the root.
- `MAUIX2016` — the root element doesn't have an `x:Class` attribute.
- `MAUIX2023` — the file doesn't use `SourceGen` as its only XAML inflator.

You can declare any member in an `x:Code` block, including the constructor, so a page doesn't need a code-behind file. For an example, see the `x:Code` page in the [XAML fundamentals sample](/samples/dotnet/maui-samples/xaml-fundamentals).

:::moniker-end
