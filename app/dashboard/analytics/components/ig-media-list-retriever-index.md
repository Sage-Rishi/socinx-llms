# DEEPDIVE - ig-media-list.tsx

### Analysis of `ig-media-list.tsx`

#### **1. Function Signature**
**Component:** `IGMediaList`
*   **Type:** `React.FC<{ account_id: string; encryptedToken: string; }>` (Async Server Component)
*   **Parameters:**
    *   `account_id`: `string` — The unique identifier for the Instagram account.
    *   `encryptedToken`: `string` — The encrypted access token used for API authentication.
*   **Return Type:** `Promise<JSX.Element>`

---

#### **2. Purpose and Functionality**
The `IGMediaList` component is a server-side component responsible for retrieving and displaying a list of Instagram posts associated with a specific account. It serves as a data-driven view within the analytics dashboard, providing a summary of media performance (likes, comments) and metadata (captions, post types, timestamps). It also provides an interface for exporting this data via a sub-component.

---

#### **3. Key Logic and Implementation Details**
*   **Data Retrieval:** The component asynchronously invokes `getInstagramPosts`, passing the `account_id` and `encryptedToken`. This utility fetches fields including `id`, `caption`, `media_type`, `media_url`, `permalink`, `timestamp`, `like_count`, `comments_count`, `thumbnail_url`, and `media_product_type`.
*   **Empty State Handling:** If the API returns an empty list or `null`, the component renders a centered fallback message: "No posts found for this account."
*   **Dynamic Media Rendering:** 
    *   It uses the `InstagramImage` component to display post previews.
    *   **Logic:** If the `media_type` is `"IMAGE"`, it uses `media_url`. For other types (such as Video or Reels), it defaults to the `thumbnail_url`.
*   **Data Transformation and Formatting:**
    *   **Captions:** Captions are checked for existence and then truncated to the first 50 characters followed by an ellipsis (`...`) to maintain table row consistency.
    *   **Post Type:** Displays a combined string of `media_type` and `media_product_type` (e.g., `VIDEO/REELS`).
    *   **Timestamps:** Converts the ISO timestamp from the API into a localized string using `en-US` formatting with a `medium` date style and `short` time style.
*   **Interactive Elements:** Each post preview is wrapped in an anchor tag (`<a>`) that opens the post's `permalink` in a new browser tab.

---

#### **4. Dependencies and Relationships**
*   **Internal API Utilities:** 
    *   `getInstagramPosts`: Fetches the raw data from the Instagram Graph API.
*   **Shared Components:**
    *   `IGExportButton`: Receives the `postList` and `encryptedToken` to handle data export functionality.
    *   `InstagramImage`: A specialized component for rendering Instagram-hosted media.
    *   **UI Library:** Utilizes a custom Table system (`Table`, `TableHeader`, `TableBody`, `TableRow`, `TableCell`, `TableCaption`, `TableHead`) for structured data display.
*   **Parent Relationship:** This component is typically rendered within the `AnalyticsView` in `page.tsx`, often wrapped in a `Suspense` boundary to handle the asynchronous data fetching.

---

#### **5. Third-Party Libraries and Tools**
*   **React:** Used for component structure and type definitions.
*   **Standard Web APIs:** Uses `new Date().toLocaleString` for time formatting and `Array.map` for rendering the list.

---

#### **6. Error Handling Approach**
The component handles data absence by checking if `postList` is empty. However, it does not contain internal `try-catch` blocks for API failures; instead, it relies on the error handling defined in the `getInstagramPosts` utility (which throws errors on non-200 status codes) and the parent `AnalyticsPage` (which catches errors and renders an `ErrorAnalyticsPage`).

---

#### **7. Usage Example**
The component is invoked within a server-side context as follows:
```tsx
<IGMediaList 
  account_id="123456789" 
  encryptedToken="a1b2c3d4..." 
/>
```