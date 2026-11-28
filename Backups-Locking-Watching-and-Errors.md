# Backups, Locking, Watching & Errors

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.prettierignore](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierignore)
- [go/internal/jsonstore/atomic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go)
- [go/internal/jsonstore/backup.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go)
- [go/internal/jsonstore/misc_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go)
- [go/internal/jsonstore/store.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go)
- [go/internal/library/watch_bg_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/watch_bg_test.go)

</details>



## Purpose and Scope
This page details the resilience, concurrency control, filesystem monitoring, and error handling mechanisms implemented in the Go backend ([go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore) and related packages). It covers automated rolling backups via `BackupManager`, instance process locking, real-time filesystem watcher integration for external edits, and robust atomic input/output routines with strict security guards.

---

## 1. Backup Management (`BackupManager`)

The `BackupManager` struct manages rolling ZIP archives of the data directory to ensure data durability without blocking the application runtime [go/internal/jsonstore/backup.go:39-44](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L39-L44).

### Key Options and Structures
- **`BackupOptions`**: Configures `DataDir`, `BackupDir`, retention count (`Keep`, defaulting to `20`), and `Exclude` patterns [go/internal/jsonstore/backup.go:18-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L18-L24).
- **`BackupInfo`**: Describes backup metadata including `Name`, `File` path, `CreatedAt` timestamp, `Reason`, and `Size` [go/internal/jsonstore/backup.go:27-35](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L27-L35).
- **`defaultExclude`**: Skips transient or non-core directories (`backups`, `exports`, `logs`, `imports`, `.quarantine`, `.lock`, `.electron-session`, `.desktop-session`) during archiving [go/internal/jsonstore/backup.go:37](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L37).

### Core Operations
- **`Create(reason)`**: Collects eligible files using `collect()`, streams them into a temporary ZIP archive via `writeZip()`, renames the temporary file atomically into `BackupDir`, prunes old archives exceeding the `Keep` threshold, and returns a `BackupInfo` descriptor [go/internal/jsonstore/backup.go:68-99](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L68-L99).
- **`CreateIfStale(hours, reason)`**: Evaluates the timestamp of the newest backup; if it is older than the specified hour threshold, a new backup is triggered [go/internal/jsonstore/backup.go:145-158](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L145-L158).
- **`Restore(name)`**: Extracts a backup archive into `DataDir` using `zip.OpenReader()`. It includes a built-in zip-slip guard ensuring resolved target paths remain strictly inside the data root before calling `AtomicWriteFile()` [go/internal/jsonstore/backup.go:221-253](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L221-L253).

Title: "BackupManager Lifecycle and Archive Flow"
```mermaid
graph TD
    A["Caller"] -->|Calls Create| B["BackupManager.Create()"]
    B -->|Invokes collect| C["FileSystem scan excluding defaultExclude"]
    C -->|Streams files| D["writeZip()"]
    D -->|Writes temp file| E["Atomic rename to .zip"]
    E -->|Calls prune| F["Remove archives exceeding Keep limit"]
    
    G["Caller"] -->|Calls Restore| H["BackupManager.Restore()"]
    H -->|Opens zip reader| I["zip-slip guard check target filepath.HasPrefix"]
    I -->|Valid target| J["AtomicWriteFile()"]
```
Sources: [go/internal/jsonstore/backup.go:18-253](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go#L18-L253)

---

## 2. Instance Locking (`InstanceLock`)

To prevent data corruption resulting from concurrent write operations across multiple processes accessing the same data directory, Cipherkeep implements process-level instance locking.

### Implementation and Stale Takeover
- **Lock Acquisition**: Attempts to acquire exclusive ownership of the data directory by writing a process identifier (`pid`) to a `.lock` file [go/internal/jsonstore/misc_test.go:63-71](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go#L63-L71).
- **Stale Lock Detection**: If the lock file already exists, the process inspects the stored PID. If the owning process is dead (detected via system process checks) or the lock file contains malformed or unreadable data, the stale lock is automatically cleaned up and acquisition is retried [go/internal/jsonstore/misc_test.go:72-85](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go#L72-L85).

Title: "InstanceLock Acquisition and Stale Takeover Flow"
```mermaid
graph TD
    A["AcquireInstanceLock()"] --> B["Create .lock file exclusively"]
    B -->|Success| C["Return lock handle"]
    B -->|File Exists| D["Read existing .lock file"]
    D -->|Parse PID| E["Check if process is active"]
    E -->|Process Active| F["Return Locked error"]
    E -->|Process Dead or Unreadable| G["Remove stale lock and retry acquisition"]
```
Sources: [go/internal/jsonstore/misc_test.go:63-85](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go#L63-L85)

---

## 3. Filesystem Watcher & Hand Edits

Cipherkeep monitors storage files for external modifications (such as hand edits performed by users in external text editors) using internal event subscription hooks managed by `Store` [go/internal/jsonstore/store.go:37-53](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L53).

### Event Dispatchers
- **`OnReload(fn)`**: Registers a callback invoked when a file is modified externally and successfully reloaded into memory [go/internal/jsonstore/store.go:67-72](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L67-L72).
- **`OnInvalid(fn)`**: Registers a handler for external edits that fail validation, ensuring in-memory state is preserved [go/internal/jsonstore/store.go:74-79](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L74-L79).
- **`OnQuarantine(fn)`**: Registers a callback for unrecoverable corrupt files that are moved aside into a quarantine directory [go/internal/jsonstore/store.go:81-86](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L81-L86).
- **Background Watcher Integration**: Tests verify that background file watching picks up hand-edited markdown notes placed in collection directories and dispatches change events appropriately [go/internal/library/watch_bg_test.go:10-39](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/watch_bg_test.go#L10-L39).

Title: "Store Event Emission and Watcher Flow"
```mermaid
graph TD
    A["Filesystem Event / Hand Edit"] --> B["Watcher detects change"]
    B -->|Read file with ReadFileRetry| C["Parse & Validate Content"]
    C -->|Valid Edit| D["Store.emitReload() -> OnReload handlers"]
    C -->|Invalid Syntax| E["Store.emitInvalid() -> OnInvalid handlers"]
    C -->|Corrupt Data| F["Store.emitQuarantine() -> OnQuarantine handlers"]
```
Sources: [go/internal/jsonstore/store.go:37-113](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L113), [go/internal/library/watch_bg_test.go:10-39](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/watch_bg_test.go#L10-L39)

---

## 4. Error Taxonomy & Atomic I/O

Storage and transactional integrity are enforced through specialized I/O wrappers and structured error definitions in `jsonstore` [go/internal/jsonstore/atomic.go:25-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L25-L88).

### Atomic Writing and Transient Retries
- **`AtomicWriteFile(file, data)`**: Writes data to a randomized temporary file in the target directory, calls `Sync()` to flush buffers to disk, and performs an atomic `Rename()` over the target file, ensuring readers never observe partially written states [go/internal/jsonstore/atomic.go:25-54](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L25-L54).
- **`ReadFileRetry(file)`**: Retries reading files up to 6 times with backoff delays when encountering transient system errors (such as Windows file-sharing violations or temporary process locks) [go/internal/jsonstore/atomic.go:65-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L65-L88).
- **`StableStringify(v)`**: Renders objects as stable, deterministically sorted JSON matching frontend stringification rules for cross-platform data parity [go/internal/jsonstore/atomic.go:93-100](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L93-L100).
- **Path Traversal Protection (`Abs`)**: Validates relative paths against the root data directory, immediately rejecting any paths that attempt directory traversal [go/internal/jsonstore/store.go:116-122](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L116-L122).

Title: "Atomic I/O and Transient Retry Data Flow"
```mermaid
graph TD
    A["AtomicWriteFile()"] --> B["Create random temp file .filename.tmp"]
    B --> C["Write buffer & call f.Sync()"]
    C --> D["Close temp file and atomic os.Rename()"]
    
    E["ReadFileRetry()"] --> F["os.ReadFile()"]
    F -->|Success| G["Return bytes"]
    F -->|Transient Error EBUSY/Sharing Violation| H["Sleep with backoff & retry up to 6 times"]
    H --> F
```
Sources: [go/internal/jsonstore/atomic.go:25-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L25-L88), [go/internal/jsonstore/store.go:116-122](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L116-L122)

---
