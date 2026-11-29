---
title: "Create XAML markup extensions"
description: "This article explains how to define your own custom .NET MAUI XAML markup extensions. A XAML markup extension is a class that implements the IMarkupExtension or IMarkupExtension<T> interface."
ms.date: 11/29/2026
ai-usage: ai-assisted
---

# Create XAML markup extensions

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/xaml-markupextensions)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The screenshots in this article come from the MarkupExtensions sample, which adds its own styling, such as a page header, a rounded surface card, and fonts for the swatch captions. The examples in this article omit that styling, and use the sample's colors as literal values.

::: moniker-end

At the developer level, a .NET Multi-platform App UI (.NET MAUI) XAML markup extension is a class that implements the <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension> or <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension`1> interface. It's also possible to define your own custom XAML markup extensions by deriving from <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension> or <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension`1>. Use the generic form if the markup extension obtains a value of a particular type. This is the case with several of the .NET MAUI markup extensions:

- `TypeExtension` derives from `IMarkupExtension<Type>`
- `ArrayExtension` derives from `IMarkupExtension<Array>`
- `DynamicResourceExtension` derives from `IMarkupExtension<DynamicResource>`
- `BindingExtension` derives from `IMarkupExtension<BindingBase>`

::: moniker range=">=net-maui-9.0"

All classes that implement <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension> or <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension`1> need to be annotated with either the <xref:Microsoft.Maui.Controls.Xaml.RequireServiceAttribute> or <xref:Microsoft.Maui.Controls.Xaml.AcceptEmptyServiceProviderAttribute>. For more information, see [Service providers](#service-providers).

::: moniker-end

The two <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension> interfaces define only one method each, named `ProvideValue`:

```csharp
public interface IMarkupExtension
{
    object ProvideValue(IServiceProvider serviceProvider);
}

public interface IMarkupExtension<out T> : IMarkupExtension
{
    new T ProvideValue(IServiceProvider serviceProvider);
}
```

Since <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension`1> derives from <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension> and includes the `new` keyword on `ProvideValue`, it contains both `ProvideValue` methods.

Often, XAML markup extensions define properties that contribute to the return value, and the `ProvideValue` method has a single argument of type `IServiceProvider`. For more information about service providers, see [Service providers](#service-providers).

## Create a markup extension

The following XAML markup extension demonstrates how to create your own markup extension. It allows you to construct a <xref:Microsoft.Maui.Graphics.Color> value using hue, saturation, and luminosity components. It defines four properties for the four components of the color, including an alpha component that is initialized to 1. The class derives from `IMarkupExtension<Color>` to indicate a <xref:Microsoft.Maui.Graphics.Color> return value:

::: moniker range="=net-maui-8.0"

```csharp
public class HslColorExtension : IMarkupExtension<Color>
{
    public float H { get; set; }
    public float S { get; set; }
    public float L { get; set; }
    public float A { get; set; } = 1.0f;

    public Color ProvideValue(IServiceProvider serviceProvider)
    {
        return Color.FromHsla(H, S, L, A);
    }

    object IMarkupExtension.ProvideValue(IServiceProvider serviceProvider)
    {
        return (this as IMarkupExtension<Color>).ProvideValue(serviceProvider);
    }
}
```

::: moniker-end

::: moniker range=">=net-maui-9.0"

```csharp
[AcceptEmptyServiceProvider]
public class HslColorExtension : IMarkupExtension<Color>
{
    public float H { get; set; }
    public float S { get; set; }
    public float L { get; set; }
    public float A { get; set; } = 1.0f;

    public Color ProvideValue(IServiceProvider serviceProvider)
    {
        return Color.FromHsla(H, S, L, A);
    }

    object IMarkupExtension.ProvideValue(IServiceProvider serviceProvider)
    {
        return (this as IMarkupExtension<Color>).ProvideValue(serviceProvider);
    }
}
```

This markup extension is annotated with <xref:Microsoft.Maui.Controls.Xaml.AcceptEmptyServiceProviderAttribute> because it doesn't use a service from the service provider. For more information, see [Service providers](#service-providers).

::: moniker-end

Because <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension`1> derives from <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension>, the class must contain two `ProvideValue` methods, one that returns a <xref:Microsoft.Maui.Graphics.Color> and another that returns an `object`, but the second method can call the first method.

## Consume a markup extension

The following XAML demonstrates a variety of approaches that can be used to invoke the `HslColorExtension` to specify the color for a <xref:Microsoft.Maui.Controls.BoxView>:

::: moniker range="<=net-maui-10.0"

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MarkupExtensions"
             x:Class="MarkupExtensions.HslColorDemoPage"
             Title="HSL Color Demo">
    <ContentPage.Resources>
        <Style TargetType="BoxView">
            <Setter Property="WidthRequest" Value="80" />
            <Setter Property="HeightRequest" Value="80" />
            <Setter Property="HorizontalOptions" Value="Center" />
            <Setter Property="VerticalOptions" Value="Center" />
        </Style>
    </ContentPage.Resources>

    <StackLayout>
        <BoxView>
            <BoxView.Color>
                <local:HslColorExtension H="0" S="1" L="0.5" A="1" />
            </BoxView.Color>
        </BoxView>
        <BoxView>
            <BoxView.Color>
                <local:HslColor H="0.33" S="1" L="0.5" />
            </BoxView.Color>
        </BoxView>
        <BoxView Color="{local:HslColorExtension H=0.67, S=1, L=0.5}" />
        <BoxView Color="{local:HslColor H=0, S=0, L=0.5}" />
        <BoxView Color="{local:HslColor A=0.5}" />
    </StackLayout>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-11.0"

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MarkupExtensions"
             x:Class="MarkupExtensions.HslColorDemoPage"
             Title="HSL colors">
    <ContentPage.Resources>
        <Style TargetType="BoxView">
            <Setter Property="WidthRequest" Value="80" />
            <Setter Property="HeightRequest" Value="80" />
            <Setter Property="HorizontalOptions" Value="Center" />
            <Setter Property="VerticalOptions" Value="Center" />
        </Style>

        <Style x:Key="SwatchCaption" TargetType="VerticalStackLayout">
            <Setter Property="Spacing" Value="2" />
            <Setter Property="VerticalOptions" Value="Center" />
        </Style>
    </ContentPage.Resources>

    <Grid ColumnDefinitions="Auto,*"
          ColumnSpacing="20"
          Padding="20">
        <!-- Opaque swatches hide this strip; the half-transparent one lets it show through. -->
        <Border WidthRequest="28"
                HorizontalOptions="Center"
                StrokeThickness="0"
                StrokeShape="RoundRectangle 14"
                Background="{AppThemeBinding Light=#512BD4, Dark=#A893FF}" />

        <StackLayout Spacing="8">
            <BoxView>
                <BoxView.Color>
                    <local:HslColorExtension H="0" S="1" L="0.5" A="1" />
                </BoxView.Color>
            </BoxView>
            <BoxView>
                <BoxView.Color>
                    <local:HslColor H="0.33" S="1" L="0.5" />
                </BoxView.Color>
            </BoxView>
            <BoxView Color="{local:HslColorExtension H=0.67, S=1, L=0.5}" />
            <BoxView Color="{local:HslColor H=0, S=0, L=0.5}" />
            <BoxView Color="{local:HslColor A=0.5}" />
        </StackLayout>

        <!-- One 80-high row per swatch, so each caption lines up with its swatch. -->
        <Grid Grid.Column="1"
              RowDefinitions="80,80,80,80,80"
              RowSpacing="8">
            <VerticalStackLayout Style="{StaticResource SwatchCaption}">
                <Label Text="Red"
                       FontSize="17"
                       FontAttributes="Bold" />
                <Label Text="H=0, S=1, L=0.5, A=1"
                       FontSize="13"
                       TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
            </VerticalStackLayout>
            <VerticalStackLayout Grid.Row="1"
                                 Style="{StaticResource SwatchCaption}">
                <Label Text="Green"
                       FontSize="17"
                       FontAttributes="Bold" />
                <Label Text="H=0.33, S=1, L=0.5"
                       FontSize="13"
                       TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
            </VerticalStackLayout>
            <VerticalStackLayout Grid.Row="2"
                                 Style="{StaticResource SwatchCaption}">
                <Label Text="Blue"
                       FontSize="17"
                       FontAttributes="Bold" />
                <Label Text="H=0.67, S=1, L=0.5"
                       FontSize="13"
                       TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
            </VerticalStackLayout>
            <VerticalStackLayout Grid.Row="3"
                                 Style="{StaticResource SwatchCaption}">
                <Label Text="Gray"
                       FontSize="17"
                       FontAttributes="Bold" />
                <Label Text="H=0, S=0, L=0.5"
                       FontSize="13"
                       TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
            </VerticalStackLayout>
            <VerticalStackLayout Grid.Row="4"
                                 Style="{StaticResource SwatchCaption}">
                <Label Text="Half-transparent black"
                       FontSize="17"
                       FontAttributes="Bold" />
                <Label Text="A=0.5 (H, S, and L default to 0)"
                       FontSize="13"
                       TextColor="{AppThemeBinding Light=#5B5670, Dark=#ADA8BF}" />
            </VerticalStackLayout>
        </Grid>
    </Grid>
</ContentPage>
```

::: moniker-end

::: moniker range="<=net-maui-10.0"

In this example, when `HslColorExtension` is an XML tag the four properties are set as attributes, but when it appears between curly braces, the four properties are separated by commas without quotation marks. The default values for `H`, `S`, and `L` are 0, and the default value of `A` is 1, so those properties can be omitted if you want them set to default values. The last example shows an example where the luminosity is 0, which normally results in black, but the alpha channel is 0.5, so it is half transparent and appears gray against the white background of the page:

::: moniker-end

::: moniker range=">=net-maui-11.0"

In this example, when `HslColorExtension` is an XML tag the four properties are set as attributes, but when it appears between curly braces, the four properties are separated by commas without quotation marks. The default values for `H`, `S`, and `L` are 0, and the default value of `A` is 1, so those properties can be omitted if you want them set to default values. The last example shows an example where the luminosity is 0, which normally results in black, but the alpha channel is 0.5, so it's half transparent. Against a white background it appears gray, and the strip behind the swatches shows through it, while the opaque swatches hide the strip. Each swatch has a caption that lists the values it uses:

::: moniker-end

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/create/hslcolordemo.png" alt-text="HSL color demo.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/create/hslcolordemo-net11.png" alt-text="HSL color demo.":::

::: moniker-end

## Service providers

By using the `IServiceProvider` argument to `ProvideValue`, XAML markup extensions can get access to data about the XAML file in which they're being used. For example, the `IProvideValueTarget` service enables you to retrieve data about the object the markup extension is applied to:

```csharp
IProvideValueTarget provideValueTarget = serviceProvider.GetService(typeof(IProvideValueTarget)) as IProvideValueTarget;
```

The `IProvideValueTarget` interface defines two properties, `TargetObject` and `TargetProperty`. When this information is obtained in the `HslColorExtension` class, `TargetObject` is the <xref:Microsoft.Maui.Controls.BoxView> and `TargetProperty` is the `Color` property of <xref:Microsoft.Maui.Controls.BoxView>. This is the property on which the XAML markup extension has been set.

::: moniker range=">=net-maui-9.0"

All classes that implement <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension> or <xref:Microsoft.Maui.Controls.Xaml.IMarkupExtension`1> need to be annotated with either the <xref:Microsoft.Maui.Controls.Xaml.RequireServiceAttribute> or <xref:Microsoft.Maui.Controls.Xaml.AcceptEmptyServiceProviderAttribute>:

- For each use of `serviceProvider.GetService(typeof(T))` in the `ProvideValue` method, the class should be annotated with `[RequireService(typeof(T))]`:

    ```csharp
    [RequireService([typeof(IReferenceProvider), typeof(IProvideValueTarget)])]
    public class MyMarkupExtension : IMarkupExtension
    {
        public object ProvideValue(IServiceProvider serviceProvider)
        {
            ...
            var referenceProvider = serviceProvider.GetService<IReferenceProvider>();
            var valueProvider = serviceProvider.GetService<IProvideValueTarget>() as IProvideParentValues
                                    ?? throw new ArgumentException("serviceProvider does not provide an IProvideValueTarget");
            ...
        }
    }
    ```

- If the markup extension doesn't use any service from the service provider, the class should be annotated with `[AcceptEmptyServiceProvider]`.

These annotations are required due to a XAML compiler optimization that enables the generation of more efficient code, which helps reduce the app size and improve runtime performance.

::: moniker-end
