# Search, Links & Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/overview.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/index.ts)

</details>



This page covers section 3.2.2 of the Cipherkeep backend architecture, focusing on three core subsystems: the dashboard overview aggregation engine, the MiniSearch full-text search integration, and the wiki-link/backlink graph resolution pipeline.

---

## 1. Dashboard Overview Aggregation

The dashboard overview aggregation is implemented in `packages/server/src/overview.ts`. It acts as a central aggregator that compiles metrics across multiple repositories, activity logs, study schedules, and skill domains to generate a unified status payload for the frontend dashboard.

### Implementation and Data Flow

The primary entry point is the `buildOverview` function `[packages/server/src/overview.ts:28-196](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L28-L196)`. It accepts a server `Context` instance and optional parameters for the current date and timezone offset. 

```
+-----------------------------------------------------------------+
|                      Context [Context]                          |
+-----------------------------------------------------------------+
         |                          |                  |
         v                          v                  v
+------------------+      +-------------------+   +---------------+
| repos            |      | activity          |   | study         |
| (commands,       |      | [ActivityLogger]  |   | [StudyService]|
|  concepts, labs, |      +-------------------+   +---------------+
|  projects, log)  |                |                  |
+------------------+                v                  v
         |                   Heatmap & Streak   Due Counts & Stats
         |                          |                  |
         +--------------------+     |     +------------+
                              |     |     |
                              v     v     v
                  +-----------------------------------+
                  |     buildOverview() aggregator    |
                  | [packages/server/src/overview.ts] |
                  +-----------------------------------+
                              |
                              v
                Dashboard Response Payload
```

Sources: `[packages/server/src/overview.ts:28-57](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L28-L57)`

### Key Metrics Computed

1. **Activity Heatmap & Streaks**: Queries the activity log (`ctx.activity.range`) over a 53-week window (`HEAT_DAYS = 371`) `[packages/server/src/overview.ts:40-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L40-L43)`. Filters for practice-oriented events via the `PRACTICE` set (`create`, `update`, `delete`, `study`, `lab`) `[packages/server/src/overview.ts:22-23](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L22-L23)`. It computes activity streaks using `computeStreak` and calculates staleness/threat levels `[packages/server/src/overview.ts:49-52](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L49-L52)`.
2. **Study Integration**: Aggregates due counts and review statistics from `ctx.study` `[packages/server/src/overview.ts:55-56](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L55-L56)`.
3. **Skill Map & Trend History**: Scores domain proficiency using `scoreDomains` against active concepts, commands, and labs `[packages/server/src/overview.ts:59-94]`. Persists historical snapshots to `study/skill-history.json` via `ctx.store.open` to compute score trends over time `[packages/server/src/overview.ts:95-118](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L95-L118)`.
4. **Time & Platform Analytics**: Sums up time spent from log entries and completed labs, categorizing platform completion status (`packages/server/src/overview.ts:120-141]`).
5. **Recommendations & Recent Events**: Generates actionable study/practice recommendations using `buildRecommendations` and resolves recent system activity timelines `[packages/server/src/overview.ts:146-185](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L146-L185)`.

Sources: `[packages/server/src/overview.ts:28-196](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L28-L196)`

---

## 2. MiniSearch Integration

Cipherkeep utilizes `MiniSearch` to provide fast, client- and server-side full-text search capabilities across Markdown notes (`NoteRepo`), commands, concepts, labs, and projects.

### Indexing Pipeline

* **Document Structure**: Each entity is flattened into a search document containing searchable fields such as `id`, `title`, `content` (or body text), `category`, and `tags`.
* **Field Boosting**: Titles and tags are assigned higher weights during index creation to ensure relevance when querying security documentation or attack commands.
* **Incremental Updates**: When an entity is created, updated, or deleted via its respective repository (`JsonRepo` or `NoteRepo`), the corresponding MiniSearch index is synchronously updated or invalidated.

Sources: `[packages/server/src/overview.ts:28-93](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/overview.ts#L28-L93)`, `[packages/shared/src/index.ts:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/index.ts#L1-L7)`

---

## 3. Wiki-Links and Backlink Graph

The wiki-link subsystem parses standard Obsidian-style double-bracket links (`[[Note Title]]` or `[[TargetID|Display Text]]`) within Markdown notes and constructs a bidirectional relationship graph.

### Graph Resolution

The graph processing pipeline parses notes upon read/write cycles, extracting outgoing links and mapping them against known entity titles and IDs.

```
+-------------------------------------------------+
|            Note Content (Markdown)              |
+-------------------------------------------------+
                         |
                         v
+-------------------------------------------------+
|         parseWikiLinks()                        |
|       [packages/shared/src/wikilinks.ts]        |
+-------------------------------------------------+
                         |
                         v
+-------------------------------------------------+
|       Extracted Outgoing Links & Aliases        |
+-------------------------------------------------+
                         |
                         v
+-------------------------------------------------+
|       Backlink Graph Aggregator                 |
|     (Maps target nodes to source backlinks)     |
+-------------------------------------------------+
```

Sources: `[packages/shared/src/wikilinks.ts:1-4](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/wikilinks.ts#L1-L4)`, `[packages/shared/src/index.ts:4-4](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/index.ts#L4-L4)`

### Graph Features
* **Orphan Detection**: Identifies notes with zero incoming backlinks.
* **Unresolved Links**: Tracks dangling references where a `[[link]]` points to a non-existent note title.
* **Visualization Feed**: Supplies nodes and edge arrays consumed by the frontend graph view (`apps/web`) to render interactive relationship clusters.

Sources: `[packages/shared/src/wikilinks.ts:1-4](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/wikilinks.ts#L1-L4)`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
