# DEEPDIVE - connected_accounts.tsx

### Detailed Analysis of `connected_accounts.tsx`

This module provides server-side functions for managing user-linked social media accounts within a Supabase database. It handles data retrieval, account creation, and secure token management.

---

#### 1. `getAllConnectedAccounts`
*   **Signature:** `export async function getAllConnectedAccounts(): Promise<any[] | undefined>`
*   **Purpose:** Retrieves all social media accounts associated with the currently authenticated user.
*   **Key Logic:**
    *   Initializes the Supabase client and retrieves the current user's session.
    *   Queries the `user_connected_accounts` table.
    *   Filters results where the `user_id` matches the ID of the authenticated user.
*   **Dependencies:** `createClient` (Supabase server utility).

#### 2. `getConnectedAccounts`
*   **Signature:** `export async function getConnectedAccounts({ platform }: { platform: string }): Promise<any[] | undefined>`
*   **Purpose:** Fetches linked accounts for a specific social media platform (e.g., "instagram") for the current user.
*   **Key Logic:**
    *   Authenticates the user session via Supabase.
    *   Queries the `user_connected_accounts` table with a dual filter: `user_id` and the provided `platform` string.
*   **Dependencies:** `createClient`.

#### 3. `addConnectedAccount`
*   **Signature:** 
    ```typescript
    export async function addConnectedAccount({
        account_id,
        platform,
        user_name,
        profile_picture_url,
    }: {
        account_id: string;
        platform: string;
        user_name?: string;
        profile_picture_url?: string;
    }): Promise<any>
    ```
*   **Purpose:** Records a new external social media account connection in the database.
*   **Key Logic:**
    *   Verifies the user is authenticated; throws an error if no user is found.
    *   Inserts a new row into `user_connected_accounts` containing the external `account_id`, `platform` name, optional profile metadata, and the internal `user_id`.
    *   Returns the newly created record using `.select("*").single()`.
*   **Dependencies:** `createClient`.

#### 4. `updateLongAccessToken`
*   **Signature:**
    ```typescript
    export async function updateLongAccessToken({
        account_id,
        code,
    }: {
        account_id: string;
        code: string;
    }): Promise<any>
    ```
*   **Purpose:** Encrypts and stores a long-lived access token for a specific connected account.
*   **Key Logic:**
    *   Encrypts the raw token (`code`) using the `encryptToken` utility.
    *   Updates the `access_token` field in the database for the matching `account_id`.
    *   Calculates and sets an `expires_at` timestamp exactly 60 days from the current time.
*   **Dependencies:** `createClient`, `encryptToken`.

#### 5. `getIGLongAccessToken`
*   **Signature:** `export async function getIGLongAccessToken({ account_id }: { account_id: number }): Promise<string>`
*   **Purpose:** Retrieves and decrypts a stored access token for an Instagram account.
*   **Key Logic:**
    *   Queries the database for the `access_token` associated with the provided numeric `account_id`.
    *   Validates that a token exists for the account.
    *   Uses the `decryptToken` utility to convert the stored encrypted data back into a usable string.
*   **Dependencies:** `createClient`, `decryptToken`.

---

### Technical Summary

**Third-Party Libraries & Internal Utilities:**
*   **Supabase:** Used for authentication (`auth.getUser`) and database operations (`from().select()`, `insert()`, `update()`).
*   **Token Encryption:** Internal utilities (`encryptToken`, `decryptToken`) are used to ensure sensitive access tokens are never stored in plain text.

**Error Handling Approach:**
*   The module uses a consistent error-handling pattern:
    1.  Check for errors returned by Supabase or authentication failures.
    2.  Log the specific error to the console for debugging.
    3.  Throw an object containing a descriptive error message (e.g., `throw { error: "..." }`) to be handled by the calling function.

**Usage Patterns:**
*   **OAuth Callbacks:** These functions are primarily used during the OAuth redirect flow (e.g., `IGAuthCallbackPage`). After exchanging an authorization code for a token, `addConnectedAccount` and `updateLongAccessToken` are called to persist the account and its credentials.
*   **Data Fetching:** `getIGLongAccessToken` is used by API wrappers (like `instagram-api.ts`) to retrieve the necessary credentials for making authorized requests to external platforms.