# SIDEBAR: Implementation Requirements

## Intent

This file specifies the implementation contract for reproducing the shadcn/ui `sidebar` component whose user-visible behavior is defined in [the user spec](../user/sidebar.md).
The reference implementation is `reference/typescript/sidebar.tsx`, mirrored verbatim from the `new-york-v4` registry item.

## Exports and part anatomy

### SIDEBAR-18

The module shall export exactly the following 23 components plus the `useSidebar` hook, each rendering the listed element and exposing the listed `data-slot` and `data-sidebar` attributes:

| Export | Renders | `data-slot` | `data-sidebar` |
| --- | --- | --- | --- |
| `SidebarProvider` | `div` | `sidebar-wrapper` | — |
| `Sidebar` | `div` (desktop and `collapsible="none"`) or sheet content (mobile) | `sidebar` | `sidebar` on mobile sheet content and desktop inner element only |
| `SidebarTrigger` | registry `Button` | `sidebar-trigger` | `trigger` |
| `SidebarRail` | `button` | `sidebar-rail` | `rail` |
| `SidebarInset` | `main` | `sidebar-inset` | — |
| `SidebarInput` | registry `Input` | `sidebar-input` | `input` |
| `SidebarHeader` | `div` | `sidebar-header` | `header` |
| `SidebarFooter` | `div` | `sidebar-footer` | `footer` |
| `SidebarSeparator` | registry `Separator` | `sidebar-separator` | `separator` |
| `SidebarContent` | `div` | `sidebar-content` | `content` |
| `SidebarGroup` | `div` | `sidebar-group` | `group` |
| `SidebarGroupLabel` | `div` or Slot | `sidebar-group-label` | `group-label` |
| `SidebarGroupAction` | `button` or Slot | `sidebar-group-action` | `group-action` |
| `SidebarGroupContent` | `div` | `sidebar-group-content` | `group-content` |
| `SidebarMenu` | `ul` | `sidebar-menu` | `menu` |
| `SidebarMenuItem` | `li` | `sidebar-menu-item` | `menu-item` |
| `SidebarMenuButton` | `button` or Slot | `sidebar-menu-button` | `menu-button` |
| `SidebarMenuAction` | `button` or Slot | `sidebar-menu-action` | `menu-action` |
| `SidebarMenuBadge` | `div` | `sidebar-menu-badge` | `menu-badge` |
| `SidebarMenuSkeleton` | `div` | `sidebar-menu-skeleton` | `menu-skeleton` |
| `SidebarMenuSub` | `ul` | `sidebar-menu-sub` | `menu-sub` |
| `SidebarMenuSubItem` | `li` | `sidebar-menu-sub-item` | `menu-sub-item` |
| `SidebarMenuSubButton` | `a` or Slot | `sidebar-menu-sub-button` | `menu-sub-button` |

The skeleton bars inside `SidebarMenuSkeleton` shall carry `data-sidebar="menu-skeleton-text"` on the text bar and `data-sidebar="menu-skeleton-icon"` on the icon bar rendered where `showIcon` is set.
`SidebarMenuButton` and `SidebarMenuSubButton` shall additionally expose `data-size` and `data-active`.

### SIDEBAR-19

Where `collapsible` is not `"none"`, While on a desktop viewport, `Sidebar` shall render a root `div` (`data-slot="sidebar"`, classes `group peer`) carrying `data-state`, `data-collapsible`, `data-variant`, and `data-side`, containing a spacer `div` (`data-slot="sidebar-gap"`) that reserves layout width and a fixed-position container `div` (`data-slot="sidebar-container"`) holding an inner flex-column `div` (`data-slot="sidebar-inner"`, `data-sidebar="sidebar"`).
The root shall set `data-collapsible` to the `collapsible` prop while `data-state="collapsed"` and to the empty string otherwise.
All collapse, side, and variant styling shall key off these root attributes through attribute-based selectors — chiefly `group-data-*` and `peer-data-*`, plus `has-data-*` on the wrapper and `in-data-*` and `[[data-...]_&]` variants on the rail (e.g., `SidebarInset` applies its inset margins via `peer-data-[variant=inset]`, and `SidebarMenuSub` hides via `group-data-[collapsible=icon]:hidden`).

### SIDEBAR-20

The `SidebarMenuButton` classes shall come from a `sidebarMenuButtonVariants` cva definition with exactly the following variants and defaults:

| Axis | Value | Classes |
| --- | --- | --- |
| `variant` | `default` | `hover:bg-sidebar-accent hover:text-sidebar-accent-foreground` |
| `variant` | `outline` | `bg-background shadow-[0_0_0_1px_var(--sidebar-border)] hover:bg-sidebar-accent hover:text-sidebar-accent-foreground hover:shadow-[0_0_0_1px_var(--sidebar-accent)]` |
| `size` | `default` | `h-8 text-sm` |
| `size` | `sm` | `h-7 text-xs` |
| `size` | `lg` | `h-12 text-sm group-data-[collapsible=icon]:p-0!` |

The `defaultVariants` shall be `variant: "default"` and `size: "default"`.
The cva base string shall be:

```text
peer/menu-button flex w-full items-center gap-2 overflow-hidden rounded-md p-2 text-left text-sm ring-sidebar-ring outline-hidden transition-[width,height,padding] group-has-data-[sidebar=menu-action]/menu-item:pr-8 group-data-[collapsible=icon]:size-8! group-data-[collapsible=icon]:p-2! hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 active:bg-sidebar-accent active:text-sidebar-accent-foreground disabled:pointer-events-none disabled:opacity-50 aria-disabled:pointer-events-none aria-disabled:opacity-50 data-[active=true]:bg-sidebar-accent data-[active=true]:font-medium data-[active=true]:text-sidebar-accent-foreground data-[state=open]:hover:bg-sidebar-accent data-[state=open]:hover:text-sidebar-accent-foreground [&>span:last-child]:truncate [&>svg]:size-4 [&>svg]:shrink-0
```

## State and constants

### SIDEBAR-21

The `useSidebar` hook shall return a context object with exactly the fields `state` (`"expanded" | "collapsed"`), `open`, `setOpen`, `openMobile`, `setOpenMobile`, `isMobile`, and `toggleSidebar`, where `state` is `"expanded"` when `open` is true and `"collapsed"` otherwise.
When called outside a `SidebarProvider`, `useSidebar` shall throw an `Error` with the message `useSidebar must be used within a SidebarProvider.`.

### SIDEBAR-22

The implementation shall use exactly these constants:

| Constant | Value |
| --- | --- |
| cookie name | `sidebar_state` |
| cookie max age | `604800` seconds (7 days) |
| desktop width | `16rem` |
| mobile width | `18rem` |
| icon-collapsed width | `3rem` |
| keyboard shortcut key | `b` |

The provider shall set `--sidebar-width: 16rem` and `--sidebar-width-icon: 3rem` inline on the wrapper, after-spreading the caller `style` prop so callers can override both.
The mobile sheet shall override `--sidebar-width` to `18rem` on its content.
Where `variant` is `floating` or `inset`, While icon-collapsed, the gap shall reserve `calc(var(--sidebar-width-icon) + (--spacing(4)))` and the fixed container shall be 2px wider than the gap.

### SIDEBAR-23

The component shall depend on exactly the npm packages `radix-ui` (for `Slot`), `class-variance-authority` (for `cva`), and `lucide-react` (for `PanelLeftIcon`), besides React.

### SIDEBAR-24

The component shall declare exactly the registry dependencies `["button", "separator", "sheet", "tooltip", "input", "use-mobile", "skeleton"]` and use them as follows:

| Registry dependency | Used by |
| --- | --- |
| `button` | `SidebarTrigger` base |
| `separator` | `SidebarSeparator` base |
| `sheet` | mobile `Sidebar` presentation |
| `tooltip` | collapsed menu-button tooltips; `SidebarProvider` wraps children in a `TooltipProvider` with `delayDuration={0}` |
| `input` | `SidebarInput` base |
| `use-mobile` | `isMobile` viewport detection for the provider |
| `skeleton` | `SidebarMenuSkeleton` bars |

### SIDEBAR-25

The component classes shall consume the following semantic theme tokens, mapped per the registry item's `sidebar` color scale (`hsl(var(--sidebar-*))`):

| Token | Consumed by |
| --- | --- |
| `--sidebar-background` | `bg-sidebar` on the panel, wrapper (inset variant), mobile sheet, and hovered off-canvas rail |
| `--sidebar-foreground` | `text-sidebar-foreground` on the panel, group labels (at 70% opacity), actions, badges, and sub-buttons |
| `--sidebar-accent`, `--sidebar-accent-foreground` | hover, press, `data-active=true`, and `data-state=open` states of menu buttons, actions, and sub-buttons; outline-variant hover shadow |
| `--sidebar-border` | `SidebarSeparator` fill, floating-variant border, sub-menu left border, rail hover line, outline-variant shadow |
| `--sidebar-ring` | `focus-visible` rings on labels, actions, and menu/sub buttons |
| `--background` | `SidebarInset` surface, `SidebarInput` fill, outline-variant menu-button fill |

The registry item shall additionally define `--sidebar-primary` and `--sidebar-primary-foreground` (light and dark values) for consumer use, even though no class in this file consumes them.

## Composition

### SIDEBAR-26

Where `asChild={true}` is set on `SidebarGroupLabel`, `SidebarGroupAction`, `SidebarMenuButton`, `SidebarMenuAction`, or `SidebarMenuSubButton`, the part shall render its single child element through `Slot.Root`, merging the part's props and data attributes onto that child instead of rendering its default element.
The parts `Sidebar`, `SidebarTrigger`, `SidebarRail`, and `SidebarMenuButton` shall require a `SidebarProvider` ancestor (they read the sidebar context).
The menu shall nest as `SidebarMenu > SidebarMenuItem > SidebarMenuButton` with optional sibling `SidebarMenuAction`, `SidebarMenuBadge`, and `SidebarMenuSub`, and sub-menus as `SidebarMenuSub > SidebarMenuSubItem > SidebarMenuSubButton`; `SidebarMenuAction` and `SidebarMenuBadge` shall align their vertical offset to the sibling menu button's `data-size` via `peer-data-[size=*]/menu-button` selectors.

### SIDEBAR-27

The `SidebarTrigger` shall compose the registry `Button` with `variant="ghost"`, `size="icon"`, and class `size-7`, containing a `PanelLeftIcon` and a `sr-only` span with the text `Toggle Sidebar`.
When clicked, the trigger shall invoke the caller-supplied `onClick` first and then call `toggleSidebar()` unconditionally.
The `SidebarRail` shall render a native `button` with `tabIndex={-1}`, `aria-label="Toggle Sidebar"`, `title="Toggle Sidebar"`, an `onClick` of `toggleSidebar`, and resize-direction cursors keyed off the root's `data-side` and `data-state` attributes.

### SIDEBAR-28

The provider shall resolve the open state as `openProp ?? internalState`; its `setOpen` shall call `onOpenChange` with the resolved next value when the prop is provided and otherwise set internal state, and in both cases shall write the state cookie of [SIDEBAR-22](#sidebar-22).
The `toggleSidebar` callback shall toggle `openMobile` when `isMobile` is true and otherwise call `setOpen` with the negated open state.
The provider shall register a window `keydown` listener that, when `event.key` equals `b` and `event.metaKey || event.ctrlKey` holds, calls `event.preventDefault()` and `toggleSidebar()`, and shall remove the listener on unmount.
