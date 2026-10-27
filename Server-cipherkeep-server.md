# Server (@cipherkeep/server)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.prettierignore](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.prettierignore)
- [packages/server/package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/package.json)
- [packages/server/src/app.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts)
- [packages/server/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts)
- [packages/server/test/import.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts)

</details>



The `@cipherkeep/server` package provides the backend runtime for Cipherkeep, implemented using Fastify and integrating closely with `@cipherkeep/jsonstore` for atomic data storage. It manages server bootstrapping, context initialization, cryptographic vault states, data repositories, custom search and linking indices, import/export pipelines, and study engine services. 

For comprehensive details on specific subsystems, refer to the child pages:
- Context & Configuration: See [Context & Configuration](Context-and-Configuration)
- Repositories & Data Model: See [Repositories & Data Model](Repositories-and-Data-Model)
- HTTP API Layer: See [HTTP API Layer](HTTP-API-Layer)
- Import & Export Pipeline: See [Import & Export Pipeline](Import-and-Export-Pipeline)
- Vault & Encryption Routes: See [Vault & Encryption Routes](Vault-and-Encryption-Routes)
- Study Engine Service: See [Study Engine Service](Study-Engine-Service)

Sources: [packages/server/package.json:1-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/package.json#L1-L32), [packages/server/src/index.ts:1-56](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L1-L56)

```mermaid
graph TD
  subgraph "Natural Language Space"
    ServerBoot["Server Startup"]
    ContextInit["Context & Config"]
    APIEndpoints["HTTP API Routes"]
    VaultControl["Vault Security"]
  end

  subgraph "Code Entity Space"
    startServer["startServer()"] --> createContext["createContext()"]
    createContext --> buildApp["buildApp()"]
    buildApp --> registerVaultRoutes["registerVaultRoutes()"]
    startServer --> Vault["Vault"]
  end

  ServerBoot --> startServer
  ContextInit --> createContext
  APIEndpoints --> buildApp
  VaultControl --> registerVaultRoutes
```
Sources: [packages/server/src/index.ts:44-144](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L44-L144), [packages/server/src/app.ts:1-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L1-L19)

## 3.1 Context & Configuration

The context bootstrap process initializes the application runtime state, resolving data directory paths, loading configuration files (such as settings, categories, and skills JSON schemas), establishing an event bus, and maintaining an activity log. 

For full details on data directory resolution, config lifecycle, and event handling, see [Context & Configuration](Context-and-Configuration).

Sources: [packages/server/src/index.ts:119-144](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L119-L144)

## 3.2 Repositories & Data Model

Cipherkeep organizes data into distinct collections via the `JsonRepo` abstraction and shared Zod schemas. 

For details on entity structures, see [Repositories & Data Model](Repositories-and-Data-Model).

### 3.2.1 NoteRepo (Markdown Notes)
Notes are stored as markdown files with frontmatter, utilizing folder/slug layouts and supporting encrypted storage variants (`_enc/`), file watcher integration, and recoding. For details, see [NoteRepo (Markdown Notes)](NoteRepo-Markdown-Notes).

### 3.2.2 Search, Links & Overview
The server indexes entities using `SearchIndex` (backed by MiniSearch), maintains a wiki-link/backlink graph, and aggregates dashboard overview statistics via `buildOverview`. For details, see [Search, Links & Overview](Search-Links-and-Overview).

```mermaid
graph TD
  subgraph "Code Entity Space"
    Query["queryEntities()"] --> JsonRepo["JsonRepo"]
    NoteRepo["NoteRepo"] --> JsonStore["@cipherkeep/jsonstore"]
    Search["SearchIndex"] --> MiniSearch["minisearch"]
    Overview["buildOverview()"] --> Query
  end
  
  Query -.-> NoteRepo
```
Sources: [packages/server/src/app.ts:21-22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L21-L22), [packages/server/src/index.ts:24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L24)

Sources: [packages/server/src/app.ts:18-22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L18-L22)

## 3.3 HTTP API Layer

The HTTP API layer uses Fastify for app wiring, enforcing bearer token authentication (`token`), handling CRUD operations, metadata, and search routes, and serving the static UI bundle with strict Content Security Policy headers (`UI_CSP`).

For full routing specifications, static file serving mechanics, and error handling, see [HTTP API Layer](HTTP-API-Layer).

Sources: [packages/server/src/app.ts:47-99](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L47-L99), [packages/server/src/index.ts:44-57](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L44-L57)

## 3.4 Import & Export Pipeline

Data migration is handled via preview/commit/undo semantics. The pipeline supports multiple import strategies, Notion zip/markdown/CSV/JSON parsing, custom exporters, and zip-slip security guards.

For details on importer logic and file parsing, see [Import & Export Pipeline](Import-and-Export-Pipeline).

### 3.4.1 Notion API Importer
Live Notion workspace ingestion is supported through the integration token runner and associated tests. For details, see [Notion API Importer](Notion-API-Importer).

### 3.4.2 Starter Pack & Fixtures
First-launch seeding applies a pre-configured starter pack, while synthetic Notion export fixtures validate the import pipeline. For details, see [Starter Pack & Fixtures](Starter-Pack-and-Fixtures).

Sources: [packages/server/test/import.test.ts:30-48](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts#L30-L48), [packages/server/src/app.ts:33-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L33-L45)

## 3.5 Vault & Encryption Routes

Vault controls manage passphrase and recovery-key workflows, providing lock and unlock endpoints, attempt rate-limiting (`AttemptLimiter`), and dynamic library re-encryption.

For implementation details on unlocking sequences and key management, see [Vault & Encryption Routes](Vault-and-Encryption-Routes).

Sources: [packages/server/src/index.ts:60-117](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts#L60-L117), [packages/server/src/app.ts:19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/app.ts#L19)

## 3.6 Study Engine Service

The study engine computes spaced repetition scheduling schedules, manages skills maps, aggregates study statistics, and exposes dedicated server-side endpoints for active learning workflows.

For details on the spaced repetition algorithm and skill graph calculations, see [Study Engine Service](Study-Engine-Service).

Sources: [packages/server/package.json:11-23](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/package.json#L11-L23)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
