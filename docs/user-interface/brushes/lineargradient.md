---
title: "Linear gradient brushes"
description: "The .NET MAUI LinearGradientBrush class paints an area with a linear gradient."
ms.date: 11/29/2026
ai-usage: ai-assisted
---

# Linear gradient brushes

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/userinterface-brushes)

The .NET Multi-platform App UI (.NET MAUI)  <xref:Microsoft.Maui.Controls.LinearGradientBrush> class derives from the <xref:Microsoft.Maui.Controls.GradientBrush> class, and paints an area with a linear gradient, which blends two or more colors along a line known as the gradient axis. <xref:Microsoft.Maui.Controls.GradientStop> objects are used to specify the colors in the gradient and their positions. For more information about <xref:Microsoft.Maui.Controls.GradientStop> objects, see [Gradients](gradient.md).

The <xref:Microsoft.Maui.Controls.LinearGradientBrush> class defines the following properties:

- `StartPoint`, of type `Point`, which represents the starting two-dimensional coordinates of the linear gradient. The default value of this property is (0,0).
- `EndPoint`, of type `Point`, which represents the ending two-dimensional coordinates of the linear gradient. The default value of this property is (1,1).

These properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that they can be targets of data bindings, and styled.

The <xref:Microsoft.Maui.Controls.LinearGradientBrush> class also has an `IsEmpty` method that returns a `bool` that represents whether the brush has been assigned any <xref:Microsoft.Maui.Controls.GradientStop> objects.

> [!NOTE]
> Linear gradients can also be created with the `linear-gradient()` CSS function.

## Create a LinearGradientBrush

A linear gradient brush's gradient stops are positioned along the gradient axis. The orientation and size of the gradient axis can be changed using the brush's `StartPoint` and `EndPoint` properties. By manipulating these properties, you can create horizontal, vertical, and diagonal gradients, reverse the gradient direction, condense the gradient spread, and more.

The `StartPoint` and `EndPoint` properties are relative to the area being painted. (0,0) represents the top-left corner of the area being painted, and (1,1) represents the bottom-right corner of the area being painted. The following diagram shows the gradient axis for a diagonal linear gradient brush:

:::image type="content" source="media/lineargradient/gradient-axis.png" alt-text="Screenshot of a Border with a diagonal gradient axis." border="false":::

In this diagram, the dashed line shows the gradient axis, which highlights the interpolation path of the gradient from the start point to the end point.

### Create a horizontal linear gradient

To create a horizontal linear gradient, create a <xref:Microsoft.Maui.Controls.LinearGradientBrush> object and set its `StartPoint` to (0,0) and its `EndPoint` to (1,0). Then, add two or more <xref:Microsoft.Maui.Controls.GradientStop> objects to the `LinearGradientBrush.GradientStops` collection, that specify the colors in the gradient and their positions.

The following XAML example shows a horizontal <xref:Microsoft.Maui.Controls.LinearGradientBrush> that's set as the `Background` of a <xref:Microsoft.Maui.Controls.Border>:

```xaml
<Border Stroke="LightGray"
        StrokeShape="RoundRectangle 12"
        HeightRequest="120"
        WidthRequest="120">
    <Border.Background>
        <!-- StartPoint defaults to (0,0) -->
        <LinearGradientBrush EndPoint="1,0">
            <GradientStop Color="Yellow"
                          Offset="0.1" />
            <GradientStop Color="Green"
                          Offset="1.0" />
        </LinearGradientBrush>
    </Border.Background>
</Border>  
```

In this example, the background of the <xref:Microsoft.Maui.Controls.Border> is painted with a <xref:Microsoft.Maui.Controls.LinearGradientBrush> that interpolates from yellow to green horizontally:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/lineargradient/horizontal.png" alt-text="Screenshot of a Border painted with a horizontal LinearGradientBrush.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/lineargradient/horizontal-net11.png" alt-text="Screenshot of a Border painted with a horizontal LinearGradientBrush.":::

::: moniker-end

### Create a vertical linear gradient

To create a vertical linear gradient, create a <xref:Microsoft.Maui.Controls.LinearGradientBrush> object and set its `StartPoint` to (0,0) and its `EndPoint` to (0,1). Then, add two or more <xref:Microsoft.Maui.Controls.GradientStop> objects to the `LinearGradientBrush.GradientStops` collection, that specify the colors in the gradient and their positions.

The following XAML example shows a vertical <xref:Microsoft.Maui.Controls.LinearGradientBrush> that's set as the `Background` of a <xref:Microsoft.Maui.Controls.Border>:

```xaml
<Border Stroke="LightGray"
        StrokeShape="RoundRectangle 12"
        HeightRequest="120"
        WidthRequest="120">
    <Border.Background>
        <!-- StartPoint defaults to (0,0) -->    
        <LinearGradientBrush EndPoint="0,1">
            <GradientStop Color="Yellow"
                          Offset="0.1" />
            <GradientStop Color="Green"
                          Offset="1.0" />
        </LinearGradientBrush>
    </Border.Background>
</Border>
```

In this example, the background of the <xref:Microsoft.Maui.Controls.Border> is painted with a <xref:Microsoft.Maui.Controls.LinearGradientBrush> that interpolates from yellow to green vertically:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/lineargradient/vertical.png" alt-text="Screenshot of a Border painted with a vertical LinearGradientBrush.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/lineargradient/vertical-net11.png" alt-text="Screenshot of a Border painted with a vertical LinearGradientBrush.":::

::: moniker-end

### Create a diagonal linear gradient

To create a diagonal linear gradient, create a <xref:Microsoft.Maui.Controls.LinearGradientBrush> object and set its `StartPoint` to (0,0) and its `EndPoint` to (1,1). Then, add two or more <xref:Microsoft.Maui.Controls.GradientStop> objects to the `LinearGradientBrush.GradientStops` collection, that specify the colors in the gradient and their positions.

The following XAML example shows a diagonal <xref:Microsoft.Maui.Controls.LinearGradientBrush> that's set as the `Background` of a <xref:Microsoft.Maui.Controls.Border>:

```xaml
<Border Stroke="LightGray"
        StrokeShape="RoundRectangle 12"
        HeightRequest="120"
        WidthRequest="120">
    <Border.Background>
        <!-- StartPoint defaults to (0,0)      
             Endpoint defaults to (1,1) -->
        <LinearGradientBrush>
            <GradientStop Color="Yellow"
                          Offset="0.1" />
            <GradientStop Color="Green"
                          Offset="1.0" />
        </LinearGradientBrush>
    </Border.Background>
</Border>
```

In this example, the background of the <xref:Microsoft.Maui.Controls.Border> is painted with a <xref:Microsoft.Maui.Controls.LinearGradientBrush> that interpolates from yellow to green diagonally:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/lineargradient/diagonal.png" alt-text="Screenshot of a Border painted with a diagonal LinearGradientBrush.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/lineargradient/diagonal-net11.png" alt-text="Screenshot of a Border painted with a diagonal LinearGradientBrush.":::

::: moniker-end
