# DEEPDIVE - context-menu.tsx

### Detailed Analysis of `context-menu.tsx`

This module provides a comprehensive set of components for building accessible, styled context menus using Radix UI primitives.

#### Core Dependencies
*   **@radix-ui/react-context-menu**: Provides the underlying accessible logic and state management.
*   **lucide-react**: Supplies icons (`CheckIcon`, `ChevronRightIcon`, `CircleIcon`).
*   **@/lib/utils**: Provides the `cn` utility for conditional class merging.
*   **React**: Core library for component definitions and type definitions.

---

#### Component Analysis

**1. ContextMenu**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Root>) => JSX.Element`
*   **Purpose**: The primary root component that manages the state of the context menu.
*   **Implementation**: Wraps `ContextMenuPrimitive.Root` and assigns a `data-slot="context-menu"` for styling purposes.

**2. ContextMenuTrigger**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Trigger>) => JSX.Element`
*   **Purpose**: The target element that, when right-clicked, opens the context menu.
*   **Implementation**: Wraps `ContextMenuPrimitive.Trigger` with a `context-menu-trigger` data slot.

**3. ContextMenuGroup**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Group>) => JSX.Element`
*   **Purpose**: Used to group related `ContextMenuItem` components together.
*   **Implementation**: Wraps `ContextMenuPrimitive.Group`.

**4. ContextMenuPortal**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Portal>) => JSX.Element`
*   **Purpose**: Portals the menu content into a different part of the DOM (usually the body) to avoid z-index or clipping issues.
*   **Implementation**: Wraps `ContextMenuPrimitive.Portal`.

**5. ContextMenuSub**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Sub>) => JSX.Element`
*   **Purpose**: The root component for creating nested submenus.
*   **Implementation**: Wraps `ContextMenuPrimitive.Sub`.

**6. ContextMenuRadioGroup**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.RadioGroup>) => JSX.Element`
*   **Purpose**: A container for `ContextMenuRadioItem` components, ensuring only one item in the group is selected at a time.
*   **Implementation**: Wraps `ContextMenuPrimitive.RadioGroup`.

**7. ContextMenuSubTrigger**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.SubTrigger> & { inset?: boolean }) => JSX.Element`
*   **Purpose**: An item that opens a submenu when hovered or clicked.
*   **Implementation**: 
    *   Uses `ChevronRightIcon` positioned at the end of the item.
    *   Supports an `inset` prop to add left padding (useful for aligning with items that have icons).
    *   Includes focus and open state styling via Tailwind classes.

**8. ContextMenuSubContent**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.SubContent>) => JSX.Element`
*   **Purpose**: The container holding the items within a submenu.
*   **Implementation**: 
    *   Features complex animation classes for entry and exit (`animate-in`, `fade-in`, `zoom-in`, etc.).
    *   Styled with a popover background, border, and shadow.

**9. ContextMenuContent**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Content>) => JSX.Element`
*   **Purpose**: The main container for the context menu items.
*   **Implementation**: 
    *   Automatically wrapped in `ContextMenuPrimitive.Portal`.
    *   Implements `overflow-y-auto` and `max-h` constraints to handle long lists.
    *   Includes the same animation suite as `ContextMenuSubContent`.

**10. ContextMenuItem**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Item> & { inset?: boolean, variant?: "default" | "destructive" }) => JSX.Element`
*   **Purpose**: An individual selectable item within the menu.
*   **Implementation**: 
    *   **Variants**: Supports a `destructive` variant which changes text and focus colors to represent a dangerous action.
    *   **Alignment**: Uses the `inset` prop for alignment.
    *   **Styling**: Handles disabled states via `data-[disabled]` and manages SVG icon sizing/coloring automatically.

**11. ContextMenuCheckboxItem**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.CheckboxItem>) => JSX.Element`
*   **Purpose**: A menu item that can be toggled on or off.
*   **Implementation**: 
    *   Uses `ContextMenuPrimitive.ItemIndicator` to conditionally render a `CheckIcon`.
    *   The icon is absolutely positioned to the left.

**12. ContextMenuRadioItem**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.RadioItem>) => JSX.Element`
*   **Purpose**: A menu item used within a `ContextMenuRadioGroup`.
*   **Implementation**: 
    *   Uses `ContextMenuPrimitive.ItemIndicator` to render a `CircleIcon` when selected.
    *   Styled similarly to the checkbox item but with a circular indicator.

**13. ContextMenuLabel**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Label> & { inset?: boolean }) => JSX.Element`
*   **Purpose**: A non-interactive heading for a group of items.
*   **Implementation**: Supports the `inset` prop for consistent horizontal alignment.

**14. ContextMenuSeparator**
*   **Signature**: `(props: React.ComponentProps<typeof ContextMenuPrimitive.Separator>) => JSX.Element`
*   **Purpose**: A visual horizontal line used to separate sections of the menu.
*   **Implementation**: Styled as a 1px height line with background color from the theme's border variable.

**15. ContextMenuShortcut**
*   **Signature**: `(props: React.ComponentProps<"span">) => JSX.Element`
*   **Purpose**: Displays keyboard shortcut hints (e.g., "⌘C") on the right side of a menu item.
*   **Implementation**: A simple `span` with `ml-auto` and `tracking-widest` typography.

---

#### Implementation Details & Patterns

*   **Error Handling**: The components rely on React's standard prop-type validation and Radix UI's internal error handling for state transitions. There is no explicit try-catch logic within the UI definitions.
*   **Data Attributes**: Every component utilizes a `data-slot` attribute. This facilitates easier CSS targeting and debugging.
*   **Styling Strategy**: Uses Tailwind CSS with a focus on data-attributes (e.g., `data-[state=open]`, `data-[disabled]`) to handle dynamic styling based on the component's internal state.
*   **Usage Pattern**: The components are designed for a compositional pattern:
    ```tsx
    <ContextMenu>
      <ContextMenuTrigger>Right click here</ContextMenuTrigger>
      <ContextMenuContent>
        <ContextMenuItem>Profile</ContextMenuItem>
        <ContextMenuSeparator />
        <ContextMenuSub>
          <ContextMenuSubTrigger>Settings</ContextMenuSubTrigger>
          <ContextMenuSubContent>
            <ContextMenuItem>Privacy</ContextMenuItem>
          </ContextMenuSubContent>
        </ContextMenuSub>
      </ContextMenuContent>
    </ContextMenu>
    ```