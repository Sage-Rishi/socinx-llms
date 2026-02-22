# DEEPDIVE - routes.ts

The `routes.ts` file serves as a centralized configuration for defining access control levels across the application. It does not contain functions or classes, but rather exports constant data structures used for route management.

### Analysis of Exported Constants

#### 1. `protectedRoutes`
*   **Type Signature:** `string[]`
*   **Purpose:** This constant defines a list of URL paths that require user authentication and specific role-based authorization to access.
*   **Implementation Details:** It is an array containing the strings:
    *   `"/dashboard"`
    *   `"/admin"`
    *   `"/ig-auth-callback"`
*   **Usage Pattern:** This array is imported by the middleware to check if a requested path starts with any of these values. If a match is found, the system triggers authentication checks and role-based redirection logic.

#### 2. `publicRoutes`
*   **Type Signature:** `string[]`
*   **Purpose:** This constant defines the URL paths that are accessible to all users, regardless of their authentication status.
*   **Implementation Details:** It is an array containing the strings:
    *   `"/"`
    *   `"/auth"`
    *   `"/privacy-policy"`
*   **Usage Pattern:** These routes are intended for landing pages, authentication entry points, and legal documentation that do not require a session.

### Key Logic and Implementation Details
The file utilizes static array definitions to categorize application routes. The logic is declarative, providing a single source of truth for the application's routing structure. By exporting these as constants, the application ensures consistency when performing route matching in other parts of the system, such as the middleware.

### Dependencies and Relationships
*   **Internal Dependencies:** None. The file is self-contained and does not import external modules.
*   **External Relationships:** These constants are imported into `middleware.ts`. The middleware uses `protectedRoutes.some()` to determine if the current `request.nextUrl.pathname` matches a protected path, which then dictates whether the user is redirected to the login page or allowed to proceed based on their session and role.

### Summary of Technical Specifications
*   **Parameters/Return Types:** As these are constants, there are no parameters. The inferred type for both exports is `string[]`.
*   **Third-party Libraries:** None are used in this file.
*   **Error Handling:** There is no explicit error handling within this file as it contains static data. Error handling related to these routes (such as handling unauthorized access) is managed within the middleware.
*   **Usage Example:**
    ```typescript
    import { protectedRoutes } from "@/lib/routes";

    const isProtectedRoute = protectedRoutes.some((route) =>
        request.nextUrl.pathname.startsWith(route),
    );
    ```