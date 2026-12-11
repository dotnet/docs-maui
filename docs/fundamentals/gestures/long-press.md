---
title: "Recognize a long press gesture"
description: "This article explains how to recognize a long press gesture in a .NET MAUI app, using LongPressGestureRecognizer."
ms.date: 12/08/2026
ai-usage: ai-assisted
---

# Recognize a long press gesture

::: moniker range=">=net-maui-11.0"

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/gestures-longpressgesture)

> [!NOTE]
> The screenshots in this article come from the LongPressGesture sample, which adds its own UI around each example, such as page headers, cards, status chips, and an event log. The examples in this article show only the gesture recognizer code.

A .NET Multi-platform App UI (.NET MAUI) long press gesture recognizer is used to detect when the user presses and holds on an element for a specified duration. It is implemented with the `LongPressGestureRecognizer` class.

The `LongPressGestureRecognizer` class defines the following properties:

- `LongPressGestureRecognizer.Command`, of type <xref:System.Windows.Input.ICommand>, which is executed when a long press gesture is recognized.
- `LongPressGestureRecognizer.CommandParameter`, of type `object`, which is the parameter that's passed to the `Command`.
- `LongPressGestureRecognizer.MinimumPressDuration`, of type `int`, which represents the minimum duration in milliseconds the user must press before the gesture is recognized. The default value is 500.
- `LongPressGestureRecognizer.NumberOfTouchesRequired`, of type `int`, which represents the number of fingers required for the gesture to be recognized. The default value is 1. This property is only supported on iOS and Mac Catalyst.
- `LongPressGestureRecognizer.AllowableMovement`, of type `double`, which represents the maximum distance in pixels the touch can move before the gesture is canceled. The default value is 10.
- `LongPressGestureRecognizer.State`, of type <xref:Microsoft.Maui.GestureStatus>, which gets the current state of the gesture.

These properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that they can be targets of data bindings, and styled.

The `LongPressGestureRecognizer` class also defines two events:

- `LongPressGestureRecognizer.LongPressed`, which is raised when the long press gesture is completed. On iOS and Mac Catalyst, that's when the user releases the touch after the minimum duration has elapsed. On Android and Windows, it's when the minimum duration elapses while the touch is still held. The `LongPressedEventArgs` object provides a `Parameter` property and a `GetPosition` method.
- `LongPressGestureRecognizer.LongPressing`, which is raised when the gesture state changes. The `LongPressingEventArgs` object provides a `Status` property of type <xref:Microsoft.Maui.GestureStatus> and a `GetPosition` method. This event is primarily useful on iOS and Mac Catalyst, where it provides real-time `Started`, `Running`, `Completed`, and `Canceled` state updates.

## Create a LongPressGestureRecognizer

To make a <xref:Microsoft.Maui.Controls.View> recognize a long press gesture, create a `LongPressGestureRecognizer` object, handle the `LongPressGestureRecognizer.LongPressed` event, and add the gesture recognizer to the `GestureRecognizers` collection on the view. The following XAML example shows a `LongPressGestureRecognizer` attached to an <xref:Microsoft.Maui.Controls.Image>:

```xaml
<Image Source="dotnet_bot.png">
    <Image.GestureRecognizers>
        <LongPressGestureRecognizer LongPressed="OnLongPressed" />
    </Image.GestureRecognizers>
</Image>
```

The code for the `OnLongPressed` event handler should be added to the code-behind file:

```csharp
void OnLongPressed(object? sender, LongPressedEventArgs args)
{
    // Handle the long press
}
```

The equivalent C# code is:

```csharp
var longPressGesture = new LongPressGestureRecognizer();
longPressGesture.LongPressed += (s, e) =>
{
    // Handle the long press
};
image.GestureRecognizers.Add(longPressGesture);
```

## Use a command

The `LongPressGestureRecognizer.Command` property provides an alternative to the event-based approach. The command is executed when the long press is recognized, before the `LongPressed` event is raised:

```xaml
<BoxView Color="#7C5CFF"
         HeightRequest="180"
         CornerRadius="20">
    <BoxView.GestureRecognizers>
        <LongPressGestureRecognizer Command="{Binding LongPressCommand}"
                                    CommandParameter="BoxView" />
    </BoxView.GestureRecognizers>
</BoxView>
```

In this example, the `LongPressCommand` property is defined in the view model that's the binding context of the page, and it receives `"BoxView"` as its parameter:

```csharp
public class LongPressViewModel
{
    public ICommand LongPressCommand { get; } = new Command<string>(parameter =>
    {
        // Handle the long press on the element named by parameter
    });
}
```

Set the page's `BindingContext` to an instance of the view model, for example `BindingContext = new LongPressViewModel();` in the page constructor.

## Configure the press duration

The `LongPressGestureRecognizer.MinimumPressDuration` property specifies how long (in milliseconds) the user must press before the gesture is recognized. The default value is 500 milliseconds:

```xaml
<Image Source="dotnet_bot.png">
    <Image.GestureRecognizers>
        <LongPressGestureRecognizer LongPressed="OnLongPressed"
                                    MinimumPressDuration="1500" />
    </Image.GestureRecognizers>
</Image>
```

> [!NOTE]
> On Android, the `LongPressGestureRecognizer.MinimumPressDuration` property is not configurable. The platform uses the system-default long press timeout (typically 400ms), which cannot be changed per gesture recognizer. The property value is ignored on Android.

## Track gesture state changes

The `LongPressGestureRecognizer.LongPressing` event provides real-time state updates during the gesture. The `LongPressingEventArgs.Status` property indicates the current <xref:Microsoft.Maui.GestureStatus>:

| Status | Description |
|--------|-------------|
| `Started` | The press has been held long enough for the gesture to be recognized. |
| `Running` | The touch is still being held down after recognition. |
| `Completed` | The long press succeeded. On iOS and Mac Catalyst, the user has released the touch. On Android and Windows, the minimum duration has elapsed while the touch is still held. |
| `Canceled` | The gesture was canceled, for example because the touch moved beyond the `LongPressGestureRecognizer.AllowableMovement` threshold. |

The following example shows how to handle state changes:

```csharp
var longPressGesture = new LongPressGestureRecognizer();
longPressGesture.LongPressing += (s, e) =>
{
    switch (e.Status)
    {
        case GestureStatus.Started:
            statusLabel.Text = "Long press started!";
            break;
        case GestureStatus.Running:
            statusLabel.Text = "Still pressing...";
            break;
        case GestureStatus.Completed:
            statusLabel.Text = "Long press completed!";
            break;
        case GestureStatus.Canceled:
            statusLabel.Text = "Long press canceled.";
            break;
    }
};
image.GestureRecognizers.Add(longPressGesture);
```

The following screenshot shows the `LongPressing` events that iOS reports while the user holds a view and then releases it. The sample logs each event, newest first, so `Completed` appears above the `Running` events that preceded it:

:::image type="content" source="media/long-press/long-press-state.png" alt-text="Screenshot of a log of LongPressing events, newest first, with Completed above several Running events.":::

> [!NOTE]
> On Android and Windows, the `LongPressing` event fires only with the `Completed` status, when the long press is recognized. It doesn't provide `Started`, `Running`, or `Canceled` state updates. Full state tracking is available on iOS and Mac Catalyst.

## Get the gesture position

The position at which the long press gesture occurred can be obtained by calling the `GetPosition` method on a `LongPressedEventArgs` or `LongPressingEventArgs` object. The `GetPosition` method accepts an `Element?` argument, and returns the position as a `Point?` object.

The following XAML example attaches a `LongPressGestureRecognizer` to a <xref:Microsoft.Maui.Controls.Grid> that contains an <xref:Microsoft.Maui.Controls.Image>. The `Grid` needs a background so that its empty area responds to touch:

```xaml
<Grid BackgroundColor="{AppThemeBinding Light=White, Dark=Black}">
    <Grid.GestureRecognizers>
        <LongPressGestureRecognizer LongPressed="OnLongPressed" />
    </Grid.GestureRecognizers>
    <Image x:Name="image"
           Source="dotnet_bot.png"
           WidthRequest="200"
           HeightRequest="125" />
</Grid>
```

The `OnLongPressed` event handler gets the position relative to the window, the image, and the `Grid`:

```csharp
void OnLongPressed(object? sender, LongPressedEventArgs e)
{
    // Position inside the window
    Point? windowPosition = e.GetPosition(null);

    // Position relative to an Image
    Point? relativeToImagePosition = e.GetPosition(image);

    // Position relative to the container view
    Point? relativeToContainerPosition = e.GetPosition((View)sender!);
}
```

Supplying `null` as the argument means that the `GetPosition` method returns a `Point?` object that defines the position of the long press gesture inside the window.

> [!NOTE]
> In .NET MAUI 11.0.20 and earlier, `GetPosition(null)` on Android and Windows returns a position relative to the view that the gesture recognizer is attached to, rather than the window. On Android, `GetPosition` also returns pixels rather than device-independent units. For more information, see [dotnet/maui#41032](https://github.com/dotnet/maui/issues/41032).

The following screenshot shows the three positions on iOS for a long press on the `Grid`, near the image. The marker shows where the user pressed:

:::image type="content" source="media/long-press/long-press-position.png" alt-text="Screenshot of a long press marker on an image, with the positions returned by GetPosition for the window, the image, and the container view.":::

## Combine with other gestures

A `LongPressGestureRecognizer` can be combined with other gesture recognizers on the same view. For example, you can add both a tap gesture and a long press gesture to handle different interaction types:

```xaml
<Image Source="dotnet_bot.png">
    <Image.GestureRecognizers>
        <TapGestureRecognizer Tapped="OnTapped" />
        <LongPressGestureRecognizer LongPressed="OnLongPressed" />
    </Image.GestureRecognizers>
</Image>
```

On iOS and Mac Catalyst, the tap gesture recognizer is configured to wait for the long press gesture recognizer to fail. A quick tap still reaches the tap gesture recognizer, and a successful long press doesn't also count as a tap.

## Platform differences

The following table summarizes the platform-specific behavior of the `LongPressGestureRecognizer`:

| Feature | Android | iOS / Mac Catalyst | Windows |
|---------|---------|-------------------|---------|
| `LongPressGestureRecognizer.MinimumPressDuration` | Ignored (uses system default ~400ms) | ✅ Configurable | ✅ Configurable |
| `LongPressGestureRecognizer.NumberOfTouchesRequired` | Ignored (always 1) | ✅ Configurable | Ignored (always 1) |
| `LongPressGestureRecognizer.AllowableMovement` | Ignored (uses the system touch slop) | ✅ Supported | ✅ Supported |
| `LongPressing` state updates | Completed only | Started, Running, Completed, Canceled | Completed only |
| `LongPressed` event | ✅ | ✅ | ✅ |
| `GetPosition` | ✅ | ✅ | ✅ |

::: moniker-end

::: moniker range="<=net-maui-10.0"

The long press gesture recognizer is available starting in .NET MAUI 11. For earlier versions, consider using a <xref:Microsoft.Maui.Controls.PointerGestureRecognizer> with custom timing logic, or implementing a platform-specific effect.

::: moniker-end
