# System Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md)
- [packages/jsonstore/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts)
- [packages/server/src/activity.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts)
- [packages/server/src/config-files.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts)
- [packages/server/src/context.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts)

</details>



The purpose of this page is to detail the system architecture of Cipherkeep, explaining how the web, desktop, server, shared, and jsonstore components fit together. It maps out the request and data flow through the application and references internal structures described in `docs/ARCHITECTURE.md` and `docs/DATA_FORMAT.md`.

## Overview of Components and Monorepo Layout

Cipherkeep is structured as a monorepo consisting of a desktop wrapper, a local web UI, a backend API server, a standalone storage package, and shared domain logic/types.

```
Title: "Cipherkeep Monorepo Component Architecture"
graph TD
    subgraph "apps/desktop"
        Electron[Electron Main & Preload Process]
    end

    subgraph "apps/web"
        React[React + Vite Frontend UI]
    end

    subgraph "packages/server"
        Fastify[Fastify API Server]
    end

    subgraph "packages/jsonstore"
        JsonStore[JsonStore Storage Engine]
    end

    subgraph "packages/shared"
        Shared[Zod Schemas & Domain Logic]
    end

    Electron -->|Spawns & Bridges| Fastify
    React -->|HTTP / Bearer Token| Fastify
    Fastify -->|Uses Storage Engine| JsonStore
    Fastify -->|Validates via| Shared
    React -->|Uses Models & Types| Shared
    JsonStore -->|Applies Codecs| FileSystem[(File System Data Dir)]
```

- **`apps/desktop`**: Electron shell managing application windows, native menus, security policies, and application packaging [docs/ARCHITECTURE.md:4](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L4).
- **`apps/web`**: React and Vite single-page application served locally by the backend server [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L5).
- **`packages/server`**: Fastify backend running on an ephemeral loopback port (`127.0.0.1`), containing entity repositories, search engines, import/export pipelines, study logic, and vault state handling [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L6).
- **`packages/jsonstore`**: A reusable storage library that provides atomic I/O, file watching, schema migrations, backup management, single-instance file locking, and codecs for encryption at rest [docs/ARCHITECTURE.md:7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L7).
- **`packages/shared`**: Pure domain logic, Zod validation models, study engine algorithms, and shared constants [docs/ARCHITECTURE.md:8](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L8).

Sources: [docs/ARCHITECTURE.md:3-11](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L3-L11), [packages/jsonstore/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts#L1-L7)

---

## Process Model & Server Lifecycle

The Electron main process initializes the backend by calling `startServer` from `packages/server` on an ephemeral loopback port (`127.0.0.1`) with a per-launch cryptographically secure bearer token [docs/ARCHITECTURE.md:15-16](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L15-L16). It opens a sandboxed window loading the UI from this local server [docs/ARCHITECTURE.md:16-17](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L16-L17).

The Fastify server maintains a single listening socket that switches between two runtime app states:
1. **Open App**: Full API access when the library is unlocked.
2. **Locked App**: Active when an encrypted library lacks a key. It serves the UI shell, `/vault/unlock`, and responds with HTTP status `423 Locked` for all other entity endpoints [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L18-L21).

```
Title: "Cipherkeep Server Context Bootstrap and Vault State Flow"
sequenceDiagram
    participant Electron as Electron Main
    participant Server as Fastify Server
    participant Context as createContext()
    participant Store as JsonStore

    Electron->>Server: startServer(dataDir)
    Server->>Context: Check vault.json / Check Encryption
    alt Library is Encrypted & Locked
        Context-->>Server: Return Locked App State
        Server-->>Electron: Serve UI & /vault/unlock (Other routes return 423)
    else Library is Open or Unlocked
        Server->>Context: createContext({ dataDir, codec })
        Context->>Store: Initialize JsonStore & Repositories
        Context-->>Server: Return Full App Context
        Server-->>Electron: Serve Full API & Web App
    end
```

The server context is bootstrapped via `createContext` [packages/server/src/context.ts:54](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L54), which configures the storage directory, enforces single-instance locking via `acquireInstanceLock`, loads configuration files like settings, categories, and skills, initializes repository instances, and sets up search and link indexing.

Sources: [packages/server/src/context.ts:54-150](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L54-L150), [docs/ARCHITECTURE.md:13-22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L13-L22)

---

## Data Flow & Request Lifecycle

When a user interacts with the web UI, requests flow from the React components through the API client (`lib/api.ts`) using the per-launch bearer token into the Fastify server routes.

```
Title: "Request and Data Flow Architecture"
graph LR
    subgraph "UI Layer (apps/web)"
        ReactComp[React Components / Zustand / TanStack Query]
        ApiClient[API Client apps/web/lib/api.ts]
    end

    subgraph "API Layer (packages/server)"
        FastifyRoutes[Fastify Route Handlers]
        RepoLayer[Repo Layer JsonRepo / NoteRepo]
    end

    subgraph "Storage Layer (packages/jsonstore)"
        StoreEngine[JsonStore & Codecs]
        Disk[(OS File System)]
    end

    ReactComp -->|Action/Query| ApiClient
    ApiClient -->|HTTP + Bearer Token| FastifyRoutes
    FastifyRoutes -->|Read/Write Entity| RepoLayer
    RepoLayer -->|Storage Command| StoreEngine
    StoreEngine -->|Atomic Write / Read| Disk
```

1. **Client Request**: `apps/web` issues an HTTP request via `lib/api.ts` attaching the bearer token.
2. **Route Handling**: Fastify handles the endpoint, validating payloads against shared Zod schemas from `@cipherkeep/shared`.
3. **Repository Execution**: The request passes to the relevant repository (`JsonRepo` or `NoteRepo`), which manages entities in memory and interacts with `JsonStore`.
4. **Storage & Codecs**: `JsonStore` acquires a keyed mutex lock for the target file, applies encryption/decryption via `CodecHolder`, performs atomic writes with `fsync`, and flushes updates to disk [docs/ARCHITECTURE.md:25-31](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L25-L31).

Sources: [docs/ARCHITECTURE.md:23-38](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L23-L38), [packages/jsonstore/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts#L1-L7)

---

## Storage & Repository Subsystem

The storage engine (`@cipherkeep/jsonstore`) coordinates file access, ensuring safe concurrent updates, recovery, and backup management.

```
Title: "Storage and Repository Class Hierarchy"
classDiagram
    class JsonStore {
        +string dataDir
        +BackupManager backups
        +CodecHolder codec
        +open<T>() JsonFile<T>
        +watch()
    }
    class JsonFile {
        +string relPath
        +read()
        +write(data)
    }
    class Repo {
        <<interface>>
        +init()
        +reloadAll()
    }
    class JsonRepo {
        +string collection
        +list()
        +get(id)
        +upsert(entity)
    }
    class NoteRepo {
        +string dataDir
        +listNotes()
        +readNote(id)
    }

    JsonStore --> JsonFile : manages
    Repo <|-- JsonRepo : implements
    Repo <|-- NoteRepo : implements
    JsonRepo --> JsonStore : uses
    NoteRepo --> CodecHolder : encrypts notes in _enc/
```

- **`JsonStore`**: Manages collection shards, configuration json files, and coordinates with `BackupManager` and `CodecHolder` [packages/server/src/context.ts:66-67](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L66-L67).
- **`JsonFile`**: Represents a validated, versioned JSON shard on disk with integrated schema version checks and automatic backups prior to migrations [docs/DATA_FORMAT.md:29-37](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L29-L37).
- **`Repo` / `JsonRepo` / `NoteRepo`**: Abstract and concrete repository implementations that maintain entity caches in memory, emit change events (`upsert`, `remove`, `rebuild`), and synchronize with index structures like `SearchIndex` (MiniSearch) and `LinkIndex` [packages/server/src/context.ts:103-118](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L103-L118).

Sources: [packages/server/src/context.ts:103-145](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L103-L145), [docs/ARCHITECTURE.md:25-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L25-L32), [docs/DATA_FORMAT.md:29-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L29-L59)

---

## Activity Logging and Configuration Data Files

The server maintains append-only logs and system configuration files inside the data directory (`dataDir`). 

- **Activity Log (`ActivityLog`)**: Records append-only monthly JSONL events under `activity/<yyyy-mm>.jsonl`. Events track entity creation, updates, deletions, study sessions, and imports containing IDs and timestamps, but **never raw note contents** [packages/server/src/activity.ts:12-14](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L12-L14).
- **Configuration Files**: Settings (`config/settings.json`), categories (`config/categories.json`), skills (`config/skills.json`), and templates (`config/templates/<coll>.json`) are managed as validated JSON files via `store.open()` [packages/server/src/context.ts:86-101](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L86-L101), [docs/DATA_FORMAT.md:10-13](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L10-L13).

```
Title: "ActivityLog Append-Only Flow"
sequenceDiagram
    participant Service as App Service
    participant Activity as ActivityLog
    participant Mutex as JsonStore.mutex
    participant FileSystem as File System (activity/YYYY-MM.jsonl)

    Service->>Activity: record({ type: 'create', collection, id })
    Activity->>Mutex: run("activity/YYYY-MM.jsonl", ...)
    Mutex->>FileSystem: fs.appendFile(encodedJSONLine)
    FileSystem-->>Activity: Append Complete
    Activity-->>Service: Resolved
```

Sources: [packages/server/src/activity.ts:1-63](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L1-L63), [packages/server/src/context.ts:86-101](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L86-L101), [docs/DATA_FORMAT.md:10-23](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L10-L23)

---

## Sources

- [docs/ARCHITECTURE.md:1-48](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L1-L48)
- [docs/DATA_FORMAT.md:1-64](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L1-L64)
- [packages/jsonstore/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts#L1-L7)
- [packages/server/src/activity.ts:1-63](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L1-L63)
- [packages/server/src/config-files.ts:1-108](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts#L1-L108)
- [packages/server/src/context.ts:1-150](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L1-L150)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
