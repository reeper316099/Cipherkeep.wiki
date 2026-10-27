# API Client & Entity Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts)
- [apps/web/src/lib/entities.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts)
- [apps/web/src/lib/vault.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts)

</details>



This page details the client-side communication and entity management layer for the Cipherkeep web and desktop application (`apps/web`). It covers the authenticated `fetch` wrapper (`lib/api.ts`), the TanStack Query entity hooks and optimization strategies (`lib/entities.ts`), and the cryptographic vault lock/unlock state machine (`lib/vault.ts`).

---

## 1. HTTP & Electron Fetch Wrapper (`lib/api.ts`)

The API client abstracts HTTP communications between the frontend app and the Fastify backend server (`@cipherkeep/server`). It handles environment bifurcation: running natively inside an Electron desktop shell versus running in a development browser via Vite's proxy [apps/web/src/lib/api.ts:3-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L3-L19).

### Runtime Target Resolution & Authentication
The `base()` helper checks whether `window.cipherkeep` has been injected via the Electron context bridge [apps/web/src/lib/api.ts:3-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L3-L19). If present, it resolves the API endpoint base using `b.apiBase` and attaches the session Bearer token (`authorization: Bearer <token>`) [apps/web/src/lib/api.ts:38-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L38-L43). Otherwise, it falls back to the relative `/api/v1` path routed through the local Vite dev proxy [apps/web/src/lib/api.ts:38-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L38-L43).

```
+-----------------------------------+
| window.cipherkeep (Electron Host) |
+-----------------------------------+
                  | (Injected)
                  v
+-----------------------------------+     +-----------------------------------+
|  base() -> ${b.apiBase}/api/v1    | --> | Fastify Backend (@cipherkeep/server)|
+-----------------------------------+     +-----------------------------------+
                  | (Fallback)
                  v
+-----------------------------------+
|  base() -> /api/v1 (Vite Proxy)   |
+-----------------------------------+
```
Sources: [apps/web/src/lib/api.ts:3-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L3-L43)

### Error Handling & Vault Locking
The core `api<T>()` function handles JSON serialization, response parsing, and error mapping [apps/web/src/lib/api.ts:45-79](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L45-L79). When the server responds with HTTP `423 Locked`, indicating the cryptographic vault requires unlocking or has timed out, `api()` dispatches a global `LOCKED_EVENT` (`ck-locked`) across the `window` object [apps/web/src/lib/api.ts:22-23, 60](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L22-L23). Non-OK responses are parsed and rejected as a custom `ApiError` containing status codes, error codes, request IDs, and detailed diagnostics [apps/web/src/lib/api.ts:25-36, 64-77](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L25-L36).

```
+-----------------------------------+
|          api<T>() call            |
+-----------------------------------+
                  |
                  v
         [Fetch HTTP Response]
                  |
        +---------+---------+
        |                   |
    [Status 423]        [Status !ok]
        |                   |
        v                   v
[Dispatch LOCKED_EVENT]  [Throw ApiError]
```
Sources: [apps/web/src/lib/api.ts:22-79](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L22-L79)

### Pagination and Binaries
* `listAll<T>()`: Iterates through collection pagination pages (defaulting to chunks of 500 items) until all entries are retrieved, supporting custom field omission parameters [apps/web/src/lib/api.ts:113-123](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L113-L123).
* `apiBlob()`: Fetches binary assets and attachments through authenticated headers, returning a raw `Blob` [apps/web/src/lib/api.ts:81-87](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L81-L87).
* `downloadExport()`: Downloads export streams, parses `content-disposition` headers for filenames, and triggers programmatic browser download flows with automatic object URL cleanup [apps/web/src/lib/api.ts:89-103](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L89-L103).

Sources: [apps/web/src/lib/api.ts:81-123](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L81-L123)

---

## 2. Entity Management & TanStack Query Integration (`lib/entities.ts`)

Entity state is managed using TanStack Query integrated with the backend collection endpoints. 

### Performance Optimization via `LIST_OMIT`
To prevent massive payloads when listing notes (whose markdown text bodies can grow large across thousands of entries), `LIST_OMIT` explicitly strips bulky fields like `'markdown'` during list queries [apps/web/src/lib/entities.ts:28-29](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L28-L29). Full entities are fetched on-demand when an item is selected in the UI [apps/web/src/lib/entities.ts:97-104](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L97-L104).

### Key Hooks
* `useEntities(name)`: Fetches a full collection list using `listAll` with a stale time of 30 seconds [apps/web/src/lib/entities.ts:31-37](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L31-L37).
* `useTitleIndex()`: Combines queries across all collections (`COLLECTIONS`) to build a unified title lookup index via `buildTitleIndex()` from `@cipherkeep/shared`, which powers `[[wiki-link]]` autocompletion and entity pickers [apps/web/src/lib/entities.ts:39-67](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L39-L67).
* `useEntityMutations(name)`: Exposes `create`, `patch`, and `remove` mutations that automatically invalidate collection caches, search indexes, graph views, and overview aggregations upon success [apps/web/src/lib/entities.ts:69-95](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L69-L95).
* `useBacklinks(id)` and `useOutgoing(id)`: Query relationship and wiki-link graphs for specific entities [apps/web/src/lib/entities.ts:106-123](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L106-L123).

```
+-------------------------------------------------------+
|                useEntityMutations(name)               |
+-------------------------------------------------------+
          |                         |
          v                         v
   [Mutation Executed]     [Invalidate Queries]
          |                         |
          v                         +---> qc.invalidateQueries(['coll', name])
  api('/commands', POST)            +---> qc.invalidateQueries(['meta'])
                                    +---> qc.invalidateQueries(['search'])
                                    +---> qc.invalidateQueries(['graph'])
```
Sources: [apps/web/src/lib/entities.ts:1-123](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L1-L123)

---

## 3. Client-Side Vault State & Lockout (`lib/vault.ts`)

The vault module manages encryption lock states on the client side, ensuring that sensitive decrypted data is purged from memory when the vault locks or the user navigates away securely [apps/web/src/lib/vault.ts:1-44](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts#L1-L44).

### Cache Purging and Forgetting Secrets
* `useVaultStatus()`: Queries the `/vault` endpoint every 5 seconds (with a short stale time and no retries) to verify if the vault is enabled, locked, or busy [apps/web/src/lib/vault.ts:5-20](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts#L5-L20).
* `dropCached(qc)`: Wipes all cached TanStack Query entries except the vault status itself (`queryKey[0] !== 'vault'`) to ensure stale decrypted notes or commands do not linger in memory [apps/web/src/lib/vault.ts:22-26](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts#L22-L26).
* `useForgetEverything()`: Combines `dropCached()` with UI store value clearances (`clearValues()`) and resets the vault query data state to locked [apps/web/src/lib/vault.ts:28-36](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts#L28-L36).
* `useLockNow()`: Triggers an HTTP `POST /vault/lock` call and invokes the forget routine upon success [apps/web/src/lib/vault.ts:38-44](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts#L38-L44).

Sources: [apps/web/src/lib/vault.ts:1-44](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/vault.ts#L1-L44)

---

## 4. Architecture & Data Flow

The following diagrams bridge the architectural concepts of the API client and entity layer to their specific code symbols in the codebase.

### Diagram: API Request Execution and Vault Lock Interception
```
Title: "API Request and Vault Lock Flow"

+--------------------------+
| "ReactComponent / Hook"  |
+--------------------------+
             |
             | calls
             v
+--------------------------+
|      "api<T>()"          | ---> apps/web/src/lib/api.ts:45
+--------------------------+
             |
             | invokes
             v
+--------------------------+
|       "base()"           | ---> apps/web/src/lib/api.ts:38
+--------------------------+
             |
             | executes HTTP fetch
             v
+--------------------------+
|     "fetch(url+path)"    | ---> apps/web/src/lib/api.ts:59
+--------------------------+
             |
    +--------+--------+
    | (Status 423)    | (Other Status)
    v                 v
+--------------------------+     +--------------------------+
| "window.dispatchEvent"   |     | "ApiError" / Parsing     |
| (LOCKED_EVENT / ck-locked)|    | apps/web/src/lib/api.ts:25 |
+--------------------------+     +--------------------------+
```
Sources: [apps/web/src/lib/api.ts:22-79](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L22-L79)

### Diagram: Entity Hook & Cache Invalidation Pipeline
```
Title: "Entity Mutation and Cache Invalidation Lifecycle"

+--------------------------+
| "useEntityMutations"     | ---> apps/web/src/lib/entities.ts:69
+--------------------------+
             |
             | executes mutationFn
             v
+--------------------------+
|   "api<EntityMap[K]>()"  | ---> apps/web/src/lib/api.ts:45
+--------------------------+
             |
             | on success calls `refresh()`
             v
+--------------------------+
|   "QueryClient.invalidateQueries" | ---> apps/web/src/lib/entities.ts:70
+--------------------------+
             |
             +---> queryKey: ["coll", name]
             +---> queryKey: ["search"]
             +---> queryKey: ["graph"]
             +---> queryKey: ["overview"]
```
Sources: [apps/web/src/lib/api.ts:45-79](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/api.ts#L45-L79), [apps/web/src/lib/entities.ts:69-95](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/lib/entities.ts#L69-L95)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
