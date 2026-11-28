# System Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md)
- [e2e/cleanup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts)
- [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/internal/api/routes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)

</details>



## Purpose & Scope
This page details the system architecture of Cipherkeep following its migration to a Go + Wails desktop model [docs/ARCHITECTURE.md:3-8](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L3-L8). It explains the single-process runtime model, embedded UI asset delivery, in-process HTTP request handling (`/api/v1`), the lifecycle state machine between open and locked vault handlers, and the integration of the storage engine, domain repositories, search index, link graph, and UI event dispatching.

Sources: [docs/ARCHITECTURE.md:1-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L1-L22), [go/app/main.go:1-6](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L6)

---

## Single-Process Wails Model & Embedded UI Assets
Cipherkeep runs as a single-process desktop application built using Wails [go/app/main.go:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L3). The compiled React frontend assets ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)) are embedded directly into the Go binary at build time using Go's `embed` package (`//go:embed all:frontend`) [go/app/main.go:35-39](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L35-L39).

```mermaid
flowchart TD
    subgraph WailsDesktopProcess["go/app/main.go"]
        Embed["Embedded UI Assets<br/>[frontend/dist]"]
        AssetServer["Wails Asset Server<br/>[assetserver.Options]"]
        ApiHandler["API Server Handler<br/>[api.Server]"]
        WailsBindings["Desktop Bindings<br/>[App]"]
    end

    subgraph UILayer["apps/web"]
        ReactUI["React Application"]
        ApiClient["API Client<br/>[api.ts]"]
    end

    ReactUI -->|"Loads HTML/JS/CSS"| AssetServer
    AssetServer -->|"Serves embedded"| Embed
    ApiClient -->|"Fetch /api/v1/..."| ApiHandler
    ReactUI -->|"Desktop Actions"| WailsBindings
```
*Diagram 1: Single-process model bridging UI assets and Go backend.*

Sources: [docs/ARCHITECTURE.md:15-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L22), [go/app/main.go:1-49](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L49), [go/app/app.go:22-25](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L22-L25)

---

## In-Process API Handler & Open vs. Locked Handlers
Because the UI and backend run within the same operating system process, requests directed to `/api/v1/...` are intercepted by the Wails asset server and routed directly to the `api.Server` HTTP handler in memory [docs/ARCHITECTURE.md:17-21](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L17-L21), [go/app/main.go:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L3). There is no TCP network loopback port exposed for normal desktop usage, eliminating external socket attack vectors and token authentication overhead [docs/ARCHITECTURE.md:18-20](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L18-L20).

The `api.Server` manages an instance lock on the data directory and serves one of two operational handlers depending on vault encryption status:
1. **Open Handler**: The full REST API suite mounted when the library is decrypted and open ([go/internal/api/routes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go)) [docs/ARCHITECTURE.md:23-25](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L23-L25), [go/internal/api/routes.go:59-65](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go#L59-L65).
2. **Locked Handler**: Active when an encrypted library lacks a decryption key. It restricts access to health checks, status endpoints, and `/vault/unlock`, returning HTTP status `423 Locked` for all entity and content routes [docs/ARCHITECTURE.md:23-26](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L23-L26).

```mermaid
sequenceDiagram
    participant UI as React UI [apps/web]
    participant Server as API Server [go/internal/api]
    participant Vault as Vault Gate [go/internal/vault]
    participant Store as JSON Store [go/internal/jsonstore]

    UI->>Server: HTTP GET/POST /api/v1/...
    Server->>Vault: Check Library Encryption State
    alt Library is Locked
        Vault-->>Server: Key Missing / Locked
        Server-->>UI: HTTP 423 Locked / Unlock Prompt
        UI->>Server: POST /api/v1/vault/unlock {passphrase}
        Server->>Vault: Validate & Derive Key via scrypt
        Vault-->>Server: Success / Decrypted Codec
        Server->>Server: Swap to Open Handler
    else Library is Open
        Server->>Store: Execute Repository CRUD / Search
        Store-->>Server: Return Data
        Server-->>UI: HTTP 200 OK / JSON Payload
    end
```
*Diagram 2: Request handling lifecycle and vault unlock state transition.*

Sources: [docs/ARCHITECTURE.md:15-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L30), [go/internal/api/routes.go:59-80](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/routes.go#L59-L80), [go/app/main.go:65-92](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L65-L92)

---

## Library, Repositories, Search & Link Subsystems
When a library opens via `library.Open`, it initializes the storage engine (`jsonstore.Store`), backup managers, codecs, and entity repositories [go/internal/library/library.go:76-183](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L76-L183).

```mermaid
classDiagram
    class Library {
        +string Dir
        +Store *jsonstore.Store
        +Backups *jsonstore.BackupManager
        +Codec *jsonstore.CodecHolder
        +Repos map[string]repo.Repo
        +Search *search.Index
        +Links *links.Index
        +Open()
        +Close()
    }

    class Store {
        +string Dir
        +NewStore()
        +Watch()
    }

    class Repo {
        <<interface>>
        +Init()
        +All() Get(id)
        +Create() Patch() Remove()
    }

    class NoteRepo {
        +Markdown + Frontmatter
        +_enc/ encrypted storage
    }

    class JSONRepo {
        +Shard collection files
    }

    class SearchIndex {
        +Attach(repo)
        +Search(query)
    }

    class LinkIndex {
        +New(repos)
    }

    Library --> Store : uses
    Library --> Repo : contains
    Library --> SearchIndex : indexes
    Library --> LinkIndex : graphs
    Repo <|-- NoteRepo : implements
    Repo <|-- JSONRepo : implements
```
*Diagram 3: Library bootstrap and repository architecture.*

- **Repositories ([go/internal/repo](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo))**: Collections like notes, labs, snippets, and questions are managed via `JSONRepo` (storing collections in versioned JSON shards) or `NoteRepo` (storing Markdown files with frontmatter and encrypted notes under `_enc/`) [go/internal/library/library.go:141-152](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L141-L152), [docs/ARCHITECTURE.md:38-40](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L38-L40).
- **Search & Links ([go/internal/search](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/search), [go/internal/links](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links))**: The BM25 search index with prefix/typo matching and the wiki-link/backlink graph index attach to all repositories during bootstrap, maintaining in-memory indexes updated via repository event listeners [go/internal/library/library.go:153-160](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L153-L160), [docs/ARCHITECTURE.md:38-40](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L38-L40).

Sources: [docs/ARCHITECTURE.md:31-41](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L31-L41), [go/internal/library/library.go:46-183](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L46-L183)

---

## Event Flow to the UI
Live modifications—such as hand edits detected by the filesystem watcher, imports, or background updates—propagate through the library pub/sub event system (`library.Event`) [go/internal/library/library.go:38-44](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L38-L44), [go/internal/library/library.go:103-105](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L103-L105).

In the desktop Wails environment, `App.onOpen` subscribes to library events and emits them to the web UI window via Wails runtime events (`wr.EventsEmit(ctx, "ck:event", e.Kind)`) [go/app/app.go:107-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L107-L138). For development servers or contract test harnesses ([go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server)), these events are alternatively streamed via Server-Sent Events (SSE) over loopback [docs/ARCHITECTURE.md:28-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L28-L30).

```mermaid
sequenceDiagram
    participant Watcher as Filesystem Watcher / Importer
    participant Store as jsonstore / repo
    participant Lib as Library pub/sub [library.go]
    participant App as Wails Shell [app.go]
    participant UI as React UI [apps/web]

    Watcher->>Store: File Modified / Entity Upserted
    Store->>Lib: Trigger Event (change, quarantine, reload)
    Lib->>App: emit(Event) via Subscription Channel
    App->>UI: wr.EventsEmit(ctx, "ck:event", kind)
    UI->>UI: TanStack Query Cache Invalidation / Re-fetch
```
*Diagram 4: Live event flow from storage changes to UI updates.*

Sources: [docs/ARCHITECTURE.md:28-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L28-L30), [go/internal/library/library.go:38-160](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L38-L160), [go/app/app.go:107-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L107-L138)

---
