# OpenAPI Multi-Language Client Libraries

This repository contains generated client libraries for interacting with a REST API. It provides type-safe, idiomatic implementations for **Kotlin Multiplatform**, **Swift (iOS/macOS)**, and **TypeScript (Fetch API)**.

The generators are heavily customized to support specific server-side conventions, particularly regarding complex form data serialization (`serde_qs` style bracket notation) and type-safe union types (`oneOf`).

## Supported Platforms

*   **Kotlin Multiplatform**: Supports JVM, iOS (Simulator/Device), and JavaScript. Uses Ktor for networking and kotlinx-serialization for JSON.
*   **Swift**: Supports iOS, macOS, tvOS, watchOS. Uses `URLSession` for networking. Supports multiple reactive paradigms (Async/Await, Combine, RxSwift, PromiseKit).
*   **TypeScript**: Supports Node.js and Browsers. Uses the native `fetch` API.

## Key Architectural Features

### 1. Bracket-Notation Form Data (`serde_qs` Compatibility)
The server expects nested objects and arrays in multipart forms to be serialized using bracket notation (e.g., `upsert[data][0][audio]=file.mp3`).

*   **Kotlin**: The `ApiClient` and generated operations use a recursive `appendBracket` function that walks JSON structures and maps them to `FormPart` keys.
*   **Swift**: A private `appendBracket` function converts `Encodable` objects into a flat dictionary of bracket-keyed strings.
*   **TypeScript**: A global `appendBracket` utility function handles `FormData` and `URLSearchParams` recursion.

### 2. Type-Safe OneOf Unions
Standard OpenAPI generators often flatten `oneOf` schemas into a single class with an `any` property. This project uses custom templates to generate:
*   **Kotlin**: A `sealed interface` with a custom `KSerializer` that handles discriminator-based dispatch or trial decoding.
*   **Swift**: A `sealed protocol` with value class wrappers for each variant.
*   **TypeScript**: Interfaces with literal type intersections to ensure type safety at compile time.

### 3. Streaming File Uploads
File uploads are handled efficiently to avoid loading large files into memory:
*   **Kotlin**: Uses `MultipartFileSource` with `InputProvider` to stream bytes via Ktor.
*   **Swift**: Uses a custom `MultipartInputStream` subclass of `InputStream` that reads files from disk in chunks during the request body stream.

## Installation & Build

### Kotlin Multiplatform

**Prerequisites**:
*   Kotlin 2.2.20
*   Gradle 8+

**Dependencies**:
Add the repository and dependencies to your `build.gradle.kts`:

```kotlin
kotlin {
    jvm()
    iosX64()
    iosArm64()
    iosSimulatorArm64()
    js {
        browser()
        nodejs()
    }

    sourceSets {
        commonMain {
            dependencies {
                implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
                implementation("org.jetbrains.kotlinx:kotlinx-serialization-core:1.9.0")
                
                api("io.ktor:ktor-client-core:3.2.3")
                api("io.ktor:ktor-client-serialization:3.2.3")
                api("io.ktor:ktor-client-content-negotiation:3.2.3")
                api("io.ktor:ktor-serialization-kotlinx-json:3.2.3")
            }
        }
        
        jvmMain {
            dependencies {
                implementation("io.ktor:ktor-client-cio-jvm:3.2.3")
            }
        }
        
        iosMain {
            dependencies {
                api("io.ktor:ktor-client-ios:3.2.3")
            }
        }
        
        jsMain {
            dependencies {
                api("io.ktor:ktor-client-js:3.2.3")
            }
        }
    }
}
```

**Building**:
```bash
./gradlew build
```

### Swift

**Prerequisites**:
*   Xcode 15+ (Swift 6 compatible)
*   Swift Package Manager or CocoaPods

**Integration**:
1.  Add the generated Swift files to your Xcode project or SPM package.
2.  Ensure `Foundation` and `UniformTypeIdentifiers` (iOS 14+) are imported.

**Configuration**:
Initialize the API client with your base URL:
```swift
let config = ApiAPIConfiguration(basePath: "https://api.example.com")
let api = DefaultApi(apiConfiguration: config)
```

### TypeScript

**Prerequisites**:
*   Node.js 18+
*   TypeScript 4.0+ or 5.0+

**Installation**:
```bash
npm install <package-name>
```

**Usage**:
```typescript
import { Configuration, DefaultApi } from '<package-name>';

const config = new Configuration({
    basePath: 'https://api.example.com',
    // Optional: Add auth headers here
});

const api = new DefaultApi(config);
```

## Usage Examples

### Kotlin

```kotlin
import io.ktor.client.*
import io.ktor.client.engine.cio.*
import {{packageName}}.apis.DefaultApi

// Initialize client
val client = HttpClient(CIO)
val api = DefaultApi(
    baseUrl = "https://api.example.com",
    httpClient = client
)

// Call an endpoint
val response = api.someOperation(
    param1 = "value",
    param2 = listOf("a", "b")
)

// Handle file upload
val files = mapOf(
    "audio.mp3" to MultipartFileSource(
        filename = "audio.mp3",
        provider = FileSource(File("path/to/audio.mp3"))
    )
)
val uploadResponse = api.uploadFile(
    fileData = someData,
    files = files
)
```

### Swift

```swift
import Foundation

let config = ApiAPIConfiguration(basePath: "https://api.example.com")
let api = DefaultApi(apiConfiguration: config)

// Async/Await usage
do {
    let result = try await api.someOperation(param1: "value")
    print(result)
} catch {
    print("Error: \(error)")
}

// Combine usage
api.someOperation(param1: "value")
    .sink { completion in
        if case .failure(let error) = completion {
            print("Error: \(error)")
        }
    } receiveValue: { value in
        print("Value: \(value)")
    }
    .store(in: &cancellables)
```

### TypeScript

```typescript
import { Configuration, DefaultApi } from '<package-name>';

const config = new Configuration({
    basePath: 'https://api.example.com',
});
const api = new DefaultApi(config);

// Async/Await usage
try {
    const result = await api.someOperation({ param1: "value" });
    console.log(result);
} catch (error) {
    console.error(error);
}

// With Middleware
const apiWithAuth = api.withMiddleware({
    pre: async (context) => {
        context.init.headers = {
            ...context.init.headers,
            'Authorization': 'Bearer token123'
        };
        return context;
    }
});
```

## Architecture & Key Files

### Kotlin Multiplatform

*   `libraries/multiplatform/api.mustache`: Generates the main API classes. Contains the `appendBracket` helper for form data serialization.
*   `libraries/multiplatform/infrastructure/ApiClient.kt.mustache`: The core HTTP client wrapper. Handles authentication, JSON serialization, and request execution.
*   `libraries/multiplatform/oneof_class.mustache`: Custom template for generating type-safe `oneOf` unions using sealed interfaces and custom serializers.
*   `libraries/multiplatform/build.gradle.kts.mustache`: Gradle configuration for multiplatform targets and dependencies.

### Swift

*   `swift6/api.mustache`: Generates the API classes. Contains the `appendBracket` helper for form data. Supports multiple reactive patterns (Async/Await, Combine, RxSwift, PromiseKit).
*   `swift6/URLSessionImplementations.mustache`: Core networking implementation. Includes `MultipartInputStream` for efficient file streaming and `FormDataEncoding` for bracket-notation form data.

### TypeScript

*   `typescript-fetch/apis.mustache`: Generates the API classes and interfaces.
*   `typescript-fetch/runtime.mustache`: Core runtime utilities. Includes `appendBracket` for form data, `Configuration` class, and `BaseAPI` for request handling.
*   `typescript-fetch/modelGenericInterfaces.mustache`: Custom template for model interfaces. Fixes discriminated union inhabitability issues by emitting literal types for single-value enums.
*   `typescript-fetch/package.mustache`: NPM package configuration.

## Non-Obvious Conventions

1.  **File Uploads**:
    *   In Kotlin, you must pass a `Map<String, MultipartFileSource>` to operations with `x-form-file-fields`. The key is the filename, and the value is the source.
    *   In Swift, file paths are resolved relative to the Documents directory if not absolute. The server expects the filename in the `Content-Disposition` header.
    *   In TypeScript, files are passed as `File` or `Blob` objects to the form parameters.

2.  **Enum Handling**:
    *   Kotlin enums are serialized using `@SerialName`.
    *   Swift enums conform to `Sendable` and `CaseIterable`.
    *   TypeScript enums are generated as const objects or string enums depending on the `stringEnums` flag.

3.  **Authentication**:
    *   Authentication is configured via the `Configuration` object (TypeScript) or `ApiClient` constructor (Kotlin/Swift).
    *   Supported types: Basic Auth, Bearer Token, API Key (Header/Query), OAuth2.

4.  **Error Handling**:
    *   Kotlin: Throws exceptions on non-2xx responses.
    *   Swift: Throws `ErrorResponse` or custom errors.
    *   TypeScript: Throws `ResponseError` or `FetchError`.

5.  **Bracket Notation**:
    *   The `appendBracket` function is critical for nested form data. It converts nested objects/arrays into keys like `parent[child][0]`. This is required for the server's `serde_qs` parser.