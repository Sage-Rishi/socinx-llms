# DEEPDIVE - token-encryption.tsx

### Module Configuration and Initialization

The module utilizes a strictly validated configuration for cryptographic operations.

*   **Algorithm**: `aes-256-cbc`
*   **Secret Key Initialization**: 
    *   The `SECRET_KEY` is established via an immediately invoked function expression that retrieves `ENCRYPTION_SECRET` from environment variables.
    *   **Validation**: It requires the environment variable to be exactly 64 hex characters, which converts to a 32-byte buffer.
    *   **Error Handling**: If the variable is missing, has an incorrect length, or results in a buffer size other than 32 bytes, the module throws an error during initialization to prevent insecure operations.

---

### Function Analysis

#### 1. `encryptToken`
*   **Signature**: `encryptToken({ token }: { token: string }): string`
*   **Purpose**: Converts a plaintext string into a secure, encrypted format suitable for storage.
*   **Key Logic and Implementation**:
    *   **IV Generation**: Generates a unique 16-byte Initialization Vector (IV) for every encryption operation using `crypto.randomBytes(16)`.
    *   **Cipher Creation**: Initializes a cipher using the `aes-256-cbc` algorithm, the pre-validated `SECRET_KEY`, and the fresh `IV`.
    *   **Encryption Process**: Processes the input string as `utf8` and outputs the result in `hex` format.
    *   **Output Format**: Returns a single string combining the IV and the encrypted data, separated by a colon (`iv:encryptedData`).
*   **Dependencies**: Relies on the Node.js `crypto` module and the internal `SECRET_KEY` constant.

#### 2. `decryptToken`
*   **Signature**: `decryptToken({ encryptedData }: { encryptedData: string }): string`
*   **Purpose**: Reverses the encryption process to retrieve the original plaintext string.
*   **Key Logic and Implementation**:
    *   **Parsing**: Splits the input string by the colon (`:`) to isolate the hex-encoded IV and the encrypted ciphertext.
    *   **Validation**: Checks for the presence of both the IV and the encrypted segment; throws an error if the format is invalid.
    *   **Decipher Creation**: Converts the IV hex string back into a Buffer and initializes the decipher with the `SECRET_KEY`.
    *   **Decryption Process**: Converts the `hex` ciphertext back into a `utf8` plaintext string.
*   **Dependencies**: Relies on the Node.js `crypto` module and the internal `SECRET_KEY` constant.

---

### Module Characteristics

#### Third-Party Libraries
*   **crypto**: This is a built-in Node.js module used for all cryptographic functions (random bytes, cipher, and decipher).
*   **No external third-party packages** are used for the core logic, relying instead on standard Node.js APIs.

#### Error Handling Approach
*   **Initialization Errors**: Throws explicit, descriptive errors if the environment configuration is incorrect.
*   **Runtime Errors**: Both functions wrap their logic in `try...catch` blocks. 
    *   They log the specific error to the console for debugging purposes.
    *   They throw a generic user-facing error (e.g., "Token encryption failed" or "Token decryption failed") to avoid leaking sensitive cryptographic details in stack traces.

#### Usage Patterns and Relationships
*   **Database Integration**: The module is used when interacting with the database to ensure sensitive information like access tokens are never stored in plaintext. For example, when updating a long-lived access token, the token is passed through `encryptToken` before being sent to the database.
*   **API Integration**: When making external requests (such as to the Instagram Graph API), `decryptToken` is used to retrieve the raw token from its stored encrypted format to include it in API headers or parameters.
*   **Data Flow**: 
    1.  **Storage**: `Plaintext Token` -> `encryptToken` -> `Database`.
    2.  **Retrieval**: `Database` -> `decryptToken` -> `API Request`.