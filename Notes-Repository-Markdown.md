# Notes Repository (Markdown)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/compat/importers/library/data/notes/study-club/notes.md](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/data/notes/study-club/notes.md)
- [go/README.md](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md)
- [go/go.sum](https://github.com/reeper316099/Cipherkeep/blob/main/go/go.sum)
- [go/internal/api/server.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go)
- [go/internal/notionapi/fetch.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go)
- [go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)

</details>



## Purpose and Scope
The `NoteRepo` struct ([go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)) manages Markdown note persistence, YAML frontmatter parsing, folder and slug layouts, encrypted note encapsulation under `_enc/`, filesystem watching via `fsnotify`, and integration with storage codecs (`jsonstore.Codec`). It serves as the primary Markdown repository backend within the Go backend architecture.

Sources: [go/internal/repo/notes.go:144-176](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L144-L176)

---

## 1. Frontmatter Serialization and Layout Rules

Notes in `NoteRepo` are stored as `.md` files containing YAML frontmatter and a Markdown body. The repository provides core functions for processing text and paths:

- `ParseFrontmatter(text string)`: Extracts YAML frontmatter between `---` delimiters and returns a plain map of parsed data along with the remaining body string [go/internal/repo/notes.go:27-40](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L27-L40).
- `SerializeNote(n Entity, keepPath bool)`: Converts an entity back into Markdown format with YAML frontmatter. When `keepPath` is true (used for encrypted notes where directory structures under `data/notes` are obscured), `folder` and `slug` are retained inside the frontmatter block [go/internal/repo/notes.go:83-116](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L83-L116).
- `SafeFolder(folder string)`: Sanitizes user-supplied folder strings into safe, slugged POSIX segments, preventing directory traversal attacks (`..`) [go/internal/repo/notes.go:119-132](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L119-L132).

```mermaid
graph TD
  IncomingNoteEntity["IncomingNoteEntity"] --> SerializeNote["repo.SerializeNote"]
  SerializeNote -->|"keepPath=false (Plain)"| StandardPath["data/notes/folder/slug.md"]
  SerializeNote -->|"keepPath=true (Encrypted)"| EncryptedPath["data/notes/_enc/id.md"]
  RawMarkdownText["RawMarkdownText"] --> ParseFrontmatter["repo.ParseFrontmatter"]
  ParseFrontmatter --> ParsedDataAndBody["map[string]any & BodyString"]

  style IncomingNoteEntity fill:#none
  style SerializeNote fill:#none
  style StandardPath fill:#none
  style EncryptedPath fill:#none
  style RawMarkdownText fill:#none
  style ParseFrontmatter fill:#none
  style ParsedDataAndBody fill:#none
```

Sources: [go/internal/repo/notes.go:27-132](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L27-L132)

---

## 2. Initialization and Bounded Parallel Scanning

The repository lifecycle begins with `NoteRepo.Init()`, which ensures the root notes directory (`data/notes`) exists and triggers an asynchronous scan [go/internal/repo/notes.go:187-198](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L187-L198).

- `listMarkdown(dir)` recursively walks the directory using `filepath.WalkDir`, filtering out hidden files and directories [go/internal/repo/notes.go:206-227](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L206-L227).
- `scan()` parses discovered Markdown files concurrently utilizing worker pools controlled by `Readers` (defaulting to 16 concurrent readers) to ensure efficient loading of large libraries [go/internal/repo/notes.go:151](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L151), [go/internal/repo/notes.go:173](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L173).

```mermaid
graph TD
  Init["repo.(*NoteRepo).Init"] --> Mkdir["os.MkdirAll(root)"]
  Mkdir --> Scan["repo.(*NoteRepo).scan"]
  Scan --> List["repo.listMarkdown"]
  List --> LoadFile["repo.(*NoteRepo).loadFile"]

  style Init fill:#none
  style Mkdir fill:#none
  style Scan fill:#none
  style List fill:#none
  style LoadFile fill:#none
```

Sources: [go/internal/repo/notes.go:151](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L151), [go/internal/repo/notes.go:173](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L173), [go/internal/repo/notes.go:187-227](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L187-L227)

---

## 3. File Watcher Integration and Real-Time Sync

When `watch` is enabled, `NoteRepo` initializes a background watcher using `fsnotify` to track filesystem modifications in real time [go/internal/repo/notes.go:164](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L164), [go/internal/repo/notes.go:194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L194).

- **Event Handling**: Filesystem events trigger corresponding repository actions such as re-reading modified files or dropping deleted entries.
- **Self-Write Filtering**: To prevent infinite recursion between internal writes and file watcher notifications, `NoteRepo` maintains a `written` map (`map[string]string`) tracking absolute paths against the SHA-1 hash of the last internal write [go/internal/repo/notes.go:134](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L134), [go/internal/repo/notes.go:158](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L158). If a file change notification arrives whose content hash matches the recorded write hash, disk re-loading is skipped.

```mermaid
graph TD
  WatcherEvent["fsnotify.Event"] --> CheckHash["repo.(*NoteRepo).written check"]
  CheckHash -->|"Hash matches internal write"| Skip["Skip Disk Reload"]
  CheckHash -->|"External hand edit"| LoadFile["repo.(*NoteRepo).loadFile"]
  LoadFile --> UpdateState["Update byID & Emit Events"]

  style WatcherEvent fill:#none
  style CheckHash fill:#none
  style Skip fill:#none
  style LoadFile fill:#none
  style UpdateState fill:#none
```

Sources: [go/internal/repo/notes.go:134](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L134), [go/internal/repo/notes.go:158](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L158), [go/internal/repo/notes.go:194-204](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L194-L204)

---

## 4. Encryption at Rest and `_enc/` Storage

When encryption is enabled, notes are stored under the `_enc/` directory (`data/notes/_enc/<id>.md`) using their unique identifiers as filenames, completely obscuring titles, folders, and structural metadata [go/internal/repo/notes.go:144](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L144).

- **Codec Decoding**: `loadFile()` decodes raw file buffers using the configured `jsonstore.Codec` [go/internal/repo/notes.go:168](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L168).
- **Error Handling**: If decoding fails due to a locked vault or an invalid key, errors are handled gracefully to prevent startup or watch failures.
- **Plain-Seen Tracking**: If the codec is actively encrypting (`codec.Encrypting()`) but an unencrypted file is encountered during scanning, `plainSeen` is incremented to signal unencrypted residue or an interrupted migration [go/internal/repo/notes.go:147](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L147), [go/internal/repo/notes.go:184](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L184).

Sources: [go/internal/repo/notes.go:144-185](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L144-L185)

---
