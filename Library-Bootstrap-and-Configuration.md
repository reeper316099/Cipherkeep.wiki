# Library Bootstrap & Configuration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/compat/importers/library/config/settings.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/config/settings.json)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/internal/desktop/desktop.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/desktop/desktop.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)

</details>



## Purpose & Scope
This page details the library bootstrap lifecycle, data directory resolution, instance locking, `meta.json` data versioning, configuration management (`settings.json`, `categories.json`, `skills.json`), background backups, event pub/sub, and the `Close` and `Reload` lifecycle within the Go backend package [go/internal/library](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library) and the desktop shell ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app)).

---

## 1. Data Directory Resolution & Pointer Management
Cipherkeep resolves its root data directory (`dataDir`) by inspecting environment variables, operating system conventions, and a local session pointer file (`.desktop-session/location.json`) left behind when a user moves their library.

- **`DefaultDataDir`**: Resolves paths based on `CIPHERKEEP_DATA_DIR` or platform standards (macOS `Library/Application Support/Cipherkeep`, Linux `$XDG_CONFIG_HOME/Cipherkeep`, Windows `%APPDATA%\Cipherkeep`) [go/internal/desktop/desktop.go:26-51](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/desktop/desktop.go#L26-L51).
- **`ResolveDataDir`**: Inspects the pointer file created by library migration workflows to discover custom data locations [go/internal/desktop/desktop.go:58-73](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/desktop/desktop.go#L58-L73).
- **`ValidateNewDataDir`**: Ensures target folders are absolute, non-nested, and either empty or existing valid Cipherkeep data roots [go/internal/desktop/desktop.go:116-154](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/desktop/desktop.go#L116-L154).

Sources: [go/internal/desktop/desktop.go:26-185](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/desktop/desktop.go#L26-L185)

---

## 2. Library Bootstrap Lifecycle (`library.Open`)
The server initialization routine is encapsulated in `library.Open()`, which validates the absolute path, ensures directory creation, acquires an instance lock, bootstraps `meta.json`, initializes configuration files, mounts collection repositories, and attaches search and link indexes [go/internal/library/library.go:77-183](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L77-L183).

Title: Library Bootstrap and Initialization Flow
```mermaid
graph TD
    subgraph "NaturalLanguageSpace:Bootstrap"
        A["RequestAppStartup"] --> B["ResolveDataDir"]
    end
    subgraph "CodeEntitySpace:Initialization"
        B --> C["library.Open(o Options)"]
        C --> D["filepath.Abs & os.MkdirAll"]
        D --> E["jsonstore.AcquireInstanceLock(dir)"]
        E --> F["jsonstore.NewBackupManager(...)"]
        F --> G["jsonstore.NewStore(dir, backups, codec)"]
        G --> H["os.Stat(meta.json) & AtomicWriteJSON"]
        H --> I["jsonstore.Open('config/settings.json')"]
        H --> J["jsonstore.Open('config/categories.json')"]
        H --> K["jsonstore.Open('config/skills.json')"]
        I --> L["repo.NewNoteRepo & repo.NewJSONRepo"]
        J --> L
        K --> L
        L --> M["search.NewIndex & r.OnUpsert"]
        M --> N["jsonstore.Store.Watch()"]
        N --> O["links.New & NewActivityLog & NewStudyService"]
    end
```
Sources: [go/internal/library/library.go:77-183](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L77-L183), [go/app/main.go:60-87](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L60-L87)

---

## 3. Configuration & Schemas
Configuration files are stored under the `config/` namespace within the storage engine and managed via typed JSON file wrappers:

- **Settings**: Governs UI preferences (`theme`, `accent`, `density`, `blurSensitive`, `notionApiEnabled`, `vimMode`, `backupKeep`, `backupIntervalHours`, `studyNewPerDay`, `sanitizePatterns`) [fixtures/compat/importers/library/config/settings.json:1-16](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/config/settings.json#L1-L16). Opened with `domain.DefaultSettings` and validation rules [go/internal/library/library.go:123-127](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L123-L127).
- **Categories**: Maps collection names to category option arrays [go/internal/library/library.go:128-132](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L128-L132).
- **Skills**: Manages domain skill weightings and aliases with version migration support (e.g., migrating version 1 skills to version 2 via `domain.MigrateSkillsV1`) [go/internal/library/library.go:133-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L133-L138).

Sources: [go/internal/library/library.go:123-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L123-L138), [fixtures/compat/importers/library/config/settings.json:1-16](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/config/settings.json#L1-L16)

---

## 4. Background Services & Backups
Upon opening a library, background tasks such as automated backups and file system watching are scheduled:

- **Launch Backups**: Controlled by `LaunchBackupDelay` (defaulting to 3 seconds), `Backups.CreateIfStale()` runs asynchronously to ensure a recovery snapshot exists without delaying initial window rendering [go/internal/library/library.go:115-121](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L115-L121).
- **Filesystem Watchers**: Depending on `Watch` and `WatchInBackground` options, file monitoring starts either synchronously or asynchronously via background goroutines (`repo.NoteRepo.StartWatch` and `jsonstore.Store.Watch`) to detect hand edits [go/internal/library/library.go:31-35](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L31-L35), [go/internal/library/library.go:161-175](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L161-L175).

Sources: [go/internal/library/library.go:115-175](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L115-L175)

---

## 5. Event Pub/Sub & Live Reload Architecture
The `Library` struct implements an internal publish-subscribe mechanism that translates storage notifications (`invalid`, `quarantine`, `reload`) and repository mutations (`upsert`, `remove`, `rebuild`) into unified application-level `Event` objects [go/internal/library/library.go:37-44](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L37-L44), [go/internal/library/library.go:103-105](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L103-L105), [go/internal/library/library.go:157-159](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L157-L159).

Title: Event Bus and Live Reload Signal Propagation
```mermaid
graph TD
    subgraph "NaturalLanguageSpace:FileSystemChanges"
        A["HandEditJsonShard"] --> B["FsWatcherDetectsChange"]
        C["EditMarkdownNote"] --> B
    end
    subgraph "CodeEntitySpace:StoreAndRepos"
        B --> D["jsonstore.Store.Watch()"]
        D --> E["store.OnReload / OnInvalid / OnQuarantine"]
        C --> F["repo.NoteRepo / repo.JSONRepo"]
        F --> G["r.OnUpsert / OnRemove / OnRebuild"]
    end
    subgraph "CodeEntitySpace:EventBus"
        E --> H["Library.emit(Event{Kind})"]
        G --> H
        H --> I["Library.Subscribe() channels"]
        I --> J["App.onOpen (Wails ck:event emission)"]
    end
```
Sources: [go/internal/library/library.go:103-106](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L103-L106), [go/internal/library/library.go:156-160](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L156-L160), [go/app/app.go:107-138](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L107-L138)

---

## 6. Lifecycle Management (`Close`)
The open `Library` instance coordinates cleanup of resources, releasing underlying repository watchers, closing the JSON store, and releasing the exclusive OS instance lock if owned by the caller [go/internal/library/library.go:67-95](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L67-L95).

Sources: [go/internal/library/library.go:77-95](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L77-L95)

---
