# Backups, Locking & Errors

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/backup.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/backup.ts)
- [packages/jsonstore/src/errors.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/errors.ts)
- [packages/jsonstore/src/lock.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/lock.ts)

</details>



## Purpose and Scope
This page details the resilience, concurrency control, and error handling mechanisms provided by the `@cipherkeep/jsonstore` package. It covers automated rolling backups and retention via `BackupManager`, single-instance process protection via `InstanceLock`, and the structured error taxonomy defined by `JsonStoreError` and helper functions.

---

## 1. Backup Management (`BackupManager`)

The `BackupManager` class manages rolling ZIP archives of the data directory to ensure data durability without blocking the main event loop [packages/jsonstore/src/backup.ts:35-36]. 

### Key Options and Structures
- **`BackupOptions`**: Configures `dataDir`, `backupDir`, retention count (`keep`), and paths to `exclude` [packages/jsonstore/src/backup.ts:9-15].
- **`BackupInfo`**: Describes backup metadata including `name`, `file` path, `createdAt` timestamp, `reason`, and file `size` [packages/jsonstore/src/backup.ts:17-23].
- **`DEFAULT_EXCLUDE`**: Skips transient or non-core directories such as `backups`, `exports`, `logs`, `imports`, `.quarantine`, `.lock`, and `.electron-session` during archiving [packages/jsonstore/src/backup.ts:25-33].

### Core Operations
- **`create(reason)`**: Collects eligible files via `collect()`, streams them into a temporary ZIP archive using `yazl` and Node streams (`pipeline`), renames the temporary file atomically into `backupDir`, and prunes old archives exceeding the `keep` threshold [packages/jsonstore/src/backup.ts:49-72].
- **`createIfStale(hours, reason)`**: Checks the creation date of the most recent backup; if it is older than the specified threshold (default `6` hours) or missing, a new backup is triggered [packages/jsonstore/src/backup.ts:74-79].
- **`restore(name)`**: Extracts a backup archive using `AdmZip`. It includes a built-in zip-slip security guard ensuring resolved target paths remain within `dataDir` before calling `atomicWriteFile()` [packages/jsonstore/src/backup.ts:102-112].

Title: "BackupManager Lifecycle and Archive Flow"
```mermaid
graph TD
    A["Caller"] -->|Calls create(reason)| B["BackupManager.create()"]
    B -->|Invokes collect()| C["FileSystem scan (excludes DEFAULT_EXCLUDE)"]
    C -->|Streams files| D["yazl.ZipFile()"]
    D -->|Writes via pipeline| E["Atomic rename from .tmp to .zip"]
    E -->|Calls prune()| F["Remove files exceeding keep limit"]
    
    G["Caller"] -->|Calls restore(name)| H["BackupManager.restore()"]
    H -->|Extracts via AdmZip| I["Zip-slip guard check (target startsWith dataDir)"]
    I -->|Writes entry| J["atomicWriteFile()"]
```
Sources: `packages/jsonstore/src/backup.ts:9-140`

---

## 2. Single-Instance Enforcement (`InstanceLock`)

To prevent data corruption resulting from concurrent write operations across multiple processes accessing the same data directory, Cipherkeep enforces a strict single-instance locking mechanism [packages/jsonstore/src/lock.ts:18].

### Implementation Details
- **`acquireInstanceLock(dir)`**: Creates a `.lock` file inside the target directory containing the current process ID (`process.pid`) and start timestamp [packages/jsonstore/src/lock.ts:19-22].
- **Exclusive Creation (`wx` flag)**: Attempts to create the lock file using `{ flag: 'wx' }` [packages/jsonstore/src/lock.ts:25]. If the file already exists (`EEXIST`), the lock file is inspected [packages/jsonstore/src/lock.ts:27-31].
- **Stale Lock Detection**: Reads the PID stored in the lock file and checks if the process is still alive using `alive(pid)` (which invokes `process.kill(pid, 0)`) [packages/jsonstore/src/lock.ts:9-15, 31-35]. If the process is dead or the lock file is unreadable/malformed, the stale lock is removed and acquisition is retried [packages/jsonstore/src/lock.ts:32-38]. If an active process holds the lock, a `JsonStoreError` with code `LOCKED` is thrown [packages/jsonstore/src/lock.ts:36].

Title: "InstanceLock Acquisition and Stale Takeover Flow"
```mermaid
graph TD
    A["acquireInstanceLock(dir)"] --> B["fs.writeFile(.lock, pid, {flag: 'wx'})"]
    B -->|Success| C["Return InstanceLock object with release()"]
    B -->|Throws EEXIST| D["Read existing .lock file"]
    D -->|Parse PID| E["alive(pid) check via process.kill(pid, 0)"]
    E -->|Process Active| F["Throw JsonStoreError(LOCKED)"]
    E -->|Process Dead / Unreadable| G["fs.rm(.lock) and retry acquisition"]
```
Sources: `packages/jsonstore/src/lock.ts:1-42`

---

## 3. Error Taxonomy (`JsonStoreError`)

All storage-related errors in `@cipherkeep/jsonstore` are surfaced through a standardized error class [packages/jsonstore/src/errors.ts:1].

### `JsonStoreError` Structure
- **`message`**: Human-readable description of the failure [packages/jsonstore/src/errors.ts:3].
- **`code`**: Machine-readable error code (e.g., `LOCKED`, or other storage fault identifiers) [packages/jsonstore/src/errors.ts:4].
- **`file`**: Optional file path associated with the error [packages/jsonstore/src/errors.ts:5].
- **`line`**: Optional 1-based line number for parsing failures [packages/jsonstore/src/errors.ts:6].

### Parsing Helpers
- **`jsonErrorLine(text, err)`**: Extracts a best-effort 1-based line number when a `JSON.parse` operation fails, parsing either explicit line references or character offsets from the error message [packages/jsonstore/src/errors.ts:13-21].

Title: "Error Taxonomy and Parsing Diagnostics"
```mermaid
graph TD
    A["JSON.parse() or I/O failure"] --> B["jsonErrorLine(text, err)"]
    B -->|Extracts line/position regex| C["Compute 1-based line number"]
    C --> D["Construct JsonStoreError(message, code, file, line)"]
    D --> E["Surface error to repository layer"]
```
Sources: `packages/jsonstore/src/errors.ts:1-21`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
