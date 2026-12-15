---
title: ".NET MAUI Shell navigation"
description: "Learn how .NET MAUI Shell apps can utilize a URI-based navigation experience that permits navigation to any page in the app, without having to follow a set navigation hierarchy."
ms.date: 11/28/2026
ai-usage: ai-assisted
---

# .NET MAUI Shell navigation

[![Browse sample.](~/media/code-sample.png) Browse the sample](/samples/dotnet/maui-samples/fundamentals-shell)

::: moniker range=">=net-maui-11.0"

> [!NOTE]
> The app screenshot on this page comes from the Xaminals sample, which adds its own styling, such as colors and fonts. The examples on this page omit that styling to focus on the Shell features.

::: moniker-end

.NET Multi-platform App UI (.NET MAUI) Shell includes a URI-based navigation experience that uses routes to navigate to any page in the app, without having to follow a set navigation hierarchy. In addition, it also provides the ability to navigate backwards without having to visit all of the pages on the navigation stack.

The <xref:Microsoft.Maui.Controls.Shell> class defines the following navigation-related properties:

- <xref:Microsoft.Maui.Controls.BackButtonBehavior>, of type <xref:Microsoft.Maui.Controls.BackButtonBehavior>, an attached property that defines the behavior of the back button.
- `CurrentItem`, of type `ShellItem`, the currently selected item.
- `CurrentPage`, of type <xref:Microsoft.Maui.Controls.Page>, the currently presented page.
- `CurrentState`, of type `ShellNavigationState`, the current navigation state of the <xref:Microsoft.Maui.Controls.Shell>.
- `Current`, of type <xref:Microsoft.Maui.Controls.Shell>, which provides access to the current Shell.

The <xref:Microsoft.Maui.Controls.BackButtonBehavior>, `CurrentItem`, and `CurrentState` properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that these properties can be targets of data bindings.

Navigation is performed by invoking the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method, from the <xref:Microsoft.Maui.Controls.Shell> class. When navigation is about to be performed, the `Navigating` event is fired, and the `Navigated` event is fired when navigation completes.

> [!NOTE]
> Navigation can still be performed between pages in a Shell app by using the `Navigation` property. For more information, see [Perform modeless navigation](~/user-interface/pages/navigationpage.md#perform-modeless-navigation).

## Routes

Navigation is performed in a Shell app by specifying a URI to navigate to. Navigation URIs can have three components:

- A *route*, which defines the path to content that exists as part of the Shell visual hierarchy.
- A *page*. Pages that don't exist in the Shell visual hierarchy can be pushed onto the navigation stack from anywhere within a Shell app. For example, a details page won't be defined in the Shell visual hierarchy, but can be pushed onto the navigation stack as required.
- One or more *query parameters*. Query parameters are parameters that can be passed to the destination page while navigating.

When a navigation URI includes all three components, the structure is: //route/page?queryParameters

### Register routes

Routes can be defined on <xref:Microsoft.Maui.Controls.FlyoutItem>, <xref:Microsoft.Maui.Controls.TabBar>, <xref:Microsoft.Maui.Controls.Tab>, and <xref:Microsoft.Maui.Controls.ShellContent> objects, through their `Route` properties:

```xaml
<Shell ...>
    <FlyoutItem ...
                Route="animals">
        <Tab ...
             Route="domestic">
            <ShellContent ...
                          Route="cats" />
            <ShellContent ...
                          Route="dogs" />
        </Tab>
        <ShellContent ...
                      Route="monkeys" />
        <ShellContent ...
                      Route="elephants" />  
        <ShellContent ...
                      Route="bears" />
    </FlyoutItem>
    <ShellContent ...
                  Route="about" />                  
    ...
</Shell>
```

> [!NOTE]
> All items in the Shell hierarchy have a route associated with them. If you don't set a route, one is generated at runtime. However, generated routes are not guaranteed to be consistent across different app sessions.

The above example creates the following route hierarchy, which can be used in programmatic navigation:

```
animals
  domestic
    cats
    dogs
  monkeys
  elephants
  bears
about
```

To navigate to the <xref:Microsoft.Maui.Controls.ShellContent> object for the `dogs` route, the absolute route URI is `//animals/domestic/dogs`. Similarly, to navigate to the <xref:Microsoft.Maui.Controls.ShellContent> object for the `about` route, the absolute route URI is `//about`.

> [!WARNING]
> An `ArgumentException` will be thrown on app startup if a duplicate route is detected. This exception will also be thrown if two or more routes at the same level in the hierarchy share a route name.

### Register detail page routes

In the <xref:Microsoft.Maui.Controls.Shell> subclass constructor, or any other location that runs before a route is invoked, additional routes can be explicitly registered for any detail pages that aren't represented in the Shell visual hierarchy. This is accomplished with the `Routing.RegisterRoute` method:

```csharp
Routing.RegisterRoute("monkeydetails", typeof(MonkeyDetailPage));
Routing.RegisterRoute("beardetails", typeof(BearDetailPage));
Routing.RegisterRoute("catdetails", typeof(CatDetailPage));
Routing.RegisterRoute("dogdetails", typeof(DogDetailPage));
Routing.RegisterRoute("elephantdetails", typeof(ElephantDetailPage));
```

This example registers detail pages, that aren't defined in the <xref:Microsoft.Maui.Controls.Shell> subclass, as routes. These detail pages can then be navigated to using URI-based navigation, from anywhere within the app. The routes for such pages are known as *global routes*.

> [!WARNING]
> An `ArgumentException` will be thrown if the `Routing.RegisterRoute` method attempts to register the same route to two or more different types.

Alternatively, pages can be registered at different route hierarchies if required:

```csharp
Routing.RegisterRoute("monkeys/details", typeof(MonkeyDetailPage));
Routing.RegisterRoute("bears/details", typeof(BearDetailPage));
Routing.RegisterRoute("cats/details", typeof(CatDetailPage));
Routing.RegisterRoute("dogs/details", typeof(DogDetailPage));
Routing.RegisterRoute("elephants/details", typeof(ElephantDetailPage));
```

This example enables contextual page navigation, where navigating to the `details` route from the page for the `monkeys` route displays the `MonkeyDetailPage`. Similarly, navigating to the `details` route from the page for the `elephants` route displays the `ElephantDetailPage`. For more information, see [Contextual navigation](#contextual-navigation).

> [!NOTE]
> Pages whose routes have been registered with the `Routing.RegisterRoute` method can be deregistered with the `Routing.UnRegisterRoute` method, if required.

::: moniker range=">=net-maui-11.0"

### Route templates

Starting in .NET 11, a route that's registered with the `Routing.RegisterRoute` method can include *path parameters*. A route that contains one or more path parameters is known as a *route template*. Path parameters capture part of the navigation URI and deliver it to the destination page as navigation data, which removes the need to encode every value as a query string:

```csharp
Routing.RegisterRoute("trip/{tripId}", typeof(TripDetailPage));
```

With this registration, navigating to `//routes/trip/SEA-204`, where `routes` is a route in the Shell visual hierarchy, displays `TripDetailPage` and delivers `SEA-204` to it as a navigation parameter named `tripId`.

Route templates are an additive feature. Routes that don't contain a path parameter are unaffected, and no new API is required to use them.

> [!NOTE]
> For a sample that exercises each supported route template form, see the [Shell route templates sample](/samples/dotnet/maui-samples/navigation-shell-route-templates).

#### Route template syntax

A path parameter is written as a name surrounded by braces, and occupies a single segment of the route unless it's a catch-all parameter. The following table shows the supported forms:

| Form | Description | Example route | Example URI |
| --- | --- | --- | --- |
| `{name}` | A required parameter that matches exactly one segment. | `trip/{tripId}` | `//routes/trip/SEA-204` |
| `{name?}` | An optional parameter that matches zero or one segment. | `traveler/{name?}` | `//routes/traveler/Ada` or `//routes/traveler` |
| `{name=value}` | A parameter whose default value is delivered when the segment is absent. A default value implies that the parameter is optional. | `rating/{stars=5}` | `//routes/rating/4` or `//routes/rating` |
| `{name:constraint}` | A parameter that only matches when the segment satisfies the constraint. | `reservation/{reservationId:int}` | `//routes/reservation/42` |
| `{*name}` | A catch-all parameter that captures all remaining segments as a single value, separated by `/`. | `files/{*path}` | `//routes/files/trips/SEA-204/receipt.pdf` |
| `prefix{name}suffix` | A mixed segment, where a parameter is matched between literal text within a single segment. | `trip-{tripId}-summary` | `//routes/trip-SEA-204-summary` |

Forms can be combined. For example, `{reservationId:int?}` declares an optional parameter that must be an integer when it's supplied, and `{stars:int=5}` declares a parameter that must be an integer and that defaults to `5`.

> [!IMPORTANT]
> A route template is validated when it's registered. If the template is invalid, the `Routing.RegisterRoute` method throws an `ArgumentException` that describes the problem. For more information, see [Route template restrictions](#route-template-restrictions).

#### Route parameter constraints

A constraint restricts the values that a path parameter matches, and is appended to the parameter name with a colon. The following constraints are supported:

| Constraint | Description | Example route | Matches | Doesn't match |
| --- | --- | --- | --- | --- |
| `int` | A 32-bit integer. | `reservation/{reservationId:int}` | `42` | `abc` |
| `long` | A 64-bit integer. | `loyalty/{points:long}` | `9000000000` | `abc` |
| `double` | A number, parsed using the invariant culture. | `budget/{amount:double}` | `1299.50` | `abc` |
| `bool` | `true` or `false`, in any casing. | `toggle/{enabled:bool}` | `true` | `1` |
| `guid` | A GUID. | `booking/{reference:guid}` | `550e8400-e29b-41d4-a716-446655440000` | `12345` |
| `alpha` | One or more letters. | `region/{name:alpha}` | `Pacific` | `Pacific2` |

No other constraint names are recognized, and a parameter can have at most one constraint. Registering a route with an unrecognized constraint throws an `ArgumentException`.

A constraint only controls whether a route matches a navigation URI. It doesn't convert the captured value, which is always delivered to the destination page as a `string`.

> [!NOTE]
> When a URI doesn't satisfy a constraint, the route simply doesn't match. If no other registered route matches the URI, the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method throws an `ArgumentException`, in the same way as navigating to any unknown route.

#### Register route templates

Route templates are registered with the `Routing.RegisterRoute` method, in the same way as literal routes:

```csharp
Routing.RegisterRoute("trip/{tripId}", typeof(RequiredResultPage));
Routing.RegisterRoute("traveler/{name?}", typeof(TravelerResultPage));
Routing.RegisterRoute("rating/{stars=5}", typeof(DefaultValueResultPage));
Routing.RegisterRoute("reservation/{reservationId:int}", typeof(IntConstraintResultPage));
Routing.RegisterRoute("booking/{reference:guid}", typeof(GuidConstraintResultPage));
Routing.RegisterRoute("files/{*path}", typeof(CatchAllResultPage));
Routing.RegisterRoute("trip-{tripId}-summary", typeof(MixedResultPage));
```

Pages whose routes have been registered as route templates can be deregistered with the `Routing.UnRegisterRoute` method, if required.

#### Navigate to a route template

Navigation to a route template is performed with the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method, by specifying an absolute URI. As with any global route, the URI starts with a route that's defined in the Shell visual hierarchy, followed by the route template, whose segments supply the values for the path parameters:

```csharp
await Shell.Current.GoToAsync("//routes/trip/SEA-204");
```

In this example, `routes` is the route of a <xref:Microsoft.Maui.Controls.ShellContent> object in the Shell visual hierarchy, and the `tripId` path parameter of the `trip/{tripId}` template captures the value `SEA-204`.

> [!IMPORTANT]
> Route templates only work with absolute navigation. Attempting to navigate to a route template with a relative URI, such as `await Shell.Current.GoToAsync("trip/SEA-204")`, throws an `ArgumentException`.

After navigation completes, the `Shell.Current.CurrentState.Location` property contains the resolved URI, which includes the captured values rather than the template tokens.

#### Receive path parameter values

Path parameter values are delivered to the destination page using the same mechanisms as query parameters, so no additional API is required. The class that represents the page being navigated to, or the class for the page's `BindingContext`, can be decorated with a <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> for the parameter:

```csharp
[QueryProperty(nameof(TripId), "tripId")]
public partial class TripDetailPage : ContentPage
{
    string tripId;

    public string TripId
    {
        get => tripId;
        set
        {
            tripId = value;
            OnPropertyChanged();
        }
    }

    public TripDetailPage()
    {
        InitializeComponent();
        BindingContext = this;
    }
}
```

Alternatively, the receiving class can implement the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface, where each path parameter appears in the `query` dictionary:

```csharp
public class TripDetailViewModel : IQueryAttributable
{
    public string TripId { get; private set; }

    public void ApplyQueryAttributes(IDictionary<string, object> query)
    {
        if (query.TryGetValue("tripId", out object tripId))
            TripId = tripId.ToString();
    }
}
```

The following rules apply to the values that are delivered:

- The key is the parameter name, without braces, and without any constraint, optional marker, or default value. For example, the key for `{reservationId:int}` is `reservationId`.
- The value is always a `string`, regardless of any constraint that's applied to the parameter.
- Path parameter values are URL decoded before they're delivered, regardless of whether they're received through <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> or <xref:Microsoft.Maui.Controls.IQueryAttributable>. For example, navigating to `//routes/trip/SEA%20204` delivers `SEA 204`. Any constraint is evaluated against the decoded value. This differs from query string values, which are only automatically decoded when they're received through <xref:Microsoft.Maui.Controls.QueryPropertyAttribute>.
- An optional parameter that's absent from the URI, and that has no default value, isn't delivered.
- A parameter that's declared by a route template earlier in the URI is also delivered to pages that are pushed later in the same navigation.

#### Route matching precedence

When more than one registered route can match a navigation URI, or when a value is supplied more than once, the following precedence rules apply:

- A literal route takes precedence over a route template. For example, if both `trip/{tripId}` and `trip/summary` are registered, then navigating to `//routes/trip/summary` displays the page that's registered for `trip/summary`.
- A path parameter takes precedence over a query parameter of the same name. For example, navigating to `//routes/trip/SEA-204?tripId=ignored` delivers `SEA-204`.

#### Route template restrictions

The `Routing.RegisterRoute` method throws an `ArgumentException` when a route template violates any of the following rules:

| Rule | Invalid example |
| --- | --- |
| A parameter must have a name, and the name must be a valid C# identifier. | `trip/{}` |
| A parameter name can only appear once in a route. | `trip/{id}/{id}` |
| A catch-all parameter must be the last segment in a route. | `files/{*path}/details` |
| An optional parameter, or a parameter with a default value, must be the last segment in a route. | `trip/{tripId?}/summary` |
| A constraint must be one of `int`, `long`, `double`, `bool`, `guid`, or `alpha`. | `trip/{tripId:decimal}` |
| A default value must satisfy the constraint that's applied to its parameter. | `reservation/{id:int=abc}` |
| A mixed segment can only contain one parameter, and its braces must be well formed. | `trip-{tripId}-{leg}` |

In addition, the following limitations apply:

- A route template can't consist only of a path parameter, such as `{category}`, because such a route can't be matched unambiguously. Navigating to a route that's registered in this way throws an `ArgumentException`.
- A mixed segment supports a constraint, but doesn't support the optional, default value, or catch-all forms.

::: moniker-end

## Perform navigation

To perform navigation, a reference to the <xref:Microsoft.Maui.Controls.Shell> subclass must first be obtained. This reference can be obtained through the `Shell.Current` property. Navigation can then be performed by calling the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method on the <xref:Microsoft.Maui.Controls.Shell> object. This method navigates to a `ShellNavigationState` and returns a `Task` that will complete once the navigation animation has completed. The `ShellNavigationState` object is constructed by the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method, from a `string`, or a `Uri`, and it has its `Location` property set to the `string` or `Uri` argument.

> [!IMPORTANT]
> When a route from the Shell visual hierarchy is navigated to, a navigation stack isn't created. However, when a page that's not in the Shell visual hierarchy is navigated to, a navigation stack is created.

> [!IMPORTANT]
> Always `await` the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method. Fire-and-forget navigation causes race conditions — code that runs after the call may execute before navigation completes, leading to missing query parameters, an incorrect `CurrentPage`, or silent navigation failures:
>
> ```csharp
> // Correct: always await GoToAsync
> await Shell.Current.GoToAsync($"details?id={item.Id}");
>
> // Incorrect: fire-and-forget causes a race condition
> Shell.Current.GoToAsync($"details?id={item.Id}");
> ```

The current navigation state of the <xref:Microsoft.Maui.Controls.Shell> object can be retrieved through the `Shell.Current.CurrentState` property, which includes the URI of the displayed route in the `Location` property.

### Absolute routes

Navigation can be performed by specifying a valid absolute URI as an argument to the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method:

```csharp
await Shell.Current.GoToAsync("//animals/monkeys");
```

This example navigates to the page for the `monkeys` route, with the route being defined on a <xref:Microsoft.Maui.Controls.ShellContent> object. The <xref:Microsoft.Maui.Controls.ShellContent> object that represents the `monkeys` route is a child of a <xref:Microsoft.Maui.Controls.FlyoutItem> object, whose route is `animals`.

::: moniker range="<=net-maui-10.0"

> [!WARNING]
> Absolute routes don't work with pages that are registered with the `Routing.RegisterRoute` method.

::: moniker-end

::: moniker range=">=net-maui-11.0"

> [!IMPORTANT]
> An absolute URI can't be rooted directly at a page that's registered with the `Routing.RegisterRoute` method. However, it can start with a route in the Shell visual hierarchy and continue into a registered route template. For more information, see [Route templates](#route-templates).

::: moniker-end

### Relative routes

Navigation can also be performed by specifying a valid relative URI as an argument to the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method. The routing system will attempt to match the URI to a <xref:Microsoft.Maui.Controls.ShellContent> object. Therefore, if all the routes in an app are unique, navigation can be performed by only specifying the unique route name as a relative URI.

The following example navigates to the page for the `monkeydetails` route:

```csharp
await Shell.Current.GoToAsync("monkeydetails");
```

In this example, the `monkeydetails` route is searched for until the matching page is found. When the page is found, it's pushed to the navigation stack.

> [!WARNING]
> Relative routes don't work with pages that are defined in a subclassed <xref:Microsoft.Maui.Controls.Shell> class, which is typically *AppShell.xaml*. Instead, only pages registered with the `Routing.RegisterRoute` method can be pushed onto the navigation stack using relative routes. For more information, see [Register detail page routes](#register-detail-page-routes).

#### Contextual navigation

Relative routes enable contextual navigation. For example, consider the following route hierarchy:

```
monkeys
  details
bears
  details
```

When the registered page for the `monkeys` route is displayed, navigating to the `details` route will display the registered page for the `monkeys/details` route. Similarly, when the registered page for the `bears` route is displayed, navigating to the `details` route will display the registered page for the `bears/details` route. For information on how to register the routes in this example, see [Register page routes](#register-detail-page-routes).

### Backwards navigation

Backwards navigation can be performed by specifying ".." as the argument to the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method:

```csharp
await Shell.Current.GoToAsync("..");
```

Backwards navigation with ".." can also be combined with a route:

```csharp
await Shell.Current.GoToAsync("../route");
```

In this example, backwards navigation is performed, and then navigation to the specified route.

> [!IMPORTANT]
> Navigating backwards and into a specified route is only possible if the backwards navigation places you at the current location in the route hierarchy to navigate to the specified route.

Similarly, it's possible to navigate backwards multiple times, and then navigate to a specified route:

```csharp
await Shell.Current.GoToAsync("../../route");
```

In this example, backwards navigation is performed twice, and then navigation to the specified route.

In addition, data can be passed through query properties when navigating backwards:

```csharp
await Shell.Current.GoToAsync($"..?parameterToPassBack={parameterValueToPassBack}");
```

In this example, backwards navigation is performed, and the query parameter value is passed to the query parameter on the previous page.

> [!NOTE]
> Query parameters can be appended to any backwards navigation request.

For more information about passing data when navigating, see [Pass data](#pass-data).

### Invalid routes

The following route formats are invalid:

| Format | Explanation |
| --- | --- |
| //*page* or ///*page* | Global routes currently can't be the only page on the navigation stack. Therefore, absolute routing to global routes is unsupported. |

Use of these route formats results in an `Exception` being thrown.

> [!WARNING]
> Attempting to navigate to a non-existent route results in an `ArgumentException` exception being thrown.

### Debugging navigation

Some of the Shell classes are decorated with the `DebuggerDisplayAttribute`, which specifies how a class or field is displayed by the debugger. This can help to debug navigation requests by displaying data related to the navigation request. For example, the following screenshot shows the `CurrentItem` and `CurrentState` properties of the `Shell.Current` object:

:::image type="content" source="media/navigation/debugger.png" alt-text="Screenshot of debugger.":::

In this example, the `CurrentItem` property, of type <xref:Microsoft.Maui.Controls.FlyoutItem>, displays the title and route of the <xref:Microsoft.Maui.Controls.FlyoutItem> object. Similarly, the `CurrentState` property, of type `ShellNavigationState`, displays the URI of the displayed route within the Shell app.

### Navigation stack

The <xref:Microsoft.Maui.Controls.Tab> class defines a `Stack` property, of type `IReadOnlyList<Page>`, which represents the current navigation stack within the <xref:Microsoft.Maui.Controls.Tab>. The class also provides the following overridable navigation methods:

> [!NOTE]
> `Tab.Stack` is a read-only collection. You cannot add, remove, or reorder pages by modifying it directly. All navigation changes must go through <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A>. To reset the navigation stack, use an absolute route (for example, `//route`). To go back, use the `..` syntax.

- `GetNavigationStack`, returns `IReadOnlyList<Page>`, the current navigation stack.
- `OnInsertPageBefore`, that's called when `INavigation.InsertPageBefore` is called.
- `OnPopAsync`, returns `Task<Page>`, and is called when `INavigation.PopAsync` is called.
- `OnPopToRootAsync`, returns `Task`, and is called when `INavigation.OnPopToRootAsync` is called.
- `OnPushAsync`, returns `Task`, and is called when `INavigation.PushAsync` is called.
- `OnRemovePage`, that's called when `INavigation.RemovePage` is called.

The following example shows how to override the `OnRemovePage` method:

```csharp
public class MyTab : Tab
{
    protected override void OnRemovePage(Page page)
    {
        base.OnRemovePage(page);

        // Custom logic
    }
}
```

In this example, `MyTab` objects should be consumed in your Shell visual hierarchy instead of <xref:Microsoft.Maui.Controls.Tab> objects.

## Navigation events

The <xref:Microsoft.Maui.Controls.Shell> class defines the `Navigating` event, which is fired when navigation is about to be performed, either due to programmatic navigation or user interaction. The `ShellNavigatingEventArgs` object that accompanies the `Navigating` event provides the following properties:

| Property | Type | Description |
|---|---|---|
| `Current` | `ShellNavigationState` | The URI of the current page. |
| `Source` | `ShellNavigationSource` | The type of navigation that occurred. |
| `Target` | `ShellNavigationState` | The URI representing where the navigation is destined. |
| `CanCancel`  | `bool` | A value indicating if it's possible to cancel the navigation. |
| `Cancelled`  | `bool` | A value indicating if the navigation was canceled. |

In addition, the `ShellNavigatingEventArgs` class provides a `Cancel` method that can be used to cancel navigation, and a `GetDeferral` method that returns a `ShellNavigatingDeferral` token that can be used to complete navigation. For more information about navigation deferral, see [Navigation deferral](#navigation-deferral).

The <xref:Microsoft.Maui.Controls.Shell> class also defines the `Navigated` event, which is fired when navigation has completed. The `ShellNavigatedEventArgs` object that accompanies the `Navigated` event provides the following properties:

| Property | Type | Description |
|---|---|---|
| `Current`  | `ShellNavigationState` | The URI of the current page. |
| `Previous` | `ShellNavigationState` | The URI of the previous page. |
| `Source` | `ShellNavigationSource` | The type of navigation that occurred. |

> [!IMPORTANT]
> The `OnNavigating` method is called when the `Navigating` event fires. Similarly, the `OnNavigated` method is called when the `Navigated` event fires. Both methods can be overridden in your <xref:Microsoft.Maui.Controls.Shell> subclass to intercept navigation requests.

The `ShellNavigatedEventArgs` and `ShellNavigatingEventArgs` classes both have `Source` properties, of type `ShellNavigationSource`. This enumeration provides the following values:

- `Unknown`
- `Push`
- `Pop`
- `PopToRoot`
- `Insert`
- `Remove`
- `ShellItemChanged`
- `ShellSectionChanged`
- `ShellContentChanged`

Therefore, navigation can be intercepted in an `OnNavigating` override and actions can be performed based on the navigation source. For example, the following code shows how to cancel backwards navigation if the data on the page is unsaved:

```csharp
protected override void OnNavigating(ShellNavigatingEventArgs args)
{
    base.OnNavigating(args);

    // Cancel any back navigation.
    if (args.Source == ShellNavigationSource.Pop)
    {
        args.Cancel();
    }
}
```

## Navigation deferral

Shell navigation can be intercepted and completed or canceled based on user choice. This can be achieved by overriding the `OnNavigating` method in your <xref:Microsoft.Maui.Controls.Shell> subclass, and by calling the `GetDeferral` method on the `ShellNavigatingEventArgs` object. This method returns a `ShellNavigatingDeferral` token that has a `Complete` method, which can be used to complete the navigation request:

::: moniker range="<=net-maui-9.0"

```csharp
public MyShell : Shell
{
    // ...
    protected override async void OnNavigating(ShellNavigatingEventArgs args)
    {
        base.OnNavigating(args);

        ShellNavigatingDeferral token = args.GetDeferral();

        var result = await DisplayActionSheet("Navigate?", "Cancel", "Yes", "No");
        if (result != "Yes")
        {
            args.Cancel();
        }
        token.Complete();
    }    
}
```

::: moniker-end

::: moniker range=">=net-maui-10.0"

```csharp
public MyShell : Shell
{
    // ...
    protected override async void OnNavigating(ShellNavigatingEventArgs args)
    {
        base.OnNavigating(args);

        ShellNavigatingDeferral token = args.GetDeferral();

        var result = await DisplayActionSheetAsync("Navigate?", "Cancel", "Yes", "No");
        if (result != "Yes")
        {
            args.Cancel();
        }
        token.Complete();
    }    
}
```

::: moniker-end

In this example, an action sheet is displayed that invites the user to complete the navigation request, or cancel it. Navigation is canceled by invoking the `Cancel` method on the `ShellNavigatingEventArgs` object. Navigation is completed by invoking the `Complete` method on the `ShellNavigatingDeferral` token that was retrieved by the `GetDeferral` method on the `ShellNavigatingEventArgs` object.

> [!WARNING]
> The <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method will throw a `InvalidOperationException` if a user tries to navigate while there is a pending navigation deferral.

## Pass data

Primitive data can be passed as string-based query parameters when performing URI-based programmatic navigation. This is achieved by appending `?` after a route, followed by a query parameter id, `=`, and a value:

```csharp
async void OnCollectionViewSelectionChanged(object sender, SelectionChangedEventArgs e)
{
    string elephantName = (e.CurrentSelection.FirstOrDefault() as Animal).Name;
    await Shell.Current.GoToAsync($"elephantdetails?name={elephantName}");
}
```

This example retrieves the currently selected elephant in the <xref:Microsoft.Maui.Controls.CollectionView>, and navigates to the `elephantdetails` route, passing `elephantName` as a query parameter.

::: moniker range=">=net-maui-11.0"

Primitive data can also be passed as part of the navigation URI itself, by registering a route that declares path parameters. For more information, see [Route templates](#route-templates).

::: moniker-end

### Pass multiple use object-based navigation data

Multiple use object-based navigation data can be passed with a <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> overload that specifies an `IDictionary<string, object>` argument:

```csharp
async void OnCollectionViewSelectionChanged(object sender, SelectionChangedEventArgs e)
{
    Animal animal = e.CurrentSelection.FirstOrDefault() as Animal;
    var navigationParameter = new Dictionary<string, object>
    {
        { "Bear", animal }
    };
    await Shell.Current.GoToAsync($"beardetails", navigationParameter);
}
```

This example retrieves the currently selected bear in the <xref:Microsoft.Maui.Controls.CollectionView>, as an `Animal`. The `Animal` object is added to a `Dictionary` with the key `Bear`. Then, navigation to the `beardetails` route is performed, with the `Dictionary` being passed as a navigation parameter.

Any data that's passed as an `IDictionary<string, object>` argument is retained in memory for the lifetime of the page, and isn't released until the page is removed from the navigation stack. This can be problematic, as shown in the following scenario:

1. `Page1` navigates to `Page2` using the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method, passing in an object called `MyData`. `Page2` then receives `MyData` as a query parameter.
1. `Page2` navigates to `Page3` using the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method, without passing any data.
1. `Page3` navigates backwards with the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method. `Page2` then receives `MyData` again as a query parameter.

While this is desirable in many scenarios, if it isn't desired you should clear the `IDictionary<string, object>` argument with the `Clear` method after it's first been received by a page.

### Pass single use object-based navigation data

Single use object-based navigation data can be passed with a <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> overload that specifies a <xref:Microsoft.Maui.Controls.ShellNavigationQueryParameters> argument. A <xref:Microsoft.Maui.Controls.ShellNavigationQueryParameters> object is intended for single use navigation data that's cleared after navigation has occurred. The following example shows navigating while passing single use data:

```csharp
async void OnCollectionViewSelectionChanged(object sender, SelectionChangedEventArgs e)
{
    Animal animal = e.CurrentSelection.FirstOrDefault() as Animal;
    var navigationParameter = new ShellNavigationQueryParameters
    {
        { "Bear", animal }
    };
    await Shell.Current.GoToAsync($"beardetails", navigationParameter);
}
```

This example retrieves the currently selected bear in the <xref:Microsoft.Maui.Controls.CollectionView>, as an `Animal` that's added to the <xref:Microsoft.Maui.Controls.ShellNavigationQueryParameters> object. Then, navigation to the `beardetails` route is performed, with the <xref:Microsoft.Maui.Controls.ShellNavigationQueryParameters> object being passed as a navigation parameter. After navigation has occurred the data in the <xref:Microsoft.Maui.Controls.ShellNavigationQueryParameters> object is cleared.

## Receive navigation data

There are two approaches to receiving navigation data:

1. The class that represents the page being navigated to, or the class for the page's `BindingContext`, can be decorated with a <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> for each query parameter. For more information, see [Process navigation data using query property attributes](#process-navigation-data-using-query-property-attributes).
1. The class that represents the page being navigated to, or the class for the page's `BindingContext`, can implement the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface. For more information, see [Process navigation data using a single method](#process-navigation-data-using-a-single-method).

### Process navigation data using query property attributes

Navigation data can be received by decorating the receiving class with a <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> for each string-based query parameter, object-based navigation parameter, or <xref:Microsoft.Maui.Controls.ShellNavigationQueryParameters> object:

```csharp
[QueryProperty(nameof(Bear), "Bear")]
public partial class BearDetailPage : ContentPage
{
    Animal bear;
    public Animal Bear
    {
        get => bear;
        set
        {
            bear = value;
            OnPropertyChanged();
        }
    }

    public BearDetailPage()
    {
        InitializeComponent();
        BindingContext = this;
    }
}
```

In this example the first argument for the <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> specifies the name of the property that will receive the data, with the second argument specifying the parameter id. Therefore, the <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> in the above example specifies that the `Bear` property will receive the data passed in the `Bear` navigation parameter in the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method call.

> [!IMPORTANT]
> String-based query parameter values that are received via the <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> are automatically URL decoded.

::: moniker range=">=net-maui-9.0"

> [!WARNING]
> Receiving navigation data using the <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> isn't trim safe and shouldn't be used with full trimming or NativeAOT. Instead, you should implement the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface on types that need to accept query parameters. For more information, see [Process navigation data using a single method](#process-navigation-data-using-a-single-method), [Trim a .NET MAUI app](~/deployment/trimming.md), and [Native AOT deployment](~/deployment/nativeaot.md).

::: moniker-end

### Process navigation data using a single method

Navigation data can be received by implementing the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface on the receiving class. The <xref:Microsoft.Maui.Controls.IQueryAttributable> interface specifies that the implementing class must implement the `ApplyQueryAttributes` method. This method has a `query` argument, of type `IDictionary<string, object>`, that contains any data passed during navigation. Each key in the dictionary is a query parameter id, with its value corresponding to the object that represents the data. The advantage of using this approach is that navigation data can be processed using a single method, which can be useful when you have multiple items of navigation data that require processing as a whole.

The following example shows a view model class that implements the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface:

```csharp
public class MonkeyDetailViewModel : IQueryAttributable, INotifyPropertyChanged
{
    public Animal Monkey { get; private set; }

    public void ApplyQueryAttributes(IDictionary<string, object> query)
    {
        Monkey = query["Monkey"] as Animal;
        OnPropertyChanged("Monkey");
    }
    ...
}
```

In this example, the `ApplyQueryAttributes` method retrieves the object that corresponds to the `Monkey` key in the `query` dictionary, which was passed as an argument to the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method call.

> [!IMPORTANT]
> String-based query parameter values that are received via the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface aren't automatically URL decoded.

#### Pass and process multiple items of data

Multiple string-based query parameters can be passed by connecting them with `&`. For example, the following code passes two data items:

```csharp
async void OnCollectionViewSelectionChanged(object sender, SelectionChangedEventArgs e)
{
    string elephantName = (e.CurrentSelection.FirstOrDefault() as Animal).Name;
    string elephantLocation = (e.CurrentSelection.FirstOrDefault() as Animal).Location;
    await Shell.Current.GoToAsync($"elephantdetails?name={elephantName}&location={elephantLocation}");
}
```

This code example retrieves the currently selected elephant in the <xref:Microsoft.Maui.Controls.CollectionView>, and navigates to the `elephantdetails` route, passing `elephantName` and `elephantLocation` as query parameters.

To receive multiple items of data, the class that represents the page being navigated to, or the class for the page's `BindingContext`, can be decorated with a <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> for each string-based query parameter:

```csharp
[QueryProperty(nameof(Name), "name")]
[QueryProperty(nameof(Location), "location")]
public partial class ElephantDetailPage : ContentPage
{
    public string Name
    {
        set
        {
            // Custom logic
        }
    }

    public string Location
    {
        set
        {
            // Custom logic
        }
    }
    ...    
}
```

In this example, the class is decorated with a <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> for each query parameter. The first <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> specifies that the `Name` property will receive the data passed in the `name` query parameter, while the second <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> specifies that the `Location` property will receive the data passed in the `location` query parameter. In both cases, the query parameter values are specified in the URI in the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method call.

::: moniker range=">=net-maui-9.0"

> [!WARNING]
> Receiving navigation data using the <xref:Microsoft.Maui.Controls.QueryPropertyAttribute> isn't trim safe and shouldn't be used with full trimming or NativeAOT. Instead, you should implement the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface on types that need to accept query parameters. For more information, see [Trim a .NET MAUI app](~/deployment/trimming.md) and [Native AOT deployment](~/deployment/nativeaot.md).

::: moniker-end

Alternatively, navigation data can be processed by a single method by implementing the <xref:Microsoft.Maui.Controls.IQueryAttributable> interface on the class that represents the page being navigated to, or the class for the page's `BindingContext`:

```csharp
public class ElephantDetailViewModel : IQueryAttributable, INotifyPropertyChanged
{
    public Animal Elephant { get; private set; }

    public void ApplyQueryAttributes(IDictionary<string, object> query)
    {
        string name = HttpUtility.UrlDecode(query["name"].ToString());
        string location = HttpUtility.UrlDecode(query["location"].ToString());
        ...        
    }
    ...
}
```

In this example, the `ApplyQueryAttributes` method retrieves the value of the `name` and `location` query parameters from the URI in the <xref:Microsoft.Maui.Controls.Shell.GoToAsync%2A> method call.

> [!NOTE]
> String-based query parameters and object-based navigation parameters can be simultaneously passed when performing route-based navigation.

## Back button behavior

Back button appearance and behavior can be redefined by setting the <xref:Microsoft.Maui.Controls.BackButtonBehavior> attached property to a <xref:Microsoft.Maui.Controls.BackButtonBehavior> object. The <xref:Microsoft.Maui.Controls.BackButtonBehavior> class defines the following properties:

- `Command`, of type <xref:System.Windows.Input.ICommand>, which is executed when the back button is pressed.
- `CommandParameter`, of type `object`, which is the parameter that's passed to the `Command`.
- `IconOverride`, of type <xref:Microsoft.Maui.Controls.ImageSource>, the icon used for the back button.
- `IsEnabled`, of type `boolean`, indicates whether the back button is enabled. The default value is `true`.
- `IsVisible`, of type `boolean`, indicates whether the back button is visible. The default value is `true`.
- `TextOverride`, of type `string`, the text used for the back button.

::: moniker range=">=net-maui-11.0"

Starting in .NET MAUI 11, <xref:Microsoft.Maui.Controls.BackButtonBehavior> also defines an `AccessibilityLabel` property of type `string`, which sets the accessibility label that screen readers announce for the back button. This is independent of `TextOverride`, so the visible label can stay short while the spoken label stays descriptive. The following example sets a custom icon and accessibility label together:

```xaml
<ContentPage ...>
    <Shell.BackButtonBehavior>
        <BackButtonBehavior Command="{Binding BackCommand}"
                            IconOverride="back.png"
                            AccessibilityLabel="Back to order list" />
    </Shell.BackButtonBehavior>
    ...
</ContentPage>
```

Setting an explicit `AccessibilityLabel` is recommended whenever `IconOverride` is set or `TextOverride` is hidden, because screen readers would otherwise announce a generic value or no value at all. For more accessibility guidance, see [Accessibility](~/fundamentals/accessibility.md).

For an example, see [MonkeyDetailPage.xaml](https://github.com/dotnet/maui-samples/blob/main/11.0/Fundamentals/Shell/Xaminals/Views/MonkeyDetailPage.xaml) in the [Xaminals sample](/samples/dotnet/maui-samples/fundamentals-shell).

::: moniker-end

::: moniker range="=net-maui-8.0"

All of these properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that the properties can be targets of data bindings. Each <xref:Microsoft.Maui.Controls.BindableProperty> has a `OneTime` binding mode, which means that data goes from the source to the target but only when the `BindingContext` changes.

::: moniker-end

::: moniker range=">=net-maui-9.0"

All of these properties are backed by <xref:Microsoft.Maui.Controls.BindableProperty> objects, which means that the properties can be targets of data bindings. The `Command`, `CommandParameter`, `IconOveride`, and `TextOveride` <xref:Microsoft.Maui.Controls.BindableProperty> objects have `OneTime` binding modes, which means that data goes from the source to the target but only when the `BindingContext` changes. The `IsEnabled` and `IsVisible` <xref:Microsoft.Maui.Controls.BindableProperty> objects have `OneWay` binding modes, which means that data goes from the source to the target.

::: moniker-end

The following code shows an example of redefining back button appearance and behavior:

```xaml
<ContentPage ...>    
    <Shell.BackButtonBehavior>
        <BackButtonBehavior Command="{Binding BackCommand}"
                            IconOverride="back.png" />   
    </Shell.BackButtonBehavior>
    ...
</ContentPage>
```

The `Command` property is set to an <xref:System.Windows.Input.ICommand> to be executed when the back button is pressed, and the `IconOverride` property is set to the icon that's used for the back button:

::: moniker range="<=net-maui-10.0"

:::image type="content" source="media/navigation/back-button.png" alt-text="Screenshot of a Shell back button icon override.":::

::: moniker-end

::: moniker range=">=net-maui-11.0"

:::image type="content" source="media/navigation/back-button-net11.png" alt-text="Screenshot of a Shell back button icon override.":::

::: moniker-end
