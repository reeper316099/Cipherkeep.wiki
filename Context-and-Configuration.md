# Context & Configuration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/index.ts)
- [packages/server/src/activity.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts)
- [packages/server/src/config-files.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts)
- [packages/server/src/context.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts)
- [packages/server/src/util.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/util.ts)
- [packages/server/test/persistence.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts)

</details>



## Purpose & Scope
This page details the context bootstrap lifecycle, data directory resolution, configuration files (`settings.json`, `categories.json`, `skills.json`), the internal event bus, and the append-only activity log within `@cipherkeep/server`. The server context acts as the central orchestrator linking the storage layer (`@cipherkeep/jsonstore`), repositories, search/link indexes, and background services.

---

## 1. Data Directory Resolution (`resolveDataDir`)
Cipherkeep resolves its root data directory (`dataDir`) by inspecting environment variables, operating system conventions, and user home paths. The priority order handles environment variable overrides (`CIPHERKEEP_DATA_DIR` or `XDG_CONFIG_HOME`), followed by platform-specific defaults (macOS `Library/Application Support`, Linux `.config`, Windows `AppData\Roaming`).

Sources: `packages/server/test/persistence.test.ts:70-90`

---

## 2. Context Bootstrap & Lifecycle (`createContext`)
The server initialization routine is encapsulated in `createContext()`, which ensures directory existence, acquires a single-instance lock via `acquireInstanceLock()`, initializes backups, opens configuration files through `JsonStore`, instantiates collection repositories (`NoteRepo` and `JsonRepo`), binds search and link indexes, and configures the event bus [packages/server/src/context.ts:54-150](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L54-L150).

Title: Context Bootstrap and Initialization Flow
```mermaid
graph TD
    subgraph "NaturalLanguageSpace:Bootstrap"
        A["RequestServerStart"] --> B["ResolveDataDir"]
    end
    subgraph "CodeEntitySpace:Initialization"
        B --> C["createContext(opts)"]
        C --> D["fs.mkdir(dataDir)"]
        D --> E["acquireInstanceLock(dataDir)"]
        E --> F["new BackupManager(...)"]
        F --> G["new JsonStore(dataDir, backups, codec)"]
        G --> H["store.open('config/settings.json')"]
        G --> I["store.open('config/categories.json')"]
        G --> J["store.open('config/skills.json')"]
        H --> K["Initialize Collections"]
        I --> K
        J --> K
        K --> L["NoteRepo & JsonRepo Init"]
        L --> M["SearchIndex & LinkIndex Attach"]
        M --> N["store.watch()"]
        N --> O["ActivityLog & StudyService Bind"]
    end
```
Sources: `packages/server/src/context.ts:54-150`, `packages/server/test/persistence.test.ts:70-90`

---

## 3. Configuration Files & Schemas (`config-files.ts`)
The server defines strict Zod schemas for user settings, categories, domain skills, and document templates stored under the `config/` namespace via `JsonStore`.

- **SettingsSchema**: Defines UI preferences (`theme`, `accent`, `density`, `blurSensitive`, `notionApiEnabled`, `vimMode`, `backupKeep`, `backupIntervalHours`, `studyNewPerDay`, `sanitizePatterns`) [packages/server/src/config-files.ts:4-21](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts#L4-L21).
- **CategoriesSchema**: Maps collection names to category option arrays (`name`, optional `color`) [packages/server/src/config-files.ts:24-36](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts#L24-L36).
- **SkillsSchema**: Manages domain skill weightings and aliases (`name`, `weight`, `aliases`) [packages/server/src/config-files.ts:38-44](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts#L38-L44). Includes migration support (`migrateSkillsV1`) to backfill aliases for version 1 skill data [packages/server/src/config-files.ts:51-58](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts#L51-L58).
- **TemplateSchema**: Specifies structural markdown templates per collection name (`commands`, `concepts`, `labs`, `log`) [packages/server/src/config-files.ts:60-108](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/config-files.ts#L60-L108).

Sources: `packages/server/src/config-files.ts:1-108`

---

## 4. Event Bus & Live Reload Architecture
The `Context` object houses an `EventEmitter` (`bus`) that translates storage layer notifications (`JsonStore` events like `invalid`, `quarantine`, `reload`) and repository mutations (`upsert`, `remove`, `rebuild`) into unified application-level signals [packages/server/src/context.ts:48-52](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L48-L52), [packages/server/src/context.ts:68-71](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L68-L71), [packages/server/src/context.ts:115-117](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/context.ts#L115-L117).

Title: Event Bus and Live Reload Signal Propagation
```mermaid
graph TD
    subgraph "NaturalLanguageSpace:FileSystemChanges"
        A["HandEditJsonShard"] --> B["FsWatcherDetectsChange"]
        C["EditMarkdownNote"] --> B
    end
    subgraph "CodeEntitySpace:StoreAndRepos"
        B --> D["JsonStore.watch()"]
        D --> E["store.on('reload' | 'invalid' | 'quarantine')"]
        C --> F["NoteRepo / JsonRepo"]
        F --> G["repo.emit('upsert' | 'remove' | 'rebuild')"]
    end
    subgraph "CodeEntitySpace:EventBus"
    E --> H["EventEmitter bus.emit('reload')"]
    G --> I["EventEmitter bus.emit('change', {collection, id, kind})"]
    H --> J["SearchIndex & LinkIndex Update"]
    I --> J
    end
```
Sources: `packages/server/src/context.ts:68-71`, `packages/server/src/context.ts:113-118`, `packages/server/test/persistence.test.ts:35-67`

---

## 5. Activity Log (`ActivityLog`)
The `ActivityLog` class manages append-only monthly audit logs stored as JSON Lines (`activity/YYYY-MM.jsonl`) using `JsonStore` and its keyed mutex [packages/server/src/activity.ts:13-28](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L13-L28). It intentionally avoids recording sensitive note contents, tracking strictly timestamped events (`create`, `update`, `delete`, `study`, `lab`, `import`) tied to collection IDs [packages/server/src/activity.ts:5-12](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L5-L12).

Key methods include:
- `record(ev)`: Serializes and appends an `ActivityEvent` through the codec-encoded line writer, scoped by the monthly file mutex [packages/server/src/activity.ts:20-28](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L20-L28).
- `range(fromDay, toDay)`: Aggregates events across multiple monthly files spanning `fromDay` to `toDay` [packages/server/src/activity.ts:31-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L31-L43).
- `month(yyyyMm)`: Reads, parses, and fault-tolerantly filters torn or malformed trailing lines from a specific month's JSONL file [packages/server/src/activity.ts:45-62](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/activity.ts#L45-L62).

Sources: `packages/server/src/activity.ts:1-63`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
