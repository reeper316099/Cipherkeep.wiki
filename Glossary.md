# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md)
- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md)
- [eslint.config.js](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/eslint.config.js)
- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts)
- [packages/server/src/encryption.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/encryption.ts)
- [packages/server/src/notes.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts)

</details>



## Purpose and Scope

This page serves as the technical glossary for the Cipherkeep codebase, providing precise definitions, architectural context, and exact code pointers for core classes, modules, storage primitives, security mechanisms, and domain-specific features. 

---

## 1. Storage & Concurrency Engine

### JsonStore
The central coordination class for JSON-based persistence across the application. It manages file handles, watches for external file system modifications via `chokidar`, routes file access through keyed mutexes, and coordinates multi-file atomic transactions.
- **Code Pointer:** `[packages/jsonstore/src/store.ts:42-155](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L42-L155)`

### JsonFile
Represents an individual open JSON document managed by a `JsonStore`. It maintains the in-memory state (`data`), tracks hashes to detect external changes, handles schema migrations, and validates input data using Zod schemas or custom validators.
- **Code Pointer:** `[packages/jsonstore/src/store.ts:157-183](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L157-L183)`

### CodecHolder
A wrapper container that manages active encoding and decoding strategies (plain text vs. AES-256-GCM encryption at rest). It allows hot-swapping or updating the active cipher codec without restarting the storage engine.
- **Code Pointer:** `[packages/jsonstore/src/codec.ts:1-50](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/codec.ts#L1-L50)`

### KeyedMutex
A concurrency primitive that ensures exclusive access to individual files or logical resources based on string keys. It prevents race conditions during concurrent reads, writes, and transaction commits across different shards.
- **Code Pointer:** `[packages/jsonstore/src/mutex.ts:1-16](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/mutex.ts#L1-L16)`

### Shard
A partitioned JSON data file corresponding to a specific category or collection (e.g., `data/commands/<category>.json`, `data/labs/<platform>.json`). Sharding limits memory usage and write contention by splitting large entity collections into smaller manageable files.
- **Code Pointer:** `[docs/DATA_FORMAT.md:29-37](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L29-L37)`

### Quarantine
A safety mechanism triggered when a JSON file fails validation or cannot be decoded due to corruption. Instead of overwriting or deleting user data, the malformed file is safely moved into a `.quarantine/` directory, and the store falls back to default structures or notifies observers.
- **Code Pointer:** `[packages/jsonstore/src/store.ts:39-40](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L39-L40)`

```mermaid
graph TD
    "JsonStore" -->|manages| "KeyedMutex"
    "JsonStore" -->|holds| "CodecHolder"
    "JsonStore" -->|opens| "JsonFile"
    "JsonFile" -->|performs| "atomicWriteFile"
```
*Sources: [packages/jsonstore/src/store.ts:42-183](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts#L42-L183), [docs/DATA_FORMAT.md:29-37](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L29-L37)*

---

## 2. Notes, Files & Encryption

### NoteRepo
A specialized repository implementation dedicated to managing Markdown notes stored as individual `.md` files on disk. It handles scanning directory trees with bounded parallelism, chokidar file watching, frontmatter extraction, and live-reload synchronization.
- **Code Pointer:** `[packages/server/src/notes.ts:54-101](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L54-L101)`

### Frontmatter
The YAML header block enclosed by `---` delimiters at the top of Markdown notes. It contains structured metadata such as note IDs, titles, tags, creation timestamps, and folder hierarchies.
- **Code Pointer:** `[packages/server/src/notes.ts:22-30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L22-L30)`

### _enc/
A dedicated subdirectory (`data/notes/_enc/`) where encrypted notes are stored. When encryption at rest is active, file names are randomized (`<id>.md`) to prevent file metadata leakage, and structural metadata (`folder`, `slug`) is embedded inside the encrypted frontmatter.
- **Code Pointer:** `[packages/server/src/notes.ts:33-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L33-L35), [docs/DATA_FORMAT.md:53-54](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L53-L54)`

### Loose Files
Non-shard, non-note files (such as templates, attachments, import records, and append-only log files) that sit outside standard JSON collections. They are processed in bulk during encryption switch operations by `recodeLooseFiles`.
- **Code Pointer:** `[packages/server/src/encryption.ts:26-57](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/encryption.ts#L26-L57)`

### Vault
The encryption management subsystem responsible for passphrase derivation, salt management, recovery keys, and vault lock/unlock state transitions stored in `vault.json`.
- **Code Pointer:** `[packages/server/src/vault.ts:1-50](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/vault.ts#L1-L50)`

### Recovery Key
An emergency cryptographic key generated alongside the vault passphrase. It allows decryption and restoration of the library if the primary user passphrase is forgotten.
- **Code Pointer:** `[packages/server/src/vault.ts:1-60](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/vault.ts#L1-L60)`

### InstanceLock
A mechanism ensuring that only a single instance of the backend server or desktop application operates on a specific data directory at any given time, preventing concurrent data corruption.
- **Code Pointer:** `[packages/server/src/vault.ts:1-30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/vault.ts#L1-L30)`

```mermaid
graph TD
    "NoteRepo" -->|invokes| "parseFrontmatter"
    "NoteRepo" -->|invokes| "serializeNote"
    "NoteRepo" -->|checks| "isEncrypted"
    "recodeLibrary" -->|calls| "recodeLooseFiles"
```
*Sources: [packages/server/src/notes.ts:22-101](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L22-L101), [packages/server/src/encryption.ts:26-65](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/encryption.ts#L26-L65) *

---

## 3. Importers, Security & Application Features

### PreviewId
A unique identifier assigned to an import batch during the preview phase. It allows users to review imported changes and either commit or roll back the import before final persistence.
- **Code Pointer:** `[packages/server/src/importers/](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/importers/)`

### Import Strategies
Configurable rules determining how imported items merge with existing library data (e.g., overwrite, skip, or merge duplicates).
- **Code Pointer:** `[packages/server/src/importers/](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/importers/)`

### Zip-Slip
A security vulnerability defense mechanism implemented in archive extraction utilities. It validates and sanitizes file paths extracted from untrusted ZIP archives to prevent path traversal attacks outside the target directory.
- **Code Pointer:** `[packages/server/src/importers/zip.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/importers/zip.ts)`

### Formula Injection
A security guard against CSV injection (spreadsheet formula injection), ensuring that user-supplied text starting with dangerous characters (`=`, `+`, `-`, `@`) is sanitized or escaped during CSV import/export parsing.
- **Code Pointer:** `[packages/server/src/importers/csv.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/importers/csv.ts)`

### Starter Pack
A bundle of original, MIT-licensed seed content (commands, concepts, guides, and practice labs) provided in the repository root (`starter-pack/`) that can be optionally loaded on first launch without overwriting user creations.
- **Code Pointer:** `[README.md:22-23](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L22-L23)`

### Blur Mode
A privacy-focused UI feature toggled via keyboard shortcut (`Ctrl/Cmd+Shift+B`) that obscures sensitive notes, command flags, and lab details on screen during presentations or screen sharing.
- **Code Pointer:** `[README.md:24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L24)`

### Study Engine
The core spaced-repetition service that calculates review schedules, manages card review states, computes learning metrics, and drives study queues.
- **Code Pointer:** `[packages/shared/src/study.ts:1-80](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/study.ts#L1-L80)`

### Skill Map
A hierarchical taxonomy service that maps user performance across practiced commands, concepts, and labs to visualize cybersecurity skill progression and identify knowledge gaps.
- **Code Pointer:** `[packages/shared/src/study.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/study.ts)`

### Wiki Links
Internal linking syntax (`[[wiki links]]` or `[[target-id|label]]`) used within Markdown notes to establish bidirectional navigation graphs and backlinks between entities.
- **Code Pointer:** `[packages/server/src/notes.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts)`

### Activity Log
An append-only log file (`activity/<yyyy-mm>.jsonl`) that records structural modifications and entity mutations (storing IDs and timestamps only, never raw confidential content) for auditing and activity heatmaps.
- **Code Pointer:** `[docs/DATA_FORMAT.md:22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L22)`

### Synthetic Fixtures
Generated fake Notion-style export datasets (`fixtures/synthetic/`) utilized by automated tests and CI pipelines to validate importers without exposing private user data.
- **Code Pointer:** `[README.md:71](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L71)`

---
*Sources: [README.md:22-71](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L22-L71), [docs/DATA_FORMAT.md:22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md#L22), [packages/shared/src/study.ts:1-80](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/study.ts#L1-L80)*

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
