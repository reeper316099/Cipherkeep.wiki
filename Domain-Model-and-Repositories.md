# Domain Model & Repositories

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/compat/importers/library/data/commands/general.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/data/commands/general.json)
- [go/README.md](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md)
- [go/go.sum](https://github.com/reeper316099/Cipherkeep/blob/main/go/go.sum)
- [go/internal/api/server.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go)
- [go/internal/domain/slug.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain/slug.go)
- [go/internal/notionapi/fetch.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go)
- [go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)

</details>



## Purpose and Scope
This page provides a high-level overview of the Go backend's domain model, entity validation, slugging utilities, and JSON shard repositories ([go/internal/domain](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain) and [go/internal/repo](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo)). It also outlines the physical data layout on disk (`data/`, `activity/`, and `attachments/`).

For detailed technical specifications on specific repositories and indexing subsystems, refer to the child pages:
- For Markdown file storage, frontmatter parsing, folder/slug layout, and encrypted note handling (`_enc`), see [Notes Repository (Markdown)](Notes-Repository-Markdown).
- For full-text search indexing, wiki-links graph relations, and dashboard overview aggregations, see [Search, Links & Overview Stats](Search-Links-and-Overview-Stats).

---

## 1. Domain Model & Slugging

The Go domain layer ([go/internal/domain](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain)) defines entity schemas, validation rules, and slug generation functions that replace the legacy TypeScript models. Titles and names are normalized and converted into URL- and file-safe slugs using unicode normalization and character replacement rules ([go/internal/domain/slug.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain/slug.go)).

```mermaid
graph TD
  UserTitle["User-Provided Title / Name"] -->|passed to| SlugifyFunc["domain.Slugify (go/internal/domain/slug.go:17)"]
  SlugifyFunc -->|normalizes and strips accents| SafeSlug["File- and URL-Safe Slug"]
  UserTitle -->|matched via| NormalizeTitleFunc["domain.NormalizeTitle (go/internal/domain/slug.go:42)"]
```

*Sources:* [go/internal/domain/slug.go:1-65](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain/slug.go#L1-L65)

---

## 2. Repositories & Collection Architecture

Cipherkeep organizes application data into logical collections (such as `commands`, `concepts`, `labs`, `log`, `projects`, `snippets`, and `questions`). Repositories manage entity lifecycles, schema validation, and persistence atop the `jsonstore` storage engine ([go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore)).

```mermaid
graph TD
  APIHandler["HTTP API / Library Bootstrap"] -->|queries repo| RepoInterface["Repo Interface / Collection Repos"]
  RepoInterface -->|manages shards| JsonShardFiles["JSON Shard Files on Disk"]
  JsonShardFiles -->|persists via| StoreEngine["jsonstore Engine (go/internal/jsonstore)"]
```

*Sources:* [go/README.md:8-13](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L8-L13), [go/internal/api/server.go:1-73](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L1-L73)

---

## 3. Data Layout on Disk

Cipherkeep stores all user data within a configurable data directory (`CIPHERKEEP_DATA_DIR`). The data layout separates structured JSON shards, Markdown notes, activity tracking logs, and binary attachments.

```mermaid
graph TD
  DataRoot["Data Directory (CIPHERKEEP_DATA_DIR)"] -->|contains| DataFolder["data/"]
  DataRoot -->|contains| ActivityFolder["activity/"]
  DataRoot -->|contains| AttachmentsFolder["attachments/"]
  DataFolder -->|shards collections| JsonShards["commands/, concepts/, labs/, projects/, etc."]
  DataFolder -->|stores notes| NotesFolder["notes/ (Markdown + _enc/)"]
  ActivityFolder -->|tracks history| ActivityLogs["Activity Log Shards"]
  AttachmentsFolder -->|holds binaries| BinaryFiles["Binary Assets & Files"]
```

*Sources:* [go/README.md:6-29](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L6-L29), [go/internal/api/server.go:56-73](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go#L56-L73)

---

## 4. Child Pages Overview

- **[Notes Repository (Markdown)](Notes-Repository-Markdown)**: Details the Markdown storage engine, YAML frontmatter serialization, folder and slug layouts, encrypted notes under `_enc/`, file system watcher integration, and recoding mechanisms ([go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)).
- **[Search, Links & Overview Stats](Search-Links-and-Overview-Stats)**: Covers full-text BM25 search indexing with prefix/typo matching, wiki-link and backlink graph resolution, and dashboard overview data aggregation ([go/internal/search](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/search), [go/internal/links](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links)).

---
