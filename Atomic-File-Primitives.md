# Atomic File Primitives

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/atomic.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts)

</details>



## Purpose and Scope

This page details the implementation and durability guarantees of the low-level file primitives provided by `@cipherkeep/jsonstore` in `packages/jsonstore/src/atomic.ts`. Cipherkeep is an offline, local-first application that writes user data directly to the local filesystem. To protect against data corruption, partial writes, concurrent access collisions, and operating system-specific file-locking quirks (particularly on Windows), the storage layer relies on deterministic serialization, resilient read retries, and atomic write-rename-sync cycles.

Sources: [packages/jsonstore/src/atomic.ts:1-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L1-L59)

---

## Stable JSON Serialization (`stableStringify`)

To avoid unnecessary diff noise, ensure deterministic hashing, and maintain consistent file states, JSON serialization must be structurally stable. The `stableStringify` function ensures that object keys are sorted recursively prior to serialization.

### Implementation Details

The function `stableStringify(value: unknown)` accepts any arbitrary JavaScript value and transforms it using a recursive inner helper function `sort(v)`:
- If `v` is an `Array`, it maps over the elements and recursively sorts each item [packages/jsonstore/src/atomic.ts:7-8](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L7-L8).
- If `v` is a non-null `object`, it extracts its entries via `Object.entries()`, sorts them alphabetically by key (`[a], [b] => a < b ? -1 : a > b ? 1 : 0`), and maps the values recursively to build a new sorted object via `Object.fromEntries()` [packages/jsonstore/src/atomic.ts:9-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L9-L15).
- Primitive values are returned as-is [packages/jsonstore/src/atomic.ts:16](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L16).

Finally, the sorted structure is passed to `JSON.stringify` with a 2-space indentation and terminated with a trailing newline character (`\n`) [packages/jsonstore/src/atomic.ts:18](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L18).

Sources: [packages/jsonstore/src/atomic.ts:5-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L5-L19)

---

## Resilient File Reading (`readFileRetry`)

File system watchers or background sync routines in local-first apps can attempt to read a file precisely as another process or thread is finishing a write operation. On Windows operating systems, this frequently surfaces as transient resource lock errors such as `EBUSY`, `EPERM`, or `EACCES`. A naive read implementation would fail immediately, causing missed file updates or crashes.

### Implementation Details

The `readFileRetry(file, tries = 6, delayMs = 50)` function implements an iterative retry loop [packages/jsonstore/src/atomic.ts:25-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L25-L35):
1. Attempts to read the file target using `fs.readFile(file)` [packages/jsonstore/src/atomic.ts:28](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L28).
2. If an error occurs, it inspects the `.code` property of the exception [packages/jsonstore/src/atomic.ts:30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L30).
3. If the error code is one of `EBUSY`, `EPERM`, or `EACCES`, and the attempt count has not exceeded `tries` (default 6), it waits for `delayMs * i` milliseconds using a `setTimeout` promise before retrying [packages/jsonstore/src/atomic.ts:31-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L31-L32).
4. If a non-transient error occurs or the maximum retry limit is exhausted, the error is rethrown [packages/jsonstore/src/atomic.ts:31](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L31).

Sources: [packages/jsonstore/src/atomic.ts:21-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L21-L35)

---

## Atomic Writing and Durability (`atomicWriteFile` & `atomicWriteJson`)

Directly writing to a target configuration or data file risks leaving the file in a truncated or corrupted state if the application crashes, loses power, or is terminated mid-write. Cipherkeep uses an atomic write pattern consisting of a temporary file creation, explicit disk synchronization, and an atomic file system rename.

### Implementation Details

The `atomicWriteFile(file: string, data: string | Uint8Array)` function operates through the following sequence [packages/jsonstore/src/atomic.ts:37-55](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L37-L55):
1. **Directory Resolution**: Ensures the target directory exists via `fs.mkdir(dir, { recursive: true })` [packages/jsonstore/src/atomic.ts:39-40](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L39-L40).
2. **Temporary File Generation**: Creates a uniquely named temporary file inside the target directory using random bytes: `.${path.basename(file)}.${randomBytes(6).toString('hex')}.tmp` [packages/jsonstore/src/atomic.ts:41](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L41).
3. **Writing and Syncing**: Opens the temporary file handle (`fs.open`), writes the data payload, and invokes `handle.sync()` to force flush data buffers from OS memory to physical persistent storage (`fsync`) [packages/jsonstore/src/atomic.ts:42-48](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L42-L48).
4. **Atomic Rename**: Uses `fs.rename(tmp, file)` to atomically replace the target file with the temporary file [packages/jsonstore/src/atomic.ts:50](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L50). On POSIX systems, file rename is guaranteed to be atomic.
5. **Cleanup**: If the rename fails for any reason, the temporary file is forcefully unlinked (`fs.rm(tmp, { force: true })`) and the error is propagated [packages/jsonstore/src/atomic.ts:51-54](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L51-L54).

The helper `atomicWriteJson(file: string, value: unknown)` combines stable serialization with atomic file writing by calling `stableStringify(value)` and passing the result to `atomicWriteFile` [packages/jsonstore/src/atomic.ts:57-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L57-L59).

Sources: [packages/jsonstore/src/atomic.ts:37-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L37-L59)

---

## Architecture and Data Flow

The following diagrams illustrate the control and data flow for both atomic writing and resilient reading, mapping conceptual operations directly to functions defined in `packages/jsonstore/src/atomic.ts`.

### Diagram: Atomic Write and Sync Flow

```mermaid
graph TD
    Start["Caller"] -->|Call atomicWriteJson/atomicWriteFile| A[atomicWriteFile]
    A -->|Ensure dir exists| B["fs.mkdir()"]
    B -->|Generate unique tmp path| C["fs.open(tmp)"]
    C -->|Write payload| D["handle.writeFile()"]
    D -->|Force OS flush| E["handle.sync()"]
    E -->|Close handle| F["handle.close()"]
    F -->|Atomic replace| G["fs.rename(tmp, file)"]
    G -->|Success| H["File Safely Updated"]
    G -->|Error Caught| I["fs.rm(tmp, { force: true })"]
    I --> J["Throw Error"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```

Sources: [packages/jsonstore/src/atomic.ts:37-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L37-L59)

### Diagram: Resilient Read Retry Flow

```mermaid
graph TD
    ReadStart["Caller"] -->|Call readFileRetry| RA["readFileRetry()"]
    RA -->|Attempt read| RB{"fs.readFile(file)"}
    RB -->|Success| RC["Return Buffer"]
    RB -->|Catch Exception| RD{"Check Errno code"}
    RD -->|Is EBUSY/EPERM/EACCES & tries left?| RE["Wait (delayMs * i)"]
    RE -->|Increment attempt| RA
    RD -->|Fatal error or max tries reached| RF["Throw Exception"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```

Sources: [packages/jsonstore/src/atomic.ts:21-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/atomic.ts#L21-L35)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
