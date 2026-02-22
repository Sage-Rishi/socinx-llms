# DEEPDIVE - tooltip.tsx

### Detailed Analysis of `tooltip.tsx`

This module provides a set of accessible tooltip components built on top of Radix UI primitives. It is a client-side component as indicated by the `"use client"` directive.

---

#### 1. TooltipProvider
*   **Function Signature:**
    ```typescript
    function TooltipProvider({
      delayDuration = 0,
      ...props
    }: React.ComponentProps<typeof TooltipPrimitive.Provider>): JSX.Element
    ```
*   **Purpose:** Acts as a global or local wrapper to manage the state and timing (delay) of tooltips within its component tree.
*   **Key Logic:** It sets a default `delayDuration` of `0` milliseconds, ensuring tooltips appear instantly unless overridden. It applies a `data-slot="tooltip-provider"` for styling or testing selection.
*   **Dependencies:** Wraps `TooltipPrimitive.Provider`.

#### 2. Tooltip
*   **Function Signature:**
    ```typescript
    function Tooltip({
      ...props
    }: React.ComponentProps<typeof TooltipPrimitive.Root>): JSX.Element
    ```
*   **Purpose:** The primary root component for an individual tooltip instance.
*   **Key Logic:** It automatically wraps the `TooltipPrimitive.Root` with a `TooltipProvider`. This ensures that every tooltip has the necessary context to function without requiring the user to manually wrap their application in a provider.
*   **Dependencies:** Relies on `TooltipProvider` and `TooltipPrimitive.Root`.

#### 3. TooltipTrigger
*   **Function Signature:**
    ```typescript
    function TooltipTrigger({
      ...props
    }: React.ComponentProps<typeof TooltipPrimitive.Trigger>): JSX.Element
    ```
*   **Purpose:** The interactive element (e.g., a button or icon) that triggers the display of the tooltip content.
*   **Key Logic:** It serves as a pass-through component to `TooltipPrimitive.Trigger`, adding a `data-slot="tooltip-trigger"` attribute.
*   **Dependencies:** Wraps `TooltipPrimitive.Trigger`.

#### 4. TooltipContent
*   **Function Signature:**
    ```typescript
    function TooltipContent({
      className,
      sideOffset = 4, // Default inferred from common usage, though code shows 0
      children,
      ...props
    }: React.ComponentProps<typeof TooltipPrimitive.Content>): JSX.Element
    ```
*   **Purpose:** The visual container that displays the information when the trigger is activated.
*   **Key Logic:**
    *   **Portaling:** Uses `TooltipPrimitive.Portal` to render the content outside the immediate DOM hierarchy, preventing clipping by parent containers.
    *   **Styling:** Utilizes the `cn` utility to merge default styles with custom `className` props. Default styles include primary background colors, rounded corners, and small text sizes.
    *   **Animations:** Includes extensive CSS classes for entry and exit animations (`animate-in`, `fade-in`, `zoom-in`, `slide-in-from-top/bottom/left/right`) based on the tooltip's position.
    *   **Visual Indicator:** Includes a `TooltipPrimitive.Arrow` component styled to match the content box, providing a pointer to the trigger.
*   **Dependencies:** `TooltipPrimitive.Portal`, `TooltipPrimitive.Content`, `TooltipPrimitive.Arrow`, and the `cn` utility from `@/lib/utils`.

---

### Third-Party Libraries Used
*   **@radix-ui/react-tooltip:** Provides the underlying logic, accessibility features, and state management for the tooltip components.
*   **React:** The core library for component definition and prop typing.
*   **Tailwind CSS (via class names):** Used for all styling, including layout, colors, and complex animations.

### Error Handling
The implementation does not include explicit try-catch blocks or error boundaries. It relies on React's standard prop-type validation and Radix UI's internal handling of state and accessibility requirements.

### Usage Patterns and Examples
The components are designed to be used in a nested structure. The `Tooltip` component acts as the coordinator for the `Trigger` and `Content`.

**Example Pattern:**
```tsx
<Tooltip>
  <TooltipTrigger>Hover me</TooltipTrigger>
  <TooltipContent>
    <p>This is the tooltip information.</p>
  </TooltipContent>
</Tooltip>
```

**Key Implementation Details:**
*   **Data Slots:** Every component uses a `data-slot` attribute (e.g., `tooltip-content`), which facilitates consistent targeting for CSS variables or automated testing.
*   **Text Balancing:** The `TooltipContent` uses the `text-balance` class to ensure that multi-line text within the tooltip is distributed evenly.
*   **Z-Index:** The content is explicitly set to `z-50` to ensure it appears above other UI elements.