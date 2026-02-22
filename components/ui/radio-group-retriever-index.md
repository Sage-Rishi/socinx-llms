# DEEPDIVE - radio-group.tsx

### Analysis of `radio-group.tsx`

This module provides a set of accessible radio button components built on top of Radix UI primitives. It is a client-side component designed for selection from a list of options.

---

### 1. RadioGroup

**Function Signature**
```typescript
function RadioGroup({
  className,
  ...props
}: React.ComponentProps<typeof RadioGroupPrimitive.Root>): JSX.Element
```

**Purpose and Functionality**
The `RadioGroup` component serves as the root container for a collection of radio items. It manages the state of the group, ensuring that only one item is selected at a time and handling keyboard navigation between items.

**Key Logic and Implementation Details**
*   **Layout:** It defaults to a CSS grid layout with a gap of `0.75rem` (`gap-3`) to provide consistent spacing between radio items.
*   **Slot Identification:** It includes a `data-slot="radio-group"` attribute for easier DOM identification and styling.
*   **Class Merging:** It utilizes the `cn` utility to merge the default grid styles with any custom `className` provided via props.

**Dependencies and Relationships**
*   **Radix UI:** Wraps `RadioGroupPrimitive.Root`.
*   **Utility:** Uses `cn` from `@/lib/utils`.

---

### 2. RadioGroupItem

**Function Signature**
```typescript
function RadioGroupItem({
  className,
  ...props
}: React.ComponentProps<typeof RadioGroupPrimitive.Item>): JSX.Element
```

**Purpose and Functionality**
This component represents an individual radio button within the group. It handles the visual representation of the button's state (unchecked, checked, focused, disabled, or invalid).

**Key Logic and Implementation Details**
*   **Visual Styling:** The item is styled as a small (`size-4`), circular (`rounded-full`), square element with a border. It includes transitions for color and box-shadow changes.
*   **State Management:**
    *   **Focus:** Uses `focus-visible` to apply a ring and border color change when navigated via keyboard.
    *   **Invalid State:** Uses `aria-invalid` attributes to change the border and ring color to a "destructive" (red) palette.
    *   **Disabled State:** Reduces opacity and changes the cursor to `not-allowed`.
*   **Selection Indicator:** It contains a `RadioGroupPrimitive.Indicator` which only renders when the item is selected. Inside this indicator, a `CircleIcon` is centered using absolute positioning and transforms.

**Dependencies and Relationships**
*   **Radix UI:** Wraps `RadioGroupPrimitive.Item` and `RadioGroupPrimitive.Indicator`.
*   **Lucide React:** Uses `CircleIcon` for the checked state visual.
*   **Utility:** Uses `cn` for dynamic class management.

---

### Third-Party Libraries Used
*   **React:** Core library for component structure.
*   **@radix-ui/react-radio-group:** Provides the underlying accessible logic, keyboard interactions, and state management for radio groups.
*   **lucide-react:** Provides the `CircleIcon` used as the selection indicator.
*   **Tailwind CSS (via `cn` utility):** Used for all component styling and state-based visual changes.

---

### Error Handling Approach
Error handling is managed through ARIA attributes. The component specifically monitors the `aria-invalid` state. When `aria-invalid` is true, the component applies specific CSS classes that change the border and ring colors to "destructive" variables, providing visual feedback to the user that the input is in an error state.

---

### Usage Patterns and Examples

The components are intended to be used together, where `RadioGroup` wraps multiple `RadioGroupItem` components.

**Basic Implementation:**
```tsx
import { RadioGroup, RadioGroupItem } from "@/components/ui/radio-group"

function Example() {
  return (
    <RadioGroup defaultValue="option-one">
      <div className="flex items-center space-x-2">
        <RadioGroupItem value="option-one" id="option-one" />
        <label htmlFor="option-one">Option One</label>
      </div>
      <div className="flex items-center space-x-2">
        <RadioGroupItem value="option-two" id="option-two" />
        <label htmlFor="option-two">Option Two</label>
      </div>
    </RadioGroup>
  )
}
```

**Validation Error State:**
```tsx
<RadioGroupItem value="error-state" aria-invalid="true" />
```

**Disabled State:**
```tsx
<RadioGroupItem value="disabled-state" disabled />
```