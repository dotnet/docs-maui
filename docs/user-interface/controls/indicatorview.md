---
title: "IndicatorView"
description: "The .NET MAUI IndicatorView is a control that displays indicators that represent the number of items, and current position, in a CarouselView."
ms.date: 12/08/2026
ai-usage: ai-assisted
---

# IndicatorView

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/userinterface-indicatorview)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The screenshots in this article come from the IndicatorViewDemos sample, which adds its own styling, such as fonts, accent colors, and a surface around each example. The examples in this article omit that styling, and use the sample's colors as literal values.

::: moniker-end

The .NET Multi-platform App UI (.NET MAUI) <xref:Microsoft.Maui.Controls.IndicatorView> is a control that displays indicators that represent the number of items, and current position, in a <xref:Microsoft.Maui.Controls.CarouselView>:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/indicatorview/circles.png" alt-text="Screenshot of a CarouselView and IndicatorView.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/indicatorview/circles-net11.png" alt-text="Screenshot of a CarouselView and IndicatorView.":::

::: moniker-end

<xref:Microsoft.Maui.Controls.IndicatorView> defines the following properties:

- `Count`, of type `int`, the number of indicators.
- `HideSingle`, of type `bool`, indicates whether the indicator should be hidden when only one exists. The default value is `true`.
- `IndicatorColor`, of type <xref:Microsoft.Maui.Graphics.Color>, the color of the indicators.
- `IndicatorSize`, of type `double`, the size of the indicators. The default value is 6.0.
- `IndicatorLayout`, of type `Layout<View>`, defines the layout class used to render the <xref:Microsoft.Maui.Controls.IndicatorView>. This property is set by .NET MAUI, and does not typically need to be set by developers.
- `IndicatorTemplate`, of type <xref:Microsoft.Maui.Controls.DataTemplate>, the template that defines the appearance of each indicator.
- `IndicatorsShape`, of type `IndicatorShape`, the shape of each indicator.
- `ItemsSource`, of type `IEnumerable`, the collection that indicators will be displayed for. This property will automatically be set when the `CarouselView.IndicatorView` property is set.
- `MaximumVisible`, of type `int`, the maximum number of visible indicators. The default value is `int.MaxValue`.
- `Position`, of type `int`, the currently selected indicator index. This property uses a `TwoWay` binding. This property will automatically be set when the `CarouselView.IndicatorView` property is set.
- `SelectedIndicatorColor`, of type <xref:Microsoft.Maui.Graphics.Color>, the color of the indicator that represents the current item in the <xref:Microsoft.Maui.Controls.CarouselView>.

These properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that they can be targets of data bindings, and styled.

## Create an IndicatorView

To add indicators to a page, create an <xref:Microsoft.Maui.Controls.IndicatorView> object and set its `IndicatorColor` and `SelectedIndicatorColor` properties. In addition, set the `CarouselView.IndicatorView` property to the name of the <xref:Microsoft.Maui.Controls.IndicatorView> object.

The following example shows how to create an <xref:Microsoft.Maui.Controls.IndicatorView> in XAML:

::: moniker range="<=net-maui-10.0"

```xaml
<Grid RowDefinitions="*,Auto">
    <CarouselView ItemsSource="{Binding Monkeys}"
                  IndicatorView="indicatorView">
        <CarouselView.ItemTemplate>
            <!-- DataTemplate that defines item appearance -->
        </CarouselView.ItemTemplate>
    </CarouselView>
    <IndicatorView x:Name="indicatorView"
                   Grid.Row="1"
                   IndicatorColor="LightGray"
                   SelectedIndicatorColor="DarkGray"
                   HorizontalOptions="Center" />
</Grid>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<Grid RowDefinitions="*,Auto"
      RowSpacing="16">
    <CarouselView ItemsSource="{Binding Monkeys}"
                  IndicatorView="indicatorView">
        <CarouselView.ItemTemplate>
            <!-- DataTemplate that defines item appearance -->
        </CarouselView.ItemTemplate>
    </CarouselView>
    <IndicatorView x:Name="indicatorView"
                   Grid.Row="1"
                   IndicatorColor="{AppThemeBinding Light=Gray, Dark=DimGray}"
                   SelectedIndicatorColor="{AppThemeBinding Light=DarkSlateBlue, Dark=Lavender}"
                   HorizontalOptions="Center" />
</Grid>
```

::: moniker-end

::: moniker range="<=net-maui-10.0"

In this example, the <xref:Microsoft.Maui.Controls.IndicatorView> is rendered beneath the <xref:Microsoft.Maui.Controls.CarouselView>, with an indicator for each item in the <xref:Microsoft.Maui.Controls.CarouselView>. The <xref:Microsoft.Maui.Controls.IndicatorView> is populated with data by setting the `CarouselView.IndicatorView` property to the <xref:Microsoft.Maui.Controls.IndicatorView> object. Each indicator is a light gray circle, while the indicator that represents the current item in the <xref:Microsoft.Maui.Controls.CarouselView> is dark gray.

::: moniker-end

::: moniker range=">=net-maui-11.0"

In this example, the <xref:Microsoft.Maui.Controls.IndicatorView> is rendered beneath the <xref:Microsoft.Maui.Controls.CarouselView>, with an indicator for each item in the <xref:Microsoft.Maui.Controls.CarouselView>. The <xref:Microsoft.Maui.Controls.IndicatorView> is populated with data by setting the `CarouselView.IndicatorView` property to the <xref:Microsoft.Maui.Controls.IndicatorView> object. Each indicator is a gray circle, while the indicator that represents the current item in the <xref:Microsoft.Maui.Controls.CarouselView> is dark slate blue in light theme and lavender in dark theme.

::: moniker-end

> [!IMPORTANT]
> Setting the `CarouselView.IndicatorView` property results in the `IndicatorView.Position` property binding to the `CarouselView.Position` property, and the `IndicatorView.ItemsSource` property binding to the `CarouselView.ItemsSource` property.

## Change indicator shape

The <xref:Microsoft.Maui.Controls.IndicatorView> class has an `IndicatorsShape` property, which determines the shape of the indicators. This property can be set to one of the `IndicatorShape` enumeration members:

- `Circle` specifies that the indicator shapes will be circular. This is the default value of the `IndicatorView.IndicatorsShape` property.
- `Square` indicates that the indicator shapes will be square.

The following example shows an <xref:Microsoft.Maui.Controls.IndicatorView> configured to use square indicators:

```xaml
<IndicatorView x:Name="indicatorView"
               IndicatorsShape="Square"
               IndicatorColor="LightGray"
               SelectedIndicatorColor="DarkGray" />
```

## Change indicator size

The <xref:Microsoft.Maui.Controls.IndicatorView> class has an `IndicatorSize` property, of type `double`, which determines the size of the indicators in device-independent units. The default value of this property is 6.0.

The following example shows an <xref:Microsoft.Maui.Controls.IndicatorView> configured to display larger indicators:

```xaml
<IndicatorView x:Name="indicatorView"
               IndicatorSize="18" />
```

## Limit the number of indicators displayed

The <xref:Microsoft.Maui.Controls.IndicatorView> class has a `MaximumVisible` property, of type `int`, which determines the maximum number of visible indicators.

The following example shows an <xref:Microsoft.Maui.Controls.IndicatorView> configured to display a maximum of six indicators:

```xaml
<IndicatorView x:Name="indicatorView"
               MaximumVisible="6" />
```

## Define indicator appearance

The appearance of each indicator can be defined by setting the `IndicatorView.IndicatorTemplate` property to a <xref:Microsoft.Maui.Controls.DataTemplate>:

::: moniker range="<=net-maui-10.0"

```xaml
<Grid RowDefinitions="*,Auto">
    <CarouselView ItemsSource="{Binding Monkeys}"
                  IndicatorView="indicatorView">
        <CarouselView.ItemTemplate>
            <!-- DataTemplate that defines item appearance -->
        </CarouselView.ItemTemplate>
    </CarouselView>
    <IndicatorView x:Name="indicatorView"
                   Grid.Row="1"
                   Margin="0,0,0,40"
                   IndicatorColor="Transparent"
                   SelectedIndicatorColor="Transparent"
                   HorizontalOptions="Center">
        <IndicatorView.IndicatorTemplate>
            <DataTemplate>
                <Label Text="&#xf30c;"
                       FontFamily="ionicons"
                       FontSize="12" />
            </DataTemplate>
        </IndicatorView.IndicatorTemplate>
    </IndicatorView>
</Grid>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<Grid RowDefinitions="*,Auto"
      RowSpacing="16">
    <CarouselView ItemsSource="{Binding Monkeys}"
                  IndicatorView="indicatorView">
        <CarouselView.ItemTemplate>
            <!-- DataTemplate that defines item appearance -->
        </CarouselView.ItemTemplate>
    </CarouselView>
    <IndicatorView x:Name="indicatorView"
                   Grid.Row="1"
                   IndicatorColor="Transparent"
                   SelectedIndicatorColor="Transparent"
                   HorizontalOptions="Center">
        <IndicatorView.IndicatorTemplate>
            <DataTemplate>
                <Label Text="&#xf30c;"
                       FontFamily="ionicons"
                       FontSize="12" />
            </DataTemplate>
        </IndicatorView.IndicatorTemplate>
    </IndicatorView>
</Grid>
```

::: moniker-end

The elements specified in the <xref:Microsoft.Maui.Controls.DataTemplate> define the appearance of each indicator. In this example, each indicator is a <xref:Microsoft.Maui.Controls.Label> that displays a font icon.

The following screenshot shows indicators rendered using a font icon:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/indicatorview/template.png" alt-text="Screenshot of a templated IndicatorView.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/indicatorview/template-net11.png" alt-text="Screenshot of a templated IndicatorView.":::

::: moniker-end

## Set visual states

<xref:Microsoft.Maui.Controls.IndicatorView> has a `Selected` visual state that can be used to initiate a visual change to the indicator for the current position in the <xref:Microsoft.Maui.Controls.IndicatorView>. A common use case for this <xref:Microsoft.Maui.Controls.VisualState> is to change the color of the indicator that represents the current position:

::: moniker range="<=net-maui-10.0"

```xaml
<ContentPage ...>
    <ContentPage.Resources>
        <Style x:Key="IndicatorLabelStyle"
               TargetType="Label">
            <Setter Property="VisualStateManager.VisualStateGroups">
                <VisualStateGroupList>
                    <VisualStateGroup x:Name="CommonStates">
                        <VisualState x:Name="Normal">
                            <VisualState.Setters>
                                <Setter Property="TextColor"
                                        Value="LightGray" />
                            </VisualState.Setters>
                        </VisualState>
                        <VisualState x:Name="Selected">
                            <VisualState.Setters>
                                <Setter Property="TextColor"
                                        Value="Black" />
                            </VisualState.Setters>
                        </VisualState>
                    </VisualStateGroup>
                </VisualStateGroupList>
            </Setter>
        </Style>
    </ContentPage.Resources>

    <Grid RowDefinitions="*,Auto">
        ...
        <IndicatorView x:Name="indicatorView"
                       Grid.Row="1"
                       Margin="0,0,0,40"
                       IndicatorColor="Transparent"
                       SelectedIndicatorColor="Transparent"
                       HorizontalOptions="Center">
            <IndicatorView.IndicatorTemplate>
                <DataTemplate>
                    <Label Text="&#xf30c;"
                           FontFamily="ionicons"
                           FontSize="12"
                           Style="{StaticResource IndicatorLabelStyle}" />
                </DataTemplate>
            </IndicatorView.IndicatorTemplate>
        </IndicatorView>
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<ContentPage ...>
    <ContentPage.Resources>
        <Style x:Key="IndicatorLabelStyle"
               TargetType="Label">
            <Setter Property="VisualStateManager.VisualStateGroups">
                <VisualStateGroupList>
                    <VisualStateGroup x:Name="CommonStates">
                        <VisualState x:Name="Normal">
                            <VisualState.Setters>
                                <Setter Property="TextColor"
                                        Value="{AppThemeBinding Light=Gray, Dark=DimGray}" />
                            </VisualState.Setters>
                        </VisualState>
                        <VisualState x:Name="Selected">
                            <VisualState.Setters>
                                <Setter Property="TextColor"
                                        Value="{AppThemeBinding Light=DarkSlateBlue, Dark=Lavender}" />
                            </VisualState.Setters>
                        </VisualState>
                    </VisualStateGroup>
                </VisualStateGroupList>
            </Setter>
        </Style>
    </ContentPage.Resources>

    <Grid RowDefinitions="*,Auto"
          RowSpacing="16">
        ...
        <IndicatorView x:Name="indicatorView"
                       Grid.Row="1"
                       IndicatorColor="Transparent"
                       SelectedIndicatorColor="Transparent"
                       HorizontalOptions="Center">
            <IndicatorView.IndicatorTemplate>
                <DataTemplate>
                    <Label Text="&#xf30c;"
                           FontFamily="ionicons"
                           FontSize="12"
                           Style="{StaticResource IndicatorLabelStyle}" />
                </DataTemplate>
            </IndicatorView.IndicatorTemplate>
        </IndicatorView>
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range="<=net-maui-10.0"

In this example, the `Selected` visual state specifies that the indicator that represents the current position will have its `TextColor` set to black. Otherwise the `TextColor` of the indicator will be light gray:

::: moniker-end

::: moniker range=">=net-maui-11.0"

In this example, the `Selected` visual state specifies that the indicator that represents the current position will have its `TextColor` set to dark slate blue in light theme and lavender in dark theme. Otherwise the `TextColor` of the indicator will be gray:

::: moniker-end

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/indicatorview/visual-state.png" alt-text="Screenshot of IndicatorView selected visual state.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/indicatorview/visual-state-net11.png" alt-text="Screenshot of IndicatorView selected visual state.":::

::: moniker-end

For more information about visual states, see [Visual states](~/user-interface/visual-states.md).
