# Store, Files & Atomic I/O

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/jsonstore/atomic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go)
- [go/internal/jsonstore/misc_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go)
- [go/internal/jsonstore/store.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go)

</details>



The [go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore) package provides a robust, thread-safe, and crash-resilient JSON document storage engine designed for Cipherkeep's local-first architecture. This page details the core abstractions `Store` and `JsonFile`, covering their lifecycles, atomic I/O routines, stable JavaScript-compatible serialization, concurrency control via keyed mutexes, retrying reads, durability guarantees, and quarantine management for corrupt files.

Sources: [go/internal/jsonstore/store.go:1-248](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L1-L248), [go/internal/jsonstore/atomic.go:1-100](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L1-L100)

## Core Architecture and Store Lifecycle

`Store` acts as the primary registry and manager for file handles (`JsonFile` instances) within a designated root directory (`Dir`) [go/internal/jsonstore/store.go:37-53](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L53). It maintains security boundaries by validating paths against directory traversal attacks through `Abs()`, and coordinates access using a `KeyedMutex` [go/internal/jsonstore/store.go:42](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L42), [go/internal/jsonstore/store.go:115-122](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L115-L122).

```mermaid
graph TD
  sub1["Storage Engine Container"] --> sub2["Store"]
  sub2 --> sub3["Store.Abs(rel)"]
  sub2 --> sub4["Store.Open(rel, opts)"]
  sub2 --> sub5["KeyedMutex"]
  sub2 --> sub6["JsonFile"]

  sub3 --> sub7["PathTraversalGuard"]
  sub4 --> sub6
  sub5 --> sub8["FileLocking"]
```
*Diagram 1: Mapping storage management concepts to `Store` and `JsonFile` code entities.*

`Store` manages the opening, caching, and closing of file handles. The `Open()` function checks if a file handle already exists in the internal `files` map; if not, it instantiates a `JsonFile[T]`, loads its contents from disk, registers it, and returns the handle [go/internal/jsonstore/store.go:225-247](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L225-L247). Path traversal attempts are intercepted by `Abs()`, which returns an error of code `CodePathTraversal` if a path escapes the root data directory [go/internal/jsonstore/store.go:115-122](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L115-L122).

Sources: [go/internal/jsonstore/store.go:37-122](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L122), [go/internal/jsonstore/store.go:225-247](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L225-L247)

## Atomic Operations and Stable Serialization

To prevent partial writes, corruption, or race conditions during disk writes, the storage engine implements atomic file operations and byte-stable JSON rendering that matches the legacy Node.js implementation byte-for-byte.

```mermaid
graph TD
  sub1["AtomicWriteJSON(file, value)"] --> sub2["StableStringify(value)"]
  sub2 --> sub3["writeReflect / writeValue"]
  sub3 --> sub4["AtomicWriteFile(file, data)"]
  sub4 --> sub5["MkdirAll"]
  sub5 --> sub6["CreateTempFile (dotfile + hex random)"]
  sub6 --> sub7["Write Data & Sync (fsync)"]
  sub7 --> sub8["Rename Temp Over Target"]
```
*Diagram 2: Data flow and execution steps during `AtomicWriteJSON()`.*

`AtomicWriteFile()` writes data to a temporary file in the same directory (`.target.rand.tmp`), calls `Sync()` to flush buffers to disk, closes the file handle, and atomically renames the temporary file over the target destination [go/internal/jsonstore/atomic.go:23-54](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L54). 

`StableStringify()` renders values as pretty JSON with object keys sorted using UTF-16 code units (`utf16Less`) to match JavaScript's native sorting order, a two-space indent, a trailing newline, and JavaScript-compatible string escaping [go/internal/jsonstore/atomic.go:90-100](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L90-L100), [go/internal/jsonstore/atomic.go:171-220](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L171-L220).

Sources: [go/internal/jsonstore/atomic.go:23-100](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L23-L100), [go/internal/jsonstore/atomic.go:171-220](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L171-L220)

## Concurrency Control and Keyed Mutexes

To safely handle concurrent operations and parallel file updates without locking the entire database, `Store` embeds a `KeyedMutex` [go/internal/jsonstore/store.go:42](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L42). 

```mermaid
graph TD
  sub1["Store.Lock(key)"] --> sub2["KeyedMutex.Lock(key)"]
  sub2 --> sub3{"Key Active?"}
  sub3 -- Yes --> sub4["Queue Goroutine"]
  sub3 -- No --> sub5["Acquire Exclusive Lock for Key"]
  sub5 --> sub6["Return Unlock Function"]
```
*Diagram 3: Keyed mutex acquisition flow for file path serialization.*

Every read, write, and rewrite operation targeting a specific file handle acquires a lock scoped strictly to that file's relative path (`rel`), allowing concurrent I/O across distinct shards while serializing modifications to the same file [go/internal/jsonstore/store.go:124-125](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L124-L125).

Sources: [go/internal/jsonstore/store.go:42](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L42), [go/internal/jsonstore/store.go:124-125](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L124-L125), [go/internal/jsonstore/misc_test.go:143-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go#L143-L156)

## Resilient Reads and External Synchronization

When multiple processes or background watchers interact with files on disk, read operations may encounter transient locks (particularly on Windows). `ReadFileRetry()` reads a file with brief exponential backoff when system errors indicate the file is busy (`transient`) [go/internal/jsonstore/atomic.go:65-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L65-L88).

```mermaid
graph TD
  sub1["ReadFileRetry(file)"] --> sub2["os.ReadFile(file)"]
  sub2 --> sub3{"Error Occurred?"}
  sub3 -- No --> sub4["Return File Bytes"]
  sub3 -- Yes --> sub5{"Is Transient Error?"}
  sub5 -- No --> sub6["Return Error Immediately"]
  sub5 -- Yes --> sub7{"Attempts < 6?"}
  sub7 -- Yes --> sub8["Sleep (50ms * attempt) & Retry"]
  sub7 -- No --> sub9["Return Last Error"]
  sub8 --> sub2
```
*Diagram 4: Retrying read logic for handling file system locking during concurrent access.*

Additionally, `Store` supports event handlers for external modifications (`OnReload`), invalid edits (`OnInvalid`), and corrupt files (`OnQuarantine`) [go/internal/jsonstore/store.go:67-86](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L67-L86).

Sources: [go/internal/jsonstore/store.go:67-86](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L67-L86), [go/internal/jsonstore/atomic.go:65-88](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go#L65-L88)

## Quarantine and Corrupt File Handling

When files cannot be parsed or fail validation, the storage engine triggers quarantine recovery routines. `QuarantineInfo` tracks files that were moved aside due to corruption (`Rel`, `MovedTo`, `Restored`) [go/internal/jsonstore/store.go:23-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L23-L28). Handlers registered via `OnQuarantine()` receive these telemetry objects to inform the user interface or background logging systems [go/internal/jsonstore/store.go:81-86](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L81-L86).

Sources: [go/internal/jsonstore/store.go:23-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L23-L28), [go/internal/jsonstore/store.go:81-86](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L81-L86)

---
