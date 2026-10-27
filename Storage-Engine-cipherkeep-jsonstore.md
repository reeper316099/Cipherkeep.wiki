# Storage Engine (@cipherkeep/jsonstore)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/package.json)
- [packages/jsonstore/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts)
- [packages/server/src/activity.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts)
- [packages/server/src/config-files.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts)
- [packages/server/src/context.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts)

</details>



## Purpose and Scope

The `@cipherkeep/jsonstore` package is a standalone, robust JSON storage engine designed for local-first applications `[packages/jsonstore/package.json:1-4]`. It provides atomic file operations, keyed per-file mutex locking, transaction rollbacks, automated backups, schema versioning with migrations, file system watching, and transparent encryption at rest. 

This page serves as a high-level overview of the storage engine architecture. For implementation specifics, refer to the child pages:
- [JsonStore and JsonFile](JsonStore-and-JsonFile)
- [Atomic File Primitives](Atomic-File-Primitives)
- [Codecs & Encryption at Rest](Codecs-and-Encryption-at-Rest)
- [Backups, Locking & Errors](Backups-Locking-and-Errors)

---

## Storage Engine Architecture

The storage engine exposes its core components via its root entry point `[packages/jsonstore/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts#L1-L7)`. The central orchestrator is `JsonStore`, which coordinates access to individual JSON files (`JsonFile`), concurrent operation queues (`KeyedMutex`), backup scheduling (`BackupManager`), single-instance locks (`InstanceLock`), and encryption codecs (`CodecHolder`).

```mermaid
graph TD
  subgraph JsonStoreEngine ["@cipherkeep/jsonstore Package"]
    JS["JsonStore (packages/jsonstore/src/store.ts)"] --> JF["JsonFile"]
    JS --> KM["KeyedMutex (packages/jsonstore/src/mutex.ts)"]
    JS --> BM["BackupManager (packages/jsonstore/src/backup.ts)"]
    JS --> CH["CodecHolder (packages/jsonstore/src/codec.ts)"]
    JS --> LK["InstanceLock (packages/jsonstore/src/lock.ts)"]
    JF --> AP["Atomic Primitives (packages/jsonstore/src/atomic.ts)"]
    JS --> ER["Error Taxonomy (packages/jsonstore/src/errors.ts)"]
  end
  subgraph Consumer ["Consumers e.g. @cipherkeep/server"]
    CC["createContext (packages/server/src/context.ts)"] --> JS
  end
```
*Sources: [packages/jsonstore/package.json:1-22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/package.json#L1-L22), [packages/jsonstore/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts#L1-L7), [packages/server/src/context.ts:54-150](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L54-L150)*

---

## Component Overview

### 2.1 JsonStore and JsonFile
`JsonStore` manages the root data directory, opening typed configuration and document stores via `JsonFile` wrappers. It provides keyed mutex locking to prevent concurrent write corruption, transactional updates with rollback support, automated schema migrations, file watching (`chokidar`), and quarantine recovery for malformed files.
- For details, see [JsonStore and JsonFile](JsonStore-and-JsonFile).

### 2.2 Atomic File Primitives
To guarantee durability and prevent partial writes or disk corruption, the engine implements low-level atomic primitives. This includes deterministic JSON serialization via `stableStringify`, resilient read operations with retry logic (`readFileRetry`), and safe write strategies (`atomicWriteFile` / `atomicWriteJson`) that write to temporary files before performing atomic renames.
- For details, see [Atomic File Primitives](Atomic-File-Primitives).

### 2.3 Codecs & Encryption at Rest
Data security is handled through a pluggable codec architecture managed by `CodecHolder`. The engine supports plain-text codecs as well as authenticated encryption codecs (`aes-256-gcm`). It handles runtime decryption, validation errors (`EncryptionError`), and library-wide recoding or normalization when vault keys change.
- For details, see [Codecs & Encryption at Rest](Codecs-and-Encryption-at-Rest).

### 2.4 Backups, Locking & Errors
Operational safety features protect the data store from concurrent corruption and data loss. `BackupManager` handles retention policies and stale checks, `InstanceLock` enforces single-instance execution per data directory using OS file locking, and a structured error taxonomy handles storage-specific failure modes.
- For details, see [Backups, Locking & Errors](Backups-Locking-and-Errors).

*Sources: [packages/jsonstore/package.json:1-22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/package.json#L1-L22), [packages/jsonstore/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts#L1-L7), [packages/server/src/context.ts:54-150](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L54-L150) *

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
