# DEEPDIVE - fetch-insights.ts

### Analysis of `fetch-insights.ts`

#### **1. Function Signature**
**Function:** `fetchMultiplePostInsights`
*   **Parameters:**
    *   `postIds`: `string[]` — An array of unique identifiers for Instagram posts.
    *   `encryptedToken`: `string` — An encrypted access token used for authentication with the Instagram API.
*   **Return Type:** `Promise<Array<{ postId: string; insights: PostInsights }>>` — A promise that resolves to an array of objects, each containing a post ID and its corresponding metrics.

#### **2. Purpose and Functionality**
The primary purpose of this file is to act as a **Server Action** for fetching and formatting Instagram media insights for multiple posts simultaneously. It serves as a bridge between the frontend analytics dashboard and the underlying Instagram API logic, ensuring that data is retrieved and structured correctly for the UI.

#### **3. Key Logic and Implementation Details**
*   **Server-Side Execution:** The file uses the `"use server"` directive, indicating that the logic executes exclusively on the server.
*   **Data Retrieval:** It delegates the actual API communication to the `getMultipleInstagramMediaInsights` function.
*   **Data Transformation:** The function performs a mapping operation on the results returned from the API utility. Specifically, it transforms the property name `mediaId` (used by the internal API) into `postId` to match the expected format of the calling component.
*   **Interface Definition:** The `PostInsights` interface defines the specific metrics being tracked:
    *   `ig_reels_avg_watch_time`: Average time spent watching reels.
    *   `ig_reels_video_view_total_time`: Total time reels were viewed.
    *   `reach`: The number of unique users who saw the post.
    *   `views`: Total number of views.

#### **4. Dependencies and Relationships**
*   **Internal Dependencies:**
    *   `getMultipleInstagramMediaInsights`: Imported from `@/api/instagram/instagram-api`. This function is responsible for the parallel fetching of insights for the provided list of IDs.
*   **Relationships:** This function acts as a wrapper for the lower-level Instagram API logic, providing a simplified interface for the dashboard's analytics features.

#### **5. Error Handling Approach**
The function utilizes a `try...catch` block to manage failures:
*   **Logging:** Errors encountered during the fetching process are logged to the console with the message `"Error fetching multiple post insights:"`.
*   **Graceful Degradation:** Instead of throwing an error that might crash the UI, the function returns a fallback result. It maps over the original `postIds` and returns an array where each `postId` is paired with an empty `insights` object (`{}`). This ensures the application can still render the list of posts even if their metrics are unavailable.

#### **6. Usage Patterns and Examples**
This function is designed to be called from client-side components or other server components within the analytics dashboard.

**Example Usage:**
```typescript
const postIds = ["12345", "67890"];
const token = "encrypted_access_token_here";

const insightsData = await fetchMultiplePostInsights(postIds, token);

/* 
Output format:
[
  { 
    postId: "12345", 
    insights: { reach: 100, views: 150 } 
  },
  { 
    postId: "67890", 
    insights: { reach: 50, views: 60 } 
  }
]
*/
```

#### **7. Third-Party Libraries**
While this specific file does not directly import third-party libraries, it relies on the `@/api/instagram/instagram-api` module, which utilizes **axios** for HTTP requests and **token-encryption** utilities for handling the `encryptedToken`.