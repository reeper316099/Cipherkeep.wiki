# JsonStore and JsonFile

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts)
- [packages/jsonstore/test/store.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts)
- [packages/server/src/encryption.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/encryption.ts)
- [packages/server/test/api.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts)

</details>



The `@cipherkeep/jsonstore` package provides a robust, thread-safe, and crash-resilient JSON document storage engine designed for local-first applications. This page details the core abstractions `JsonStore` and `JsonFile`, covering their lifecycles, concurrency control via keyed mutexes, multi-file transactions with automatic rollback, schema versioning and migrations, external file watching, and quarantine recovery.

Sources: `[packages/jsonstore/src/store.ts:1-198](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L1-L198)`

## Core Architecture and Store Lifecycle

`JsonStore` acts as the primary registry and manager for file handles (`JsonFile` instances) within a designated root directory (`dir`). It maintains security boundaries by validating paths against directory traversal attacks and coordinates access using a `KeyedMutex` instance.

```mermaid
graph TD
  sub5 ["Natural Language Space"]
  sub6 ["Code Entity Space"]

  sub5_1 ["Storage Engine Container"] --> sub6_1 ["JsonStore"]
  sub5_2 ["Path Security Guard"] --> sub6_2 ["JsonStore.abs(rel)"]
  sub5_3 ["File Handle Registry"] --> sub6_3 ["JsonStore.open(rel, opts)"]
  sub5_4 ["Concurrent Mutex Coordinator"] --> sub6_4 ["KeyedMutex"]
  sub5_5 ["Atomic Multi-File Operation"] --> sub6_5 ["JsonStore.transaction(files, fn)"]

  sub6_1 --> sub6_3
  sub6_1 --> sub6_4
  sub6_2 --> sub6_1
  sub6_3 --> sub6_5
```
*Diagram 1: Mapping storage management concepts to `JsonStore` methods and classes.*

`JsonStore` manages the opening, caching, and closing of file handles. The `open<T>()` method checks if a file handle already exists in the internal `files` map; if not, it instantiates a `JsonFile<T>`, loads its contents from disk, registers it, and returns it [packages/jsonstore/src/store.ts:76-83](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L76-L83). Path traversal attempts are intercepted by `abs()`, which throws a `JsonStoreError` if a path escapes the data directory [packages/jsonstore/src/store.ts:68-74](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L68-L74).

Sources: `[packages/jsonstore/src/store.ts:42-87](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L42-L87)`

## File Loading, Validation, and Schema Migrations

The `JsonFile<T>` class manages the in-memory representation (`data`), raw text, and hash tracking for a specific relative file path. When `load()` is executed, it reads the file from disk, decodes it using the store's `CodecHolder`, validates its schema version, and applies migrations sequentially if necessary.

```mermaid
graph TD
  sub1 ["Read Raw File"] --> sub2 ["Decode via CodecHolder"]
  sub2 --> sub3 {"File Exists?"}
  sub3 -- No --> sub4 ["Initialize Defaults"]
  sub3 -- Yes --> sub5 {"Check schemaVersion"}
  sub5 -- "Newer Version" --> sub6 ["Throw VERSION_TOO_NEW"]
  sub5 -- "Older Version" --> sub7 ["Run Sequential Migrations"]
  sub5 -- "Matching Version" --> sub8 ["Parse & Validate via Zod Validator"]
  sub7 --> sub8
  sub4 --> sub9 ["Set State & Hash"]
  sub8 --> sub9
  sub8 -- "Validation Fails" --> sub10 ["Trigger Quarantine or Backup Restore"]
```
*Diagram 2: Data flow and decision tree during `JsonFile.load()`.*

When a file contains a `schemaVersion` lower than the current options version, registered migration functions in `opts.migrations` are executed in order to upgrade the structure [packages/jsonstore/test/store.test.ts:57-72](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L57-L72). If a file's schema version is newer than expected, `JsonFile` throws a `VERSION_TOO_NEW` error to prevent data clobbering [packages/jsonstore/test/store.test.ts:74-80](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L74-L80). If parsing or validation fails due to corruption, `JsonFile` attempts recovery via backup restoration or moves the corrupt file to a quarantine directory, falling back to defaults if no recovery path exists [packages/jsonstore/test/store.test.ts:82-105](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L82-L105).

Sources: `[packages/jsonstore/src/store.ts:157-198]`, `[packages/jsonstore/test/store.test.ts:57-105](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L57-L105)`

## Concurrency Control and Keyed Mutexes

To safely handle asynchronous operations and parallel file updates without global locks, `JsonStore` exposes a `KeyedMutex` property (`store.mutex`) [packages/jsonstore/src/store.ts:43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L43). Every read, write, and rewrite operation targeting a specific file handle acquires a lock scoped strictly to that file's relative path (`rel`), allowing concurrent input/output across distinct shards while serializing modifications to the same file [packages/jsonstore/src/store.ts:65, 133](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L65).

Sources: `[packages/jsonstore/src/store.ts:43, 64-66, 133](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L43)`

## Transactions with Automatic Rollback

`JsonStore.transaction()` provides atomic multi-file execution semantics. When moving items between shard files or performing complex cross-document updates, developers provide an array of `JsonFile` instances and a mutation callback `fn` [packages/jsonstore/src/store.ts:127-130](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L127-L130).

1. **Mutex Acquisition**: The transaction sorts the target files by their relative paths and recursively locks their respective mutexes to prevent deadlocks and race conditions [packages/jsonstore/src/store.ts:131-133](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L131-L133).
2. **Drafting & Validation**: Deep clones of the data (`drafts`) are passed to the mutation function and subsequently checked against validators [packages/jsonstore/src/store.ts:134-136](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L134-L136).
3. **Execution & Rollback**: Files are written sequentially via `writeLocked()` [packages/jsonstore/src/store.ts:139-142](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L139-L142). If any write or validation fails partway through, the transaction catches the error, iterates through previously written files in reverse order, restores their previous text state on disk and in memory via `atomicWriteFile()` and `setState()`, and rethrows the original error [packages/jsonstore/src/store.ts:143-151](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L143-L151).

Sources: `[packages/jsonstore/src/store.ts:127-154]`, `[packages/jsonstore/test/store.test.ts:139-165](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L139-L165)`

## File Watching and External Synchronization

`JsonStore` integrates with `chokidar` to monitor the data directory for external modifications [packages/jsonstore/src/store.ts:94-101](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L94-L101). 
* **External Edits (`reload`)**: When a registered file is altered externally on disk, the watcher triggers `reloadExternal()`, updating in-memory state and emitting a `reload` event [packages/jsonstore/src/store.ts:35, 102-106](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L35) [packages/jsonstore/test/store.test.ts:110-118](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L110-L118).
* **Invalid External Edits (`invalid`)**: If an external edit introduces invalid JSON or fails validation, the store preserves the safe in-memory state and emits an `invalid` event containing line number diagnostics [packages/jsonstore/src/store.ts:36-37](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L36-L37) [packages/jsonstore/test/store.test.ts:119-125](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L119-L125).
* **Self-Write Filtering**: Changes originating from internal operations update `lastHash`, ensuring the store does not treat its own atomic writes as external changes [packages/jsonstore/test/store.test.ts:127-137](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L127-L137).

Sources: `[packages/jsonstore/src/store.ts:94-116]`, `[packages/jsonstore/test/store.test.ts:110-137](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L110-L137)`

## Quarantine Recovery

When `JsonFile` encounters unrecoverable structural corruption and lacks a clean structural parse, it interacts with the configured `BackupManager` to restore the most recent valid backup. If restoration succeeds or fails, a `quarantine` event is emitted detailing the affected file, the path of the moved corrupt file inside the `.quarantine` directory, and restoration status flags [packages/jsonstore/src/store.ts:38-40, 186-198](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L38-L40) [packages/jsonstore/test/store.test.ts:82-100](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L82-L100).

Sources: `[packages/jsonstore/src/store.ts:38-40, 186-198]`, `[packages/jsonstore/test/store.test.ts:82-100](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L82-L100)`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
