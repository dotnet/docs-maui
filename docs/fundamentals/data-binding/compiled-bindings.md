---
title: "Compiled bindings"
description: "Compiled bindings can be used to improve data binding performance in .NET MAUI applications."
ms.date: 12/04/2026
ai-usage: ai-assisted
---

# Compiled bindings

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/fundamentals-databinding)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The screenshots on this page come from the DataBindingDemos sample, which adds its own styling, such as cards, fonts, colors, icons, and layout. The examples on this page omit that styling to focus on the data binding features.

::: moniker-end

.NET Multi-platform App UI (.NET MAUI) data bindings have two main issues:

1. There's no compile-time validation of binding expressions. Instead, bindings are resolved at runtime. Therefore, any invalid bindings aren't detected until runtime when the application doesn't behave as expected or error messages appear.
1. They aren't cost efficient. Bindings are resolved at runtime using general-purpose object inspection (reflection), and the overhead of doing this varies from platform to platform.

Compiled bindings improve data binding performance in .NET MAUI applications by resolving binding expressions at compile-time rather than runtime. In addition, this compile-time validation of binding expressions enables a better developer troubleshooting experience because invalid bindings are reported as build errors.

::: moniker range=">=net-maui-9.0"

> [!IMPORTANT]
> Compiled bindings are required instead of string-based bindings in NativeAOT apps, and in apps with full trimming enabled. For more information, see [Trim a .NET MAUI app](~/deployment/trimming.md) and [Native AOT deployment](~/deployment/nativeaot.md).

::: moniker-end

## Compiled bindings in XAML

To use compiled bindings in XAML, set an `x:DataType` attribute on a <xref:Microsoft.Maui.Controls.VisualElement> to the type of the object that the <xref:Microsoft.Maui.Controls.VisualElement> and its children will bind to. It's recommended to set the `x:DataType` attribute at the same level in the view hierarchy as the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> is set. However, this attribute can be re-defined at any location in a view hierarchy.

> [!IMPORTANT]
> Compiled bindings require the use of XAML compilation, which is enabled by default in .NET MAUI. If you've disabled XAML compilation, you'll need to enable it. For more information, see [XAML Compilation](~/xaml/xamlc.md).

To use compiled bindings in XAML, the `x:DataType` attribute must be set to a string literal, or a type using the `x:Type` markup extension. At XAML compile time, any invalid binding expressions will be reported as build errors. However, the XAML compiler will only report a build error for the first invalid binding expression that it encounters. Any valid binding expressions that are defined on the <xref:Microsoft.Maui.Controls.VisualElement> or its children will be compiled, regardless of whether the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> is set in XAML or code. Compiling a binding expression generates compiled code that will get a value from a property on the *source*, and set it on the property on the *target* that's specified in the markup. In addition, depending on the binding expression, the generated code may observe changes in the value of the *source* property and refresh the *target* property, and may push changes from the *target* back to the *source*.

::: moniker range="=net-maui-8.0"

> [!IMPORTANT]
> Compiled bindings are disabled for any XAML binding expressions that define the `Source` property. This is because the `Source` property is always set using the `x:Reference` markup extension, which can't be resolved at compile time.
>
> In addition, compiled bindings in XAML are currently unsupported on multi-bindings.

By default, .NET MAUI doesn't produce build warnings for XAML bindings that don't use compiled bindings. However, you can opt into compiled bindings warnings being produced by setting the `$(MauiStrictXamlCompilation)` build property to `true` in your app's project file (*.csproj):

```xml
<MauiStrictXamlCompilation>true</MauiStrictXamlCompilation>
```

::: moniker-end

::: moniker range=">=net-maui-9.0"

By default, .NET MAUI produces build warnings for XAML bindings that don't use compiled bindings.

::: moniker-end

For more information about XAML compiled bindings warnings, see [XAML compiled bindings warnings](#xaml-compiled-bindings-warnings).

### Use compiled bindings in XAML

The following example demonstrates using compiled bindings between .NET MAUI views and viewmodel properties:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:DataBindingDemos"
             x:Class="DataBindingDemos.CompiledColorSelectorPage"
             x:DataType="local:HslColorViewModel"
             Title="Compiled Color Selector">
    <ContentPage.BindingContext>
        <local:HslColorViewModel Color="Sienna" />
    </ContentPage.BindingContext>
    ...
    <StackLayout>
        <BoxView Color="{Binding Color}"
                 ... />
        <StackLayout Margin="10, 0">
            <Label Text="{Binding Name}" />
            <Slider Value="{Binding Hue}" />
            <Label Text="{Binding Hue, StringFormat='Hue = {0:F2}'}" />
            <Slider Value="{Binding Saturation}" />
            <Label Text="{Binding Saturation, StringFormat='Saturation = {0:F2}'}" />
            <Slider Value="{Binding Luminosity}" />
            <Label Text="{Binding Luminosity, StringFormat='Luminosity = {0:F2}'}" />
        </StackLayout>
    </StackLayout>    
</ContentPage>
```

The <xref:Microsoft.Maui.Controls.ContentPage> instantiates the `HslColorViewModel` and initializes the `Color` property within property element tags for the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> property. The <xref:Microsoft.Maui.Controls.ContentPage> also defines the `x:DataType` attribute as the viewmodel type, indicating that any binding expressions in the <xref:Microsoft.Maui.Controls.ContentPage> view hierarchy will be compiled. This can be verified by changing any of the binding expressions to bind to a non-existent viewmodel property, which will result in a build error. While this example sets the `x:DataType` attribute to a string literal, it can also be set to a type with the `x:Type` markup extension. For more information about the `x:Type` markup extension, see [x:Type Markup Extension](~/xaml/markup-extensions/consume.md#xtype-markup-extension).

> [!IMPORTANT]
> The `x:DataType` attribute can be re-defined at any point in a view hierarchy.

The <xref:Microsoft.Maui.Controls.BoxView>, <xref:Microsoft.Maui.Controls.Label> elements, and <xref:Microsoft.Maui.Controls.Slider> views inherit the binding context from the <xref:Microsoft.Maui.Controls.ContentPage>. These views are all binding targets that reference source properties in the viewmodel. For the `BoxView.Color` property, and the `Label.Text` property, the data bindings are `OneWay` – the properties in the view are set from the properties in the viewmodel. However, the `Slider.Value` property uses a `TwoWay` binding. This allows each <xref:Microsoft.Maui.Controls.Slider> to be set from the viewmodel, and also for the viewmodel to be set from each <xref:Microsoft.Maui.Controls.Slider>.

When the example is first run, the <xref:Microsoft.Maui.Controls.BoxView>, <xref:Microsoft.Maui.Controls.Label> elements, and <xref:Microsoft.Maui.Controls.Slider> elements are all set from the viewmodel based on the initial `Color` property set when the viewmodel was instantiated. As the sliders are manipulated, the <xref:Microsoft.Maui.Controls.BoxView> and <xref:Microsoft.Maui.Controls.Label> elements are updated accordingly:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/compiled-bindings/compiledcolorselector.png" alt-text="Compiled color selector.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/compiled-bindings/compiledcolorselector-net11.png" alt-text="Compiled color selector.":::

::: moniker-end

For more information about this color selector, see [ViewModels and property-change notifications](binding-mode.md#viewmodels-and-property-change-notifications).

### Use compiled bindings in XAML in a DataTemplate

::: moniker range="<=net-maui-11.0"

Bindings in a <xref:Microsoft.Maui.Controls.DataTemplate> are interpreted in the context of the object being templated. Therefore, when using compiled bindings in a <xref:Microsoft.Maui.Controls.DataTemplate>, the <xref:Microsoft.Maui.Controls.DataTemplate> needs to declare the type of its data object using the `x:DataType` attribute. Failure to do this could result in the <xref:Microsoft.Maui.Controls.DataTemplate> inheriting an incorrect `x:DataType` from its parent scope:

```xaml
<ContentPage ...
             x:DataType="local:AnimalsPageViewModel">
    <!-- Binding to AnimalsPageViewModel.Animals -->
    <CollectionView ItemsSource="{Binding Animals}">
        <CollectionView.ItemTemplate>
            <DataTemplate>
                <!-- incorrect: compiler thinks you want to bind to AnimalsPageViewModel.Name -->  
                <Label Text="{Binding Name}" />
            </DataTemplate>
        </CollectionView.ItemTemplate>
    </CollectionView>
</ContentPage>
```

::: moniker-end

::: moniker range=">=net-maui-12.0"

Bindings in a <xref:Microsoft.Maui.Controls.DataTemplate> are interpreted in the context of the object being templated. From .NET MAUI 12, the XAML source generator infers the item type of a <xref:Microsoft.Maui.Controls.DataTemplate> that doesn't declare `x:DataType` when the type of the `ItemsSource` collection can be determined at compile time. For more information, see [Infer the data type of a DataTemplate](#infer-the-data-type-of-a-datatemplate).

You can still declare the type of the template's data object explicitly with the `x:DataType` attribute. An explicit `x:DataType` always takes precedence over the inferred type:

::: moniker-end

The following example demonstrates correctly setting the `x:DataType` on a <xref:Microsoft.Maui.Controls.DataTemplate>:

```xaml
<ContentPage ...
             x:DataType="local:AnimalsPageViewModel">
    <!-- Binding to AnimalsPageViewModel.Animals -->
    <CollectionView ItemsSource="{Binding Animals}">
        <CollectionView.ItemTemplate>
            <DataTemplate x:DataType="local:Animal">
                <!-- correct: compiler knows you want to bind to Animal.Name -->
                <Label Text="{Binding Name}" />
            </DataTemplate>
        </CollectionView.ItemTemplate>
    </CollectionView>
</ContentPage>
```

While this example sets the `x:DataType` attribute to a string literal, it can also be set to a type with the `x:Type` markup extension. For more information about the `x:Type` markup extension, see [x:Type Markup Extension](~/xaml/markup-extensions/consume.md#xtype-markup-extension).

### Compile bindings that specify a generic type

Generic types can be specified with the `x:DataType` attribute by specifying the generic constraint as a prefixed string argument in parentheses:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MyMauiApp"
             x:Class="MyMauiApp.MyPage"
             x:DataType="local:MyViewModel(x:Boolean)">
    ...
</ContentPage>
```

Multiple type arguments can be specified as prefixed string arguments, delimited by a comma:

```xaml
<DataTemplate x:DataType="local:MyType(local:MyObject,x:Boolean)">
    ...
</DataTemplate>
```

For more information about generics in XAML, see [Generics](~/xaml/generics.md).

::: moniker range=">=net-maui-9.0"

### Compile bindings that define the `Source` property

Prior to .NET MAUI 9, the XAML compiler would skip compilation of bindings that define the `Source` property instead of the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext>. From .NET MAUI 9, these bindings can be compiled to take advantage of better runtime performance. However, this optimization isn't enabled by default to avoid breaking existing app code. To enable this optimization, set the `$(MauiEnableXamlCBindingWithSourceCompilation)` build property to `true` in your app's project file:

```xml
<MauiEnableXamlCBindingWithSourceCompilation>true</MauiEnableXamlCBindingWithSourceCompilation>
```

Then, ensure that all your bindings are annotated with the correct `x:DataType` and that they don't inherit incorrect data types from their parent scope:

```xaml
<HorizontalStackLayout BindingContext="{x:Reference slider}" x:DataType="Slider">
    <Label Text="{Binding Value}" />
    <Label Text="{Binding Text, Source={x:Reference entry}, x:DataType=Entry}" />
</HorizontalStackLayout>
```

> [!NOTE]
> In cases where there's a binding with a `Source`, but it inherits the `x:DataType` from the parent, there can be a mismatch between the `x:DataType` and the type of the `Source`. In this scenario, a warning will be generated and a fallback to a reflection-based binding that resolves the binding path at runtime will occur.

::: moniker-end

::: moniker range=">=net-maui-11.0"

### Compile relative source ancestor bindings

In .NET MAUI 11, the XAML source generator can compile a binding that uses [`RelativeSource`](xref:Microsoft.Maui.Controls.Xaml.RelativeSourceExtension) with a resolvable `AncestorType`. The source generator uses the ancestor type as the binding source type, so an inline `x:DataType` isn't required:

```xaml
<Button Command="{Binding Source={RelativeSource AncestorType={x:Type local:PeopleViewModel}},
                          Path=DeleteEmployeeCommand}" />
```

When the ancestor type and binding path can be resolved at compile time, the source generator generates a trim-safe compiled binding rather than a reflection-based binding. This makes the binding safe for full trimming and NativeAOT.

For an `x:Reference` binding, the source generator resolves the referenced element type and compiles the binding when it can resolve the binding path. If it resolves the element type but can't compile the path, it generates a string-based runtime binding and suppresses the `MAUIG2045` warning. An `x:Reference` name that isn't found in any XAML namescope produces a `MAUIG1001` XAML compiler error.

Similarly, if `AncestorType` can't be resolved, XAML compilation fails.

::: moniker-end

::: moniker range="=net-maui-11.0"

`RelativeSource` bindings that use `Self` or `TemplatedParent` continue to use runtime bindings.

::: moniker-end

::: moniker range=">=net-maui-12.0"

## Binding source type inference

In .NET MAUI 12, the XAML source generator infers the binding source type in more places. More bindings compile to trim-safe compiled bindings without extra `x:DataType` annotations. The source generator infers a type only when it can prove the type at compile time. Otherwise, it generates a reflection-based binding instead of a binding with the wrong type.

An explicit `x:DataType` always takes precedence over an inferred type. To opt out of inference and use reflection-based bindings, set `x:DataType="{x:Null}"` on the binding, the template, or any enclosing element.

### Infer the data type of a DataTemplate

When a <xref:Microsoft.Maui.Controls.DataTemplate> doesn't declare `x:DataType`, the source generator infers the item type from the `ItemsSource` of its control. The following example compiles `{Binding Name}` against `Product.Name` because `ProductsViewModel.Products` is an `ObservableCollection<Product>`. The `IsGrouped` property is set explicitly, so the source generator knows that each item is a `Product` rather than a group:

Before .NET MAUI 12:

```xaml
<ContentPage ...
             x:Name="Root"
             x:DataType="local:ProductsViewModel">
    <CollectionView ItemsSource="{Binding Products}"
                    IsGrouped="False">
        <CollectionView.ItemTemplate>
            <DataTemplate x:DataType="local:Product">
                <HorizontalStackLayout>
                    <Label Text="{Binding Name}" />
                    <Button Text="Delete"
                            Command="{Binding BindingContext.DeleteCommand, Source={x:Reference Root}}"
                            CommandParameter="{Binding}" />
                </HorizontalStackLayout>
            </DataTemplate>
        </CollectionView.ItemTemplate>
    </CollectionView>
</ContentPage>
```

In .NET MAUI 12:

```xaml
<ContentPage ...
             x:Name="Root"
             x:DataType="local:ProductsViewModel">
    <CollectionView ItemsSource="{Binding Products}"
                    IsGrouped="False">
        <CollectionView.ItemTemplate>
            <DataTemplate>
                <HorizontalStackLayout>
                    <Label Text="{Binding Name}" />
                    <Button Text="Delete"
                            Command="{Binding BindingContext.DeleteCommand, Source={x:Reference Root}}"
                            CommandParameter="{Binding}" />
                </HorizontalStackLayout>
            </DataTemplate>
        </CollectionView.ItemTemplate>
    </CollectionView>
</ContentPage>
```

The `x:Reference` binding is also compiled, as described in [Compile x:Reference, Self, and TemplatedParent bindings](#compile-xreference-self-and-templatedparent-bindings). If you use [C# expressions in XAML](~/xaml/csharp-expressions.md), you can write the command binding as `Command="{Root.BindingContext.DeleteCommand}"`.

Inference applies to:

- <xref:Microsoft.Maui.Controls.CollectionView> item templates, and the group header and footer templates of a grouped <xref:Microsoft.Maui.Controls.CollectionView>. Set `IsGrouped` to `True` or `False`.
- <xref:Microsoft.Maui.Controls.ListView> item templates. Set `IsGroupingEnabled` to `True` or `False`.
- Templates set with the <xref:Microsoft.Maui.Controls.BindableLayout> `ItemTemplate` attached property.

The source generator doesn't infer the item type, and the template keeps its previous behavior, when:

- The control doesn't set `IsGrouped` or `IsGroupingEnabled` to a literal value. Because the default value of these properties isn't assumed, set them explicitly to enable inference.
- The control sets its own `BindingContext`.
- The `ItemsSource` binding defines a `Converter`, `StringFormat`, `TargetNullValue`, or `FallbackValue`, or uses the `OneWayToSource` mode.
- The `ItemsSource` binding has a `Source` whose type can't be determined.
- The `ItemsSource` type isn't a generic collection, such as `IEnumerable<T>`.

When a template declares an `x:DataType` that differs from the inferred type, the source generator keeps the explicit type and reports the informational diagnostic `MAUIG2047`. If the explicit type is intentional, for example a base type of the items, you can keep it and suppress the diagnostic with the `$(NoWarn)` build property.

#### Restore the previous template behavior

Template inference is enabled by default. An unannotated template that relied on the `x:DataType` inherited from the page can bind differently, or produce a build diagnostic, when its item type is inferred. To fix this, give the binding an explicit source or annotate the template. Alternatively, set the `$(MauiXamlInferDataTemplateDataType)` build property to `false` in your app's project file to restore the previous behavior, in which templates inherit `x:DataType` from their parent scope:

```xml
<MauiXamlInferDataTemplateDataType>false</MauiXamlInferDataTemplateDataType>
```

This property only affects templates. It doesn't disable the other inference described in this section.

### Infer the type of a BindingContext or binding Source

When an element sets its <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> to a value whose type is known at compile time, the bindings of the element and its children are compiled against that type. A binding's `Source` property is treated in the same way. The source generator can infer the type from:

- An `x:Reference` to a named element.
- A `StaticResource` defined in the same XAML file.
- An `x:Static` member with a known type.
- A markup extension that implements `IMarkupExtension<T>`.
- A compiled `{Binding}` path.
- A `RelativeSource` with `Self`, `TemplatedParent`, or a resolvable `AncestorType`.

The following example compiles `{Binding Name}` against `ChildViewModel` without an `x:DataType` annotation:

```xaml
<ContentPage.Resources>
    <local:ChildViewModel x:Key="Child" />
</ContentPage.Resources>

<VerticalStackLayout BindingContext="{StaticResource Child}">
    <Label Text="{Binding Name}" />
</VerticalStackLayout>
```

The source generator doesn't infer the type from resources defined in other files or in merged resource dictionaries, or from values typed as `object` or `dynamic`. Declare `x:DataType` for these bindings.

### Compile x:Reference, Self, and TemplatedParent bindings

The source generator compiles the following bindings, which previously required an `x:DataType` annotation or used reflection:

- A binding with `Source={x:Reference name}` is compiled against the type of the referenced element. A path through the element's `BindingContext`, such as `BindingContext.DeleteCommand`, is compiled only when the source generator can determine the type of that `BindingContext`. Otherwise, it uses a reflection-based binding.
- A binding with `Source={RelativeSource Self}` is compiled against the type of the target element. Bindings in style setters still use reflection-based bindings because the target type isn't known.
- A `TemplateBinding`, or a binding with `Source={RelativeSource TemplatedParent}`, is compiled when its <xref:Microsoft.Maui.Controls.ControlTemplate> sets the `TargetType` property:

```xaml
<ControlTemplate x:Key="CardViewTemplate"
                 TargetType="local:CardView">
    <Border>
        <Label Text="{TemplateBinding CardTitle}" />
    </Border>
</ControlTemplate>
```

A <xref:Microsoft.Maui.Controls.ControlTemplate> that doesn't set `TargetType` continues to use reflection-based bindings.

### Bindings in behaviors

A behavior doesn't inherit the `BindingContext` of the element it's attached to. Therefore, bindings on a behavior inside `<VisualElement.Behaviors>` don't inherit the enclosing `x:DataType` and aren't compiled against the wrong type. To compile a binding on a behavior, give the behavior its own `x:DataType` and `BindingContext`, or use `x:Reference` or `RelativeSource`. For more information, see [Bindings in behaviors](relative-bindings.md#bindings-in-behaviors).

::: moniker-end

### Combine compiled bindings with classic bindings in XAML

Binding expressions are only compiled for the view hierarchy that the `x:DataType` attribute is defined on. Conversely, any views in a hierarchy on which the `x:DataType` attribute is not defined will use classic bindings. It's therefore possible to combine compiled bindings and classic bindings on a page. For example, in the previous section the views within the <xref:Microsoft.Maui.Controls.DataTemplate> use compiled bindings, while the <xref:Microsoft.Maui.Controls.BoxView> that's set to the color selected in the <xref:Microsoft.Maui.Controls.ListView> does not.

Careful structuring of `x:DataType` attributes can therefore lead to a page using compiled and classic bindings. Alternatively, the `x:DataType` attribute can be re-defined at any point in a view hierarchy to `null` using the `x:Null` markup extension. Doing this indicates that any binding expressions within the view hierarchy will use classic bindings. The following example demonstrates this approach:

```xaml
<StackLayout x:DataType="local:HslColorViewModel">
    <StackLayout.BindingContext>
        <local:HslColorViewModel Color="Sienna" />
    </StackLayout.BindingContext>
    <BoxView Color="{Binding Color}"
             VerticalOptions="Fill" />
    <StackLayout x:DataType="{x:Null}"
                 Margin="10, 0">
        <Label Text="{Binding Name}" />
        <Slider Value="{Binding Hue}" />
        <Label Text="{Binding Hue, StringFormat='Hue = {0:F2}'}" />
        <Slider Value="{Binding Saturation}" />
        <Label Text="{Binding Saturation, StringFormat='Saturation = {0:F2}'}" />
        <Slider Value="{Binding Luminosity}" />
        <Label Text="{Binding Luminosity, StringFormat='Luminosity = {0:F2}'}" />
    </StackLayout>
</StackLayout>   
```

The root <xref:Microsoft.Maui.Controls.StackLayout> sets the `x:DataType` attribute to be the `HslColorViewModel` type, indicating that any binding expression in the root <xref:Microsoft.Maui.Controls.StackLayout> view hierarchy will be compiled. However, the inner <xref:Microsoft.Maui.Controls.StackLayout> redefines the `x:DataType` attribute to `null` with the `x:Null` markup expression. Therefore, the binding expressions within the inner <xref:Microsoft.Maui.Controls.StackLayout> use classic bindings. Only the <xref:Microsoft.Maui.Controls.BoxView>, within the root <xref:Microsoft.Maui.Controls.StackLayout> view hierarchy, uses compiled bindings.

For more information about the `x:Null` markup expression, see [x:Null Markup Extension](~/xaml/markup-extensions/consume.md#xnull-markup-extension).

### XAML compiled bindings warnings

The following table lists the compiler warnings for compiled bindings, and how to resolve them:

::: moniker range="=net-maui-8.0"

| Code | Message | Fix |
| ---- | ------- | --- |
| `XC0022` | Binding could be compiled to improve runtime performance if `x:DataType` is specified. | Add `x:DataType` to your XAML to specify the type of the current <xref:Microsoft.Maui.Controls.BindableObject.BindingContext>. It's best practice to add `x:DataType` to all elements where the binding context changes. |
| `XC0023` | Binding could be compiled to improve runtime performance if `x:DataType` is not explicitly `null`. | Replace `x:DataType="{x:Null}"` with the right type.  |

::: moniker-end

::: moniker range=">=net-maui-9.0"

| Code | Message |
| ---- | ------- |
| `XC0022` | Binding could be compiled to improve runtime performance if `x:DataType` is specified. <br><br>To fix this warning, add `x:DataType` to your XAML to specify the type of the current <xref:Microsoft.Maui.Controls.BindableObject.BindingContext>. It's best practice to add `x:DataType` to all elements where the binding context changes. |
| `XC0023` | Binding could be compiled to improve runtime performance if `x:DataType` is not explicitly `null`. <br><br>To fix this warning, replace `x:DataType="{x:Null}"` with the right type. |
| `XC0024` | Binding might be compiled incorrectly since the `x:DataType` annotation comes from an outer scope. Make sure you annotate all `DataTemplate` XAML elements with the correct `x:DataType`. <br><br>To fix this warning, ensure that all `DataTemplate` elements are annotated with the correct `x:DataType`. |
| `XC0025` | Binding was not compiled because it has an explicitly set `Source` property and compilation of bindings with `Source` is not enabled. Consider enabling this optimization by setting the `<MauiEnableXamlCBindingWithSourceCompilation>true</MauiEnableXamlCBindingWithSourceCompilation>` in your project file and make sure the correct `x:DataType` is specified for this binding. <br><br>To fix this warning, enable the `$(MauiEnableXamlCBindingWithSourceCompilation)` build property in your project file, and annotate all your bindings with the appropriate `x:DataType`. |

::: moniker-end

To ensure these warnings aren't ignored, consider changing specific warnings to build errors with the `$(WarningsAsErrors)` build property:

```xml
<WarningsAsErrors>$(WarningsAsErrors);XC0022;XC0023</WarningsAsErrors>
```

To ignore these warnings, use the `$(NoWarn)` build property with specific warning codes:

```xml
<NoWarn>$(NoWarn);XC0022;XC0023</NoWarn>
```

::: moniker range="=net-maui-8.0"

> [!IMPORTANT]
> `XC0022` and `XC0023` warnings will always be suppressed unless the `$(MauiStrictXamlCompilation)` build property is set to `true`.

::: moniker-end

If you set the `$(TreatWarningsAsErrors)` build property to `true` in your app's project file, but you want to ignore certain XAML compiler warnings, use either the `$(NoWarn)` build property to silence these warnings or the `$(WarningsNotAsErrors)` build property to reduce the severity of some specific codes.

::: moniker range=">=net-maui-9.0"

By default, .NET MAUI produces build warnings for XAML bindings that don't use compiled bindings. You can opt into compiled bindings warnings being treated as errors by setting the `$(MauiStrictXamlCompilation)` and `$(TreatWarningsAsErrors)` build properties to `true` in your app's project file (*.csproj):

```xml
<TreatWarningsAsErrors>true</TreatWarningsAsErrors>
<MauiStrictXamlCompilation>true</MauiStrictXamlCompilation>
```

> [!NOTE]
> By default, the `$(MauiStrictXamlCompilation)` build property is `false` unless you are publishing your app using full trimming or NativeAOT.

::: moniker-end

::: moniker range=">=net-maui-9.0"

## Compiled bindings in code

Bindings written in code typically use string paths that are resolved at runtime with reflection. However, the <xref:Microsoft.Maui.Controls.BindableObjectExtensions.SetBinding%2A> extension method also has an overload that defines bindings using a `Func` argument instead of a string path:

```csharp
MyLabel.SetBinding(Label.TextProperty, static (Entry entry) => entry.Text);
```

Not all methods can be used to define a compiled binding. The expression must be a simple property access expression. The following examples show valid and invalid binding expressions:

```csharp
// Valid: Property access
static (PersonViewModel vm) => vm.Name;
static (PersonViewModel vm) => vm.Address?.Street;

// Valid: Array and indexer access
static (PersonViewModel vm) => vm.PhoneNumbers[0];
static (PersonViewModel vm) => vm.Config["Font"];

// Valid: Casts
static (Label label) => (label.BindingContext as PersonViewModel).Name;
static (Label label) => ((PersonViewModel)label.BindingContext).Name;

// Invalid: Method calls
static (PersonViewModel vm) => vm.GetAddress();
static (PersonViewModel vm) => vm.Address?.ToString();

// Invalid: Complex expressions
static (PersonViewModel vm) => vm.Address?.Street + " " + vm.Address?.City;
static (PersonViewModel vm) => $"Name: {vm.Name}";
```

> [!WARNING]
> A CS0272 compiler error will occur if the set accessor for a property or indexer is inaccessible. If this occurs, increase the accessibility of the accessor.

In addition, the <xref:Microsoft.Maui.Controls.BindingBase.Create%2A?displayProperty=nameWithType> method sets the binding directly on the object with a `Func`, and returns the binding object instance:

```csharp
myEntry.SetBinding(Entry.TextProperty, new MultiBinding
{
    Bindings = new Collection<BindingBase>
    {
        Binding.Create(static (Entry entry) => entry.FontFamily, source: RelativeBindingSource.Self),
        Binding.Create(static (Entry entry) => entry.FontSize, source: RelativeBindingSource.Self),
        Binding.Create(static (Entry entry) => entry.FontAttributes, source: RelativeBindingSource.Self),
    },
    Converter = new StringConcatenationConverter()
});
```

These compiled binding approaches provide the following benefits:

- Improved data binding performance by resolving binding expressions at compile-time rather than runtime.
- A better developer troubleshooting experience because invalid bindings are reported as build errors.
- Intellisense while editing.

::: moniker-end

## Performance

Compiled bindings improve data binding performance, with the performance benefit varying:

- A compiled binding that uses property-change notification (i.e. a `OneWay`, `OneWayToSource`, or `TwoWay` binding) is resolved approximately 8 times quicker than a classic binding.
- A compiled binding that doesn't use property-change notification (i.e. a `OneTime` binding) is resolved approximately 20 times quicker than a classic binding.
- Setting the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> on a compiled binding that uses property change notification (i.e. a `OneWay`, `OneWayToSource`, or `TwoWay` binding) is approximately 5 times quicker than setting the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> on a classic binding.
- Setting the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> on a compiled binding that doesn't use property change notification (i.e. a `OneTime` binding) is approximately 7 times quicker than setting the <xref:Microsoft.Maui.Controls.BindableObject.BindingContext> on a classic binding.

These performance differences can be magnified on mobile devices, dependent upon the platform being used, the version of the operating system being used, and the device on which the application is running.

## Common mistakes

### Avoid x:DataType="x:Object"

A common mistake when migrating from Xamarin.Forms, or when trying to suppress a compiler warning quickly, is to set `x:DataType="x:Object"` on an element:

```xml
<!-- Anti-pattern: silently disables compiled bindings -->
<StackLayout x:DataType="x:Object">
    <Label Text="{Binding Name}" />
</StackLayout>

<!-- Correct: set x:DataType to the actual binding context type -->
<StackLayout x:DataType="viewmodels:PersonViewModel">
    <Label Text="{Binding Name}" />
</StackLayout>
```

> [!WARNING]
> Setting `x:DataType="x:Object"` silently disables compiled bindings for that element and all its descendants, reverting to reflection-based binding resolution (8–20× slower). It also disables compile-time type safety, so binding errors that would be caught at build time as XC0022 warnings become silent runtime failures instead. Fix the underlying type mismatch rather than using `x:Object` as an escape hatch.

### Treat XC0022 and XC0025 as errors in CI

Rather than silencing XC0022 and XC0025 warnings, treat them as errors in your CI pipeline to catch misconfigured compiled bindings before they reach production:

```xml
<WarningsAsErrors>$(WarningsAsErrors);XC0022;XC0023;XC0025</WarningsAsErrors>
```

| Warning | Root cause | Recommended fix |
|---------|-----------|-----------------|
| `XC0022` | A binding path was not found on the declared `x:DataType`, or no `x:DataType` is set. | Check property name spelling; verify the property is `public` on the declared type; add `x:DataType` where `BindingContext` changes. |
| `XC0025` | A binding with an explicit `Source` property was not compiled. | Enable `$(MauiEnableXamlCBindingWithSourceCompilation)` in your project file and ensure the correct `x:DataType` is set for the binding. |

Silencing these warnings with `$(NoWarn)` or `x:DataType="x:Object"` hides binding configuration bugs and removes the performance benefits of compiled bindings.
