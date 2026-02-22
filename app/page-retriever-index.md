# DEEPDIVE - page.tsx

### Analysis of `page.tsx` (`IGAuthCallbackPage`)

#### **1. IGAuthCallbackPage (Function)**

**Function Signature**
```typescript
const IGAuthCallbackPage: React.FC<IGAuthCallbackPageProps> = async ({
	searchParams,
}) => Promise<React.JSX.Element>
```
*   **Parameters:**
    *   `searchParams`: A `Promise` resolving to an object containing an optional `code` (string) and other optional string-based key-value pairs.
*   **Return Type:** `Promise<React.JSX.Element>` (specifically returns an empty fragment `<></>`).

**Purpose**
This function serves as the server-side entry point for the Instagram OAuth callback. Its primary role is to handle the transition from an external Instagram authorization redirect back into the application by processing the temporary authorization code, securing long-term access tokens, and persisting user account data.

**Key Logic and Implementation Details**
*   **Token Exchange Pipeline:** The component implements a three-tier authentication flow:
    1.  **Code Extraction:** It awaits the `searchParams` to retrieve the `code` provided by Instagram.
    2.  **Short-Lived Token:** It calls `exchangeAuthCodeForShortLivedToken` using the extracted code.
    3.  **Long-Lived Token:** It upgrades the short-lived token to a long-lived access token via `getInstagramLongAccessToken`.
*   **User Data Synchronization:** If a long-lived token is successfully acquired, the function fetches the user's profile details (ID, username, and profile picture URL) using `getInstagramUserInfo`.
*   **Persistence:** It performs two database operations:
    *   `addConnectedAccount`: Stores the platform type ("instagram") and user profile metadata.
    *   `updateLongAccessToken`: Associates the long-lived access token with the specific account ID.
*   **Navigation Control:** The component utilizes a `finally` block to ensure that once the processing logic is complete (or if it fails), the user is redirected to the `/dashboard`.

**Dependencies and Relationships**
*   **Instagram API Module (`@/api/instagram/instagram-api`):** Provides the external communication layer for token exchange and profile retrieval.
*   **Supabase API Module (`@/app/api/supabase/connected_accounts`):** Handles the persistence of the authenticated account and its tokens into the database.
*   **Next.js Navigation:** Uses the `redirect` function to move the user away from the callback URL.

---

### **Third-Party Libraries Used**
*   **Next.js:** Used for server-side routing and navigation (`next/navigation`).
*   **React:** Used for component structure and type definitions.

---

### **Error Handling Approach**
The component employs a `try...catch...finally` block specifically around the data retrieval and persistence phase:
*   **Catch:** If fetching user info or updating the database fails, the error is caught and logged to the console using `console.error`.
*   **Finally:** This block is used to trigger the `redirect("/dashboard")`. This ensures that the user experience is not interrupted by a blank screen or a hang, even if the background database updates encounter an issue.

---

### **Usage Patterns and Examples**
This component is designed to be used as a **Server Component** within the Next.js App Router. It is automatically invoked when a user is redirected from Instagram's OAuth screen to the `/ig-auth-callback` route.

**Example URL Trigger:**
`https://your-domain.com/ig-auth-callback?code=AQB...#_`

The framework passes the `searchParams` promise to the component, which then executes the logic server-side before the user ever sees a rendered page, ultimately landing them on the dashboard.