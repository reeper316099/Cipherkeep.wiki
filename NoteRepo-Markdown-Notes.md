# NoteRepo (Markdown Notes)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/notes.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts)

</details>



## Purpose and Scope
The `NoteRepo` class manages markdown note persistence, frontmatter parsing, folder and slug layouts, encrypted note encapsulation under `_enc/`, file system watching via Chokidar, and integration with storage codecs. It serves as the primary markdown repository backend within `@cipherkeep/server`.

Sources: `[packages/server/src/notes.ts:32-176](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L32-L176)`

---

## 1. Frontmatter Serialization and Layout Rules

Notes in `NoteRepo` are stored as `.md` files containing YAML frontmatter and a markdown body. The repository provides utility functions for processing text and paths:

- `parseFrontmatter(text: string)`: Extracts YAML frontmatter between `---` delimiters and returns an object containing parsed `data` and the remaining `body` string [packages/server/src/notes.ts:22-30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L22-L30).
- `serializeNote(n: Note, keepPath = false)`: Converts a `Note` entity back into markdown format. When `keepPath` is true (used for encrypted notes where directory structures are obscured), `folder` and `slug` are retained inside the frontmatter block [packages/server/src/notes.ts:36-41](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L36-L41).
- `safeFolder(folder: string)`: Sanitizes user-supplied folder strings into safe, slugged POSIX segments, preventing directory traversal attacks (`..`) [packages/server/src/notes.ts:43-51](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L43-L51).

```mermaid
graph TD
  A["IncomingNoteEntity"] --> B["serializeNote"]
  B -->|"keepPath=false (Plain)"| C["FileAtFolderAndSlug.md"]
  B -->|"keepPath=true (Encrypted)"| D["_enc/Id.md"]
  E["RawMarkdownText"] --> F["parseFrontmatter"]
  F --> G["ParsedDataAndBody"]

  style A fill:#none
  style B fill:#none
  style C fill:#none
  style D fill:#none
  style E fill:#none
  style F fill:#none
  style G fill:#none
```

Sources: `[packages/server/src/notes.ts:22-51](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L22-L51)`

---

## 2. Initialization and Bounded Parallel Scanning

The repository lifecycle begins with `NoteRepo.init()`, which ensures the root directory (`data/notes`) exists and triggers an asynchronous scan [packages/server/src/notes.ts:76-78](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L76-L78). 

- `listMarkdown(dir, out)` recursively traverses directories with concurrency bounds (`mapPool` with a pool size of 16) while ignoring hidden files [packages/server/src/notes.ts:103-113](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L103-L113).
- `scan()` loads discovered markdown files with a higher concurrency limit (48 workers) to ensure large libraries (e.g., 10,000+ notes) load in seconds [packages/server/src/notes.ts:115-119](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L115-L119).

```mermaid
graph TD
  A["NoteRepo.init"] --> B["fs.mkdir(root)"]
  B --> C["NoteRepo.scan"]
  C --> D["listMarkdown"]
  D --> E["mapPool(files, 48)"]
  E --> F["NoteRepo.loadFile"]

  style A fill:#none
  style B fill:#none
  style C fill:#none
  style D fill:#none
  style E fill:#none
  style F fill:#none
```

Sources: `[packages/server/src/notes.ts:76-120](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L76-L120)`

---

## 3. File Watcher Integration and Real-Time Sync

When `watch` is enabled, `NoteRepo` initializes a `chokidar` file watcher configured with stability thresholds and ignored hidden paths [packages/server/src/notes.ts:79-85](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L79-L85).

- **Event Handling**: `add` and `change` events invoke `loadFile()`, while `unlink` events invoke `dropFile()` [packages/server/src/notes.ts:86-90](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L86-L90).
- **Self-Write Filtering**: To prevent reflection loops between internal writes and file watcher notifications, `NoteRepo` tracks the SHA-1 hash of its own writes in the `written` map (`Map<string, string>`), skipping disk re-loads if the read hash matches the last written hash [packages/server/src/notes.ts:57](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L57), `[packages/server/src/notes.ts:122-123]`, `[packages/server/src/notes.ts:171-175](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L171-L175).`

Sources: `[packages/server/src/notes.ts:57]`, `[packages/server/src/notes.ts:79-96]`, `[packages/server/src/notes.ts:121-170]`, `[packages/server/src/notes.ts:171-176](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L171-L176)`

---

## 4. Encryption at Rest and `_enc/` Storage

Encrypted notes are stored under the `_enc/` directory using their unique identifiers as filenames (`_enc/<id>.md`) so that file paths reveal no metadata [packages/server/src/notes.ts:33-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L33-L35).

- **Codec Decoding**: `loadFile()` decodes raw file buffers using the assigned `Codec` (`Codec.decodeText`) [packages/server/src/notes.ts:126](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L126).
- **Error Handling**: If decoding throws an `EncryptionError` (due to the vault being locked or encrypted under a different key), the error is caught and ignored to prevent startup or watch failures [packages/server/src/notes.ts:127-129](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L127-L129).
- **Plain-Seen Tracking**: If the codec is actively encrypting (`this.codec.encrypting`) but a scanned file is unencrypted (`!sealed`), `plainSeen` is incremented to signal migration or unencrypted residue [packages/server/src/notes.ts:131-132](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L131-L132).

```mermaid
graph TD
  A["loadFile(abs)"] --> B["readFileRetry"]
  B --> C["codec.decodeText"]
  C -->|"Success"| D["parseFrontmatter & NoteSchema.safeParse"]
  C -->|"EncryptionError"| E["Catch & Ignore (Vault Locked)"]
  D --> F["byId.set & Emit Upsert"]

  style A fill:#none
  style B fill:#none
  style C fill:#none
  style D fill:#none
  style E fill:#none
  style F fill:#none
```

Sources: `[packages/server/src/notes.ts:33-35]`, `[packages/server/src/notes.ts:121-160]`, `[packages/server/src/notes.ts:171-176](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/notes.ts#L171-L176)`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
