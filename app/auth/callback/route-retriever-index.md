# DEEPDIVE - route.ts

### Analysis of Authentication Callback Route

**Function Signature**
*   `export async function GET(request: Request): Promise<NextResponse>`

**Purpose**
This function handles the OAuth2 callback flow for authentication. It exchanges a temporary authentication code for a persistent user session.

**Key Logic and Implementation**
*   **Parameter Extraction:** It parses the incoming request URL to retrieve the `code` (the authorization code) and the `next` parameter (the destination path after successful login, defaulting to `/`).
*   **Session Exchange:** If a code is present, it initializes a Supabase client and calls `auth.exchangeCodeForSession(code)`.
*   **Redirection:** Upon successful exchange, it redirects the user to the absolute URL formed by the origin and the `next` path. If the code is missing or the exchange fails, the user is redirected to an internal error page (`/auth/auth-code-error`).

**Dependencies and Relationships**
*   **Third-party Libraries:** `next/server` (for `NextResponse`).
*   **Internal Dependencies:** `createClient` from `@/lib/supabase/server`.

---

### Analysis of Image Proxy Route

**Function Signature**
*   `export async function GET(request: NextRequest): Promise<NextResponse>`

**Purpose**
This route acts as an intermediary to fetch and serve images from Instagram's CDN. This is typically used to bypass cross-origin (CORS) issues or to mask direct requests to external servers.

**Key Logic and Implementation**
*   **Validation:** It extracts the `url` parameter and validates it against a whitelist of allowed domains (e.g., `scontent.cdninstagram.com`, `fbcdn.net`). If the domain is invalid, it returns a 403 Forbidden status.
*   **Request Mimicry:** It performs a server-side `fetch` to the image URL using specific headers, including a browser-like `User-Agent` and an Instagram `Referer`, to ensure the request is accepted by the CDN.
*   **Response Handling:** It converts the response into an `arrayBuffer` and returns it as a `NextResponse` with the appropriate `content-type`.
*   **Caching:** It sets a long-term cache header (`public, max-age=31536000, immutable`) to optimize performance.
*   **Error Handling:** If the fetch fails, it catches the error and returns a 404 "Image not found" response.

**Dependencies and Relationships**
*   **Third-party Libraries:** `next/server` (for `NextRequest`, `NextResponse`).

---

### Analysis of Session Management Route (POST)

**Function Signature**
*   `export async function POST(request: NextRequest): Promise<NextResponse>`

**Purpose**
This function manually sets or refreshes a Supabase authentication session on the server side using provided tokens.

**Key Logic and Implementation**
*   **Client Initialization:** It creates a Supabase server client using `createServerClient`. It implements custom cookie handling logic (`getAll` and `setAll`) to ensure the session is persisted in the browser's cookies via the `NextResponse` object.
*   **Session Update:** It extracts `access_token` and `refresh_token` from the JSON body of the request and passes them to `supabase.auth.setSession`.
*   **Response:** Returns a JSON "ok" status once the session is established.

**Dependencies and Relationships**
*   **Third-party Libraries:** `@supabase/ssr` (for `createServerClient`), `next/server`.

---

### Analysis of Instagram Insights Route

**Function Signature**
*   `export async function GET(request: NextRequest): Promise<NextResponse>`

**Purpose**
This route fetches engagement metrics for a specific Instagram post using the Instagram Graph API.

**Key Logic and Implementation**
*   **Parameter Handling:** It retrieves `postId` and `token` from the query string. It also allows for a custom `metrics` string, providing a default set of metrics (reels watch time, reach, views) if none are specified.
*   **API Integration:** It constructs a request to `https://graph.instagram.com/{postId}/insights`.
*   **Token Usage:** While the implementation notes a placeholder for decryption, it currently uses the provided `encryptedToken` directly as the `access_token` for the API call.
*   **Error Handling:** It checks the response status from the Instagram API. If the request fails, it logs the error data and returns the corresponding status code to the client.

**Dependencies and Relationships**
*   **Third-party Libraries:** `next/server`.
*   **External API:** Instagram Graph API.