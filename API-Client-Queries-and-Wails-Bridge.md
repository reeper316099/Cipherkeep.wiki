# API Client, Queries & Wails Bridge

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/package.json](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts)
- [apps/web/src/lib/queries.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts)
- [apps/web/src/lib/wails-bridge.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts)
- [apps/web/src/main.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/main.tsx)
- [apps/web/test/wails-bridge.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/test/wails-bridge.test.ts)
- [apps/web/vite.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts)
- [eslint.config.js](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js)

</details>



## Purpose and Scope
This page details the client-side communication and architecture layer for the Cipherkeep web and desktop application ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)). It covers the authenticated `fetch` wrapper (`lib/api.ts`), TanStack Query entity hooks and live SSE/Wails event synchronization (`lib/queries.ts`), the Wails runtime bridge initializing `window.cipherkeep` (`lib/wails-bridge.ts`), the Vite development proxy configuration (`vite.config.ts`), and client-side vault state/error interception.

Sources: [apps/web/src/lib/api.ts:1-169](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L169), [apps/web/src/lib/queries.ts:1-153](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L1-L153), [apps/web/src/lib/wails-bridge.ts:1-85](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L1-L85), [apps/web/vite.config.ts:1-51](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L1-L51)

---

## 1. API Client & Runtime Target Resolution (`lib/api.ts`)

The API client abstracts HTTP communications between the frontend UI and the Go backend server. It handles environment bifurcation between running natively inside the Wails desktop shell versus running in a development browser via Vite's proxy [apps/web/src/lib/api.ts:3-26](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L3-L26).

### Runtime Target Resolution & Authentication
The `base()` helper inspects `window.cipherkeep` (injected by the Wails bridge or test harness) [apps/web/src/lib/api.ts:44-52](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L44-L52). When present, it resolves the API base URL from `b.apiBase` and attaches the session Bearer token (`authorization: Bearer <b.token>`) [apps/web/src/lib/api.ts:44-52](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L44-L52). In the dev browser, it falls back to the relative `/api/v1` path routed through the Vite proxy [apps/web/src/lib/api.ts:44-52](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L44-L52).

```
Title: "API Client Runtime Target Resolution"

+---------------------------------------------+
| window.cipherkeep                           |
+---------------------------------------------+
                       | (Injected)
                       v
+---------------------------------------------+     +---------------------------------------------+
| base                                        | --> | GoBackendServer                             |
+---------------------------------------------+     +---------------------------------------------+
                       | (Fallback / Dev Browser)
                       v
+---------------------------------------------+
| ViteProxy                                   |
+---------------------------------------------+
```
Sources: [apps/web/src/lib/api.ts:3-52](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L3-L52)

### Error Handling & Vault Locking (`LOCKED_EVENT`)
The core `api<T>()` function manages JSON serialization, response parsing, and error mapping [apps/web/src/lib/api.ts:54-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L54-L88). When the server returns HTTP `423 Locked` (indicating the cryptographic vault requires unlocking), `api()` dispatches the global `LOCKED_EVENT` (`ck-locked`) across the `window` object [apps/web/src/lib/api.ts:28-29](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L28-L29), [apps/web/src/lib/api.ts:69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L69). Non-OK responses are parsed and rejected as a custom `ApiError` class containing HTTP status codes, error codes, request IDs, and optional details [apps/web/src/lib/api.ts:31-42](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L31-L42), [apps/web/src/lib/api.ts:73-86](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L73-L86).

### Pagination, Binaries, and Exports
* `apiBlob(path)`: Fetches binary assets (such as attachments) with authentication headers and returns a raw `Blob` [apps/web/src/lib/api.ts:90-96](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L90-L96).
* `downloadExport(path, fallbackName)`: Fetches an export stream, parses `content-disposition` headers for filenames, and triggers programmatic browser download flows with automatic object URL cleanup [apps/web/src/lib/api.ts:98-112](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L98-L112).
* `listAll<T>(collection, omit)`: Iterates through collection pagination pages (chunks of 500 items) until all entries are retrieved, supporting bulk field omission via `omit` parameters [apps/web/src/lib/api.ts:114-132](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L114-L132).

Sources: [apps/web/src/lib/api.ts:28-132](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L28-L132)

---

## 2. React Query Hooks & Cache Management (`lib/queries.ts`)

Entity state and server queries are managed using TanStack Query hooks [apps/web/src/lib/queries.ts:1-153](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L1-L153).

### Key Hooks & Query Keys
Query keys are centralized in the `keys` object to ensure consistent cache invalidation [apps/web/src/lib/queries.ts:6-13](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L6-L13).
* `useCommands()`, `useConcepts()`, `useLabs()`: Fetch full entity collections using `listAll` with stale times of 30 seconds [apps/web/src/lib/queries.ts:15-28](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L15-L28).
* `useMeta()`: Queries collection counts and metadata from `/meta` [apps/web/src/lib/queries.ts:29](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L29) [apps/web/src/lib/api.ts:165-169](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L165-L169).
* `useSettings()`: Fetches application settings with an `Infinity` stale time [apps/web/src/lib/queries.ts:30-35](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L30-L35).
* `useSearch(q, type)`: Executes debounced search queries against `/search`, utilizing `keepPreviousData` and a 5-second stale time [apps/web/src/lib/queries.ts:37-49](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L37-L49).

### Mutations & Optimistic Updates
* `useSaveSettings()`: Mutates settings via `PUT /settings` with optimistic cache updating and rollback support on error [apps/web/src/lib/queries.ts:51-64](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L51-L64).
* `usePatchCommand()`: Updates a command entity with an optimistic cache update across the `commands` query data, invalidating queries on settlement [apps/web/src/lib/queries.ts:66-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L66-L88).
* `useSaveCommand()`: Handles create or update actions, invalidating command lists, metadata, and search queries upon success [apps/web/src/lib/queries.ts:90-103](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L90-L103).

### Live Event Synchronization (`useLiveEvents`)
The `useLiveEvents()` hook establishes real-time synchronization with the backend library [apps/web/src/lib/queries.ts:105-153](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L105-L153). In Wails mode, it listens to the runtime event emitter (`window.cipherkeep.onEvent`) for `change` or `reload` signals [apps/web/src/lib/queries.ts:120-130](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L120-L130). In browser mode, it connects to the Server-Sent Events (SSE) endpoint at `/api/v1/events` using `fetch` with an `AbortController`, parsing chunked event streams to invalidate collection, search, meta, and overview queries [apps/web/src/lib/queries.ts:131-152](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L131-L152).

```
Title: "Live Events and Query Invalidation Flow"

+---------------------------------------------+
| useLiveEvents                               |
+---------------------------------------------+
                       |
        +--------------+--------------+
        |                             |
        v                             v
+-------------------------------+   +-----------------------------+
| onEvent                       |   | fetchEventsEndpoint         |
+-------------------------------+   +-----------------------------+
        |                             |
        +--------------+--------------+
                       | triggers debounced refresh
                       v
+---------------------------------------------+
| QueryClientInvalidateQueries                |
+---------------------------------------------+
```
Sources: [apps/web/src/lib/queries.ts:105-153](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L105-L153)

---

## 3. Wails Desktop Bridge & Integration (`lib/wails-bridge.ts`)

When Cipherkeep runs as a Wails desktop application, `window.cipherkeep` is constructed by `installWailsBridge()` in [apps/web/src/lib/wails-bridge.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts) before React renders [apps/web/src/lib/wails-bridge.ts:1-85](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L1-L85) [apps/web/src/main.tsx:16-27](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/main.tsx#L16-L27).

### Origin Detection and Bindings
* `isWails()`: Recognizes Wails application origins (`wails:` protocol or `wails.localhost` hostname) [apps/web/src/lib/wails-bridge.ts:21-24](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L21-L24).
* `bindings()`: Polls `window.go.main.App` and `window.runtime` up to 40 times (25ms intervals) until Go bindings become available [apps/web/src/lib/wails-bridge.ts:26-33](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L26-L33).
* `installWailsBridge()`: Initializes `window.cipherkeep` with methods mapped directly to Go bindings (`Boot`, `OpenExternal`, `RevealInFolder`, `OpenDataFolder`, `PickFolder`, `setDataFolder`) and runtime event subscriptions (`onMenu`, `onEvent`) [apps/web/src/lib/wails-bridge.ts:49-70](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L49-L70). It also intercepts external link clicks and `window.open` calls to route them securely through the system browser via `OpenExternal` [apps/web/src/lib/wails-bridge.ts:71-85](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L71-L85).

Sources: [apps/web/src/lib/wails-bridge.ts:1-85](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L1-L85), [apps/web/src/main.tsx:16-27](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/main.tsx#L16-L27)

---

## 4. Vite Dev Proxy & Security Configuration (`vite.config.ts`)

The Vite configuration ([apps/web/vite.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts)) handles development bundling, proxying, and production security policies [apps/web/vite.config.ts:1-51](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L1-L51).

* **Dev Server Proxy**: Configures `server.proxy` to route `/api` requests to the local Go server (defaulting to `http://127.0.0.1:5174`), automatically injecting the development bearer token so the browser client requires no token configuration [apps/web/vite.config.ts:5-6](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L5-L6), [apps/web/vite.config.ts:45-48](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L45-L48).
* **Strict Content Security Policy (CSP)**: The `csp()` build plugin enforces a robust CSP header in production HTML (`--mode wails`), restricting resource loading and network connections to `self` or local in-process handlers [apps/web/vite.config.ts:13-29](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L13-L29).
* **App Name Substitution**: The `appName()` plugin replaces `%APP_NAME%` placeholders in `index.html` with the shared application name constant [apps/web/vite.config.ts:31-37](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L31-L37) [packages/shared/src/constants.ts](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/src/constants.ts)].

Sources: [apps/web/vite.config.ts:1-51](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L1-L51)

---

## 5. Client-Side Vault State & Event Flow

The client application responds to cryptographic vault locks and unlocks through event listeners and HTTP status interceptors.

### Diagram: Natural Language to Code Entity Mapping — API Request and Vault Lock Flow
```
Title: "API Request and Vault Lock Flow"

+---------------------------------------+
| ReactComponent                        |
+---------------------------------------+
                   |
                   | calls
                   v
+---------------------------------------+
| api                                   |
+---------------------------------------+
                   |
                   | invokes
                   v
+---------------------------------------+
| base                                  |
+---------------------------------------+
                   |
                   | executes fetch
                   v
+---------------------------------------+
| fetch                                 |
+---------------------------------------+
                   |
        +----------+----------+
        | (Status 423)        | (Other Status)
        v                     v
+---------------------------------------+     +---------------------------------------+
| windowDispatchEvent                   |     | ApiError                              |
+---------------------------------------+     +---------------------------------------+
```
Sources: [apps/web/src/lib/api.ts:28-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L28-L88)

### Diagram: Natural Language to Code Entity Mapping — Wails Bridge and Initialization Pipeline
```
Title: "Wails Bridge and App Initialization Pipeline"

+---------------------------------------+
| main                                  |
+---------------------------------------+
                   |
                   | calls
                   v
+---------------------------------------+
| installWailsBridge                    |
+---------------------------------------+
                   |
                   | awaits
                   v
+---------------------------------------+
| bindings                              |
+---------------------------------------+
                   |
                   | populates
                   v
+---------------------------------------+
| windowCipherkeep                      |
+---------------------------------------+
```
Sources: [apps/web/src/lib/wails-bridge.ts:26-70](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L26-L70), [apps/web/src/main.tsx:16-27](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/main.tsx#L16-L27)

---
Sources: [apps/web/src/lib/api.ts:1-169](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L169), [apps/web/src/lib/queries.ts:1-153](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L1-L153), [apps/web/src/lib/wails-bridge.ts:1-85](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L1-L85), [apps/web/vite.config.ts:1-51](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts#L1-L51), [apps/web/src/main.tsx:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/main.tsx#L1-L27)

---
