# SIDEBAR: Acceptance Tests

## Intent

This file defines Given-When-Then acceptance tests for the shadcn/ui `sidebar` package, mapped to GEARS (Given → Where/While, When → When, Then → shall).
Each item verifies the cited items in [the user spec](../user/sidebar.md) or [the dev spec](../dev/sidebar.md).

## Layout and variants

### SIDEBAR-29

Verifies: [SIDEBAR-1](../user/sidebar.md#sidebar-1)

Where a `Sidebar` with default props is rendered inside a `SidebarProvider` on a desktop viewport, When the page renders, the sidebar root shall expose `data-state="expanded"`, `data-side="left"`, `data-variant="sidebar"`, and `data-collapsible=""`, and the panel shall measure 16rem wide, span the viewport height, and sit on the left edge of the wrapper.

### SIDEBAR-30

Verifies: [SIDEBAR-2](../user/sidebar.md#sidebar-2)

Where a `Sidebar` with `side="right"` is rendered on a desktop viewport, When the page renders, the sidebar shall expose `data-side="right"` and its panel shall touch the right edge of the wrapper.

### SIDEBAR-31

Verifies: [SIDEBAR-3](../user/sidebar.md#sidebar-3)

Where one sidebar layout is rendered per `variant` value on a desktop viewport, When each page renders, the sidebar shall expose the matching `data-variant`; the `floating` panel's inner element shall render with rounded corners, a border, and a shadow; and the `inset` layout's `SidebarInset` main region shall render with a margin, rounded corners, and a shadow.

### SIDEBAR-32

Verifies: [SIDEBAR-4](../user/sidebar.md#sidebar-4), [SIDEBAR-5](../user/sidebar.md#sidebar-5)

Where a default (`collapsible="offcanvas"`) sidebar layout is rendered on a desktop viewport, While the sidebar is expanded, When the `SidebarTrigger` is clicked, the sidebar shall expose `data-state="collapsed"` and `data-collapsible="offcanvas"`, its panel shall end up positioned fully outside the viewport on the configured side, and its reserved layout width shall become zero; When the trigger is clicked again, the sidebar shall return to the expanded presentation with `data-collapsible=""`.

### SIDEBAR-33

Verifies: [SIDEBAR-4](../user/sidebar.md#sidebar-4)

Where a sidebar with `collapsible="icon"` containing a group label, a group action, a menu button with a menu action and a badge, and a sub-menu is rendered on a desktop viewport, When the sidebar is collapsed, the panel shall measure 3rem wide, the group label, group action, menu action, badge, and sub-menu shall not be visible, and menu buttons shall measure 2rem by 2rem.

### SIDEBAR-34

Verifies: [SIDEBAR-4](../user/sidebar.md#sidebar-4)

Where a sidebar with `collapsible="none"` is rendered on a desktop viewport, When the `SidebarTrigger` is clicked, the panel shall stay visible at its full 16rem width and shall carry no `data-state` attribute before or after the click.

## Toggling

### SIDEBAR-35

Verifies: [SIDEBAR-5](../user/sidebar.md#sidebar-5), [SIDEBAR-27](../dev/sidebar.md#sidebar-27)

Where a `SidebarTrigger` with a spy `onClick` handler is rendered in an expanded desktop sidebar layout, the trigger shall have the accessible name "Toggle Sidebar" with no visible text label; When the trigger is clicked, the spy shall have been called once and the sidebar shall expose `data-state="collapsed"`.

### SIDEBAR-36

Verifies: [SIDEBAR-6](../user/sidebar.md#sidebar-6), [SIDEBAR-7](../user/sidebar.md#sidebar-7)

Where a `SidebarRail` is rendered in an expanded desktop sidebar layout, the rail shall expose `aria-label="Toggle Sidebar"`, `title="Toggle Sidebar"`, and `tabindex="-1"`; When the rail is clicked, the sidebar shall expose `data-state="collapsed"`; When focus is moved through the whole page with `Tab`, the rail shall never receive focus.

### SIDEBAR-37

Verifies: [SIDEBAR-7](../user/sidebar.md#sidebar-7)

Where an expanded desktop sidebar layout is rendered, When `B` is pressed with the Meta key held, the sidebar shall expose `data-state="collapsed"` and the key event's default shall be prevented; When `B` is pressed with the Control key held, the sidebar shall return to `data-state="expanded"`; When `B` is pressed with neither modifier, `data-state` shall not change.

### SIDEBAR-38

Verifies: [SIDEBAR-7](../user/sidebar.md#sidebar-7), [SIDEBAR-5](../user/sidebar.md#sidebar-5)

While the `SidebarTrigger` of an expanded desktop sidebar has keyboard focus, When `Enter` is pressed, the sidebar shall expose `data-state="collapsed"`; When `Space` is then pressed, the sidebar shall expose `data-state="expanded"`.

## State ownership and persistence

### SIDEBAR-39

Verifies: [SIDEBAR-8](../user/sidebar.md#sidebar-8)

Where a `SidebarProvider` with `defaultOpen={false}` and no `open` prop is rendered on a desktop viewport, When the page renders, the sidebar shall expose `data-state="collapsed"`; When the `SidebarTrigger` is clicked, the sidebar shall expose `data-state="expanded"` without any prop change.

### SIDEBAR-40

Verifies: [SIDEBAR-9](../user/sidebar.md#sidebar-9)

Where a `SidebarProvider` with `open={true}` and a spy `onOpenChange` is rendered on a desktop viewport, When the `SidebarTrigger` is clicked, the spy shall have been called with `false` while the sidebar still exposes `data-state="expanded"`; When the harness re-renders with `open={false}`, the sidebar shall expose `data-state="collapsed"`.

### SIDEBAR-41

Verifies: [SIDEBAR-10](../user/sidebar.md#sidebar-10)

Where an expanded desktop sidebar layout is rendered with no `sidebar_state` cookie, When the `SidebarTrigger` is clicked, `document.cookie` shall contain `sidebar_state=false`; Where the same layout is rendered on a mobile viewport with cookies cleared, When the trigger is clicked, `document.cookie` shall not contain `sidebar_state`.

## Mobile presentation

### SIDEBAR-42

Verifies: [SIDEBAR-11](../user/sidebar.md#sidebar-11)

Where a default sidebar layout is rendered on a mobile viewport, While the sidebar is closed, the document shall contain no element with `data-slot="sidebar"`; When the `SidebarTrigger` is clicked, a sheet with `data-mobile="true"` shall appear from the configured `side` measuring 18rem wide.

### SIDEBAR-43

Verifies: [SIDEBAR-12](../user/sidebar.md#sidebar-12)

Where a sidebar layout is rendered on a mobile viewport, When the sidebar is opened, the sheet shall expose the `dialog` role with the accessible name "Sidebar" and accessible description "Displays the mobile sidebar.", neither text being visible, no default sheet close button shall be visible, focus shall be inside the sheet, and repeated `Tab` presses shall keep focus within the sheet.

### SIDEBAR-44

Verifies: [SIDEBAR-13](../user/sidebar.md#sidebar-13), [SIDEBAR-7](../user/sidebar.md#sidebar-7), [SIDEBAR-12](../user/sidebar.md#sidebar-12)

While the mobile sheet is open after clicking the `SidebarTrigger`, When `Escape` is pressed, the sheet shall close and focus shall return to the trigger.

### SIDEBAR-45

Verifies: [SIDEBAR-13](../user/sidebar.md#sidebar-13)

While the mobile sheet is open, When a pointer is pressed down outside the sheet, the sheet shall close.

## Menu parts

### SIDEBAR-46

Verifies: [SIDEBAR-14](../user/sidebar.md#sidebar-14)

Where menu buttons are rendered with `isActive={true}`, each `size` value, and `variant="outline"`, When the menu renders, the active button shall expose `data-active="true"` with the sidebar accent background and medium font weight; the `default`, `sm`, and `lg` buttons shall expose matching `data-size` values and measure 2rem, 1.75rem, and 3rem tall respectively; the outline button shall render with the page-background fill and a border-colored outline shadow; and a `SidebarMenuSubButton` without a `size` prop shall render as an `a` element exposing `data-size="md"`.

### SIDEBAR-47

Verifies: [SIDEBAR-15](../user/sidebar.md#sidebar-15)

Where a `SidebarMenuButton` with `tooltip="Home"` is rendered, the tooltip shall behave per the following table:

| While | When | Outcome the test shall observe |
| --- | --- | --- |
| desktop sidebar collapsed | button hovered or focused | tooltip showing "Home" becomes visible to the right of the button |
| desktop sidebar expanded | button hovered | no visible tooltip |
| mobile viewport, sheet open | button hovered | no visible tooltip |

### SIDEBAR-48

Verifies: [SIDEBAR-16](../user/sidebar.md#sidebar-16)

Where a `SidebarMenuAction` with `showOnHover={true}` and a `SidebarMenuBadge` are rendered inside a menu item on a desktop viewport, When the page renders, the action shall be invisible and the badge shall have the `pointer-events: none` computed style; When the menu item is hovered or focus moves inside it, the action shall become visible.

### SIDEBAR-49

Verifies: [SIDEBAR-17](../user/sidebar.md#sidebar-17)

Where one `SidebarMenuSkeleton` with `showIcon={true}` and one without are rendered, When the page renders, each row's text skeleton bar shall have a maximum width between 50% and 90% of the row, the first row shall contain an icon skeleton before the text bar, and the second row shall contain no icon skeleton.

### SIDEBAR-50

Verifies: [SIDEBAR-21](../dev/sidebar.md#sidebar-21)

Where a component that calls `useSidebar` is rendered without a `SidebarProvider` ancestor, When it renders, it shall throw an `Error` with the message `useSidebar must be used within a SidebarProvider.`.
