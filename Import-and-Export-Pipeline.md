# Import & Export Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.prettierignore](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.prettierignore)
- [docs/NOTION_IMPORT.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md)
- [packages/server/package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/package.json)
- [packages/server/src/export.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts)
- [packages/server/src/import/commit.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts)
- [packages/server/test/import.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts)

</details>



## Purpose and Scope

The Import & Export Pipeline coordinates data ingestion and serialization for Cipherkeep via `@cipherkeep/server`. It supports importing offline Notion Markdown/CSV/JSON exports and native JSON archives, alongside exporting internal entities back into structured Markdown with YAML frontmatter, CSV, and JSON formats. 

This is a parent page providing a high-level overview of import strategies, preview/commit/undo workflows, parser architectures, and exporters. For live workspace ingestion, see [Notion API Importer](Notion-API-Importer). For bootstrap seeding and test fixtures, see [Starter Pack & Fixtures](Starter-Pack-and-Fixtures).

Sources: `packages/server/src/import/commit.ts` [packages/server/src/import/commit.ts:1-186](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L1-L186), `packages/server/src/export.ts` [packages/server/src/export.ts:1-225](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts#L1-L225), `docs/NOTION_IMPORT.md` [docs/NOTION_IMPORT.md:1-36](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L1-L36)

---

## Preview, Commit & Undo Semantics

The import process separates execution into three distinct API phases: parsing/previewing, committing, and reverting (`undo`). 

1. **Preview (`POST /import/preview`)**: Ingests uploaded archives or directories, parses databases and markdown files via virtual file systems (`VirtualFs`), resolves relations, and computes a migration `Plan` without modifying persistent storage [docs/NOTION_IMPORT.md:3-4](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L3-L4).
2. **Commit (`POST /import/commit`)**: Executes `commitPlan()` in `packages/server/src/import/commit.ts`. Before writing any new entities, it automatically triggers a `pre-import` backup via `BackupsManager` and stores a commit manifest under `imports/<id>/manifest.json` [packages/server/src/import/commit.ts:90-93](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L90-L93), [docs/NOTION_IMPORT.md:4-6](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L4-L6).
3. **Undo (`POST /import/undo/:id`)**: Reverts changes using the pre-import backup snapshot [docs/NOTION_IMPORT.md:5](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L5).

```mermaid
graph TD
  Client["Client"] -->|"POST /import/preview"| Preview["preview() / VirtualFs"]
  Preview -->|"Returns Plan & previewId"| Client
  Client -->|"POST /import/commit"| Commit["commitPlan()"]
  Commit -->|"Create pre-import backup"| Backup["BackupsManager"]
  Commit -->|"Write entities & manifest"| Store["JsonRepo / JsonStore"]
  Client -->|"POST /import/undo/:id"| Undo["Restore snapshot"]
```
*Figure 1: Import Lifecycle Architecture bridging request endpoints to storage layers.*

Sources: `packages/server/src/import/commit.ts` [packages/server/src/import/commit.ts:84-94](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L84-L94), `docs/NOTION_IMPORT.md` [docs/NOTION_IMPORT.md:1-6](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L1-L6)

---

## Import Strategies and Merging

When incoming entities collide with existing vault items, `commitPlan` and `mergePatch` determine how fields are combined based on the chosen strategy [packages/server/src/import/commit.ts:39-61](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L39-L61).

- **`update-empty-only` (Default)**: Fills only empty fields (`isEmpty(cur) && !isEmpty(v)`), and computes unions for collection fields like `tags`, `links`, and relation arrays (`commandIds`, `conceptIds`), ensuring user edits are never overwritten [packages/server/src/import/commit.ts:50-58](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L50-L58), [docs/NOTION_IMPORT.md:33-34](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L33-L34).
- **`overwrite`**: Overwrites existing fields with incoming values unless explicitly skipped [packages/server/src/import/commit.ts:48-49](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L48-L49).
- **`skip`**: Skips conflicting records entirely [packages/server/src/import/commit.ts:185-186](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L185-L186).
- **`keep-both`**: Ignores identity matching (`importRef` or normalized title) and duplicates records [docs/NOTION_IMPORT.md:34](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L34).

Sources: `packages/server/src/import/commit.ts` [packages/server/src/import/commit.ts:39-61](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/commit.ts#L39-L61), `docs/NOTION_IMPORT.md` [docs/NOTION_IMPORT.md:31-36](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L31-L36)

---

## Notion Export Parsing Pipeline

Cipherkeep ingests standard Notion "Markdown & CSV" ZIP exports offline without requiring network connectivity [docs/NOTION_IMPORT.md:3](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L3). The parser handles several format quirks and normalization challenges:

- **Encoding & Normalization**: Strips UTF-8 BOM headers from CSV files, deduplicates `*_all.csv` database files, and normalizes file paths via `NFC` normalization [docs/NOTION_IMPORT.md:12-14](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L12-L14).
- **Relations & Links**: Parses relation cells (`Title (url-encoded/path.md)`) and relative paths, resolving them to entity IDs or flagging them as warnings [docs/NOTION_IMPORT.md:15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L15).
- **Frontmatter & Properties**: Parses `Key: value` property blocks under database row pages, storing unmapped keys inside `extras.notionProperties` [docs/NOTION_IMPORT.md:16](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L16).
- **Attachments**: Copies local media references to `attachments/<hash>/` and rewrites links using the internal `ck://attachments/` protocol [docs/NOTION_IMPORT.md:28](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L28).

```mermaid
graph TD
  Zip["ZIP / Folder Archive"] -->|"adm-zip extraction"| VFS["VirtualFs"]
  VFS -->|"Papa.parse CSV"| DB["Database CSV Parser"]
  VFS -->|"YAML frontmatter / Markdown"| MD["Page Parser"]
  DB -->|Normalized Entities| Plan["Plan Generation"]
  MD -->|Normalized Entities| Plan
  Plan -->|"commitPlan()"| TargetRepo["JsonRepo Collections"]
```
*Figure 2: Data transformation flow from raw archives to persistent repositories.*

Sources: `packages/server/package.json` [packages/server/package.json:15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/package.json#L15), `docs/NOTION_IMPORT.md` [docs/NOTION_IMPORT.md:1-30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/NOTION_IMPORT.md#L1-L30)

---

## Exporters & Serialization

The server provides export endpoints (`/export/json`, `/export/markdown`, `/export/csv`) to serialize vault entities back into standard flat files [packages/server/test/import.test.ts:39-41](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts#L39-L41).

`entityFile()` in `packages/server/src/export.ts` maps each collection (`commands`, `concepts`, `labs`, `projects`, `log`, `notes`, `snippets`) into well-structured Markdown with YAML frontmatter [packages/server/src/export.ts:127-225](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts#L127-L225).

```typescript
// Example frontmatter helper from packages/server/src/export.ts
function fm(data: Record<string, unknown>): string {
  const clean = Object.fromEntries(
    Object.entries(data).filter(
      ([, v]) => v !== undefined && v !== '' && !(Array.isArray(v) && !v.length),
    ),
  );
  return `---\n${YAML.stringify(clean).trimEnd()}\n---\n\n`;
}
```[packages/server/src/export.ts:28-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts#L28-L35)

Sources: `packages/server/src/export.ts` [packages/server/src/export.ts:1-225](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts#L1-L225), `packages/server/test/import.test.ts` [packages/server/test/import.test.ts:34-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts#L34-L45)

---

## Security Guards

- **Authentication**: All import and export endpoints require a valid bearer token header, returning `401 Unauthorized` if omitted [packages/server/test/import.test.ts:34-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts#L34-L45).
- **Path Traversal Protection**: Archive extractors validate paths to prevent zip-slip vulnerabilities when handling malicious or malformed archives.
- **Data Isolation**: Private lab writeups (`writeupPrivate: true`) are strictly filtered out during public/standard exports unless `includePrivate: true` is explicitly provided in `ExportOptions` [packages/server/src/export.ts:13-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts#L13-L19).

Sources: `packages/server/src/export.ts` [packages/server/src/export.ts:13-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/export.ts#L13-L19), `packages/server/test/import.test.ts` [packages/server/test/import.test.ts:34-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/import.test.ts#L34-L45)

---

## Child Pages

- [Notion API Importer](Notion-API-Importer) — Live Notion workspace ingestion via integration token and its tests.
- [Starter Pack & Fixtures](Starter-Pack-and-Fixtures) — Starter pack seeding on first launch and the synthetic Notion export fixtures used for tests.

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
