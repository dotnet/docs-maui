---
title: "Material 3"
description: "Learn how to enable Material 3 design on Android in .NET MAUI apps by setting the UseMaterial3 build property to apply modern Material Design theming and components."
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Material 3

Material 3 (also known as Material You) is the latest evolution of Google's Material Design system, offering a more personalized and adaptive user interface. In .NET Multi-platform App UI (.NET MAUI), Material 3 design is available on the Android platform but is not enabled by default.

## Overview

Material 3 introduces several improvements over Material 2, including:

- Dynamic color schemes that adapt to user preferences and system themes
- Updated component designs with refined shapes and elevations
- More flexible customization options

Without enabling Material 3, your .NET MAUI Android app will continue to use Material 2 styles, which may not provide the latest design patterns and user experience enhancements.

## Enable Material 3

To enable Material 3 design on Android, set the `UseMaterial3` build property to `true` in your project file (.csproj).

Add the following property to a `<PropertyGroup>` in your project file:

```xml
<PropertyGroup>
  <UseMaterial3>true</UseMaterial3>
</PropertyGroup>
```

### Full example

The following example shows a complete project file with the `UseMaterial3` property enabled:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFrameworks>net10.0-android;net10.0-ios;net10.0-maccatalyst</TargetFrameworks>
    <TargetFrameworks Condition="$([MSBuild]::IsOSPlatform('windows'))">$(TargetFrameworks);net10.0-windows10.0.19041.0</TargetFrameworks>
    
    <OutputType>Exe</OutputType>
    <RootNamespace>MyMauiApp</RootNamespace>
    <UseMaui>true</UseMaui>
    <SingleProject>true</SingleProject>
    <ImplicitUsings>enable</ImplicitUsings>
    
    <!-- Enable Material 3 design on Android -->
    <UseMaterial3>true</UseMaterial3>
    
    <!-- Display name -->
    <ApplicationTitle>MyMauiApp</ApplicationTitle>
    
    <!-- App Identifier -->
    <ApplicationId>com.companyname.mymauiapp</ApplicationId>
    
    <!-- Versions -->
    <ApplicationDisplayVersion>1.0</ApplicationDisplayVersion>
    <ApplicationVersion>1</ApplicationVersion>
    
    <SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">15.0</SupportedOSPlatformVersion>
    <SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'maccatalyst'">15.0</SupportedOSPlatformVersion>
    <SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">21.0</SupportedOSPlatformVersion>
    <SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'windows'">10.0.17763.0</SupportedOSPlatformVersion>
    <TargetPlatformMinVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'windows'">10.0.17763.0</TargetPlatformMinVersion>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.Maui.Controls" Version="$(MauiVersion)" />
  </ItemGroup>

</Project>
```

## Platform availability

The `UseMaterial3` build property is specific to the Android platform. It has no effect on other platforms such as iOS, macOS, or Windows. On these platforms, .NET MAUI apps use the native design systems and controls specific to each platform.

> [!NOTE]
> Material 3 styling only applies on Android when `UseMaterial3` is set to `true`. Controls on iOS, macOS, and Windows are unaffected.

### Entry

The [Entry](controls/entry.md) control on Android is rendered using Material 3's `TextInputLayout` with an outlined text field when the feature is enabled. The following visual changes apply:

- **Outlined text field**: The entry renders as an outlined box with a visible border, replacing the legacy underline-only `EditText` styling, conforming to the [Material 3 text field specification](https://m3.material.io/components/text-fields/specs).

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/entry.png" alt-text="Screenshot of an Entry with Material 2 styling on Android, showing a standard underline text field." lightbox="media/material2/entry.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/entry.png" alt-text="Screenshot of an Entry with Material 3 styling on Android, showing an outlined text field with floating label." lightbox="media/material3/entry.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android controls, see [TextInputLayout](https://developer.android.com/reference/com/google/android/material/textfield/TextInputLayout) and [TextInputEditText](https://developer.android.com/reference/com/google/android/material/textfield/TextInputEditText).

### Editor

The [Editor](controls/editor.md) control on Android uses the Material 3 text field when the feature is enabled.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/editor.png" alt-text="Screenshot of an Editor with Material 2 styling on Android." lightbox="media/material2/editor.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/editor.png" alt-text="Screenshot of an Editor with Material 3 styling on Android, showing modern text field design with updated Material 3 color roles and focus states." lightbox="media/material3/editor.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android control, see [TextInputEditText](https://developer.android.com/reference/com/google/android/material/textfield/TextInputEditText).

### SearchBar

The [SearchBar](controls/searchbar.md) control on Android uses a Material 3-styled inline text input field. The field includes a leading search icon and a trailing clear button that appears whenever the field contains text. The search field uses Material 3 color tokens that adapt to light and dark themes.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/search-bar.png" alt-text="Screenshot of a SearchBar with Material 2 styling on Android." lightbox="media/material2/search-bar.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/search-bar.png" alt-text="Screenshot of a SearchBar with Material 3 styling on Android, showing a Material 3 filled text field with a leading search icon and trailing clear button." lightbox="media/material3/search-bar.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android component, see [SearchBar](https://developer.android.com/reference/com/google/android/material/search/SearchBar).

### RadioButton

The [RadioButton](controls/radiobutton.md) control on Android automatically adopts Material 3 styling when the feature is enabled.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/radio-button.png" alt-text="Screenshot of a RadioButton with Material 2 styling on Android." lightbox="media/material2/radio-button.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/radio-button.png" alt-text="Screenshot of a RadioButton with Material 3 styling on Android, showing updated Material 3 color roles and visual feedback." lightbox="media/material3/radio-button.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android control, see [MaterialRadioButton](https://developer.android.com/reference/com/google/android/material/radiobutton/MaterialRadioButton).

### ProgressBar

The [ProgressBar](controls/progressbar.md) control on Android uses the Material 3 linear progress indicator when the feature is enabled.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/progress-bar.png" alt-text="Screenshot of a ProgressBar with Material 2 styling on Android." lightbox="media/material2/progress-bar.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/progress-bar.png" alt-text="Screenshot of a ProgressBar with Material 3 styling on Android, showing the LinearProgressIndicator design with Material 3 color roles." lightbox="media/material3/progress-bar.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android control, see [LinearProgressIndicator](https://developer.android.com/reference/com/google/android/material/progressindicator/LinearProgressIndicator).

### Slider

The [Slider](controls/slider.md) control on Android automatically adopts Material 3 styling when the feature is enabled.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/slider.png" alt-text="Screenshot of a Slider with Material 2 styling on Android, showing a standard slider with default track and thumb." lightbox="media/material2/slider.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/slider.png" alt-text="Screenshot of a Slider with Material 3 styling on Android, showing a slider with updated track and thumb conforming to Material You design." lightbox="media/material3/slider.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android control, see [Material Slider](https://developer.android.com/reference/com/google/android/material/slider/Slider).

### Picker

The [Picker](controls/picker.md) control on Android uses the Material 3 picker when the feature is enabled.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/picker.png" alt-text="Screenshot of a Picker with Material 2 styling on Android." lightbox="media/material2/picker.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/picker.png" alt-text="Screenshot of a Picker with Material 3 styling on Android, showing updated dialog design and Material 3 color roles." lightbox="media/material3/picker.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android controls, see [TextInputEditText](https://developer.android.com/reference/com/google/android/material/textfield/TextInputEditText) and [MaterialAlertDialogBuilder](https://developer.android.com/reference/com/google/android/material/dialog/MaterialAlertDialogBuilder).

### TimePicker

The [TimePicker](controls/timepicker.md) control on Android uses the Material 3 time picker dialog when the feature is enabled.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/time-picker.png" alt-text="Screenshot of a TimePicker with Material 2 styling on Android, showing the legacy clock dial time picker dialog." lightbox="media/material2/time-picker.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/time-picker.png" alt-text="Screenshot of a TimePicker with Material 3 styling on Android, showing a clock dial time picker dialog with Material You color scheme." lightbox="media/material3/time-picker.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

For more information about the underlying Android control, see [MaterialTimePicker](https://developer.android.com/reference/com/google/android/material/timepicker/MaterialTimePicker).

### DatePicker

The [DatePicker](controls/datepicker.md) control on Android replaces the system date picker dialog with Google's Material 3 `MaterialDatePicker` full-screen calendar overlay when the feature is enabled. The dialog always opens in calendar mode and uses Material 3 color tokens that adapt to light and dark themes. `MinimumDate` and `MaximumDate` are applied as immutable calendar constraints each time the dialog is opened.

The following screenshot shows the difference between Material 2 and Material 3.

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/date-picker.png" alt-text="Screenshot of a DatePicker with Material 2 styling on Android, showing the legacy spinner-style calendar dialog." lightbox="media/material2/date-picker.png":::
      **Material 2**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/date-picker.png" alt-text="Screenshot of a DatePicker with Material 3 styling on Android, showing the Material DatePicker calendar dialog with Material You color scheme." lightbox="media/material3/date-picker.png":::
      **Material 3**
   :::column-end:::
:::row-end:::

> [!IMPORTANT]
> `MinimumDate` and `MaximumDate` cannot be updated dynamically while the date picker dialog is open. Calendar constraints are immutable after the dialog is built and are re-applied fresh each time the dialog is shown.

For more information about the underlying Android component, see [MaterialDatePicker](https://developer.android.com/reference/com/google/android/material/datepicker/MaterialDatePicker).

:::moniker range=">=net-maui-11.0"

### ImageButton

The [ImageButton](controls/imagebutton.md) control on Android is rendered using the Material 3 `ShapeableImageView` when the feature is enabled, picking up Material 3 shape, ripple, and elevation behaviors that match other Material 3 buttons.

For more information about the underlying Android control, see [ShapeableImageView](https://developer.android.com/reference/com/google/android/material/imageview/ShapeableImageView).

### Switch

The [Switch](controls/switch.md) control on Android is rendered using the Material 3 `MaterialSwitch` when the feature is enabled, replacing the legacy `SwitchCompat` track and thumb with the updated Material 3 design.

For more information about the underlying Android control, see [MaterialSwitch](https://developer.android.com/reference/com/google/android/material/materialswitch/MaterialSwitch).

### Shell

When the feature is enabled, the [Shell](~/fundamentals/shell/index.md) tab bar on Android is rendered using the Material 3 navigation components. Bottom tabs use the Material 3 `BottomNavigationView` and top tabs use the Material 3 `TabLayout`, both of which adopt Material 3 color tokens, shape, and selection states. Tab badges set with `BadgeText`, `BadgeColor`, and `BadgeTextColor` are rendered through the Material 3 `BadgeDrawable`.

For more information about the underlying Android controls, see [BottomNavigationView](https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView) and [TabLayout](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout).

:::moniker-end

:::moniker range=">=net-maui-11.0"

## Customize Material 3 controls

Starting in .NET MAUI 11, the Material 3 helper types in the `Microsoft.Maui.Platform` namespace are public, so you can subclass them and supply your own variants from a [custom handler](handlers/index.md). Use this when the default Material 3 rendering is close to what you need but you want to override a specific behavior—for example, intercepting touch events, customizing measurement, or applying a custom theme wrapper—without re-implementing the full Material 3 integration.

The following helper types are public. When `UseMaterial3` is `true`, MAUI swaps to the "`Handler2`" variant of the corresponding control's handler, whose platform view type is the Material 3 helper:

| Type | Used as the platform view by |
|---|---|
| `Microsoft.Maui.Platform.MauiMaterialEditText` | `Microsoft.Maui.Handlers.EditorHandler2` |
| `Microsoft.Maui.Platform.MauiMaterialPicker` | `Microsoft.Maui.Handlers.PickerHandler2` |
| `Microsoft.Maui.Platform.MauiMaterialDatePicker` | `Microsoft.Maui.Handlers.DatePickerHandler2` |
| `Microsoft.Maui.Platform.MauiMaterialTimePicker` | `Microsoft.Maui.Handlers.TimePickerHandler2` |
| `Microsoft.Maui.Platform.MauiMaterialSearchBarTextInputLayout` | `Microsoft.Maui.Handlers.SearchBarHandler2` (wraps the search input) |
| `Microsoft.Maui.Platform.MauiMaterialTextView` | Internal Material 3 <xref:Microsoft.Maui.Controls.Label> rendering. |
| `Microsoft.Maui.Platform.MaterialActivityIndicator` | Internal Material 3 <xref:Microsoft.Maui.Controls.ActivityIndicator> rendering. |
| `Microsoft.Maui.Platform.MauiMaterialContextThemeWrapper` | A Material 3 `ContextThemeWrapper` you can build with `MauiMaterialContextThemeWrapper.Create(context)` for your own custom platform views. |

For the types that are direct platform views of a `Handler2` variant, you can swap them by setting the handler's `PlatformViewFactory`. The factory **replaces** the handler's default `CreatePlatformView` method, so it must apply any default Material 3 theming and control-specific setup that the handler would otherwise perform. If the factory returns `null`, the handler creates its default platform view, so you can limit the customization to specific controls.

The following example gives an <xref:Microsoft.Maui.Controls.Editor> subclass a Material 3 platform view that capitalizes text as the user types. First, in your shared code, define the control that you want to customize. For example, add the following class in `Controls/AllergiesEditor.cs`:

```csharp
namespace MyApp.Controls;

public class AllergiesEditor : Editor
{
}
```

Then, in the `Platforms/Android` folder of your project, subclass `MauiMaterialEditText`:

```csharp
using Android.Content;
using Android.Text;
using Android.Util;
using Microsoft.Maui.Platform;

public class UppercaseMaterialEditText : MauiMaterialEditText
{
    public UppercaseMaterialEditText(Context context) : base(context)
    {
        AddAllCapsFilter();
    }

    public UppercaseMaterialEditText(Context context, IAttributeSet? attrs) : base(context, attrs)
    {
        AddAllCapsFilter();
    }

    // An input filter changes text before the EditText stores it, so it works with the
    // keyboard's suggestions and keeps Editor.Text in sync. The handler's MaxLength
    // mapping keeps existing filters when it adds its own.
    void AddAllCapsFilter()
    {
        SetFilters([.. GetFilters() ?? [], new InputFilterAllCaps()]);
    }
}
```

> [!TIP]
> To change the text that users type, use an Android input filter, as in this example. Don't call `SetText` from a text-changed listener: this approach can drop keystrokes and leave the `Editor.Text` property out of sync with the native text.

Also in the `Platforms/Android` folder, add a method that sets `EditorHandler2.PlatformViewFactory`:

```csharp
using Android.Views;
using Android.Views.InputMethods;
using Microsoft.Maui.Handlers;
using Microsoft.Maui.Platform;
using MyApp.Controls;

static class MaterialEditorSetup
{
    public static void RegisterCustomEditor()
    {
        EditorHandler2.PlatformViewFactory = handler =>
        {
            // Returning null makes the handler create its default platform view, so every
            // other Editor is unchanged. The return type isn't nullable, so null! suppresses
            // the compiler warning.
            if (handler.VirtualView is not AllergiesEditor)
                return null!;

            // Match the setup in EditorHandler2.CreatePlatformView, so the Editor keeps its Material 3 look.
            var context = MauiMaterialContextThemeWrapper.Create(handler.Context!);
            var editText = new UppercaseMaterialEditText(context)
            {
                ImeOptions = ImeAction.Done,
                Gravity = GravityFlags.Top,
                TextAlignment = global::Android.Views.TextAlignment.ViewStart,
            };
            editText.SetSingleLine(false);
            editText.SetHorizontallyScrolling(false);
            return editText;
        };
    }
}
```

Call the method in your `MauiProgram.CreateMauiApp` method, before `builder.Build()`:

```csharp
#if ANDROID
MaterialEditorSetup.RegisterCustomEditor();
#endif

return builder.Build();
```

Then use the control in your pages:

```xaml
<controls:AllergiesEditor Placeholder="Allergies" />
```

In this example, the `controls` XML namespace maps to the namespace of `AllergiesEditor`: `xmlns:controls="clr-namespace:MyApp.Controls"`.

Implicit styles don't apply to derived types by default. If your app has an implicit <xref:Microsoft.Maui.Controls.Editor> style, set `ApplyToDerivedTypes="True"` on it so that `AllergiesEditor` keeps your colors and visual states. For more information, see [Apply a style to derived types](~/user-interface/styles/xaml.md#apply-a-style-to-derived-types).

When `UseMaterial3` is `true`, `EditorHandler2` creates an `UppercaseMaterialEditText` for each `AllergiesEditor`, and the default `MauiMaterialEditText` for every other <xref:Microsoft.Maui.Controls.Editor>. The Material 3 theme overlay and multi-line behavior continue to apply.

For a complete example, see [MaterialEditorSetup.cs](https://github.com/dotnet/maui-samples/blob/main/11.0/UserInterface/Material3Demo/HealthProfile/HealthProfile/Platforms/Android/MaterialEditorSetup.cs) and [UppercaseMaterialEditText.cs](https://github.com/dotnet/maui-samples/blob/main/11.0/UserInterface/Material3Demo/HealthProfile/HealthProfile/Platforms/Android/UppercaseMaterialEditText.cs), both in the `Platforms/Android` folder of the [Material 3 sample](/samples/dotnet/maui-samples/userinterface-material3).

For more information about handler customization, see [Customize controls with handlers](handlers/customize.md).

:::moniker-end

## Considerations

When enabling Material 3 in your .NET MAUI Android app, consider the following:

- **Visual changes**: Enabling Material 3 will change the appearance of UI controls throughout your app. Test your app's UI thoroughly to ensure the new styles work well with your design.
- **Dynamic theming**: Material 3 supports dynamic color schemes based on the user's wallpaper and preferences. Ensure your app's custom colors and themes work well with this feature.
- **Backward compatibility**: Material 3 requires Android 5.0 (API level 21) or higher, which is the minimum version supported by .NET MAUI.
- **Default behavior**: If the `UseMaterial3` property is not set or is set to `false`, your app will use Material 2 design by default.

> [!NOTE]
> When `UseMaterial3` is enabled in a default .NET MAUI app, controls are still rendered using the default .NET MAUI styles rather than Material 3 styles. This happens because the default styles and color tokens defined in `Styles.xaml` and `Colors.xaml` override the Material 3 styles.
>
> For example, buttons don't automatically adopt Material 3 attributes such as a rounded corner radius or color tokens, because their styles are already customized in the default configuration.
>
> To apply Material 3 design tokens—including CornerRadius and colors—refer to the styles and color definitions used in the [.NET MAUI Material 3 demo](https://github.com/dotnet/maui-samples/tree/main/10.0/UserInterface/Material3Demo/HealthProfile/HealthProfile/Resources/Styles). Updating your app to use those styles ensures proper adoption of Material 3 styling.

The following screenshot shows the difference between the default .NET MAUI button style and a button styled with Material 3 design tokens:

:::row:::
   :::column span="":::
      :::image type="content" source="media/material2/button.png" alt-text="Screenshot of a Button using the default .NET MAUI style on Android, showing a button with the default corner radius and colors." lightbox="media/material2/button.png":::
      **Default .NET MAUI style**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/material3/button.png" alt-text="Screenshot of a Button styled with Material 3 design tokens on Android, showing a fully rounded button with Material 3 color tokens." lightbox="media/material3/button.png":::
      **Material 3 style**
   :::column-end:::
:::row-end:::
