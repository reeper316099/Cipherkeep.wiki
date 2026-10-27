# Repositories & Data Model

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/DATA_FORMAT.md)
- [packages/server/src/repo.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/repo.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/index.ts)

</details>



## Purpose and Scope
This page provides a high-level overview of the server-side repository architecture, data models, and collection abstractions used across Cipherkeep. Repositories coordinate entity lifecycle management, schema validation, and persistence atop the `@cipherkeep/jsonstore` storage engine. 

For detailed technical specifications on specific repositories and indexing subsystems, refer to the child pages:
- For Markdown file storage, frontmatter parsing, and encryption handling, see [NoteRepo (Markdown Notes)](NoteRepo-Markdown-Notes).
- For full-text search indexing, wiki-links graph relations, and dashboard aggregations, see [Search, Links & Overview](Search-Links-and-Overview).

---

## 1. The Repo Abstraction & JsonRepo

Cipherkeep structures application data into logical collections (such as `commands`, `concepts`, `labs`, `log`, `projects`, `snippets`, and `questions`). The server defines a standard `Repo` interface extending `EventEmitter` (`packages/server/src/repo.ts:31-43`), which unifies operations across all collections including `init()`, `all()`, `get()`, `create()`, `patch()`, `remove()`, and `restore()`.

The concrete implementation `JsonRepo` (`packages/server/src/repo.ts:126-193`) bridges these collection queries to file-backed JSON shards managed by `JsonStore`. It maintains an in-memory index of entities and listens to external file reloads to trigger incremental re-indexing and event emissions.

```mermaid
graph TD
  Client["HTTP Request / Service"] -->|invokes methods| RepoInterface["Repo Interface (packages/server/src/repo.ts:31)"]
  RepoInterface -->|implemented by| JsonRepoClass["JsonRepo (packages/server/src/repo.ts:126)"]
  JsonRepoClass -->|manages shards| JsonFileShard["JsonFile<Shard>"]
  JsonFileShard -->|persists via| JsonStoreEngine["JsonStore (@cipherkeep/jsonstore)"]
```

*Sources:* `packages/server/src/repo.ts:31-193`

---

## 2. Entity Schemas & Validation

Entity structures are formally defined using Zod schemas exported from `@cipherkeep/shared`. The server uses helper utilities like `inputSchemas(name)` (`packages/server/src/repo.ts:74-81`) to automatically derive creation and patch input schemas directly from the primary collection definitions (`SCHEMAS`). 

When new records are ingested, `prepareCreate` (`packages/server/src/repo.ts:83-91`) normalizes fields (such as aliasing names or dates to titles), and `finishCreate` (`packages/server/src/repo.ts:93-105`) validates titles, computes URL-friendly slugs using `slugify`, assigns unique `ulid` identifiers (`packages/server/src/repo.ts:5`), and sets ISO timestamps for `createdAt` and `updatedAt`.

*Sources:* `packages/server/src/repo.ts:4-105`, `packages/shared/src/index.ts:1-8`

---

## 3. Sharding Strategy

To prevent locking bottlenecks and keep file sizes manageable, Cipherkeep shards collections into granular files rather than using a single monolithic database. The `shardOf(name, entity)` function (`packages/server/src/repo.ts:108-122`) maps entities to their respective physical JSON shard paths based on collection type and attributes.

```mermaid
graph TD
  InputEntity["Entity Object"] -->|passed to| ShardOfFunc["shardOf (packages/server/src/repo.ts:108)"]
  ShardOfFunc -->|commands or concepts| CatShard["data/<name>/<category>.json"]
  ShardOfFunc -->|labs| LabShard["data/labs/<platform>.json"]
  ShardOfFunc -->|log| LogShard["data/log/<yyyy-mm>.json"]
  ShardOfFunc -->|projects| ProjShard["data/projects/projects.json"]
  ShardOfFunc -->|default collections| DefaultShard["data/<name>/<name>.json"]
```

*Sources:* `packages/server/src/repo.ts:108-122`, `docs/DATA_FORMAT.md:14-18`

---

## 4. Child Pages Overview

- **[NoteRepo (Markdown Notes)](NoteRepo-Markdown-Notes)**: Details the Markdown storage engine, YAML frontmatter serialization, folder and slug layouts, encrypted notes under `_enc/`, file system watcher integration, and recoding mechanisms.
- **[Search, Links & Overview](Search-Links-and-Overview)**: Covers the MiniSearch-powered full-text search index, wiki-link and backlink graph resolution, and dashboard overview data aggregation.

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
