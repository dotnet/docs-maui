---
title: "TabbedPage"
description: "The .NET MAUI TabbedPage consists of a series of pages that are navigable by tabs across the top or bottom of the page, with each tab loading the page content."
ms.date: 12/02/2026
ai-usage: ai-assisted
---

# TabbedPage

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/navigation-TabbedPageWithNavigationPage)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The screenshots in this article come from the TabbedPageWithNavigationPage and TabbedPageDemo samples on Android, which add their own styling, such as page headers, cards, and fonts. The examples in this article omit that styling, and use the samples' colors as literal values.

::: moniker-end

:::image type="content" source="media/tabbedpage/pages.png" alt-text=".NET MAUI TabbedPage." border="false":::

The .NET Multi-platform App UI (.NET MAUI) <xref:Microsoft.Maui.Controls.TabbedPage> maintains a collection of children of type <xref:Microsoft.Maui.Controls.Page>, only one of which is fully visible at a time. Each child is identified by a series of tabs across the top or bottom of the page. Typically, each child will be a <xref:Microsoft.Maui.Controls.ContentPage> and when its tab is selected the page content is displayed.

<xref:Microsoft.Maui.Controls.TabbedPage> defines the following properties:

- `BarBackground`, of type <xref:Microsoft.Maui.Controls.Brush>, defines the background of the tab bar.
- `BarBackgroundColor`, of type <xref:Microsoft.Maui.Graphics.Color>, defines the background color of the tab bar.
- `BarTextColor`, of type <xref:Microsoft.Maui.Graphics.Color>, represents the color of the text on the tab bar.
- `SelectedTabColor`, of type <xref:Microsoft.Maui.Graphics.Color>, indicates the color of a tab when it's selected.
- `UnselectedTabColor`, of type <xref:Microsoft.Maui.Graphics.Color>, represents the color of a tab when it's unselected.

These properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that they can be targets of data bindings, and styled.

The title of a tab is defined by the <xref:Microsoft.Maui.Controls.Page.Title?displayProperty=nameWithType> property of the child page, and the tab icon is defined by the <xref:Microsoft.Maui.Controls.Page.IconImageSource?displayProperty=nameWithType> property of the child page. For an example that uses SVG images as tab icons, see the [TabbedPageSVGIcons sample](/samples/dotnet/maui-samples/navigation-TabbedPageSVGIcons).

In a <xref:Microsoft.Maui.Controls.TabbedPage>, each <xref:Microsoft.Maui.Controls.Page> object is created when the <xref:Microsoft.Maui.Controls.TabbedPage> is constructed. This can lead to a poor user experience, particularly if the <xref:Microsoft.Maui.Controls.TabbedPage> is the root page of your app. However, .NET MAUI Shell enables pages accessed through a tab bar to be created on demand, in response to navigation. For more information about Shell apps, see [Shell](~/fundamentals/shell/index.md).

> [!WARNING]
> <xref:Microsoft.Maui.Controls.TabbedPage> is incompatible with .NET MAUI Shell apps, and an exception will be thrown if you attempt to use <xref:Microsoft.Maui.Controls.TabbedPage> in a Shell app.

## Create a TabbedPage

Two approaches can be used to create a <xref:Microsoft.Maui.Controls.TabbedPage>:

- Populate the <xref:Microsoft.Maui.Controls.TabbedPage> with a collection of child <xref:Microsoft.Maui.Controls.Page> objects, such as a collection of <xref:Microsoft.Maui.Controls.ContentPage> objects. For more information, see [Populate a TabbedPage with a Page collection](#populate-a-tabbedpage-with-a-page-collection).
- Assign a collection to the `ItemsSource` property and assign a <xref:Microsoft.Maui.Controls.DataTemplate> to the `ItemTemplate` property to return pages for objects in the collection. For more information, see [Populate a TabbedPage with a DataTemplate](#populate-a-tabbedpage-with-a-datatemplate).

> [!IMPORTANT]
> A <xref:Microsoft.Maui.Controls.TabbedPage> should only be populated with <xref:Microsoft.Maui.Controls.NavigationPage> and <xref:Microsoft.Maui.Controls.ContentPage> objects.

Regardless of the approach taken, the location of the tab bar in a <xref:Microsoft.Maui.Controls.TabbedPage> is platform-dependent:

- On iOS, the list of tabs appears at the bottom of the screen, and the page content is above. Each tab consists of a title and an icon. In portrait orientation, tab bar icons appear above tab titles. In landscape orientation, icons and titles appear side by side. In addition, a regular or compact tab bar may be displayed, depending on the device and orientation. If there are more than five tabs, a **More** tab will appear, which can be used to access the additional tabs.
- On Android, the list of tabs appears at the top of the screen, and the page content is below. Each tab consists of a title and an icon. However, the tabs can be moved to the bottom of the screen with a platform-specific property. If there are more than five tabs, and the tab list is at the bottom of the screen, a *More* tab will appear that can be used to access the additional tabs. For information about moving the tabs to the bottom of the screen, see [TabbedPage toolbar placement on Android](~/android/platform-specifics/tabbedpage-toolbar-placement.md).
- On Windows, the list of tabs appears at the top of the screen, and the page content is below. Each tab consists of a title. <!--However, icons can be added to each tab with a platform-specific. For more information, see [TabbedPage Icons on Windows](~/platform/windows/tabbedpage-icons.md).-->

### Populate a TabbedPage with a Page collection

A <xref:Microsoft.Maui.Controls.TabbedPage> can be populated with a collection of child <xref:Microsoft.Maui.Controls.Page> objects, which will typically be <xref:Microsoft.Maui.Controls.ContentPage> objects. This is achieved by adding <xref:Microsoft.Maui.Controls.ContentPage> objects as children of the <xref:Microsoft.Maui.Controls.TabbedPage>:

```xaml
<TabbedPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            xmlns:local="clr-namespace:TabbedPageWithNavigationPage"
            x:Class="TabbedPageWithNavigationPage.MainPage">
    <local:TodayPage />
    <local:SchedulePage />
    <local:SettingsPage />
</TabbedPage>
```

<xref:Microsoft.Maui.Controls.Page> objects that are added as child elements of <xref:Microsoft.Maui.Controls.TabbedPage> are added to the `Children` collection. The `Children` property of the `MultiPage<T>` class, from which <xref:Microsoft.Maui.Controls.TabbedPage> derives, is the [`ContentProperty`](xref:Microsoft.Maui.Controls.ContentPropertyAttribute) of `MultiPage<T>`. Therefore, in XAML it's not necessary to explicitly assign the <xref:Microsoft.Maui.Controls.Page> objects to the `Children` property.

The following screenshot shows the appearance of the resulting tab bar on the <xref:Microsoft.Maui.Controls.TabbedPage>:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/tabbedpage/tabbar.png" alt-text=".NET MAUI tab bar on a TabbedPage.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/tabbedpage/tabbar-net11.png" alt-text=".NET MAUI tab bar on a TabbedPage.":::

::: moniker-end

The page content for a tab appears when the tab is selected.

### Populate a TabbedPage with a DataTemplate

<xref:Microsoft.Maui.Controls.TabbedPage> inherits `ItemsSource`, `ItemTemplate`, and `SelectedItem` bindable properties from the `MultiPage<T>` class. These properties enable you to generate <xref:Microsoft.Maui.Controls.TabbedPage> children dynamically, by setting the `ItemsSource` property to an `IEnumerable` collection of objects with public properties suitable for data bindings, and by setting the `ItemTemplate` property to a <xref:Microsoft.Maui.Controls.DataTemplate> with a page type as the root element.

For a complete example, see the [TabbedPageDemo sample](/samples/dotnet/maui-samples/navigation-tabbedpagedemo).

The following example shows generating <xref:Microsoft.Maui.Controls.TabbedPage> children dynamically:

::: moniker range="<=net-maui-10.0"

```xaml
<TabbedPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            xmlns:local="clr-namespace:TabbedPageDemo"
            x:Class="TabbedPageDemo.TabbedPageDemoPage"
            ItemsSource="{x:Static local:MonkeyDataModel.All}">
    <TabbedPage.ItemTemplate>
        <DataTemplate x:DataType="local:MonkeyDataModel">
            <ContentPage Title="{Binding Name}"
                         IconImageSource="monkeyicon.png">
                <StackLayout Padding="5, 25">
                    <Label Text="{Binding Name}"
                           FontAttributes="Bold"
                           FontSize="18"
                           HorizontalOptions="Center" />
                    <Image Source="{Binding PhotoUrl}"
                           HorizontalOptions="Center"
                           WidthRequest="200"
                           HeightRequest="200" />
                    <StackLayout Padding="50, 10">
                        <StackLayout Orientation="Horizontal">
                            <Label Text="Family: "
                                   FontAttributes="Bold" />
                            <Label Text="{Binding Family}" />
                        </StackLayout>
                        ...
                    </StackLayout>
                </StackLayout>
            </ContentPage>
        </DataTemplate>
    </TabbedPage.ItemTemplate>
</TabbedPage>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<TabbedPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            xmlns:local="clr-namespace:TabbedPageDemo"
            x:Class="TabbedPageDemo.TabbedPageDemoPage"
            ItemsSource="{x:Static local:MonkeyDataModel.All}">
    <TabbedPage.ItemTemplate>
        <DataTemplate x:DataType="local:MonkeyDataModel">
            <ContentPage Title="{Binding Name}"
                         IconImageSource="monkeyicon.png">
                <VerticalStackLayout Padding="20"
                                     Spacing="16">
                    <Label Text="{Binding Name}"
                           FontAttributes="Bold"
                           FontSize="28" />
                    <Border WidthRequest="176"
                            HeightRequest="176"
                            StrokeThickness="0"
                            StrokeShape="RoundRectangle 88"
                            Background="{AppThemeBinding Light=#ECE7FF, Dark=#2D2363}">
                        <Image Source="{Binding PhotoUrl}"
                               WidthRequest="128"
                               HeightRequest="128" />
                    </Border>
                    <Grid ColumnDefinitions="*,Auto">
                        <Label Text="Family"
                               TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
                        <Label Grid.Column="1"
                               Text="{Binding Family}"
                               FontAttributes="Bold" />
                    </Grid>
                    <Grid ColumnDefinitions="*,Auto">
                        <Label Text="Genus"
                               TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
                        <Label Grid.Column="1"
                               Text="{Binding Genus}"
                               FontAttributes="Bold" />
                    </Grid>
                </VerticalStackLayout>
            </ContentPage>
        </DataTemplate>
    </TabbedPage.ItemTemplate>
</TabbedPage>
```

::: moniker-end

::: moniker range="<=net-maui-10.0"

In this example, each tab consists of a <xref:Microsoft.Maui.Controls.ContentPage> object that uses <xref:Microsoft.Maui.Controls.Image> and <xref:Microsoft.Maui.Controls.Label> objects to display data for the tab:

::: moniker-end

::: moniker range=">=net-maui-11.0"

In this example, each tab consists of a <xref:Microsoft.Maui.Controls.ContentPage> object that uses <xref:Microsoft.Maui.Controls.Border>, <xref:Microsoft.Maui.Controls.Image>, <xref:Microsoft.Maui.Controls.Label>, and <xref:Microsoft.Maui.Controls.Grid> objects to display data for the tab. The `PhotoUrl` property of each `MonkeyDataModel` object holds the file name of an image that's bundled with the app as a `MauiImage`, rather than a URL:

::: moniker-end

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/tabbedpage/tabbedpage.png" alt-text="Screenshot of a .NET MAUI TabbedPage.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/tabbedpage/tabbedpage-net11.png" alt-text="Screenshot of a .NET MAUI TabbedPage.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

## Display badges on tabs

In .NET 11, a badge can be displayed on each child page of a <xref:Microsoft.Maui.Controls.TabbedPage>. Set the following attached properties on the child page:

- `TabbedPage.BadgeText`, of type `string`, is the text displayed on the badge. Set it to a non-empty value to show text, an empty string to show a dot, or `null` to hide the badge. The default value is `null`.
- `TabbedPage.BadgeColor`, of type <xref:Microsoft.Maui.Graphics.Color>, is the background color of the badge. When this property is `null`, the platform default color is used.
- `TabbedPage.BadgeTextColor`, of type <xref:Microsoft.Maui.Graphics.Color>, is the text color of the badge. When this property is `null`, the platform default color is used.

The following example displays a badge on the **Inbox** tab:

```xaml
<TabbedPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            x:Class="TabbedPageDemo.MainPage">
    <ContentPage x:Name="inboxPage"
                 Title="Inbox"
                 IconImageSource="inbox.png"
                 TabbedPage.BadgeText="3"
                 TabbedPage.BadgeColor="Red"
                 TabbedPage.BadgeTextColor="White" />
    <ContentPage Title="Sent"
                 IconImageSource="sent.png" />
</TabbedPage>
```

These properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects. Therefore, they can be data-bound and updated at runtime. You can also update them with the `SetBadgeText`, `SetBadgeColor`, and `SetBadgeTextColor` methods:

```csharp
TabbedPage.SetBadgeText(inboxPage, "4");
TabbedPage.SetBadgeColor(inboxPage, Colors.Orange);
TabbedPage.SetBadgeTextColor(inboxPage, Colors.Black);
```

Set the badge text to `null` to remove the badge:

```csharp
TabbedPage.SetBadgeText(inboxPage, null);
```

Badge rendering varies by platform:

- **iOS and Mac Catalyst** use `UITabBarItem.BadgeValue`, `BadgeColor`, and `SetBadgeTextAttributes`. On iOS 18 and Mac Catalyst 18 or later, the system tab bar may ignore custom badge colors and instead display the system red background and white text.
- **Tizen** exposes the attached properties, but doesn't display badges.

::: moniker-end

## Navigate within a tab

Navigation can be performed within a tab, provided that the <xref:Microsoft.Maui.Controls.ContentPage> object is wrapped in a <xref:Microsoft.Maui.Controls.NavigationPage> object:

```xaml
<TabbedPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            xmlns:local="clr-namespace:TabbedPageWithNavigationPage"
            x:Class="TabbedPageWithNavigationPage.MainPage">
    <local:TodayPage />
    <NavigationPage Title="Schedule"
                    IconImageSource="schedule.png">
        <x:Arguments>
            <local:SchedulePage />
        </x:Arguments>
    </NavigationPage>
</TabbedPage>
```

In this example, the <xref:Microsoft.Maui.Controls.TabbedPage> is populated with two <xref:Microsoft.Maui.Controls.Page> objects. The first child is a <xref:Microsoft.Maui.Controls.ContentPage> object, and the second child is a <xref:Microsoft.Maui.Controls.NavigationPage> object containing a <xref:Microsoft.Maui.Controls.ContentPage> object.

When a <xref:Microsoft.Maui.Controls.ContentPage> is wrapped in a <xref:Microsoft.Maui.Controls.NavigationPage>, forward page navigation can be performed by calling the `PushAsync` method on the `Navigation` property of the <xref:Microsoft.Maui.Controls.ContentPage> object:

```csharp
await Navigation.PushAsync(new UpcomingAppointmentsPage());
```

For more information about performing navigation using the <xref:Microsoft.Maui.Controls.NavigationPage> class, see [NavigationPage](navigationpage.md).

> [!WARNING]
> While a <xref:Microsoft.Maui.Controls.NavigationPage> can be placed in a  <xref:Microsoft.Maui.Controls.TabbedPage>, it's not recommended to place a <xref:Microsoft.Maui.Controls.TabbedPage> into a <xref:Microsoft.Maui.Controls.NavigationPage>.

::: moniker range=">=net-maui-11.0"

## TabbedPage on iOS and Mac Catalyst

Starting in .NET 11, <xref:Microsoft.Maui.Controls.TabbedPage> uses a handler on iOS and Mac Catalyst, rather than the compatibility renderer that was used in previous releases. This aligns iOS and Mac Catalyst with Android, Windows, and Tizen, which already used a handler, and means that <xref:Microsoft.Maui.Controls.TabbedPage> uses the same handler architecture as other .NET MAUI controls on every platform.

This change is enabled by default and isn't gated behind a feature switch. Other platforms are unaffected, because they already used a handler for <xref:Microsoft.Maui.Controls.TabbedPage>.

> [!NOTE]
> The <xref:Microsoft.Maui.Controls.NavigationPage> control also moved from a compatibility renderer to a handler on iOS and Mac Catalyst in .NET 11. For more information, see [NavigationPage on iOS and Mac Catalyst](navigationpage.md#navigationpage-on-ios-and-mac-catalyst).

Existing <xref:Microsoft.Maui.Controls.TabbedPage> functionality is preserved by the handler, including:

- Tab titles, icons, and selection, and adding or removing child pages at runtime.
- The `BarBackground`, `BarBackgroundColor`, `BarTextColor`, `SelectedTabColor`, and `UnselectedTabColor` properties.
- The **More** tab, which appears when there are more than five tabs.
- The `TranslucencyMode` platform-specific. For more information, see [TabbedPage translucent tab bar on iOS](~/ios/platform-specifics/tabbedpage-translucent-tabbar.md).

However, apps that subclass the compatibility renderer are affected. A <xref:Microsoft.Maui.Controls.TabbedPage> is no longer displayed by `Microsoft.Maui.Controls.Handlers.Compatibility.TabbedRenderer`, and so a custom renderer that derives from it is no longer used unless you register it explicitly.

### Use the compatibility renderer

If your app depends on the compatibility renderer, you can continue to use it by registering it for <xref:Microsoft.Maui.Controls.TabbedPage> with <xref:Microsoft.Maui.Hosting.HandlerMauiAppBuilderExtensions.ConfigureMauiHandlers%2A> in your `MauiProgram` class:

```csharp
builder.ConfigureMauiHandlers(handlers =>
{
#if IOS || MACCATALYST
    handlers.AddHandler<TabbedPage, Microsoft.Maui.Controls.Handlers.Compatibility.TabbedRenderer>();
#endif
});
```

If you've derived a custom renderer from `TabbedRenderer`, register your own type instead.

> [!IMPORTANT]
> Registering the compatibility renderer is intended as a temporary migration step. You should migrate any custom renderers to the handler architecture. For more information, see [Migrate iOS TabbedPage renderers](~/migration/custom-renderers.md#migrate-ios-tabbedpage-renderers).

::: moniker-end
