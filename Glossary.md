# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/reeper316099/Cipherkeep/blob/main/.gitignore)
- [README.md](https://github.com/reeper316099/Cipherkeep/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md)
- [docs/PACKAGING.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md)
- [e2e/cleanup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts)
- [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/build/linux/cipherkeep.desktop](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop)
- [go/app/build/linux/nfpm.yaml](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)
- [vitest.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts)

</details>



## Purpose and Scope

This page serves as the technical glossary for the Cipherkeep codebase, providing precise definitions, architectural context, and exact code pointers for core Go packages, storage primitives, security mechanisms, domain repositories, and desktop shell features.

---

## 1. Storage, Concurrency & Encryption

### Library
The central coordination structure (`library.Library`) that bootstraps a Cipherkeep data directory. It manages the underlying `jsonstore.Store`, active `jsonstore.CodecHolder`, entity repositories (`repo.Repo`), search and link indexes, activity logging, study services, and background backups.
- **Code Pointer:** [go/internal/library/library.go:47-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L47-L74)

### jsonstore
The Go persistence engine ([go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore)) responsible for reading, writing, validating, and versioning JSON files. It implements keyed mutexes, transactional file operations, atomic writes via temp files, and filesystem watching for external edits.
- **Code Pointer:** [go/internal/library/library.go:11-14](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L11-L14)

### codec
The serialization abstraction (`jsonstore.CodecHolder`) that sits between memory and disk. It supports a plain codec (storing JSON/Markdown as plaintext) and an AES-256-GCM codec for encryption at rest, allowing dynamic recoding when vault states change.
- **Code Pointer:** [go/internal/library/library.go:25-26](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L25-L26)

### CKENC1B
The binary file signature/header layout used by the AES-256-GCM codec to identify encrypted files at rest, ensuring that encrypted payloads are properly distinguished from plain JSON or Markdown documents.
- **Code Pointer:** [go/internal/jsonstore/codec.go:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/codec.go#L1-L50)

### instance lock
A concurrency protection mechanism (`jsonstore.InstanceLock`) implemented via platform-specific file locking (`lock_unix.go` and `lock_windows.go`) that ensures only a single instance of the backend or desktop app can access a given data directory at a time.
- **Code Pointer:** [go/internal/library/library.go:86-91](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L86-L91)

### quarantine
A safety feature triggered when a JSON file fails validation or cannot be decoded due to data corruption. The store moves the malformed file into a `.quarantine/` directory rather than overwriting user data, and emits an event.
- **Code Pointer:** [go/internal/library/library.go:103-104](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L103-L104)

### shard
A partitioned JSON data file corresponding to a specific collection (e.g., commands, labs, projects). Sharding bounds memory usage and write contention by splitting large entity sets across distinct files.
- **Code Pointer:** [go/internal/library/library.go:146-147](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L146-L147)

### CIPHERKEEP_DATA_DIR
An environment variable that overrides the default OS app-data folder location, allowing the entire application state and library data to reside in a custom directory.
- **Code Pointer:** [docs/PACKAGING.md:41-42](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L41-L42)

```mermaid
graph TD
    subgraph "Go Entity Space"
    node_lib["Library<br/>[library.go]"]
    node_store["Store<br/>[jsonstore]"]
    node_codec["CodecHolder<br/>[codec.go]"]
    node_lock["InstanceLock<br/>[lock_unix.go]"]
    end

    node_lib -->|"initializes"| node_store
    node_store -->|"uses"| node_codec
    node_lib -->|"acquires"| node_lock
```
*Sources: [go/internal/library/library.go:47-105](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L47-L105), [docs/PACKAGING.md:41-42](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L41-L42)*

---

## 2. Repositories, Notes & Data Layout

### notes repo
A specialized repository (`repo.NoteRepo`) for managing Markdown notes stored as individual `.md` files on disk. It handles recursive directory scanning, frontmatter parsing, file watching, and integration with the note encryption layer.
- **Code Pointer:** [go/internal/repo/notes.go:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L1-L50)

### frontmatter
The YAML metadata header enclosed by `---` delimiters at the top of Markdown note files. It stores structured attributes such as unique entity IDs, titles, tags, folder structures, and custom metadata.
- **Code Pointer:** [go/internal/repo/notes.go:20-45](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L20-L45)

### _enc/
A dedicated subdirectory (`data/notes/_enc/`) where encrypted notes are stored. When encryption is enabled, individual note filenames are randomized (`<id>.md`) to prevent file-system metadata leakage.
- **Code Pointer:** [e2e/vault.spec.ts:44-47](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L44-L47)

### wiki links
Internal linking syntax (`[[wiki links]]` or `[[target-id|label]]`) parsed across notes and entity collections to construct bidirectional backlink graphs and in-memory link indexes.
- **Code Pointer:** [go/internal/links/links.go:1-40](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links/links.go#L1-L40)

### activity log
An append-only log subsystem (`Library.Activity`) that records structural mutations and entity changes into timestamped JSONL files (`activity/<yyyy-mm>.jsonl`) for analytics, streaks, and heatmaps without storing confidential content.
- **Code Pointer:** [go/internal/library/library.go:180-180](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L180)

```mermaid
graph TD
    subgraph "Go Entity Space"
    node_noterepo["NoteRepo<br/>[notes.go]"]
    node_links["Links Index<br/>[links.go]"]
    node_activity["ActivityLog<br/>[activity.go]"]
    end

    node_noterepo -->|"parses frontmatter"| node_noterepo
    node_noterepo -->|"updates"| node_links
    node_noterepo -->|"records events"| node_activity
```
*Sources: [go/internal/library/library.go:179-180](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L179-L180), [go/internal/repo/notes.go:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L1-L50), [go/internal/links/links.go:1-40](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links/links.go#L1-L40)*

---

## 3. Security, Importers & Vault

### vault
The encryption management service ([go/internal/vault](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault)) responsible for passphrase verification, scrypt-based KDF, salt generation, recovery key management, and state transitions stored in `vault.json`.
- **Code Pointer:** [go/internal/api/vault.go:1-45](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L1-L45)

### recovery key
An emergency cryptographic key generated alongside the vault passphrase. It allows decryption and restoration of the library if the primary user passphrase is forgotten.
- **Code Pointer:** [README.md:26-27](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L26-L27)

### VaultGate
A frontend UI gate component that intercepts requests returning `423 Locked` HTTP status codes, presenting the passphrase unlock screen or recovery dialog to the user.
- **Code Pointer:** [e2e/vault.spec.ts:52-59](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L52-L59)

### importRef
An idempotency identifier embedded in imported records, preventing duplicate entity creation when re-importing Notion workspaces, CSV files, or JSON backups.
- **Code Pointer:** [docs/ARCHITECTURE.md:46-46](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L46)

### preview/commit/undo
The three-phase lifecycle of the import pipeline: **preview** builds a non-destructive change plan; **commit** applies the plan after creating an automated backup and manifest; **undo** reverses the committed import using the generated manifest.
- **Code Pointer:** [docs/ARCHITECTURE.md:44-46](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L44-L46)

### zip-slip
A security defense mechanism in archive extraction utilities that validates and sanitizes file paths extracted from untrusted ZIP archives to prevent path traversal attacks outside the target directory.
- **Code Pointer:** [docs/ARCHITECTURE.md:34-34](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L34)

### formula injection
A security sanitization guard ensuring that user-supplied text starting with dangerous spreadsheet formula characters (`=`, `+`, `-`, `@`) is neutralized during CSV import and export processing.
- **Code Pointer:** [README.md:19-21](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L19-L21)

### starter pack
A bundle of original, MIT-licensed seed content (commands, concepts, guides, practice labs) located in `starter-pack/` that can be optionally loaded on first launch without overwriting user-created data.
- **Code Pointer:** [README.md:22-23](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L22-L23)

```mermaid
graph TD
    subgraph "Go Entity Space"
    node_vault_api["Vault API<br/>[vault.go]"]
    node_importer["Import Pipeline<br/>[importer]"]
    node_server["HTTP Server<br/>[server.go]"]
    end

    node_server -->|"guards library"| node_vault_api
    node_importer -->|"generates preview"| node_importer
    node_importer -->|"creates manifest"| node_importer
```
*Sources: [README.md:22-27](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L22-L27), [docs/ARCHITECTURE.md:44-46](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L44-L46), [go/internal/api/vault.go:1-45](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L1-L45)*

---

## 4. Study Engine, UI & Desktop Shell

### study engine
The core spaced-repetition scheduling service (`Library.Study`) that computes review intervals, processes card reviews, updates mastery states, and drives study queues.
- **Code Pointer:** [go/internal/library/library.go:181-181](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L181)

### skill map
A hierarchical taxonomy service computing user proficiency across practiced commands, concepts, and labs to visualize cybersecurity skill progression.
- **Code Pointer:** [README.md:18-18](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L18)

### blur mode
A privacy-focused frontend UI feature toggled via keyboard shortcut (`Ctrl/Cmd+Shift+B`) that obscures sensitive notes, command flags, and lab details on screen during screen sharing.
- **Code Pointer:** [README.md:24-25](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L24-L25)

### Wails
The desktop shell framework binding the Go backend ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app)) and React frontend ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)) into a single-process native desktop application via embedded assets and IPC bindings.
- **Code Pointer:** [go/app/main.go:1-30](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L30)

### WebView2/WebKitGTK
The native system web view engines utilized by Wails across platforms: WebKit on macOS, WebView2 on Windows, and WebKitGTK 4.1 on Linux.
- **Code Pointer:** [README.md:44-46](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L44-L46)

### nfpm/NSIS
Packaging and installation tools used by release scripts to build distribution targets (`.deb`, `.rpm`, `.tar.gz`, Windows NSIS setup installers, and macOS `.dmg` packages).
- **Code Pointer:** [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27), [docs/PACKAGING.md:5-7](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L5-L7)

### parity and compat fixtures
Test fixture libraries and recordings ([fixtures/compat](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat) and [fixtures/synthetic](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/synthetic)) used by Go unit tests and API contract tests to verify backward compatibility with legacy Node-era libraries and guarantee exact functional parity.
- **Code Pointer:** [README.md:83-85](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L83-L85)

```mermaid
graph TD
    subgraph "Desktop Shell Space"
    node_wails["Wails Shell<br/>[main.go]"]
    node_app["App Bindings<br/>[app.go]"]
    node_frontend["React Frontend<br/>[apps/web]"]
    node_study["Study Service<br/>[library.go]"]
    end

    node_wails -->|"boots"| node_app
    node_app -->|"exposes bridge"| node_frontend
    node_frontend -->|"requests review"| node_study
```
*Sources: [README.md:44-85](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L44-L85), [go/app/main.go:1-30](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L30), [go/app/app.go:1-25](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L1-L25), [go/internal/library/library.go:181-181](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L181)*
