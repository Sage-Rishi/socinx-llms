# DEEPDIVE - instagram-image.tsx

### Detailed Analysis of `instagram-image.tsx`

#### **1. InstagramImage (Main Component)**

*   **Function Signature:**
    ```typescript
    export function InstagramImage({
        src,
        alt,
        width = 400,
        height = 400,
        className = "",
        fallbackIcon = "📷",
        isProfile = false,
        priority = false,
        useProxy = false,
    }: InstagramImageProps): JSX.Element
    ```
*   **Purpose:**
    This component is designed to reliably display images sourced from Instagram or Facebook CDNs. It addresses common issues like broken links or cross-origin restrictions by implementing a multi-stage loading strategy that includes a proxy retry and a final fallback UI.
*   **Key Logic and Implementation Details:**
    *   **State Management:** It tracks three states: `hasError` (boolean) to determine if all loading attempts failed, `isLoading` (boolean) to manage placeholder visibility, and `useProxyFallback` (boolean) to toggle between the direct URL and a proxy service.
    *   **Conditional Rendering:** 
        *   If `isProfile` is true, it utilizes a specialized Avatar layout.
        *   If `hasError` is true, it renders the `FallbackImage` sub-component.
        *   Otherwise, it renders a standard image container with a loading pulse animation.
    *   **Optimization:** When using the proxy fallback, the `unoptimized` prop is passed to the Next.js Image component to prevent redundant image processing. It also uses `referrerPolicy="no-referrer-when-downgrade"` to maintain compatibility with Instagram's CDN requirements.
*   **Dependencies and Relationships:**
    *   **Next.js (`next/image`):** Used for optimized image rendering.
    *   **React (`useState`):** Used for internal state tracking.
    *   **UI Components (`../ui/avatar`):** Used when the image is designated as a profile picture.

---

#### **2. handleError**

*   **Function Signature:**
    ```typescript
    const handleError: () => void
    ```
*   **Purpose:**
    Acts as the error recovery coordinator when an image fails to load.
*   **Key Logic and Implementation Details:**
    *   **Two-Tier Recovery:** It first checks if the failure occurred on a direct link from known Instagram/Facebook domains (`cdninstagram.com` or `fbcdn.net`).
    *   **Proxy Retry:** If the first attempt fails and a proxy hasn't been used yet, it sets `useProxyFallback` to true and resets `isLoading` to true to attempt a second load via the internal proxy API.
    *   **Final Failure:** If the proxy attempt also fails, or if the URL is not from a recognized CDN, it sets `hasError` to true to trigger the fallback UI.

---

#### **3. handleLoad**

*   **Function Signature:**
    ```typescript
    const handleLoad: () => void
    ```
*   **Purpose:**
    Finalizes the component state once an image is successfully retrieved.
*   **Key Logic and Implementation Details:**
    *   Sets `isLoading` to false to hide pulse animations and reveal the image.
    *   Sets `hasError` to false to ensure the image remains visible.

---

#### **4. getImageSrc**

*   **Function Signature:**
    ```typescript
    const getImageSrc: () => string
    ```
*   **Purpose:**
    Determines the correct URL string to pass to the image source attribute.
*   **Key Logic and Implementation Details:**
    *   If `useProxyFallback` is active, it constructs a URL pointing to `/api/proxy-image`, appending the original source as a URI-encoded query parameter.
    *   Otherwise, it returns the original `src` string.

---

#### **5. FallbackImage**

*   **Function Signature:**
    ```typescript
    const FallbackImage: () => JSX.Element
    ```
*   **Purpose:**
    Provides a visual placeholder when an image cannot be loaded through any available method.
*   **Key Logic and Implementation Details:**
    *   Renders a styled `div` with a light/dark mode compatible background (`bg-gray-100` / `dark:bg-gray-800`).
    *   Displays the `fallbackIcon` (defaulting to "📷") centered within the container.
    *   Inherits the `width`, `height`, and `className` props from the parent component to maintain layout consistency.

---

### **Summary of Technical Implementation**

*   **Third-Party Libraries:** Relies on **Next.js** for image optimization and **React** for state management.
*   **Error Handling Approach:** Implements a "Try Direct -> Try Proxy -> Show Fallback" flow. This is specifically tailored for social media CDNs which often have strict hotlinking or expiration policies.
*   **Usage Patterns:**
    *   **Standard Post Image:** `<InstagramImage src="..." alt="..." />`
    *   **Profile Avatar:** `<InstagramImage src="..." alt="..." isProfile={true} />`
    *   **Forced Proxy:** `<InstagramImage src="..." alt="..." useProxy={true} />` (Starts with the proxy immediately).