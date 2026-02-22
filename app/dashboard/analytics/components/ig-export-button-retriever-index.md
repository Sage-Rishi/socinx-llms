# DEEPDIVE - ig-export-button.tsx

### Detailed Analysis of `ig-export-button.tsx`

#### **Interfaces**

**1. `Post`**
*   **Purpose**: Defines the structure of an Instagram post object passed into the component.
*   **Fields**: `id` (string), `caption` (string), `permalink` (string), `media_type` (string), `media_product_type` (string), `like_count` (number), `comments_count` (number), and `timestamp` (string).

**2. `PostInsights`**
*   **Purpose**: Defines the structure for specific performance metrics, primarily for Reels.
*   **Fields**: `ig_reels_avg_watch_time` (number), `ig_reels_video_view_total_time` (number), `reach` (number), and `views` (number). All fields are optional.

---

#### **Functions and Components**

### **1. `IGExportButton`**
*   **Signature**: `React.FC<{ postList: Post[]; encryptedToken: string; }>`
*   **Purpose**: A client-side React component that provides a user interface for exporting Instagram post data and insights into a CSV file.
*   **Key Logic**:
    *   Manages a local state `isExporting` (boolean) to handle the loading state of the button.
    *   Renders a layout containing a descriptive text span and a `Button` component.
    *   The button is disabled while an export is in progress and displays "Exporting..." or "Export Data" based on the state.
*   **Dependencies**: 
    *   `useState` from React.
    *   `Button` component from the UI library.
    *   `Download` icon from `lucide-react`.
    *   `fetchMultiplePostInsights` server action.

### **2. `handleExport`**
*   **Signature**: `async () => Promise<void>`
*   **Purpose**: The core logic for processing data, fetching additional insights, formatting CSV content, and triggering a browser download.
*   **Key Logic and Implementation**:
    *   **Validation**: Immediately returns and alerts the user if the `postList` is empty or undefined.
    *   **Filtering**: Separates posts with the `media_product_type` of "REELS" from the main list.
    *   **Insight Retrieval**:
        *   If no Reels are present, it maps the existing `postList` to a new array where all insight values are set to `undefined`.
        *   If Reels are present, it extracts their IDs and calls `fetchMultiplePostInsights` using the provided `encryptedToken`. It then merges the returned insights back into the post objects.
    *   **CSV Formatting**:
        *   Defines a header row including fields like "Avg Watch Time", "Reach", and "Views".
        *   Iterates through posts to build rows. It converts milliseconds (watch times) to seconds with two decimal places.
        *   Formats the `timestamp` into a readable string using `toLocaleString` with "medium" date and "short" time styles.
        *   **Escaping Logic**: Implements a mapping function for each field to handle CSV-breaking characters. If a field contains a comma, double quote, or newline, it wraps the field in double quotes and escapes existing double quotes by doubling them (`""`).
    *   **File Generation**:
        *   Creates a `Blob` from the CSV string with `text/csv;charset=utf-8;` type.
        *   Generates a temporary URL using `URL.createObjectURL`.
        *   Dynamically creates an `<a>` element, sets the `download` attribute to "instagram_posts_insights.csv", appends it to the document, clicks it, and then cleans up by removing the element and revoking the URL.
*   **Error Handling**: 
    *   Wrapped in a `try...catch...finally` block.
    *   Errors are logged to the console, and a generic alert is shown to the user.
    *   The `isExporting` state is reset to `false` in the `finally` block regardless of success or failure.

---

#### **Dependencies and Relationships**

*   **Server Actions**: Relies on `fetchMultiplePostInsights` to retrieve deep metrics (like watch time and views) that are not part of the initial `postList`.
*   **Parent Component**: This component is utilized within `IGMediaList`, which passes the `postList` (fetched via `getInstagramPosts`) and the `encryptedToken` as props.
*   **Third-Party Libraries**:
    *   `lucide-react`: Provides the `Download` icon for the UI.
    *   `React`: Uses functional component patterns and hooks.

#### **Usage Pattern**
The component is designed to be placed above a data table. It acts as a bridge between the high-level summary data displayed in the UI and the detailed metrics available via the Instagram API that are better suited for spreadsheet analysis.

**Example Usage**:
```tsx
<IGExportButton 
  postList={posts} 
  encryptedToken="example_token_string" 
/>
```