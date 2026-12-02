---
title: "FlyoutPage"
description: "The .NET MAUI FlyoutPage is a page that manages two related pages of information – a flyout page that presents items, and a detail page that presents details about items on the flyout page."
ms.date: 12/02/2026
ai-usage: ai-assisted
---

# FlyoutPage

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/navigation-flyoutpagenavigation)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The flyout screenshot in this article comes from the FlyoutPageNavigation sample, which adds its own styling, such as a header above the list, a surface color, wider item padding, and a selection highlight. The examples in this article omit that styling.

::: moniker-end

:::image type="content" source="media/flyoutpage/pages.png" alt-text=".NET MAUI FlyoutPage." border="false":::

The .NET Multi-platform App UI (.NET MAUI) <xref:Microsoft.Maui.Controls.FlyoutPage> is a page that manages two related pages of information – a flyout page that presents items, and a detail page that presents details about items on the flyout page.

A <xref:Microsoft.Maui.Controls.FlyoutPage> has two layout behaviors:

- In a popover layout, the detail page covers or partially covers the flyout page. Selecting an item on the flyout page will navigate to the corresponding detail page. Apps running on phones always use this layout behavior.
- In a split layout, the flyout page is displayed on the left and the detail page is on the right. Apps running on tablets or the desktop can use this layout behavior, with Windows using it by default.

For more information about layout behavior, see [Layout behavior](#layout-behavior).

<xref:Microsoft.Maui.Controls.FlyoutPage> defines the following properties:

- `Detail`, of type <xref:Microsoft.Maui.Controls.Page>, defines the detail page displayed for the selected item in the flyout page.
- `Flyout`, of type <xref:Microsoft.Maui.Controls.Page>, defines the flyout page.
- `FlyoutLayoutBehavior`, of type `FlyoutLayoutBehavior`, indicates the layout behavior of flyout and detail pages.
- `IsGestureEnabled`, of type `bool`, determines whether a swipe gesture will switch between flyout and detail pages. The default value of this property is `true`.
- `IsPresented`, of type `bool`, determines whether the flyout or detail page is displayed. The default value of this property is `false`, which displays the detail page. It should be set to `true` to display the flyout page.

The `IsGestureEnabled`, `IsPresented`, and `FlyoutLayoutBehavior` properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that they can be targets of data bindings, and styled.

<xref:Microsoft.Maui.Controls.FlyoutPage> also defines an `IsPresentedChanged` event, that's raised when the `IsPresented` property changes value.

> [!WARNING]
> <xref:Microsoft.Maui.Controls.FlyoutPage> is incompatible with .NET MAUI Shell apps, and an exception will be thrown if you attempt to use <xref:Microsoft.Maui.Controls.FlyoutPage> in a Shell app. For more information about Shell apps, see [Shell](~/fundamentals/shell/index.md).

::: moniker range=">=net-maui-11.0"

## FlyoutPage on iOS and Mac Catalyst

Starting in .NET 11, <xref:Microsoft.Maui.Controls.FlyoutPage> uses <xref:Microsoft.Maui.Handlers.FlyoutViewHandler> by default on iOS and Mac Catalyst. In earlier releases, it used the `Microsoft.Maui.Controls.Handlers.Compatibility.PhoneFlyoutPageRenderer` compatibility renderer.

If your app has a custom renderer that derives from `PhoneFlyoutPageRenderer`, register your renderer explicitly with <xref:Microsoft.Maui.Hosting.HandlerMauiAppBuilderExtensions.ConfigureMauiHandlers%2A>:

```csharp
builder.ConfigureMauiHandlers(handlers =>
{
#if IOS || MACCATALYST
    handlers.AddHandler<FlyoutPage, MyPhoneFlyoutPageRenderer>();
#endif
});
```

To use the built-in compatibility renderer during migration, replace `MyPhoneFlyoutPageRenderer` with `Microsoft.Maui.Controls.Handlers.Compatibility.PhoneFlyoutPageRenderer`.

> [!IMPORTANT]
> Compatibility renderer registration is a temporary migration step. Migrate custom renderers to the handler architecture. For more information, see [Migrate iOS FlyoutPage renderers](~/migration/custom-renderers.md#migrate-ios-flyoutpage-renderers).

::: moniker-end

## Create a FlyoutPage

To create a flyout page, create a <xref:Microsoft.Maui.Controls.FlyoutPage> object and set its `Flyout` and `Detail` properties. The `Flyout` property should be set to a <xref:Microsoft.Maui.Controls.ContentPage> object, and the `Detail` property should be set to a <xref:Microsoft.Maui.Controls.TabbedPage>, <xref:Microsoft.Maui.Controls.NavigationPage>, or <xref:Microsoft.Maui.Controls.ContentPage> object. This will help to ensure a consistent user experience across all platforms.

> [!IMPORTANT]
> A <xref:Microsoft.Maui.Controls.FlyoutPage> is designed to be the root page of an app, and using it as a child page in other page types could result in unexpected and inconsistent behavior.

The following example shows a <xref:Microsoft.Maui.Controls.FlyoutPage> that sets the `Flyout` and `Detail` properties:

```xaml
<FlyoutPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
            xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
            xmlns:local="clr-namespace:FlyoutPageNavigation"
            x:Class="FlyoutPageNavigation.MainPage">
    <FlyoutPage.Flyout>
        <local:FlyoutMenuPage x:Name="flyoutPage" />
    </FlyoutPage.Flyout>
    <FlyoutPage.Detail>
        <NavigationPage>
            <x:Arguments>
                <local:ContactsPage />
            </x:Arguments>
        </NavigationPage>
    </FlyoutPage.Detail>
</FlyoutPage>
```

In this example, the `Flyout` property is set to a <xref:Microsoft.Maui.Controls.ContentPage> object, and the `Detail` property is set to a <xref:Microsoft.Maui.Controls.NavigationPage> containing a <xref:Microsoft.Maui.Controls.ContentPage> object.

The following example shows the definition of the `FlyoutMenuPage` object, which is of type <xref:Microsoft.Maui.Controls.ContentPage>:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:FlyoutPageNavigation"
             x:Class="FlyoutPageNavigation.FlyoutMenuPage"
             Padding="0,40,0,0"
             IconImageSource="hamburger.png"
             Title="Personal Organiser">
    <CollectionView x:Name="collectionView"
                    x:FieldModifier="public"
                    SelectionMode="Single">
        <CollectionView.ItemsSource>
            <x:Array Type="{x:Type local:FlyoutPageItem}">
                <local:FlyoutPageItem Title="Contacts"
                                      IconSource="contacts.png"
                                      TargetType="{x:Type local:ContactsPage}" />
                <local:FlyoutPageItem Title="TodoList"
                                      IconSource="todo.png"
                                      TargetType="{x:Type local:TodoListPage}" />
                <local:FlyoutPageItem Title="Reminders"
                                      IconSource="reminders.png"
                                      TargetType="{x:Type local:ReminderPage}" />
            </x:Array>
        </CollectionView.ItemsSource>
        <CollectionView.ItemTemplate>
            <DataTemplate x:DataType="local:FlyoutPageItem">
                <Grid Padding="5,10">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="30"/>
                        <ColumnDefinition Width="*" />
                    </Grid.ColumnDefinitions>
                    <Image Source="{Binding IconSource}" />
                    <Label Grid.Column="1"
                           Margin="20,0"
                           Text="{Binding Title}"
                           FontSize="20"
                           FontAttributes="Bold"
                           VerticalOptions="Center" />
                </Grid>
            </DataTemplate>
        </CollectionView.ItemTemplate>
    </CollectionView>
</ContentPage>
```

In this example, the flyout page consists of a <xref:Microsoft.Maui.Controls.CollectionView> that's populated with data by setting its `ItemsSource` property to an array of `FlyoutPageItem` objects. The following example shows the definition of the `FlyoutPageItem` class:

```csharp
public class FlyoutPageItem
{
    public string Title { get; set; } = string.Empty;
    public string IconSource { get; set; } = string.Empty;
    public Type TargetType { get; set; } = typeof(Page);
}
```

A <xref:Microsoft.Maui.Controls.DataTemplate> is assigned to the `CollectionView.ItemTemplate` property, to display each `FlyoutPageItem`. The <xref:Microsoft.Maui.Controls.DataTemplate> contains a <xref:Microsoft.Maui.Controls.Grid> that consists of an <xref:Microsoft.Maui.Controls.Image> and a <xref:Microsoft.Maui.Controls.Label>. The <xref:Microsoft.Maui.Controls.Image> displays the `IconSource` property value, and the <xref:Microsoft.Maui.Controls.Label> displays the `Title` property value, for each `FlyoutPageItem`. In addition, the flyout page has its `Title` and `IconImageSource` properties set. The icon will appear on the detail page, provided that the detail page has a title bar.

> [!NOTE]
> The `Flyout` page must have its `Title` property set, or an exception will occur.

The following screenshot shows the resulting flyout:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/flyoutpage/flyout.png" alt-text=".NET MAUI flyout.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/flyoutpage/flyout-net11.png" alt-text=".NET MAUI flyout.":::

::: moniker-end

### Create and display the detail page

The `FlyoutMenuPage` object contains a <xref:Microsoft.Maui.Controls.CollectionView> that's referenced from the `MainPage` class. This allows the `MainPage` class to register a handler for the `SelectionChanged` event. This enables the `MainPage` object to set the `Detail` property to the page that represents the selected <xref:Microsoft.Maui.Controls.CollectionView> item. The following example shows the event handler:

```csharp
public partial class MainPage : FlyoutPage
{
    public MainPage()
    {
        ...
        flyoutPage.collectionView.SelectionChanged += OnSelectionChanged;
    }

    void OnSelectionChanged(object? sender, SelectionChangedEventArgs e)
    {
        var item = e.CurrentSelection.FirstOrDefault() as FlyoutPageItem;
        if (item != null)
        {
            Detail = new NavigationPage((Page)Activator.CreateInstance(item.TargetType)!);
            flyoutPage.collectionView.SelectedItem = null;
            if (!((IFlyoutPageController)this).ShouldShowSplitMode)
                IsPresented = false;
        }
    }
}
```

In this example, the `OnSelectionChanged` event handler retrieves the `CurrentSelection` from the <xref:Microsoft.Maui.Controls.CollectionView> object and sets the detail page to an instance of the page type stored in the `TargetType` property of the `FlyoutPageItem`. It then clears the selection, so that selecting the same item again raises the `SelectionChanged` event. Clearing the selection also raises the `SelectionChanged` event, with an empty `CurrentSelection`, which the `null` check ignores. The detail page is displayed by setting the `FlyoutPage.IsPresented` property to `false`, provided that the `FlyoutPage` isn't using a split layout. When the `FlyoutPage` is using a split layout, the flyout and detail pages are both displayed and so it's not necessary to set the `FlyoutPage.IsPresented` property.

## Layout behavior

How the <xref:Microsoft.Maui.Controls.FlyoutPage> displays the flyout and detail pages depends on the form factor of the device the app is running on, the orientation of the device, and the value of the `FlyoutLayoutBehavior` property. This property should be set to a value of the `FlyoutLayoutBehavior` enumeration, which defines the following members:

- `Default` – pages are displayed using the platform default.
- `Popover` – the flyout page covers, or partially covers the detail page.
- `Split` – the flyout page is displayed on the left and the detail page is on the right.
- `SplitOnLandscape` – a split screen is used when the device is in landscape orientation.
- `SplitOnPortrait` – a split screen is used when the device is in portrait orientation.

The following example shows how to set the `FlyoutLayoutBehavior` property on a <xref:Microsoft.Maui.Controls.FlyoutPage>:

```xaml
<FlyoutPage ...
            FlyoutLayoutBehavior="Split">
  ...
</FlyoutPage>
```

> [!IMPORTANT]
> The value of the `FlyoutLayoutBehavior` property only affects apps running on tablets or the desktop. Apps running on phones always have the `Popover` behavior.
