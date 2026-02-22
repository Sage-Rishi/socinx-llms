# DEEPDIVE - instagram-api.ts

The `instagram-api.ts` file provides a comprehensive suite of functions for interacting with the Instagram Graph API (v23.0). It handles authentication flows, user data retrieval, media fetching, and detailed analytics.

### Core Dependencies
*   **axios**: Used as the primary HTTP client for making API requests.
*   **decryptToken**: An internal utility imported from `@/lib/token-encryption` used to decrypt access tokens before sending them to Instagram.
*   **FormData**: Used to construct multipart/form-data bodies for token exchange and refresh requests.
*   **Environment Variables**: The module relies on `INSTAGRAM_APP_ID`, `INSTAGRAM_APP_SECRET`, and `NEXT_PUBLIC_INSTAGRAM_OAUTH_REDIRECT_URL`.

---

### Function Analysis

#### 1. `exchangeAuthCodeForShortLivedToken`
*   **Signature**: `async function exchangeAuthCodeForShortLivedToken(authCode: string): Promise<string>`
*   **Purpose**: Converts an initial authorization code obtained from the OAuth redirect into a short-lived access token.
*   **Implementation Details**: 
    *   Constructs a `FormData` object containing the client credentials, grant type (`authorization_code`), redirect URI, and the provided code.
    *   Sends a POST request to `https://api.instagram.com/oauth/access_token`.
    *   **Logic Note**: The implementation contains a specific check where it throws an error if the response status does *not* start with "4", which is atypical for standard error handling.
*   **Error Handling**: Throws a descriptive error if the exchange fails or if the response does not contain an `access_token`.

#### 2. `getInstagramLongAccessToken`
*   **Signature**: `async function getInstagramLongAccessToken(shortLivedToken: string): Promise<any>`
*   **Purpose**: Exchanges a short-lived token (typically valid for 1-2 hours) for a long-lived access token (typically valid for 60 days).
*   **Implementation Details**: 
    *   Performs a GET request to `https://graph.instagram.com/access_token`.
    *   Uses query parameters: `grant_type: "ig_exchange_token"`, the client secret, and the short-lived token.
*   **Relationships**: This is the second step in the authentication persistence flow.

#### 3. `refreshInstagramLongAccessToken`
*   **Signature**: `async function refreshInstagramLongAccessToken(accessToken: string): Promise<any>`
*   **Purpose**: Refreshes an existing long-lived access token to extend its validity.
*   **Implementation Details**: 
    *   Uses a POST request to `https://graph.instagram.com/refresh_access_token`.
    *   Sends `grant_type: "ig_refresh_token"` and the current `accessToken` via `FormData`.
*   **Error Handling**: Validates that the response status starts with "2" and ensures a new token is present in the data.

#### 4. `getInstagramUserInfo`
*   **Signature**: `async function getInstagramUserInfo(accessToken: string): Promise<any>`
*   **Purpose**: Retrieves the basic profile details of the authenticated user.
*   **Implementation Details**: 
    *   Requests the `id`, `username`, and `profile_picture_url` fields from the `/me` endpoint.
    *   Uses the v23.0 Graph API.

#### 5. `getInstagramPosts`
*   **Signature**: `async function getInstagramPosts(accountId: string, accessToken: string): Promise<any[]>`
*   **Purpose**: Fetches a list of media objects (posts) for a specific Instagram account.
*   **Implementation Details**: 
    *   **Token Decryption**: Decrypts the provided `accessToken` using the `decryptToken` utility before the request.
    *   **Data Retrieval**: Requests a comprehensive set of fields including `id`, `caption`, `media_type`, `media_url`, `permalink`, `timestamp`, `like_count`, `comments_count`, `thumbnail_url`, and `media_product_type`.
    *   **Pagination**: Sets a hard limit of 1000 items.

#### 6. `getInstagramMediaInsights`
*   **Signature**: `async function getInstagramMediaInsights(mediaId: string, accessToken: string): Promise<PostInsights>`
*   **Purpose**: Retrieves specific performance metrics for an individual media item (Reel or Post).
*   **Implementation Details**: 
    *   **Metrics Requested**: Specifically targets `ig_reels_avg_watch_time`, `ig_reels_video_view_total_time`, `reach`, and `views`.
    *   **Data Transformation**: The function iterates through the raw API response (which returns metrics in an array format) and maps them into a flat object. It extracts the numeric value from the first element of the `values` array for each metric.
*   **Error Handling**: Unlike other functions, if this request fails, it logs the error and returns an empty object `{}` rather than throwing. This prevents a single failed insight request from breaking bulk operations.

#### 7. `getMultipleInstagramMediaInsights`
*   **Signature**: `async function getMultipleInstagramMediaInsights(mediaIds: string[], accessToken: string): Promise<Array<{ mediaId: string, insights: any }>>`
*   **Purpose**: Orchestrates the parallel retrieval of insights for multiple posts.
*   **Implementation Details**: 
    *   Maps the array of `mediaIds` to a collection of `getInstagramMediaInsights` promises.
    *   Uses `Promise.all` to execute all requests concurrently, improving performance for dashboard views.
*   **Error Handling**: If the bulk operation fails, it returns the original list of IDs with empty insight objects.

---

### Usage Summary
The module is designed to be used in both API routes and Server Actions. For example, the `getMultipleInstagramMediaInsights` function is utilized by server-side actions to populate analytics dashboards, while the individual insight functions are exposed via API endpoints (e.g., `/api/instagram/insights`) for client-side consumption. All data-fetching functions targeting specific media or accounts require a decrypted token to interact with the Instagram Graph API.