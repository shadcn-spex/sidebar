# SIDEBAR: Composable Application Sidebar

## Intent

This package pins the user-visible behavioral contract of the official shadcn/ui `sidebar` component [[2]].
The ground truth is the `new-york-v4` registry source at <https://ui.shadcn.com/r/styles/new-york-v4/sidebar.json> [[1]], distributed under the MIT license, Copyright (c) 2023 shadcn.
The component is a composable application sidebar: a `SidebarProvider` holds open state, a `Sidebar` panel collapses to off-canvas or an icon strip on desktop and becomes a modal sheet on mobile, and menu parts render navigable content.
"Desktop viewport" and "mobile viewport" in this package mean at or above, respectively below, the 768px `md` breakpoint as reported by the `use-mobile` registry hook.

## Layout and variants

### SIDEBAR-1

Where a `Sidebar` with default props is rendered inside a `SidebarProvider` on a desktop viewport, the sidebar shall render as a full-height panel on the left edge of the layout, 16rem wide, exposing `data-state="expanded"`, `data-side="left"`, `data-variant="sidebar"`, and an empty `data-collapsible` attribute.
The `SidebarProvider` shall render a wrapper element spanning the full width and at least the full height of the viewport, laying out the sidebar and the page content side by side.

### SIDEBAR-2

Where `side="right"` is set on `Sidebar`, the sidebar shall anchor to the right edge of the layout and expose `data-side="right"`, and the mobile sheet shall slide in from the right.
Where `side` is omitted, the sidebar shall behave as `side="left"`.

### SIDEBAR-3

Where `variant` is set on `Sidebar`, the sidebar shall expose it as `data-variant` and render the corresponding desktop presentation:

| `variant` | Desktop presentation |
| --- | --- |
| `sidebar` (default) | panel flush with the viewport edge, separated from the page content by a border on its inner edge |
| `floating` | panel inset from the viewport edges with rounded corners, a border, and a shadow |
| `inset` | panel flush with the edge; the sidebar area shows the sidebar background color |

Where `variant="inset"`, While rendered on a desktop viewport, the `SidebarInset` main region shall render inset with a margin, rounded corners, and a shadow.

### SIDEBAR-4

Where `collapsible` is set on `Sidebar`, While the sidebar is collapsed on a desktop viewport, the sidebar shall render the corresponding presentation, exposing `data-state="collapsed"` and `data-collapsible` equal to the configured mode in the `offcanvas` and `icon` modes:

| `collapsible` | Collapsed presentation |
| --- | --- |
| `offcanvas` (default) | panel slides fully off-screen past its configured side and its reserved layout width animates to zero |
| `icon` | panel narrows to a 3rem icon strip; group labels, group actions, menu actions, menu badges, and sub-menus become hidden; menu buttons render as 2rem squares |
| `none` | panel renders as a static full-height column, 16rem wide, that stays visible and carries no `data-state` or `data-collapsible` attribute; toggle requests shall not change its presentation |

Where `collapsible` is `offcanvas` or `icon`, While the sidebar is expanded, the sidebar shall expose an empty `data-collapsible` attribute.

## Toggling

### SIDEBAR-5

When a `SidebarTrigger` is clicked, the sidebar shall toggle between expanded and collapsed on a desktop viewport, and shall open or close the mobile sheet on a mobile viewport.
The trigger shall render as a button showing a panel icon with the visually hidden accessible name "Toggle Sidebar".
Where a custom `onClick` handler is supplied to `SidebarTrigger`, when the trigger is clicked, the sidebar shall invoke that handler and still toggle.

### SIDEBAR-6

When the `SidebarRail` is clicked, the sidebar shall toggle exactly as with `SidebarTrigger`.
The rail shall render as a button with `aria-label="Toggle Sidebar"` and `title="Toggle Sidebar"` that is excluded from the Tab order via `tabindex="-1"`.

### SIDEBAR-7

The sidebar shall implement the following keyboard behavior:

| Key | Context | Outcome |
| --- | --- | --- |
| `B` with Meta (⌘) or Control held | any element in the window has focus | the sidebar toggles (desktop panel or mobile sheet) and the browser default for the key event is prevented |
| `B` without Meta or Control | any element in the window has focus | no sidebar state change occurs |
| `Enter` | `SidebarTrigger` has focus | the trigger activates and the sidebar toggles |
| `Space` | `SidebarTrigger` has focus | the trigger activates and the sidebar toggles |
| `Escape` | the mobile sheet is open | the sheet closes |
| `Tab` / `Shift+Tab` | traversing focusable elements | `SidebarRail` is skipped and never receives focus |

## State ownership and persistence

### SIDEBAR-8

Where no `open` prop is supplied to `SidebarProvider`, the sidebar shall render initially expanded when `defaultOpen` is `true` or omitted and initially collapsed when `defaultOpen` is `false`, and each toggle shall directly update the rendered state.

### SIDEBAR-9

Where `open` and `onOpenChange` are supplied to `SidebarProvider`, When a desktop toggle is requested (trigger, rail, keyboard shortcut, or programmatic `setOpen`), the provider shall call `onOpenChange` with the next boolean value and shall keep rendering the state given by the `open` prop until that prop changes.

### SIDEBAR-10

When the desktop open state is set (toggle or programmatic `setOpen`), the provider shall write the cookie `sidebar_state=<true|false>` with `path=/` and `max-age=604800`, reflecting the new state.
When only the mobile sheet state changes, the provider shall not write the cookie.

## Mobile presentation

### SIDEBAR-11

Where the viewport is mobile, While the sidebar is closed, the sidebar shall render no panel content in the document.
Where the viewport is mobile, When the sidebar is opened (trigger, rail, or keyboard shortcut), the sidebar shall present as a modal sheet, 18rem wide, sliding in from the configured `side`, exposing `data-mobile="true"`.

### SIDEBAR-12

While the mobile sheet is open, the sheet shall expose a dialog with the visually hidden accessible title "Sidebar" and accessible description "Displays the mobile sidebar.", shall hide the sheet's default close button, and shall keep Tab focus cycling within the sheet [[3]].
When the mobile sheet opens, focus shall move inside the sheet; when it closes, focus shall return to the element that opened it [[3]].

### SIDEBAR-13

While the mobile sheet is open, When the user presses `Escape` or presses a pointer down outside the sheet, the sheet shall close [[3]].

## Menu parts

### SIDEBAR-14

Where `isActive={true}` is set on a `SidebarMenuButton`, the button shall expose `data-active="true"` and render with the sidebar accent background, accent foreground color, and medium font weight.
The `SidebarMenuButton` shall expose its size as `data-size` and render its `variant` and `size` per the following table:

| Prop | Value | Visible outcome |
| --- | --- | --- |
| `variant` | `default` | transparent at rest; accent background and foreground on hover or press |
| `variant` | `outline` | page-background fill with a 1px border-colored outline shadow; accent-colored outline on hover |
| `size` | `default` | 2rem tall with small text |
| `size` | `sm` | 1.75rem tall with extra-small text |
| `size` | `lg` | 3rem tall with small text |

The `SidebarMenuSubButton` shall render as a link exposing `data-size` (`sm` or `md`, default `md`) and the same `data-active` marking and accent styling when `isActive={true}`.

### SIDEBAR-15

Where a `SidebarMenuButton` has a `tooltip` prop, While the sidebar is collapsed on a desktop viewport, When the button is hovered or receives focus, a tooltip with the given content shall show to the right of the button.
Where a `SidebarMenuButton` has a `tooltip` prop, While the sidebar is expanded or the viewport is mobile, the tooltip content shall stay hidden.

### SIDEBAR-16

Where `showOnHover={true}` is set on a `SidebarMenuAction`, While on a desktop viewport, the action shall be invisible until its menu item is hovered, focus is inside its menu item, or its own `data-state` is `open`, and While on a mobile viewport it shall always be visible.
The `SidebarMenuBadge` shall render as a non-interactive element that ignores pointer events.

### SIDEBAR-17

The `SidebarMenuSkeleton` shall render a placeholder menu row containing a text-shaped skeleton bar whose width is randomly fixed between 50% and 90% of the row.
Where `showIcon={true}` is set, the skeleton row shall additionally render a square icon-shaped skeleton before the text bar; where it is omitted, no icon skeleton shall render.

## References

[1]: https://ui.shadcn.com/r/styles/new-york-v4/sidebar.json "shadcn/ui sidebar registry item (new-york-v4)"
[2]: https://ui.shadcn.com/docs/components/radix/sidebar "shadcn/ui Sidebar documentation"
[3]: https://www.radix-ui.com/primitives/docs/components/dialog "Radix UI Dialog primitive (underlying the sheet)"
