# DEEPDIVE - middleware.ts

### Detailed Analysis of `middleware.ts`

#### 1. Function: `middleware`

**Function Signature**
*   **Parameters:** `request: NextRequest`
*   **Return Type:** `Promise<NextResponse>`

**Purpose and Functionality**
The `middleware` function serves as a centralized gatekeeper for the application. Its primary purposes are to maintain the user's authentication session via Supabase, synchronize session cookies between the request and response, and enforce role-based access control (RBAC) by redirecting users to appropriate routes based on their authentication status and assigned roles.

**Key Logic and Implementation Details**
*   **Cookie Management:** It initializes a Supabase client using `createServerClient`. The implementation includes a custom cookie handler:
    *   `getAll()`: Retrieves cookies from the incoming request.
    *   `setAll()`: When Supabase updates a session, this logic applies the new cookies to both the `request` (to ensure subsequent middleware/server components see the update) and the `supabaseResponse` (to update the browser's cookies).
*   **Authentication Check:** It calls `supabase.auth.getUser()` to verify the current user's session.
*   **Route Protection Logic:** It checks if the current URL path starts with any string defined in the `protectedRoutes` array (imported from `@/lib/routes`).
*   **Role-Based Redirection:**
    *   **Authenticated Users:** If a user is logged in, the function queries the `user_roles` table for the user's specific role.
        *   If the user is on a non-protected route, they are automatically redirected to their respective home: `/admin` for the `admin` role and `/dashboard` for the `content_creator` role.
        *   If the user is on a protected route, the middleware ensures they are in the correct section. For example, an `admin` attempting to access a non-admin protected route is redirected to `/dashboard`, and a `content_creator` is restricted to `/dashboard` or `/ig-auth-callback`.
    *   **Unauthenticated Users:** If no user session is found, the middleware redirects the request to `/auth`, regardless of whether the route was marked as protected or public (within the scope of the matcher).
*   **Error Handling:** If there is an error fetching the user's role from the database, the error is logged to the console, and the user is redirected to `/auth/auth-code-error`.

**Dependencies and Relationships**
*   **`@supabase/ssr`**: Utilizes `createServerClient` for session management in a Server-Side Rendering environment.
*   **`next/server`**: Uses `NextRequest` and `NextResponse` for handling HTTP abstractions within the Next.js Edge Runtime.
*   **`@/lib/routes`**: Depends on `protectedRoutes` to identify which paths require authorization checks.
*   **Database**: Directly interacts with the `user_roles` table in Supabase to determine access levels.

---

#### 2. Exported Object: `config`

**Signature**
*   **Type:** Object (Next.js Middleware Configuration)
*   **Properties:** `matcher` (Array of Strings)

**Purpose and Functionality**
The `config` object defines the execution scope of the middleware. It ensures the middleware does not run on every single request (like static assets), which optimizes performance.

**Key Logic and Implementation Details**
*   **Matcher Regex:** The `matcher` uses a negative lookahead regular expression to exclude specific paths:
    *   Internal Next.js paths: `_next/static`, `_next/image`.
    *   Static files: `favicon.ico` and various image formats (`svg`, `png`, `jpg`, etc.).
    *   Specific public routes: `auth`, `privacy-policy`, `terms-and-conditions`, and `user-data-deletion`.
*   The middleware will execute for all other routes not explicitly excluded by this pattern.

---

### Summary of Usage Patterns
*   **Session Persistence:** By refreshing the session in the middleware, the application ensures that the user remains logged in as long as they are active.
*   **Strict Access:** The implementation demonstrates a "redirect to auth by default" approach for any route matched by the config if a session is missing.
*   **Role Enforcement:** It prevents `content_creators` from accessing `admin` areas and vice versa, ensuring internal security boundaries.