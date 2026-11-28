# Go Backend (go/internal)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/README.md](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/go.sum](https://github.com/reeper316099/Cipherkeep/blob/main/go/go.sum)
- [go/internal/api/server.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)
- [go/internal/notionapi/fetch.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go)
- [go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)

</details>



The Go backend ([go/internal](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal)) provides the core engine, storage repositories, search and link indexes, import/export pipelines, study engine, and HTTP API for Cipherkeep. Following the migration from Node/Fastify to Go, Wails, and React, the backend runs either as an in-process handler embedded within the Wails desktop shell or as a standalone server ([go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server)) for development and testing [go/README.md:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L1-L27).

For comprehensive details on specific subsystems, refer to the child pages:
- Library Bootstrap & Configuration: See [Library Bootstrap & Configuration](Library-Bootstrap-and-Configuration)
- Domain Model & Repositories: See [Domain Model & Repositories](Domain-Model-and-Repositories)
- HTTP API Layer: See [HTTP API Layer](HTTP-API-Layer)
- Import & Export Pipeline: See [Import & Export Pipeline](Import-and-Export-Pipeline)
- Vault & Encryption Routes: See [Vault & Encryption Routes](Vault-and-Encryption-Routes)
- Study Engine: See [Study Engine](Study-Engine)

Sources: [go/README.md:1-29](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L1-L29), [go/internal/library/library.go:1-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L1-L74)

```mermaid
graph TD
  subgraph "Natural Language Space"
    ServerBoot["Library & Server Bootstrap"]
    ConfigLoad["Configuration & Settings"]
    APIHandler["HTTP Request Router"]
  end

  subgraph "Code Entity Space"
    libraryOpen["library.Open()"] --> jsonStore["jsonstore.NewStore()"]
    serverNew["api.New()"] --> serverServe["Server.ServeHTTP()"]
    libraryOpen --> settingsLoad["jsonstore.Open()"]
  end

  ServerBoot --> libraryOpen
  ConfigLoad --> settingsLoad
  APIHandler --> serverServe
```
Sources: [go/internal/library/library.go:77-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L77-L138), [go/internal/api/server.go:76-98](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L76-L98)

## 3.1 Library Bootstrap & Configuration

The bootstrap lifecycle centers around `library.Open()`, which resolves data directory paths, acquires instance locks (`jsonstore.AcquireInstanceLock`), initializes `meta.json` with the required `DataVersion`, and loads configuration files such as settings, categories, and skills schemas [go/internal/library/library.go:17-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L17-L138). It also wires up background backups via `jsonstore.BackupManager` and manages the live event subscription system (`library.Event`) [go/internal/library/library.go:37-44](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L37-L44), [go/internal/library/library.go:97-121](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L97-L121).

For full details on data directory resolution, config lifecycle, and event handling, see [Library Bootstrap & Configuration](Library-Bootstrap-and-Configuration).

Sources: [go/internal/library/library.go:21-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L21-L138)

## 3.2 Domain Model & Repositories

Cipherkeep organizes domain entities and slugging under [go/internal/domain](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain), while [go/internal/repo](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo) implements JSON shard repositories (`repo.NewJSONRepo`) and markdown note repositories (`repo.NewNoteRepo`) maintaining layouts across `data/`, `activity/`, and `attachments/` [go/README.md:9-10](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L9-L10).

For details on entity structures, see [Domain Model & Repositories](Domain-Model-and-Repositories).

### 3.2.1 Notes Repository (Markdown)
Notes are stored as real Markdown files with YAML frontmatter via `repo.NoteRepo` [go/internal/repo/notes.go:144-165](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L144-L165), supporting folder/slug hierarchies, file system watcher integration, and encrypted storage variants (`_enc/`) [go/README.md:10](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L10). For details, see [Notes Repository (Markdown)](Notes-Repository-Markdown).

### 3.2.2 Search, Links & Overview Stats
The backend indexes entities using a BM25 full-text search index (`search.Index`) [go/internal/library/library.go:153-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L153-L156), maintains a wiki-link and backlink graph (`links.Index`) [go/internal/library/library.go:179](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L179), and aggregates dashboard overview statistics [go/README.md:11-12](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L11-L12). For details, see [Search, Links & Overview Stats](Search-Links-and-Overview-Stats).

```mermaid
graph TD
  subgraph "Natural Language Space"
    NoteStorage["Markdown Note Management"]
    FullTextSearch["BM25 Search Indexing"]
    WikiGraph["Wiki Links & Backlinks"]
  end

  subgraph "Code Entity Space"
    noteRepo["repo.NoteRepo"] --> serializeNote["SerializeNote()"]
    searchIndex["search.Index"] --> attachRepo["Index.Attach()"]
    linksIndex["links.New()"] --> repoMap["Library.Repos"]
  end

  NoteStorage --> noteRepo
  FullTextSearch --> searchIndex
  WikiGraph --> linksIndex
```
Sources: [go/internal/repo/notes.go:83-116](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go#L83-L116), [go/internal/library/library.go:153-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L153-L156), [go/internal/library/library.go:179](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L179)

Sources: [go/README.md:9-12](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L9-L12), [go/internal/library/library.go:140-181](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L140-L181)

## 3.3 HTTP API Layer

The HTTP API layer ([go/internal/api](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api)) is managed by `api.Server` to serve `/api/v1` routes [go/internal/api/server.go:1-73](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L1-L73). It enforces per-launch bearer-token authentication and loopback host validation [go/internal/api/server.go:172-191](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L172-L191), handles CRUD, metadata, and search operations, emits server-sent events or forwards events to the Wails UI bridge [go/app/app.go:107-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L107-L138), serves static UI assets, and correctly responds with `423 Locked` semantics when vaults require unlocking [go/README.md:24](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L24).

For full routing specifications, static file serving mechanics, and error handling, see [HTTP API Layer](HTTP-API-Layer).

Sources: [go/README.md:24](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L24), [go/internal/api/server.go:31-98](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L31-L98), [go/internal/api/server.go:158-209](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L158-L209)

## 3.4 Import & Export Pipeline

Data ingestion and migration are driven by [go/internal/importer](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer), `notion`, `notionapi`, `exporter`, and `csvx`, implementing preview/commit/undo workflows, `importRef` idempotency, and security guards against path traversal vulnerabilities [go/README.md:15-20](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L15-L20).

For details on importer logic and file parsing, see [Import & Export Pipeline](Import-and-Export-Pipeline).

### 3.4.1 Notion Importers
Notion zip, markdown, and CSV parsing are handled by `internal/notion`, alongside live workspace ingestion via `internal/notionapi` (`FetchExport`) [go/internal/notionapi/fetch.go:65-245](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L65-L245). For details, see [Notion Importers](Notion-Importers).

### 3.4.2 Exporters, CSV Safety & Generic Imports
Exporters package data into JSON and Markdown vaults or CSV files via `exporter`, guard against CSV formula injection via `csvx`, and protect against zip-slip using virtual filesystems (`VirtualFS`) [go/internal/notionapi/fetch.go:31](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L31). For details, see [Exporters, CSV Safety & Generic Imports](Exporters-CSV-Safety-and-Generic-Imports).

### 3.4.3 Starter Pack & Fixtures
First-launch seeding applies the pre-configured starter pack via `internal/starter`, while synthetic Notion export and compatibility fixtures under `fixtures/` validate the import and vault pipelines [go/README.md:19](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L19), [go/README.md:41-46](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L41-L46). For details, see [Starter Pack & Fixtures](Starter-Pack-and-Fixtures).

Sources: [go/README.md:15-20](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L15-L20), [go/internal/notionapi/fetch.go:65-245](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L65-L245)

## 3.5 Vault & Encryption Routes

The vault module (`internal/vault`) paired with `api/vault.go` and `api/encryption.go` governs passphrase and recovery-key workflows using scrypt KDF, rate-limited unlock attempts, lock/unlock endpoints, `423 Locked` error responses, and dynamic library re-encryption [go/README.md:23-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L23-L24).

For implementation details on unlocking sequences and key management, see [Vault & Encryption Routes](Vault-and-Encryption-Routes).

Sources: [go/README.md:23-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L23-L24), [go/internal/api/server.go:88-91](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L88-L91)

## 3.6 Study Engine

The study engine (`internal/study`) handles spaced repetition scheduling, streak tracking, heatmaps, skill maps, and statistics endpoints, maintaining strict functional and behavioral parity with the TypeScript study logic [go/README.md:13](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L13).

For details on the spaced repetition algorithm and skill graph calculations, see [Study Engine](Study-Engine).

Sources: [go/README.md:13](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L13), [go/internal/library/library.go:181](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L181)

---
