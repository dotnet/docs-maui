---
title: "Safe area layout"
description: "Learn how to control safe area behavior in .NET MAUI using SafeAreaEdges to ensure content is positioned correctly on devices with notches and other screen features."
ms.date: 12/08/2026
ai-usage: ai-assisted
---

# Safe area layout

The safe area is the region of the screen that is guaranteed to be visible and not obscured by device-specific features such as notches, sensor housings, system bars, or on-screen keyboards. .NET Multi-platform App UI (.NET MAUI) provides the `SafeAreaEdges` property to give you precise control over how your content interacts with these safe area regions.

::: moniker range=">=net-maui-10.0"

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/userinterface-safearea)

## SafeAreaEdges property

The <xref:Microsoft.Maui.Controls.ContentPage.SafeAreaEdges> property, available in .NET 10 and later, provides fine-grained control over safe area behavior. This property is available on the following controls:

- <xref:Microsoft.Maui.Controls.ContentPage>
- <xref:Microsoft.Maui.Controls.Layout> (and all derived layouts: <xref:Microsoft.Maui.Controls.Grid>, <xref:Microsoft.Maui.Controls.StackLayout>, <xref:Microsoft.Maui.Controls.AbsoluteLayout>, <xref:Microsoft.Maui.Controls.FlexLayout>)
- <xref:Microsoft.Maui.Controls.ScrollView>
- <xref:Microsoft.Maui.Controls.ContentView>
- <xref:Microsoft.Maui.Controls.Border>

The `SafeAreaEdges` property is of type <xref:Microsoft.Maui.SafeAreaEdges>, a struct that holds a <xref:Microsoft.Maui.SafeAreaRegions> value for each edge: left, top, right, and bottom. In XAML, you can set one value for all edges, two values for the horizontal and vertical edges, or four values for the left, top, right, and bottom edges.

## SafeAreaRegions values

The <xref:Microsoft.Maui.SafeAreaRegions> enum defines the following values:

| Value | Description |
|-------|-------------|
| `None` | Edge-to-edge content with no safe area padding. Content can extend behind system bars, notches, and the keyboard. |
| `SoftInput` | Respect only the soft input (keyboard) safe area. Content flows under system bars and notches but avoids overlapping the keyboard. |
| `Container` | Respect container safe areas (system bars, notches) but allow content to extend under the keyboard. |
| `Default` | Uses the platform-specific default behavior for the control type. See the note below for details on how this differs by control. |
| `All` | Respect all safe area insets including system bars, notches, and the keyboard. |

> [!NOTE]
> **Default values and behavior by control type:**
>
> - <xref:Microsoft.Maui.Controls.ContentPage> defaults to `None` (edge-to-edge). On iOS and Mac Catalyst, a page that doesn't set `SafeAreaEdges` uses the legacy `Page.UseSafeArea` platform-specific instead: it's edge-to-edge unless `UseSafeArea` is `true`, in which case it behaves like `Container`.
> - <xref:Microsoft.Maui.Controls.Layout> and derived layouts (<xref:Microsoft.Maui.Controls.Grid>, <xref:Microsoft.Maui.Controls.StackLayout>, etc.) default to `Container`
> - <xref:Microsoft.Maui.Controls.ContentView>, <xref:Microsoft.Maui.Controls.Border>, and controls deriving from `ContentView` default to `None`
> - <xref:Microsoft.Maui.Controls.ScrollView> defaults to `Default`. On iOS, `Default` uses `UIScrollViewContentInsetAdjustmentBehavior.Automatic`. On Android, `Default` pads the content for system bars and display cutouts, like `Container`. `Container` and `All` keep the ScrollView content out of system bars and notches, and `None` lets it extend behind them. On iOS, `Container` and `Default` don't always position ScrollView content correctly ([dotnet/maui#36863](https://github.com/dotnet/maui/issues/36863)). Setting `SoftInput` or `All` on a ScrollView doesn't move its content above the keyboard. For keyboard avoidance with ScrollView, place it inside a container and set `SafeAreaEdges` on that container instead.

## Usage examples

::: moniker-end

::: moniker range=">=net-maui-11.0"

The screenshots in this section come from the [SafeArea sample](/samples/dotnet/maui-samples/userinterface-safearea). In them, amber shows the safe area insets, and blue bands mark the first and last rows of the content. The colors come from the sample, not from `SafeAreaEdges`. The snippets are abridged: they omit the sample's styling and page content, and the `Shell.NavBarIsVisible="False"` setting that hides the Shell navigation bar on the edge-to-edge and respect-all pages.

::: moniker-end

::: moniker range=">=net-maui-10.0"

### Edge-to-edge content

To create edge-to-edge content that extends behind system UI elements:

::: moniker-end

::: moniker range="=net-maui-10.0"

```xaml
<ContentPage SafeAreaEdges="None">
    <Grid SafeAreaEdges="None">
        <Image Source="background.jpg" 
               Aspect="AspectFill" />
        <VerticalStackLayout Padding="20"
                             VerticalOptions="End">
            <Label Text="Overlay content"
                   TextColor="White"
                   FontSize="24" />
        </VerticalStackLayout>
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<ContentPage SafeAreaEdges="None">
    <Grid SafeAreaEdges="None"
          RowDefinitions="50,*,75,30">
        <!-- Top band -->
        <Label Text="Top of content"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />
        <ScrollView Grid.Row="1">
            <!-- Page content -->
        </ScrollView>
        <Entry Grid.Row="2"
               Placeholder="Enter text here"
               Margin="15,10" />
        <!-- Bottom band -->
        <Label Grid.Row="3"
               Text="Bottom of content"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-10.0"

> [!NOTE]
> The `Grid` is explicitly set to `SafeAreaEdges="None"` because layouts default to `Container`. Without this, the `Grid` would respect system bars and notches, preventing true edge-to-edge content.

The following screenshots show edge-to-edge content on Android and iOS:

::: moniker-end

::: moniker range="=net-maui-10.0"

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-edge-to-edge.png" alt-text="Screenshot of edge-to-edge content on Android showing content extending behind the status bar and navigation bar." lightbox="media/safe-area/android-edge-to-edge.png":::
      **Android**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-edge-to-edge.png" alt-text="Screenshot of edge-to-edge content on iOS showing content extending behind the status bar and home indicator." lightbox="media/safe-area/ios-edge-to-edge.png":::
      **iOS**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-11.0"

The "Top of content" and "Bottom of content" labels sit behind the system bars, so only the blue bands are visible.

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-edge-to-edge-net11.png" alt-text="Screenshot of edge-to-edge content on Android, with the top and bottom bands behind the status bar and navigation bar." lightbox="media/safe-area/android-edge-to-edge-net11.png":::
      **Android**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-edge-to-edge-net11.png" alt-text="Screenshot of edge-to-edge content on iOS, with the top and bottom bands behind the status bar and home indicator." lightbox="media/safe-area/ios-edge-to-edge-net11.png":::
      **iOS**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-10.0"

> [!TIP]
> **iOS navigation bar transparency**: On iOS, for content to extend behind the navigation bar (Shell or NavigationPage), you must configure two things:
>
> 1. **Set a transparent or semi-transparent background color** on the navigation bar
> 2. **Hide the navigation bar separator line**: Without this, a visible line appears below the navigation bar
>
> **Shell:**
>
> ```xaml
> <Shell xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
>        Shell.BackgroundColor="#80000000"
>        Shell.NavBarHasShadow="False">
>     <!-- Shell.NavBarHasShadow="False" removes the shadow/separator line -->
> ```
>
> **NavigationPage:**
>
> ```xaml
> xmlns:ios="clr-namespace:Microsoft.Maui.Controls.PlatformConfiguration.iOSSpecific;assembly=Microsoft.Maui.Controls"
> 
> <NavigationPage BarBackgroundColor="#80000000"
>                 ios:NavigationPage.HideNavigationBarSeparator="True">
>     <!-- ios:NavigationPage.HideNavigationBarSeparator="True" removes the separator line -->
> ```
>
> In C#, create the `NavigationPage` in the `CreateWindow` override in your `App` class:
>
> ```csharp
> protected override Window CreateWindow(IActivationState? activationState)
> {
>     var navigationPage = new NavigationPage(new MainPage())
>     {
>         BarBackgroundColor = Color.FromArgb("#80000000") // Semi-transparent black
>     };
>     // Remove the separator line below the navigation bar
>     Microsoft.Maui.Controls.PlatformConfiguration.iOSSpecific.NavigationPage.SetHideNavigationBarSeparator(
>         navigationPage, true);
>     return new Window(navigationPage);
> }
> ```
>
> These iOS-specific configurations allow content to extend behind the navigation bar when using `SafeAreaEdges="None"`.
>
> :::image type="content" source="media/safe-area/ios-transparent-navbar.png" alt-text="iOS app showing content extending behind a transparent navigation bar":::

### Respect all safe areas

To keep content within all safe areas:

::: moniker-end

::: moniker range="=net-maui-10.0"

```xaml
<ContentPage SafeAreaEdges="All">
    <VerticalStackLayout Padding="20">
        <Label Text="Safe content area"
               FontSize="18" />
        <Entry Placeholder="Enter text here" />
        <Button Text="Submit" />
    </VerticalStackLayout>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<ContentPage SafeAreaEdges="All">
    <Grid RowDefinitions="50,*,75,30">
        <!-- Top band -->
        <Label Text="Top of content"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />
        <ScrollView Grid.Row="1">
            <!-- Page content -->
        </ScrollView>
        <Entry Grid.Row="2"
               Placeholder="Enter text here"
               Margin="15,10" />
        <!-- Bottom band -->
        <Label Grid.Row="3"
               Text="Bottom of content"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-10.0"

This keeps your content out of system bars and notches, and above the keyboard.

The following screenshots show content respecting all safe areas on Android and iOS:

::: moniker-end

::: moniker range="=net-maui-10.0"

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-respect-all.png" alt-text="Screenshot on Android showing content that respects system bars and avoids the keyboard." lightbox="media/safe-area/android-respect-all.png":::
      **Android**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-respect-all.png" alt-text="Screenshot on iOS showing content that respects status bar, notch, and home indicator." lightbox="media/safe-area/ios-respect-all.png":::
      **iOS**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-respect-all-net11.png" alt-text="Screenshot on Android showing the amber safe area insets above and below the content, which stays out of the status bar and navigation bar." lightbox="media/safe-area/android-respect-all-net11.png":::
      **Android**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-respect-all-net11.png" alt-text="Screenshot on iOS showing the amber safe area insets above and below the content, which stays out of the status bar, Dynamic Island, and home indicator." lightbox="media/safe-area/ios-respect-all-net11.png":::
      **iOS**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-10.0"

When the keyboard appears, the content adjusts to remain visible. On Android, this requires `WindowSoftInputModeAdjust.Resize`. For more information, see [Android](#android).

The following screenshots show the content with the keyboard open:

::: moniker-end

::: moniker range="=net-maui-10.0"

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-respect-all-keyboard.png" alt-text="Screenshot on Android showing content avoiding the on-screen keyboard." lightbox="media/safe-area/android-respect-all-keyboard.png":::
      **Android with keyboard**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-respect-all-keyboard.png" alt-text="Screenshot on iOS showing content avoiding the keyboard." lightbox="media/safe-area/ios-respect-all-keyboard.png":::
      **iOS with keyboard**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-11.0"

On iOS, the top of the keyboard's frame is transparent, so the amber inset color shows through above the keys.

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-respect-all-keyboard-net11.png" alt-text="Screenshot on Android showing the entry and the bottom band above the on-screen keyboard." lightbox="media/safe-area/android-respect-all-keyboard-net11.png":::
      **Android with keyboard**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-respect-all-keyboard-net11.png" alt-text="Screenshot on iOS showing the entry and the bottom band above the keyboard." lightbox="media/safe-area/ios-respect-all-keyboard-net11.png":::
      **iOS with keyboard**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-10.0"

### Keyboard-aware layouts

::: moniker-end

::: moniker range="=net-maui-10.0"

For layouts with input controls at the bottom, use `SoftInput` on a container to avoid keyboard overlap while allowing content under system bars:

```xaml
<ContentPage>
    <Grid RowDefinitions="*,Auto" SafeAreaEdges="Container, Container, Container, SoftInput">
        <ScrollView Grid.Row="0">
            <VerticalStackLayout Padding="20" Spacing="10">
                <Label Text="User Profile" FontSize="24" />
                <Entry Placeholder="Name" />
                <Entry Placeholder="Email" />
                <Entry Placeholder="Phone" />
                <Editor Placeholder="Bio" HeightRequest="100" />
            </VerticalStackLayout>
        </ScrollView>
        
        <Border Grid.Row="1" 
                BackgroundColor="LightGray"
                Padding="20">
            <HorizontalStackLayout Spacing="10">
                <Entry Placeholder="Type a message..." 
                       HorizontalOptions="Fill" />
                <Button Text="Send" />
            </HorizontalStackLayout>
        </Border>
    </Grid>
</ContentPage>
```

This example sets `SafeAreaEdges` to respect system bars on the top and sides (`Container`) but avoid the keyboard at the bottom (`SoftInput`). The Grid layout controls the safe area behavior, while the ScrollView inside handles scrolling content.

::: moniker-end

::: moniker range=">=net-maui-11.0"

To keep input controls at the bottom of a page above the keyboard, set `SafeAreaEdges` to `SoftInput` on the page:

```xaml
<ContentPage SafeAreaEdges="SoftInput">
    <Grid RowDefinitions="*,75,30">
        <ScrollView>
            <!-- Page content -->
        </ScrollView>
        <Grid Grid.Row="1"
              ColumnDefinitions="*,Auto"
              ColumnSpacing="10"
              Padding="15,10">
            <Entry Placeholder="Enter text here" />
            <Button Grid.Column="1"
                    Text="Send" />
        </Grid>
        <!-- Bottom band -->
        <Label Grid.Row="2"
               Text="Bottom of content"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />
    </Grid>
</ContentPage>
```

In this example, the page avoids the keyboard, so the message bar and the bottom band move up above the keyboard when it opens. The `Grid` inside the page doesn't set `SafeAreaEdges`, so it uses the layout default, `Container`, and its content stays out of the system bars and notches.

You can also set a different value for each edge. Unlike the page-level example, the following example sets the behavior on a `Grid`. It keeps the `Grid` content out of system bars and notches on the left, top, and right edges, and avoids only the keyboard at the bottom:

```xaml
<Grid SafeAreaEdges="Container, Container, Container, SoftInput">
    <!-- Content -->
</Grid>
```

::: moniker-end

::: moniker range=">=net-maui-10.0"

The following screenshots show keyboard-aware layouts on Android and iOS. On Android, the layout avoids the keyboard only when the app uses `WindowSoftInputModeAdjust.Resize`. For more information, see [Android](#android).

::: moniker-end

::: moniker range="=net-maui-10.0"

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-keyboard-aware.png" alt-text="Screenshot on Android showing a form with input field and button at the bottom that avoids the keyboard." lightbox="media/safe-area/android-keyboard-aware.png":::
      **Android**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-keyboard-aware.png" alt-text="Screenshot on iOS showing a form that respects the keyboard while allowing content under the top safe area." lightbox="media/safe-area/ios-keyboard-aware.png":::
      **iOS**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-11.0"

The sample keeps the Shell navigation bar on this page, so the top of the screen shows the navigation bar rather than an inset. On iOS, the top of the keyboard's frame is transparent, so the amber inset color shows through above the keys.

:::row:::
   :::column span="":::
      :::image type="content" source="media/safe-area/android-keyboard-aware-net11.png" alt-text="Screenshot on Android showing the message bar and the bottom band above the on-screen keyboard." lightbox="media/safe-area/android-keyboard-aware-net11.png":::
      **Android**
   :::column-end:::
   :::column span="":::
      :::image type="content" source="media/safe-area/ios-keyboard-aware-net11.png" alt-text="Screenshot on iOS showing the message bar and the bottom band above the keyboard." lightbox="media/safe-area/ios-keyboard-aware-net11.png":::
      **iOS**
   :::column-end:::
:::row-end:::

::: moniker-end

::: moniker range=">=net-maui-10.0"

> [!NOTE]
> `SoftInput` doesn't work directly on ScrollView because ScrollView manages its own content insets. To make a ScrollView keyboard-aware, wrap it in a layout (such as Grid or VerticalStackLayout) and set `SafeAreaEdges="SoftInput"` or `SafeAreaEdges="All"` on the wrapping container.

### Per-layout control

You can set `SafeAreaEdges` on individual layouts within a page:

```xaml
<ContentPage SafeAreaEdges="None">
    <Grid RowDefinitions="Auto,*,Auto"
          SafeAreaEdges="None">
        <!-- Header extends edge-to-edge -->
        <Grid BackgroundColor="#512BD4">
            <Label Text="App Header" 
                   TextColor="White"
                   Margin="20,40,20,20" />
        </Grid>
        
        <!-- Main content stays out of system bars and notches -->
        <ScrollView Grid.Row="1" 
                    SafeAreaEdges="Container">
            <VerticalStackLayout Padding="20">
                <Label Text="Main content" />
            </VerticalStackLayout>
        </ScrollView>
        
        <!-- Footer respects only keyboard -->
        <Grid Grid.Row="2" 
              SafeAreaEdges="SoftInput"
              BackgroundColor="LightGray"
              Padding="20">
            <Entry Placeholder="Type a message..." />
        </Grid>
    </Grid>
</ContentPage>
```

## Platform-specific behavior

### iOS and Mac Catalyst

On iOS and Mac Catalyst:

- Safe area insets include the status bar, navigation bar, tab bar, notch/Dynamic Island, and home indicator
- The `SoftInput` region includes the keyboard when visible
- Safe area insets automatically adjust during device rotation and when system UI visibility changes

### Android

On Android:

- Safe area insets include system bars (status bar, navigation bar) and display cutouts (notches)
- The `SoftInput` region includes the soft keyboard
- Behavior can vary based on edge-to-edge display settings and Android version

> [!IMPORTANT]
> On Android, keyboard insets only apply when the app resizes its window for the keyboard. By default, .NET MAUI uses the `Pan` soft input mode, which moves the whole window up when the keyboard opens, so `SoftInput`, `All`, `Container`, and `None` all look the same while the keyboard is open. To make `SafeAreaEdges` handle the keyboard on Android:
>
> 1. Set the `Application.WindowSoftInputModeAdjust` platform-specific to `Resize`, for example in *App.xaml*:
>
>    ```xaml
>    <Application xmlns:android="clr-namespace:Microsoft.Maui.Controls.PlatformConfiguration.AndroidSpecific;assembly=Microsoft.Maui.Controls"
>                 android:Application.WindowSoftInputModeAdjust="Resize"
>                 ...>
>    ```
>
>    Alternatively, call `Application.Current.On<Microsoft.Maui.Controls.PlatformConfiguration.Android>().UseWindowSoftInputModeAdjust(WindowSoftInputModeAdjust.Resize);` in C#.
>
> 1. Set `SafeAreaEdges` to `SoftInput`, or to `All` if the content should also stay out of the system bars, on the page or on a layout that wraps the content.
>
> For more information, see [Soft keyboard input mode on Android](~/android/platform-specifics/soft-keyboard-input-mode.md).

> [!IMPORTANT]
> **Breaking change in .NET 10 for Android:**
>
> - In .NET 9, `ContentPage` on Android behaved similar to `Container` by default (content avoided system bars).
> - In .NET 10, `ContentPage` defaults to `None` (edge-to-edge), providing a more immersive experience by default.
> - If you want .NET 9 behavior in .NET 10, explicitly set `ContentPage.SafeAreaEdges="Container"`.

> [!NOTE]
> **WindowSoftInputModeAdjust changes in .NET 10:**
>
> - If you're using the Android platform-specific `WindowSoftInputModeAdjust.Resize`, you might need to set `ContentPage.SafeAreaEdges="All"` to maintain the same keyboard avoidance behavior.
> - For more information, see [Soft keyboard input mode on Android](~/android/platform-specifics/soft-keyboard-input-mode.md).

## Best practices

1. **Choose the right value for your scenario**:
   - Use `All` on a page or layout for critical content like forms that must always be visible
   - Use `None` for immersive experiences like photo viewers or games
   - Use `Container` for scrollable content with fixed headers/footers
   - Use `SoftInput` on a page or layout for input-focused UIs like messaging apps. On Android, keyboard handling also requires `WindowSoftInputModeAdjust.Resize`

2. **Test on multiple devices**: Test on:
   - Devices with notches (iPhone X and later)
   - Tablets in landscape orientation
   - Devices with different aspect ratios

3. **Combine with padding**: `SafeAreaEdges` controls automatic safe area padding. You can still add your own padding for visual spacing:

   ```xaml
   <ContentPage SafeAreaEdges="All">
       <VerticalStackLayout Padding="20">
           <!-- Your content with both safe area and custom padding -->
       </VerticalStackLayout>
   </ContentPage>
   ```

4. **Use per-control settings**: Take advantage of being able to set `SafeAreaEdges` on individual controls to create sophisticated layouts where different sections have different safe area behavior.

## Migration from legacy APIs

If you're migrating from earlier versions of .NET MAUI:

### From iOS-specific Page.UseSafeArea

The iOS-specific `Page.UseSafeArea` property still works but is considered legacy. Migrate to `SafeAreaEdges`:

**Old approach (.NET 9 and earlier):**

```xaml
<ContentPage xmlns:ios="clr-namespace:Microsoft.Maui.Controls.PlatformConfiguration.iOSSpecific;assembly=Microsoft.Maui.Controls"
             ios:Page.UseSafeArea="True">
    <!-- Content -->
</ContentPage>
```

**New approach (.NET 10+):**

```xaml
<ContentPage SafeAreaEdges="Container">
    <!-- Content -->
</ContentPage>
```

### From Layout.IgnoreSafeArea

The `Layout.IgnoreSafeArea` property still works but is less flexible. Migrate to `SafeAreaEdges`:

**Old approach:**

```xaml
<Grid IgnoreSafeArea="True">
    <!-- Content -->
</Grid>
```

**New approach:**

```xaml
<Grid SafeAreaEdges="None">
    <!-- Content -->
</Grid>
```

## See also

- [Safe area enhancements in .NET 10](~/whats-new/dotnet-10.md#safearea-enhancements)
- [iOS safe area layout guide](~/ios/platform-specifics/page-safe-area-layout.md)
- [ContentPage](~/user-interface/pages/contentpage.md)
- [Layouts](~/user-interface/layouts/index.md)

::: moniker-end

::: moniker range="<net-maui-10.0"

Safe area management in .NET MAUI versions earlier than .NET 10 is handled through iOS-specific platform APIs and the `Layout.IgnoreSafeArea` property. For information about these legacy approaches, see [Enable the safe area layout guide on iOS](~/ios/platform-specifics/page-safe-area-layout.md).

::: moniker-end
