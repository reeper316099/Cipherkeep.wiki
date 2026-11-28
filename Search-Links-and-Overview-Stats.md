# Search, Links & Overview Stats

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-migration/phase-0-baseline-and-scaffold.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md)
- [docs/go-migration/phase-1-storage-engine.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-1-storage-engine.md)
- [docs/go-migration/phase-2-domain-search-study.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)

</details>



This page covers section 3.2.2 of the Cipherkeep backend architecture, focusing on three core subsystems implemented in Go under [go/internal](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal): the custom BM25 full-text search index (`search`), the wiki-link and backlink graph resolution engine (`links`), and the dashboard overview and metrics aggregation subsystem (`library` and `study`).

---

## 1. BM25 Full-Text Search Index ([go/internal/search](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/search))

Cipherkeep replaces client-side search engines with a custom Go-native BM25 search index (`search.Index`) designed to match MiniSearch scoring parameters, field boosts, and query syntax [docs/go-migration/phase-2-domain-search-study.md:30-32](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L30-L32).

### Indexing Pipeline & Tokenization

* **Document Attachment**: Repositories are attached to the search index via `search.Index.Attach(r)` during library bootstrap [go/internal/library/library.go:153-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L153-L156).
* **Tokenization**: Words are tokenized in parallel using a robust tokenizer that handles separators, dashes, and Unicode characters identically across platforms [docs/go-migration/phase-2-domain-search-study.md:30-32](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L30-L32).
* **Field Boosting**: Titles and tags are assigned higher scoring weights to prioritize exact matches on critical security metadata.
* **Filter Criteria**: Supports prefixed query operators such as `cmd:`, `tag:`, `cat:`, `status:`, and `type:` during evaluation [docs/go-migration/phase-2-domain-search-study.md:17-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L19).

```mermaid
graph TD
  sub5["NoteRepo & JSONRepo"] -->|Upsert/Remove| sub6["search.Index.Attach"]
  sub6 -->|Parallel Tokenizer| sub7["BM25 Scoring Engine"]
  sub7 -->|Query Filters cmd/tag/cat| sub8["Ranked Search Results"]
```
Sources: [go/internal/library/library.go:153-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L153-L156), [docs/go-migration/phase-2-domain-search-study.md:17-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L19)

---

## 2. Wiki-Links and Backlink Graph ([go/internal/links](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links))

The `links` package ([go/internal/links](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links)) processes Obsidian-style double-bracket links (`[[Note Title]]` or `[[TargetID|Display Text]]`) and typed relations across Markdown notes and JSON shards to build a bidirectional relationship graph [docs/go-migration/phase-2-domain-search-study.md:17-20](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L20).

### Graph Resolution Pipeline

The graph index initializes by scanning repository collections via `links.New(lib.Repos)` ([go/internal/library/library.go:179-179](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L179)). It extracts outgoing references, resolves target entity IDs or titles, and constructs adjacency lists for backlinks.

```mermaid
graph TD
  sub9["domain entities & notes"] -->|Parse Wiki-Links| sub10["links.New()"]
  sub10 -->|Adjacency Mapping| sub11["Backlink & Outgoing Graph"]
  sub11 -->|Orphan & Dangling Check| sub12["Graph Visualization API"]
```
Sources: [go/internal/library/library.go:179-179](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L179), [docs/go-migration/phase-2-domain-search-study.md:17-20](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L20)

### Graph Features
* **Backlink & Outgoing Mapping**: Tracks bidirectional traversal between connected cybersecurity notes, commands, and labs.
* **Orphan & Unresolved Detection**: Identifies isolated nodes with zero incoming links and flags dangling references pointing to missing titles.
* **Graph Feed**: Supplies structured node and edge payloads to the frontend graph view ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)) [docs/go-migration/phase-2-domain-search-study.md:17-20](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L20).

Sources: [docs/go-migration/phase-2-domain-search-study.md:17-20](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L20)

---

## 3. Dashboard Overview Aggregation (`library` & `study`)

The dashboard aggregation engine compiles status metrics across repositories, activity logs (`ActivityLog`), study schedules (`StudyService`), and skill domain maps [docs/go-migration/phase-2-domain-search-study.md:17-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L22).

### Implementation and Data Flow

During `library.Open`, the backing stores, study service, activity log, and search/link indices are wired together into a unified `Library` struct ([go/internal/library/library.go:46-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L46-L74), [go/internal/library/library.go:140-182](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L140-L182)).

```mermaid
graph TD
  sub13["jsonstore.Store"] -->|Load Shards & Meta| sub14["library.Open"]
  sub14 -->|Initialize Repos| sub15["repo.NoteRepo & JSONRepo"]
  sub14 -->|Attach Indices| sub16["search.Index & links.Index"]
  sub14 -->|Bind Services| sub17["ActivityLog & StudyService"]
  sub17 -->|Overview Stats| sub18["Dashboard & UI Event Stream"]
```
Sources: [go/internal/library/library.go:46-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L46-L74), [go/internal/library/library.go:140-182](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L140-L182)

### Aggregated Metrics
* **Activity Heatmaps & Streaks**: Aggregates practice-oriented events over time windows to compute current streaks, threat levels, and staleness metrics [docs/go-migration/phase-2-domain-search-study.md:17-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L22).
* **Study Queue & Spaced Repetition**: Queries review due counts and SM-2 scheduling statistics from `StudyService` [docs/go-migration/phase-2-domain-search-study.md:17-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L22).
* **Skill Map & Proficiency Scoring**: Computes domain proficiency across active concepts, commands, and labs, tracking score trends over historical snapshots [docs/go-migration/phase-2-domain-search-study.md:17-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L22).

Sources: [go/internal/library/library.go:46-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L46-L74), [go/internal/library/library.go:140-182](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go#L140-L182), [docs/go-migration/phase-2-domain-search-study.md:17-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L17-L22)

---
