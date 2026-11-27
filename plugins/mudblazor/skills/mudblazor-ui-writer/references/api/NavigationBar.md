# NavigationBar components — API (generated from source)

## MudNavigationBar : MudComponentBase

Represents a navigation bar component that allows for navigation between different sections of the application.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `SelectedClass` | `string?` | – | The CSS classes that applies on selected items if set. |
| `FabClass` | `string?` | – | Additional CSS classes applied to the floating action button container. |
| `Ripple` | `bool` | `true` | Shows a ripple effect when the user clicks on the navigation item. |
| `Hover` | `bool` | `true` | If true, changes background color slightly on hover. |
| `Underline` | `bool` | – | Whether to underline the selected navigation item. |
| `Dense` | `bool` | – | If true, the navigation bar will have less height. |
| `Color` | `Color` | `Color.Primary` | The color of the selected navigation item. |
| `Typo` | `Typo` | `Typo.subtitle2` | The typography option of the item text. |
| `CustomHrefComparisonFunc` | `Func<string?, string?, bool>?` | – | Determines whether the current location matches an item's Href. The first argument is the base-relative location, including its query string and fragment. The second argument is the item's Href. |
| `OnSelectionChange` | `EventCallback<string?>` | – | Fires when the navigation item changes. |
| `ChildContent` | `RenderFragment?` | – | Custom content to be rendered inside the navigation bar. |
| `FabContent` | `RenderFragment?` | – | Custom content to be rendered as primary action right next to navigation bar. |

## MudNavigationBarItem : MudComponentBase

Represents a navigation item within a navigation bar.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `BadgeParameters` | `NavigationBarBadgeParameters` | `new()` | The grouped parameter that contains the badge parameters. |
| `SelectedClass` | `string?` | – | The CSS classes that applies on selected items if set. |
| `ChildContent` | `RenderFragment?` | – | The custom content displayed inside the navigation item. When `Href` is not set, custom content is rendered inside a non-interactive container, allowing interactive child components. When `Href` is set, the item renders as a native link; avoid nesting buttons, links, or other interactive elements. |
| `Disabled` | `bool` | – | If true, the navigation item will be disabled and not clickable or selectable. |
| `Icon` | `string?` | – | The icon to display in the navigation item. |
| `Text` | `string?` | – | The text displayed for the navigation item. For icon-only items, provide an accessible name using `aria-label` or `aria-labelledby`. |
| `Id` | `string?` | – | The id of the navigation item. Used for identify to the selected item. If not set, the Text property will be used instead. |
| `Href` | `string?` | – | The navigation item href. If set, the navigation item will be treated as a link and will navigate to the specified href when clicked. |
| `OnClick` | `EventCallback<MouseEventArgs>` | – | Fires when the navigation item is clicked. |
