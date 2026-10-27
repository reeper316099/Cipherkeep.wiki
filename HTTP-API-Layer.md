# HTTP API Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/app.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts)
- [packages/server/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts)
- [packages/server/test/static.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/static.test.ts)

</details>



## Purpose and Scope

The HTTP API Layer, implemented within `@cipherkeep/server` using the [Fastify](https://www.fastify.io/) framework, handles incoming client requests, enforces authentication, routes CRUD/meta/search queries across collections, serves the bundled desktop/web user interface, and enforces security headers and path traversal protections [packages/server/src/app.ts:1-99](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L1-L99), [packages/server/src/index.ts:38-205](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L38-L205). 

Sources: `packages/server/src/app.ts:1-99`, `packages/server/src/index.ts:38-205`

---

## App Wiring and Lifecycle

The server can operate in an open (unlocked) state or a locked state (when encryption is enabled and the master key has not yet been provided) [packages/server/src/index.ts:38-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L38-L43). 

The application architecture utilizes factory functions to assemble Fastify instances:
- `createBaseApp`: Wires shared middleware, ID generation, request logging, host and token verification guards, error response formatting, and static file serving [packages/server/src/app.ts:193-201](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L193-L201) (extended further in `buildApp` and `buildLockedApp` [packages/server/src/index.ts:13-205](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L13-L205)).
- `startServer`: Initializes Fastify via Node's `http.createServer`, manages instance locking via `acquireInstanceLock`, tracks active handlers, and handles runtime swapping between the locked UI app and the full database-backed API app [packages/server/src/index.ts:44-205](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L44-L205).

```mermaid
graph TD
    subgraph "Lifecycle & Server"
        startServer["startServer"] --> acquireInstanceLock["acquireInstanceLock"]
        startServer --> Vault["Vault & AttemptLimiter"]
        startServer --> openLibrary["openLibrary"]
        startServer --> closeLibrary["closeLibrary"]
    end

    subgraph "Fastify App Builders"
        openLibrary --> buildApp["buildApp"]
        Vault --> buildLockedApp["buildLockedApp"]
        buildApp --> createBaseApp["createBaseApp"]
        buildLockedApp --> createBaseApp
    end

    subgraph "Runtime Handling"
        createBaseApp --> serveStatic["serveStatic"]
        createBaseApp --> fastifyInstance["FastifyInstance"]
    end

    style startServer fill:none,stroke:#000,stroke-width:1px
    style buildApp fill:none,stroke:#000,stroke-width:1px
    style buildLockedApp fill:none,stroke:#000,stroke-width:1px
    style createBaseApp fill:none,stroke:#000,stroke-width:1px
```

Sources: `packages/server/src/app.ts:1-201`, `packages/server/src/index.ts:38-205`

---

## Static Asset Serving & Path Traversal Prevention

When `staticDir` is provided, the server serves built web/desktop UI assets [packages/server/src/app.ts:103-107](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L103-L107). The `serveStatic` function handles this with strict path-resolution checks [packages/server/src/app.ts:63-99](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L63-L99):

1. **Path Normalization and Sanitization**: Decodes the URL path, drops query parameters and fragments, rejects null bytes (`\0`), and resolves paths relative to `root` using `path.resolve` and `path.posix.normalize` [packages/server/src/app.ts:64-73](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L64-L73).
2. **Boundary Enforcement**: Asserts that resolved paths reside strictly within the base directory (`file === base || file.startsWith(base + path.sep)`), preventing directory traversal attacks [packages/server/src/app.ts:74](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L74).
3. **Client-Side Routing Fallback**: Extension-less paths or directory roots fall back to `index.html` to support single-page application (SPA) client-side routing [packages/server/src/app.ts:76-79](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L76-L79).
4. **Security & Caching Headers**: Injects strict Content Security Policies (`UI_CSP`), prevents MIME sniffing (`x-content-type-options: nosniff`), disables referrers, and sets immutable cache policies for asset bundles (`/assets/`) [packages/server/src/app.ts:47-48, 86-96](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L47-L48).

```mermaid
graph TD
    IncomingURL["Incoming URL Request"] --> Decode["decodeURIComponent"]
    Decode --> CheckNull{"Contains '\\0'?"}
    CheckNull -- Yes --> Reject["Return false (404/Ignore)"]
    CheckNull -- No --> ResolvePath["Resolve via path.resolve & path.posix.normalize"]
    ResolvePath --> BoundsCheck{"Is within base directory?"}
    BoundsCheck -- No --> Reject
    BoundsCheck -- Yes --> ExtCheck{"Extension or Root?"}
    ExtCheck -- Root or Missing --> Fallback["Serve index.html"]
    ExtCheck -- Has Extension --> ReadFile["fs.readFile"]
    ReadFile --> SendReply["reply.send(data) with security headers"]

    style serveStatic fill:none,stroke:#000,stroke-width:1px
    style ResolvePath fill:none,stroke:#000,stroke-width:1px
    style BoundsCheck fill:none,stroke:#000,stroke-width:1px
```

Sources: `packages/server/src/app.ts:47-99`, `packages/server/test/static.test.ts:1-94`

---

## Authentication, Token Validation & Host Protection

- **Bearer Token Enforcement**: API endpoints under `/api/` require an authorization header matching the ephemeral per-launch token (`token`) generated by `startServer` [packages/server/src/index.ts:57](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L57), [packages/server/test/static.test.ts:65-75](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/static.test.ts#L65-L75). Static assets and the base UI routes do not require this token [packages/server/test/static.test.ts:30-42](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/static.test.ts#L30-L42).
- **Host Header Enforcement**: The server rejects non-loopback `Host` headers to protect against DNS rebinding and cross-site request forgery attacks when bound locally [packages/server/test/static.test.ts:77-94](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/static.test.ts#L77-L94).

Sources: `packages/server/src/app.ts:1-201`, `packages/server/src/index.ts:57`, `packages/server/test/static.test.ts:1-94`

---

## Request Validation, List Queries & Bulk Operations

API routes validate incoming queries and bodies using [Zod](https://github.com/colinhacks/zod) schemas defined directly in the Fastify routing layer [packages/server/src/app.ts:7-16, 129-156](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L7-L16).

- **List Query Parameters (`ListSchema`)**: Supports pagination (`limit`, `offset`), sorting (`sort`, `order`), free-text search (`q`), filtering (`category`, `tag`, `favorite`, `archived`), and performance optimization via field omission (`omit`) [packages/server/src/app.ts:129-147](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L129-L147).
- **Omittable Fields (`OMITTABLE`)**: Heavy fields like `markdown`, `sections`, `writeup`, `body`, `notes`, `code`, and `whatItDoes` can be excluded from list payloads to reduce payload sizes, requiring individual item fetches on demand [packages/server/src/app.ts:118-127](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L118-L127).
- **Bulk Operations (`BulkSchema`)**: Supports discriminated union operations (`op: 'delete'` or `op: 'patch'`) for batch processing up to 1,000 entity IDs at once [packages/server/src/app.ts:149-156](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L149-L156).
- **Collection Validation (`collectionParam`)**: Validates collection route parameters against the known set of system collections (`COLLECTIONS`), raising a `404` error for unknown endpoints [packages/server/src/app.ts:8, 158-161](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L8).

Sources: `packages/server/src/app.ts:7-16, 118-161`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
