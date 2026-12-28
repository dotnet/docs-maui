---
title: "ScrollView"
description: "The .NET MAUI ScrollView is a layout that's capable of scrolling its content."
ms.date: 11/29/2026
ai-usage: ai-assisted
---

# ScrollView

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/userinterface-scrollview)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The screenshots in this article come from the ScrollViewDemos sample, which adds its own styling, such as fonts, accent colors, and a surface around each example. The examples in this article omit that styling, and use the sample's colors as literal values.

::: moniker-end

The .NET Multi-platform App UI (.NET MAUI) <xref:Microsoft.Maui.Controls.ScrollView> is a view that's capable of scrolling its content. By default, <xref:Microsoft.Maui.Controls.ScrollView> scrolls its content vertically. A <xref:Microsoft.Maui.Controls.ScrollView> can only have a single child, although this can be other layouts.

<xref:Microsoft.Maui.Controls.ScrollView> defines the following properties:

- `Content`, of type <xref:Microsoft.Maui.Controls.View>, represents the content to display in the <xref:Microsoft.Maui.Controls.ScrollView>.
- `ContentSize`, of type `Size`, represents the size of the content. This is a read-only property.
- `HorizontalScrollBarVisibility`, of type `ScrollBarVisibility`, represents when the horizontal scroll bar is visible.
- `Orientation`, of type `ScrollOrientation`, represents the scrolling direction of the <xref:Microsoft.Maui.Controls.ScrollView>. The default value of this property is `Vertical`.
- `ScrollX`, of type `double`, indicates the current X scroll position. The default value of this read-only property is 0.
- `ScrollY`, of type `double`, indicates the current Y scroll position. The default value of this read-only property is 0.
- `VerticalScrollBarVisibility`,  of type `ScrollBarVisibility`, represents when the vertical scroll bar is visible.

These properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, with the exception of the `Content` property, which means that they can be targets of data bindings and styled.

The `Content` property is the [`ContentProperty`](xref:Microsoft.Maui.Controls.ContentPropertyAttribute) of the <xref:Microsoft.Maui.Controls.ScrollView> class, and therefore does not need to be explicitly set from XAML.

> [!WARNING]
> <xref:Microsoft.Maui.Controls.ScrollView> objects should not be nested. In addition, <xref:Microsoft.Maui.Controls.ScrollView> objects should not be nested with other controls that provide scrolling, such as <xref:Microsoft.Maui.Controls.CollectionView>, <xref:Microsoft.Maui.Controls.ListView>, and <xref:Microsoft.Maui.Controls.WebView>.

## ScrollView as a root layout

A <xref:Microsoft.Maui.Controls.ScrollView> can only have a single child, which can be other layouts. It's therefore common for a <xref:Microsoft.Maui.Controls.ScrollView> to be the root layout on a page. To scroll its child content, <xref:Microsoft.Maui.Controls.ScrollView> computes the difference between the height of its content and its own height. That difference is the amount that the <xref:Microsoft.Maui.Controls.ScrollView> can scroll its content.

A <xref:Microsoft.Maui.Controls.StackLayout> will often be the child of a <xref:Microsoft.Maui.Controls.ScrollView>. In this scenario, the <xref:Microsoft.Maui.Controls.ScrollView> causes the <xref:Microsoft.Maui.Controls.StackLayout> to be as tall as the sum of the heights of its children. Then the <xref:Microsoft.Maui.Controls.ScrollView> can determine the amount that its content can be scrolled. For more information about the <xref:Microsoft.Maui.Controls.StackLayout>, see [StackLayout](~/user-interface/layouts/stacklayout.md).

> [!CAUTION]
> In a vertical <xref:Microsoft.Maui.Controls.ScrollView>, avoid setting the `VerticalOptions` property to `Start`, `Center`, or `End`. Doing so tells the <xref:Microsoft.Maui.Controls.ScrollView> to be only as tall as it needs to be, which could be zero. While .NET MAUI protects against this eventuality, it's best to avoid code that suggests something you don't want to happen.

The following XAML example has a <xref:Microsoft.Maui.Controls.ScrollView> as a root layout on a page:

::: moniker range="<=net-maui-10.0"

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:ScrollViewDemos"
             x:Class="ScrollViewDemos.Views.XAML.ColorListPage"
             Title="ScrollView demo">
    <ScrollView Margin="20">
        <StackLayout BindableLayout.ItemsSource="{x:Static local:NamedColor.All}">
            <BindableLayout.ItemTemplate>
                <DataTemplate x:DataType="local:NamedColor">
                    <StackLayout Orientation="Horizontal">
                        <BoxView Color="{Binding Color}"
                                 HeightRequest="32"
                                 WidthRequest="32"
                                 VerticalOptions="Center" />
                        <Label Text="{Binding FriendlyName}"
                               FontSize="24"
                               VerticalOptions="Center" />
                    </StackLayout>
                </DataTemplate>
            </BindableLayout.ItemTemplate>
        </StackLayout>
    </ScrollView>
</ContentPage>

```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:ScrollViewDemos"
             x:Class="ScrollViewDemos.Views.XAML.ColorListPage"
             Title="Color list in XAML">
    <ScrollView>
        <VerticalStackLayout Padding="16,8"
                             BindableLayout.ItemsSource="{x:Static local:NamedColor.All}">
            <BindableLayout.ItemTemplate>
                <DataTemplate x:DataType="local:NamedColor">
                    <Grid ColumnDefinitions="Auto,*"
                          ColumnSpacing="14"
                          Padding="0,6">
                        <Border Stroke="#E3E0EC"
                                StrokeThickness="1"
                                StrokeShape="RoundRectangle 8"
                                VerticalOptions="Center">
                            <BoxView Color="{Binding Color}"
                                     HeightRequest="32"
                                     WidthRequest="32"
                                     VerticalOptions="Center" />
                        </Border>
                        <Label Grid.Column="1"
                               Text="{Binding FriendlyName}"
                               FontSize="24"
                               VerticalOptions="Center" />
                    </Grid>
                </DataTemplate>
            </BindableLayout.ItemTemplate>
        </VerticalStackLayout>
    </ScrollView>
</ContentPage>

```

::: moniker-end

::: moniker range="<=net-maui-10.0"

In this example, the <xref:Microsoft.Maui.Controls.ScrollView> has its content set to a <xref:Microsoft.Maui.Controls.StackLayout> that uses a bindable layout to display the `Colors` fields defined by .NET MAUI. By default, a <xref:Microsoft.Maui.Controls.ScrollView> scrolls vertically, which reveals more content:

::: moniker-end

::: moniker range=">=net-maui-11.0"

In this example, the <xref:Microsoft.Maui.Controls.ScrollView> has its content set to a <xref:Microsoft.Maui.Controls.VerticalStackLayout> that uses a bindable layout to display the `Colors` fields defined by .NET MAUI. By default, a <xref:Microsoft.Maui.Controls.ScrollView> scrolls vertically, which reveals more content:

::: moniker-end

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/scrollview/root-layout.png" alt-text="Screenshot of a root ScrollView layout.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/scrollview/root-layout-net11.png" alt-text="Screenshot of a root ScrollView layout.":::

::: moniker-end

The equivalent C# code is:

::: moniker range="<=net-maui-10.0"

```csharp
public class ColorListPage : ContentPage
{
    public ColorListPage()
    {
        DataTemplate dataTemplate = new DataTemplate(() =>
        {
            BoxView boxView = new BoxView
            {
                HeightRequest = 32,
                WidthRequest = 32,
                VerticalOptions = LayoutOptions.Center
            };
            boxView.SetBinding(BoxView.ColorProperty, static (NamedColor nc) => nc.Color);

            Label label = new Label
            {
                FontSize = 24,
                VerticalOptions = LayoutOptions.Center
            };
            label.SetBinding(Label.TextProperty, static (NamedColor nc) => nc.FriendlyName);

            StackLayout horizontalStackLayout = new StackLayout
            {
                Orientation = StackOrientation.Horizontal
            };
            horizontalStackLayout.Add(boxView);
            horizontalStackLayout.Add(label);

            return horizontalStackLayout;
        });

        StackLayout stackLayout = new StackLayout();
        BindableLayout.SetItemsSource(stackLayout, NamedColor.All);
        BindableLayout.SetItemTemplate(stackLayout, dataTemplate);

        ScrollView scrollView = new ScrollView
        {
            Margin = new Thickness(20),
            Content = stackLayout
        };

        Title = "ScrollView demo";
        Content = scrollView;
    }
}
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```csharp
using Microsoft.Maui.Controls.Shapes;

public class ColorListPage : ContentPage
{
    public ColorListPage()
    {
        DataTemplate dataTemplate = new DataTemplate(() =>
        {
            BoxView boxView = new BoxView
            {
                HeightRequest = 32,
                WidthRequest = 32,
                VerticalOptions = LayoutOptions.Center
            };
            boxView.SetBinding(BoxView.ColorProperty, static (NamedColor nc) => nc.Color);

            Label label = new Label
            {
                FontSize = 24,
                VerticalOptions = LayoutOptions.Center
            };
            label.SetBinding(Label.TextProperty, static (NamedColor nc) => nc.FriendlyName);

            Border swatch = new Border
            {
                Stroke = Color.FromArgb("#E3E0EC"),
                StrokeThickness = 1,
                StrokeShape = new RoundRectangle { CornerRadius = 8 },
                VerticalOptions = LayoutOptions.Center,
                Content = boxView
            };

            Grid row = new Grid
            {
                ColumnSpacing = 14,
                Padding = new Thickness(0, 6),
                ColumnDefinitions =
                {
                    new ColumnDefinition(GridLength.Auto),
                    new ColumnDefinition(GridLength.Star)
                }
            };
            row.Add(swatch, 0, 0);
            row.Add(label, 1, 0);

            return row;
        });

        VerticalStackLayout stackLayout = new VerticalStackLayout { Padding = new Thickness(16, 8) };
        BindableLayout.SetItemsSource(stackLayout, NamedColor.All);
        BindableLayout.SetItemTemplate(stackLayout, dataTemplate);

        ScrollView scrollView = new ScrollView
        {
            Content = stackLayout
        };

        Title = "Color list in code";
        Content = scrollView;
    }
}
```

::: moniker-end

For more information about bindable layouts, see [BindableLayout](~/user-interface/layouts/bindablelayout.md).

## ScrollView as a child layout

A <xref:Microsoft.Maui.Controls.ScrollView> can be a child layout to a different parent layout.

A <xref:Microsoft.Maui.Controls.ScrollView> will often be the child of a <xref:Microsoft.Maui.Controls.Grid>. A <xref:Microsoft.Maui.Controls.ScrollView> requires a specific height to compute the difference between the height of its content and its own height, with the difference being the amount that the <xref:Microsoft.Maui.Controls.ScrollView> can scroll its content. When a <xref:Microsoft.Maui.Controls.ScrollView> is the child of a <xref:Microsoft.Maui.Controls.Grid>, it doesn't receive a specific height. The <xref:Microsoft.Maui.Controls.Grid> wants the <xref:Microsoft.Maui.Controls.ScrollView> to be as short as possible, which is either the height of the <xref:Microsoft.Maui.Controls.ScrollView> contents or zero. To handle this scenario, the `RowDefinition` of the <xref:Microsoft.Maui.Controls.Grid> row that contains the <xref:Microsoft.Maui.Controls.ScrollView> should be set to `*`. This will cause the <xref:Microsoft.Maui.Controls.Grid> to give the <xref:Microsoft.Maui.Controls.ScrollView> all the extra space not required by the other children, and the <xref:Microsoft.Maui.Controls.ScrollView> will then have a specific height.

The following XAML example has a <xref:Microsoft.Maui.Controls.ScrollView> as a child layout to a <xref:Microsoft.Maui.Controls.Grid>:

::: moniker range="<=net-maui-10.0"

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="ScrollViewDemos.Views.XAML.BlackCatPage"
             Title="ScrollView as a child layout demo">
    <Grid Margin="20"
          RowDefinitions="Auto,*,Auto">
        <Label Text="THE BLACK CAT by Edgar Allan Poe"
               FontSize="14"
               FontAttributes="Bold"
               HorizontalOptions="Center" />
        <ScrollView x:Name="scrollView"
                    Grid.Row="1"
                    VerticalOptions="Fill"
                    Scrolled="OnScrollViewScrolled">
            <StackLayout>
                <Label Text="FOR the most wild, yet most homely narrative which I am about to pen, I neither expect nor solicit belief. Mad indeed would I be to expect it, in a case where my very senses reject their own evidence. Yet, mad am I not -- and very surely do I not dream. But to-morrow I die, and to-day I would unburthen my soul. My immediate purpose is to place before the world, plainly, succinctly, and without comment, a series of mere household events. In their consequences, these events have terrified -- have tortured -- have destroyed me. Yet I will not attempt to expound them. To me, they have presented little but Horror -- to many they will seem less terrible than barroques. Hereafter, perhaps, some intellect may be found which will reduce my phantasm to the common-place -- some intellect more calm, more logical, and far less excitable than my own, which will perceive, in the circumstances I detail with awe, nothing more than an ordinary succession of very natural causes and effects." />
                <!-- More Label objects go here -->
            </StackLayout>
        </ScrollView>
        <Button Grid.Row="2"
                Text="Scroll to end"
                Clicked="OnButtonClicked" />
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="ScrollViewDemos.Views.XAML.BlackCatPage"
             Title="The Black Cat in XAML">
    <Grid Padding="20,8,20,24"
          RowSpacing="16"
          RowDefinitions="Auto,*,Auto">
        <VerticalStackLayout Spacing="6">
            <Label Text="The Black Cat"
                   FontSize="28"
                   FontAttributes="Bold" />
            <Label Text="by Edgar Allan Poe"
                   FontSize="13"
                   TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
        </VerticalStackLayout>
        <ScrollView x:Name="scrollView"
                    Grid.Row="1"
                    VerticalOptions="Fill"
                    Scrolled="OnScrollViewScrolled">
            <VerticalStackLayout Padding="20,16,20,0"
                                 Spacing="14">
                <Label LineHeight="1.25"
                       Text="FOR the most wild, yet most homely narrative which I am about to pen, I neither expect nor solicit belief. Mad indeed would I be to expect it, in a case where my very senses reject their own evidence. Yet, mad am I not -- and very surely do I not dream. But to-morrow I die, and to-day I would unburthen my soul. My immediate purpose is to place before the world, plainly, succinctly, and without comment, a series of mere household events. In their consequences, these events have terrified -- have tortured -- have destroyed me. Yet I will not attempt to expound them. To me, they have presented little but Horror -- to many they will seem less terrible than barroques. Hereafter, perhaps, some intellect may be found which will reduce my phantasm to the common-place -- some intellect more calm, more logical, and far less excitable than my own, which will perceive, in the circumstances I detail with awe, nothing more than an ordinary succession of very natural causes and effects." />
                <!-- More Label objects go here -->
            </VerticalStackLayout>
        </ScrollView>
        <Button Grid.Row="2"
                Text="Scroll to end"
                Clicked="OnButtonClicked" />
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range="<=net-maui-10.0"

In this example, the root layout is a <xref:Microsoft.Maui.Controls.Grid> that has a <xref:Microsoft.Maui.Controls.Label>, <xref:Microsoft.Maui.Controls.ScrollView>, and <xref:Microsoft.Maui.Controls.Button> as its children. The <xref:Microsoft.Maui.Controls.ScrollView> has a <xref:Microsoft.Maui.Controls.StackLayout> as its content, with the <xref:Microsoft.Maui.Controls.StackLayout> containing multiple <xref:Microsoft.Maui.Controls.Label> objects. This arrangement ensures that the first <xref:Microsoft.Maui.Controls.Label> is always on-screen, while text displayed by the other <xref:Microsoft.Maui.Controls.Label> objects can be scrolled:

::: moniker-end

::: moniker range=">=net-maui-11.0"

In this example, the root layout is a <xref:Microsoft.Maui.Controls.Grid> that has a <xref:Microsoft.Maui.Controls.VerticalStackLayout>, <xref:Microsoft.Maui.Controls.ScrollView>, and <xref:Microsoft.Maui.Controls.Button> as its children. The <xref:Microsoft.Maui.Controls.ScrollView> has a <xref:Microsoft.Maui.Controls.VerticalStackLayout> as its content, with the <xref:Microsoft.Maui.Controls.VerticalStackLayout> containing multiple <xref:Microsoft.Maui.Controls.Label> objects. This arrangement ensures that the title and author in the first <xref:Microsoft.Maui.Controls.VerticalStackLayout> are always on-screen, while text displayed by the <xref:Microsoft.Maui.Controls.Label> objects in the <xref:Microsoft.Maui.Controls.ScrollView> can be scrolled:

::: moniker-end

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/scrollview/child-layout.png" alt-text="Screenshot of a child ScrollView layout.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/scrollview/child-layout-net11.png" alt-text="Screenshot of a child ScrollView layout.":::

::: moniker-end

The equivalent C# code is:

::: moniker range="<=net-maui-10.0"

```csharp
public class BlackCatPage : ContentPage
{
    public BlackCatPage()
    {
        Label titleLabel = new Label
        {
            Text = "THE BLACK CAT by Edgar Allan Poe",
            // More properties set here to define the Label appearance
        };

        StackLayout stackLayout = new StackLayout();
        stackLayout.Add(new Label { Text = "FOR the most wild, yet most homely narrative which I am about to pen, I neither expect nor solicit belief. Mad indeed would I be to expect it, in a case where my very senses reject their own evidence. Yet, mad am I not -- and very surely do I not dream. But to-morrow I die, and to-day I would unburthen my soul. My immediate purpose is to place before the world, plainly, succinctly, and without comment, a series of mere household events. In their consequences, these events have terrified -- have tortured -- have destroyed me. Yet I will not attempt to expound them. To me, they have presented little but Horror -- to many they will seem less terrible than barroques. Hereafter, perhaps, some intellect may be found which will reduce my phantasm to the common-place -- some intellect more calm, more logical, and far less excitable than my own, which will perceive, in the circumstances I detail with awe, nothing more than an ordinary succession of very natural causes and effects." });
        // More Label objects go here

        ScrollView scrollView = new ScrollView();
        scrollView.Content = stackLayout;

        Button button = new Button { Text = "Scroll to end" };
        // ...

        Title = "ScrollView as a child layout demo";
        Grid grid = new Grid
        {
            Margin = new Thickness(20),
            RowDefinitions =
            {
                new RowDefinition { Height = new GridLength(0, GridUnitType.Auto) },
                new RowDefinition { Height = new GridLength(1, GridUnitType.Star) },
                new RowDefinition { Height = new GridLength(0, GridUnitType.Auto) }
            }
        };
        grid.Add(titleLabel);
        grid.Add(scrollView, 0, 1);
        grid.Add(button, 0, 2);

        Content = grid;
    }
}
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```csharp
public class BlackCatPage : ContentPage
{
    public BlackCatPage()
    {
        Label authorLabel = new Label { Text = "by Edgar Allan Poe", FontSize = 13 };
        authorLabel.SetAppThemeColor(Label.TextColorProperty, Color.FromArgb("#5B5670"), Color.FromArgb("#ADA8BF"));

        VerticalStackLayout header = new VerticalStackLayout
        {
            Spacing = 6,
            Children =
            {
                new Label { Text = "The Black Cat", FontSize = 28, FontAttributes = FontAttributes.Bold },
                authorLabel
            }
        };

        VerticalStackLayout stackLayout = new VerticalStackLayout
        {
            Padding = new Thickness(20, 16, 20, 0),
            Spacing = 14
        };
        stackLayout.Add(new Label { LineHeight = 1.25, Text = "FOR the most wild, yet most homely narrative which I am about to pen, I neither expect nor solicit belief. Mad indeed would I be to expect it, in a case where my very senses reject their own evidence. Yet, mad am I not -- and very surely do I not dream. But to-morrow I die, and to-day I would unburthen my soul. My immediate purpose is to place before the world, plainly, succinctly, and without comment, a series of mere household events. In their consequences, these events have terrified -- have tortured -- have destroyed me. Yet I will not attempt to expound them. To me, they have presented little but Horror -- to many they will seem less terrible than barroques. Hereafter, perhaps, some intellect may be found which will reduce my phantasm to the common-place -- some intellect more calm, more logical, and far less excitable than my own, which will perceive, in the circumstances I detail with awe, nothing more than an ordinary succession of very natural causes and effects." });
        // More Label objects go here

        ScrollView scrollView = new ScrollView();
        scrollView.Content = stackLayout;

        Button button = new Button { Text = "Scroll to end" };
        // ...

        Title = "The Black Cat in code";
        Grid grid = new Grid
        {
            Padding = new Thickness(20, 8, 20, 24),
            RowSpacing = 16,
            RowDefinitions =
            {
                new RowDefinition { Height = new GridLength(0, GridUnitType.Auto) },
                new RowDefinition { Height = new GridLength(1, GridUnitType.Star) },
                new RowDefinition { Height = new GridLength(0, GridUnitType.Auto) }
            }
        };
        grid.Add(header);
        grid.Add(scrollView, 0, 1);
        grid.Add(button, 0, 2);

        Content = grid;
    }
}
```

::: moniker-end

## Orientation

<xref:Microsoft.Maui.Controls.ScrollView> has an `Orientation` property, which represents the scrolling direction of the <xref:Microsoft.Maui.Controls.ScrollView>. This property is of type `ScrollOrientation`, which defines the following members:

- `Vertical` indicates that the <xref:Microsoft.Maui.Controls.ScrollView> will scroll vertically. This member is the default value of the `Orientation` property.
- `Horizontal` indicates that the <xref:Microsoft.Maui.Controls.ScrollView> will scroll horizontally.
- `Both` indicates that the <xref:Microsoft.Maui.Controls.ScrollView> will scroll horizontally and vertically.
- `Neither` indicates that the <xref:Microsoft.Maui.Controls.ScrollView> won't scroll.

> [!TIP]
> Scrolling can be disabled by setting the `Orientation` property to `Neither`.

## Detect scrolling

<xref:Microsoft.Maui.Controls.ScrollView> defines a `Scrolled` event that's raised to indicate that scrolling occurred. The `ScrolledEventArgs` object that accompanies the `Scrolled` event has `ScrollX` and `ScrollY` properties, both of type `double`.

> [!IMPORTANT]
> The `ScrolledEventArgs.ScrollX` and `ScrolledEventArgs.ScrollY` properties can have negative values, due to the bounce effect that occurs when scrolling back to the start of a <xref:Microsoft.Maui.Controls.ScrollView>.

The following XAML example shows a <xref:Microsoft.Maui.Controls.ScrollView> that sets an event handler for the `Scrolled` event:

```xaml
<ScrollView Scrolled="OnScrollViewScrolled">
    ...
</ScrollView>
```

The equivalent C# code is:

```csharp
ScrollView scrollView = new ScrollView();
scrollView.Scrolled += OnScrollViewScrolled;
```

In this example, the `OnScrollViewScrolled` event handler is executed when the `Scrolled` event fires:

```csharp
void OnScrollViewScrolled(object sender, ScrolledEventArgs e)
{
    Console.WriteLine($"ScrollX: {e.ScrollX}, ScrollY: {e.ScrollY}");
}
```

In this example, the `OnScrollViewScrolled` event handler outputs the values of the `ScrolledEventArgs` object that accompanies the event.

> [!NOTE]
> The `Scrolled` event is raised for user initiated scrolls, and for programmatic scrolls.

## Scroll programmatically

<xref:Microsoft.Maui.Controls.ScrollView> defines two `ScrollToAsync` methods, that asynchronously scroll the <xref:Microsoft.Maui.Controls.ScrollView>. One of the overloads scrolls to a specified position in the <xref:Microsoft.Maui.Controls.ScrollView>, while the other scrolls a specified element into view. Both overloads have an additional argument that can be used to indicate whether to animate the scroll.

> [!IMPORTANT]
> The `ScrollToAsync` methods will not result in scrolling when the `ScrollView.Orientation` property is set to `Neither`.

### Scroll a position into view

A position within a <xref:Microsoft.Maui.Controls.ScrollView> can be scrolled to with the `ScrollToAsync` method that accepts `double` `x` and `y` arguments. Given a vertical <xref:Microsoft.Maui.Controls.ScrollView> object named `scrollView`, the following example shows how to scroll to 150 device-independent units from the top of the <xref:Microsoft.Maui.Controls.ScrollView>:

```csharp
await scrollView.ScrollToAsync(0, 150, true);
```

The third argument to the `ScrollToAsync` is the `animated` argument, which determines whether a scrolling animation is displayed when programmatically scrolling a <xref:Microsoft.Maui.Controls.ScrollView>.

### Scroll an element into view

An element within a <xref:Microsoft.Maui.Controls.ScrollView> can be scrolled into view with the `ScrollToAsync` method that accepts <xref:Microsoft.Maui.Controls.Element> and `ScrollToPosition` arguments. Given a vertical <xref:Microsoft.Maui.Controls.ScrollView> named `scrollView`, and a <xref:Microsoft.Maui.Controls.Label> named `label`, the following example shows how to scroll an element into view:

```csharp
await scrollView.ScrollToAsync(label, ScrollToPosition.End, true);
```

The third argument to the `ScrollToAsync` is the `animated` argument, which determines whether a scrolling animation is displayed when programmatically scrolling a <xref:Microsoft.Maui.Controls.ScrollView>.

When scrolling an element into view, the exact position of the element after the scroll has completed can be set with the second argument, `position`, of the `ScrollToAsync` method. This argument accepts a `ScrollToPosition` enumeration member:

- `MakeVisible` indicates that the element should be scrolled until it's visible in the <xref:Microsoft.Maui.Controls.ScrollView>.
- `Start` indicates that the element should be scrolled to the start of the <xref:Microsoft.Maui.Controls.ScrollView>.
- `Center` indicates that the element should be scrolled to the center of the <xref:Microsoft.Maui.Controls.ScrollView>.
- `End` indicates that the element should be scrolled to the end of the <xref:Microsoft.Maui.Controls.ScrollView>.

## Scroll bar visibility

<xref:Microsoft.Maui.Controls.ScrollView> defines `HorizontalScrollBarVisibility` and `VerticalScrollBarVisibility` properties, which are backed by bindable properties. These properties get or set a `ScrollBarVisibility` enumeration value that represents whether the horizontal, or vertical, scroll bar is visible. The `ScrollBarVisibility` enumeration defines the following members:

- `Default` indicates the default scroll bar behavior for the platform, and is the default value of the `HorizontalScrollBarVisibility` and `VerticalScrollBarVisibility` properties.
- `Always` indicates that scroll bars will be visible, even when the content fits in the view.
- `Never` indicates that scroll bars will not be visible, even if the content doesn't fit in the view.
