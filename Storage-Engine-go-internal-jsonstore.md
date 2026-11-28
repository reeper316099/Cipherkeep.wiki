# Storage Engine (go/internal/jsonstore)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.prettierignore](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierignore)
- [go/internal/jsonstore/atomic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go)
- [go/internal/jsonstore/backup.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go)
- [go/internal/jsonstore/misc_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go)
- [go/internal/jsonstore/store.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go)

</details>



## Purpose and Scope

The [go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore) package is a Go-based JSON and Markdown storage engine designed for local-first desktop applications. It provides atomic file operations, keyed per-file mutex locking, versioned JSON serialization with automatic schema migrations, background backups, file system watching, and transparent encryption at rest.

This page serves as a high-level overview of the storage engine architecture. For implementation specifics, refer to the child pages:
- [Store, Files & Atomic I/O](Store-Files-and-Atomic-I-O) — store.go and atomic.go: validated versioned JSON files, keyed mutexes, transactions/rollback, stable serialization, retrying reads, durability guarantees, quarantine and restore of corrupt files.
- [Codecs & Encryption at Rest](Codecs-and-Encryption-at-Rest) — codec.go: plain vs AES-256-GCM codecs, CKENC1B file layout, codec holder, recoding the library, compat tests against Node-era fixtures.
- [Backups, Locking, Watching & Errors](Backups-Locking-Watching-and-Errors) — backup.go retention and CreateIfStale, instance lock (lock_unix/lock_windows), filesystem watcher for hand edits, error taxonomy in errors.go and apperr.

---

## Storage Engine Architecture

The storage engine coordinates access to data directories, versioned JSON files, concurrency control primitives, encryption codecs, and automated backups. The central orchestrator is `Store`, which manages typed `JsonFile` handles and integrates with `BackupManager` and `CodecHolder` [go/internal/jsonstore/store.go:37-53](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L53).

```mermaid
graph TD
  subgraph JsonStoreEngine["go/internal/jsonstore Package"]
    S["Store (go/internal/jsonstore/store.go)"] --> JF["JsonFile[T]"]
    S --> KM["KeyedMutex"]
    S --> BM["BackupManager (go/internal/jsonstore/backup.go)"]
    S --> CH["CodecHolder"]
    JF --> AW["AtomicWriteFile / StableStringify (go/internal/jsonstore/atomic.go)"]
    BM --> ZW["writeZip / Restore (go/internal/jsonstore/backup.go)"]
  end
```
*Sources: [go/internal/jsonstore/store.go:37-53](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L53), [go/internal/jsonstore/backup.go:40-57](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L40-L57), [go/internal/jsonstore/atomic.go:23-63](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L63)*

---

## Concurrency & Data Flow

To ensure safe concurrent access from repositories and background routines, the storage engine serializes operations per file path using `KeyedMutex` and performs safe atomic updates via temporary files and renames (`AtomicWriteFile`) [go/internal/jsonstore/store.go:124-125](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L124-L125), [go/internal/jsonstore/atomic.go:23-54](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L54).

```mermaid
graph TD
  Caller["Repository / Caller"] -->|Store.Lock| KM["KeyedMutex (go/internal/jsonstore/store.go)"]
  KM -->|Acquire File Lock| JF["JsonFile[T] (go/internal/jsonstore/store.go)"]
  JF -->|StableStringify & AtomicWriteFile| AW["atomic.go"]
  AW -->|fsync & rename| FS["File System"]
  FS -->|ReadFileRetry| JF
```
*Sources: [go/internal/jsonstore/store.go:124-125](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L124-L125), [go/internal/jsonstore/atomic.go:23-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L88)*

---

## Component Overview

### 2.1 Store, Files & Atomic I/O
`Store` manages the data directory root, enforcing path safety (`Abs`), memory locking, and file handle tracking. `JsonFile[T]` wraps versioned JSON data structures with support for automatic schema migrations, validation hooks, immutable snapshots, and external reload handling [go/internal/jsonstore/store.go:37-247](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L247). Low-level atomic primitives guarantee durability via temporary files, `fsync`, and atomic renames, accompanied by robust retry logic for busy files (`ReadFileRetry`) [go/internal/jsonstore/atomic.go:23-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L88).
- For details, see [Store, Files & Atomic I/O](Store-Files-and-Atomic-I-O).

### 2.2 Codecs & Encryption at Rest
Data security is handled through a pluggable codec architecture managed by `CodecHolder`. The engine supports plain-text codecs as well as authenticated encryption codecs (`CKENC1B` layout with AES-256-GCM), handling runtime decryption, validation errors, and library-wide recoding (`RewriteAll`, `RewritePlaintext`) [go/internal/jsonstore/store.go:143-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L143-L194).
- For details, see [Codecs & Encryption at Rest](Codecs-and-Encryption-at-Rest).

### 2.3 Backups, Locking, Watching & Errors
Operational safety features protect the data store from concurrent multi-process access and data loss. `BackupManager` handles rolling zip backup creation, retention pruning, stale backup checks (`CreateIfStale`), and safe zip extraction with zip-slip guards [go/internal/jsonstore/backup.go:40-253](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L40-L253). Single-instance execution is enforced via `AcquireInstanceLock`, and file changes on disk are monitored via file system watchers [go/internal/jsonstore/misc_test.go:63-85](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go#L63-L85).
- For details, see [Backups, Locking, Watching & Errors](Backups-Locking-Watching-and-Errors).

*Sources: [go/internal/jsonstore/store.go:37-247](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L247), [go/internal/jsonstore/backup.go:40-253](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L40-L253), [go/internal/jsonstore/atomic.go:23-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L88), [go/internal/jsonstore/misc_test.go:63-85](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go#L63-L85)*

---
