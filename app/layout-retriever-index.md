# DEEPDIVE - layout.tsx

### RootLayout

**1. Function Signature**
```typescript
export default function RootLayout({
	children,
}: Readonly<{
	children: React.ReactNode;
}>): JSX.Element
```

**2. Purpose and Functionality**
This is the primary entry point for the application's UI. It establishes the global HTML structure, configures typography, manages the application's theme, and provides a global notification system.

**3. Key Logic and Implementation Details**
*   **Typography:** It initializes two Google Fonts, `Space_Grotesk` and `Space_Mono`, assigning them to CSS variables (`--font-space-grotesk` and `--font-space-mono`). `Space_Mono` is specifically configured with weights 400 and 700.
*   **Metadata:** Defines the application's SEO and browser tab information, setting the title to "socINX" and the description to "Social Media Insights Made Simple."
*   **Styling:** Applies global styles via `globals.css` and sets the `body` to occupy the full viewport height and width (`h-screen w-screen`) with antialiasing and a sans-serif font stack.
*   **Providers:** 
    *   Wraps the entire application in a `ThemeProvider` that uses class-based switching and defaults to the system theme.
    *   Includes a `Toaster` component at the root level to enable toast notifications across all pages.
*   **Layout Structure:** Uses a `main` element with a flex-column layout where the `children` (page content) are placed inside a `div` that grows to fill available space.

**4. Dependencies and Relationships**
*   **Next.js:** Uses `next/font/google` for font optimization and `next` for `Metadata` types.
*   **Components:** Depends on `ThemeProvider` from `@/components/theme-provider` and `Toaster` from `@/components/ui/sonner`.
*   **Styles:** Imports `./globals.css`.

---

### LoginLayout

**1. Function Signature**
```typescript
const LoginLayout: React.FC<{ children: React.ReactNode }> = ({ children })
```

**2. Purpose and Functionality**
This layout is designed specifically for authentication-related pages, providing a consistent wrapper that includes a footer.

**3. Key Logic and Implementation Details**
*   **Structure:** It wraps the provided `children` in a standard `div`.
*   **Persistent UI:** Automatically appends the `AppFooter` component below the page content.

**4. Dependencies and Relationships**
*   **Components:** Depends on `AppFooter` from `@/components/dev/app-footer`.

---

### IGAuthCallbackLayout

**1. Function Signature**
```typescript
const IGAuthCallbackLayout: React.FC<{ children: React.ReactNode }> = ({ children })
```

**2. Purpose and Functionality**
This layout manages the environment for the Instagram authentication callback route, specifically handling asynchronous loading states and dynamic rendering requirements.

**3. Key Logic and Implementation Details**
*   **Dynamic Rendering:** Exports `dynamic = "force-dynamic"`, ensuring that the route is rendered on-demand and not statically generated.
*   **Async Handling:** Wraps the `children` in a React `Suspense` boundary.
*   **Loading State:** Uses a specific `Loading` component as a fallback while the authentication callback content is being resolved.

**4. Dependencies and Relationships**
*   **React:** Uses `Suspense`.
*   **Local Components:** Depends on the `Loading` component located at `@/app/ig-auth-callback/loading`.

---

### AutCodeErrorLayout

**1. Function Signature**
```typescript
const AutCodeErrorLayout: React.FC<{ children: React.ReactNode }> = ({ children })
```

**2. Purpose and Functionality**
A specialized layout used for displaying error information related to authentication codes.

**3. Key Logic and Implementation Details**
*   **Implementation:** A minimal wrapper that renders the `children` inside a `div` without additional UI elements or logic.

**4. Dependencies and Relationships**
*   **React:** Uses the `React.FC` type and `React.ReactNode`.

---

### Summary of Technical Implementation

*   **Third-Party Libraries:** The layouts utilize `next/font` for typography, `sonner` (via the `Toaster` component) for notifications, and `next-themes` (via the `ThemeProvider`) for theme management.
*   **Error Handling:** Error handling is addressed through specialized layouts like `AutCodeErrorLayout` and the use of `Suspense` in `IGAuthCallbackLayout` to manage potential delays or loading states during external authentication processes.
*   **Usage Patterns:** The application follows a nested layout pattern where the `RootLayout` provides global providers (Theme, Toaster), while sub-layouts like `LoginLayout` and `IGAuthCallbackLayout` add route-specific UI elements (Footers) or rendering configurations (Suspense, Dynamic forcing).