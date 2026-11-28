# Import & Import & Export Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/api/imports.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go)
- [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go)
- [go/internal/importer/build.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go)
- [go/internal/importer/commit.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go)

</details>



## Purpose and Scope

The Import & Export Pipeline coordinates data ingestion and serialization for Cipherkeep via the Go backend ([go/internal/importer](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer), [go/internal/exporter](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter), and [go/internal/api/imports.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go)) [go/internal/api/imports.go:1-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go#L1-L28), [go/internal/exporter/exporter.go:1-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L1-L24). It supports importing offline Notion Markdown/CSV/JSON exports, generic markdown folders, and native JSON archives, alongside exporting internal entities back into structured Markdown with YAML frontmatter, CSV, and JSON formats.

This is a parent page providing a high-level overview of import strategies, preview/commit/undo workflows, parser architectures, and exporters. For Notion workspace ingestion, see [Notion Importers](Notion-Importers). For exporters, CSV formula injection protection, and zip-slip guards, see [Exporters, CSV Safety & Generic Imports](Exporters-CSV-Safety-and-Generic-Imports). For bootstrap seeding and test fixtures, see [Starter Pack & Fixtures](Starter-Pack-and-Fixtures).

Sources: [go/internal/api/imports.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go), [go/internal/api/imports.go:1-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go#L1-L28), [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go), [go/internal/exporter/exporter.go:1-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L1-L24), [go/internal/importer/build.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go), [go/internal/importer/build.go:1-68](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go#L1-L68)

---

## Preview, Commit & Undo Semantics

The import process separates execution into distinct API phases handled by `api.importRoutes` and `importer.PreviewStore`: previewing, committing, and reverting (`undo`) [go/internal/api/imports.go:145-223](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go#L145-L223), [go/internal/importer/build.go:70-127](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go#L70-L127). 

1. **Preview (`POST /import/preview`)**: Ingests uploaded archives or directories using `readUpload()` and `importer.FromUpload()`, parses databases and markdown files via `VirtualFS`, and computes a migration `Plan` without modifying persistent storage [go/internal/api/imports.go:178-212](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go#L178-L212), [go/internal/importer/build.go:51-67](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go#L51-L67). Stored in `importer.PreviewStore` [go/internal/importer/build.go:78-83](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go#L78-L83).
2. **Commit (`POST /import/commit`)**: Executes `importer.Commit()` in [go/internal/importer/commit.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go) [go/internal/importer/commit.go:183-195](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L183-L195). Before writing any new entities, it automatically triggers a `pre-import` backup snapshot via `lib.Backups.Create()` [go/internal/importer/commit.go:189-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L189-L194).
3. **Undo**: Reverts changes using the pre-import backup snapshot.

```mermaid
graph TD
  Client["Client"] -->|"POST /import/preview"| API["api.importRoutes go/internal/api/imports.go"]
  API -->|"importer.BuildPlan go/internal/importer/build.go"| Store["importer.PreviewStore"]
  Store -->|"Returns previewId"| Client
  Client -->|"POST /import/commit"| Commit["importer.Commit go/internal/importer/commit.go"]
  Commit -->|"Create pre-import backup"| Backup["library.Library.Backups"]
  Commit -->|"Write entities"| Repos["repo.JsonRepo Collections"]
```
*Figure 1: Import Lifecycle Architecture bridging HTTP handlers to importer and storage packages.*

Sources: [go/internal/api/imports.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go), [go/internal/api/imports.go:145-223](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/imports.go#L145-L223), [go/internal/importer/build.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go), [go/internal/importer/build.go:51-127](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go#L51-L127), [go/internal/importer/commit.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go), [go/internal/importer/commit.go:183-195](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L183-L195)

---

## Import Strategies and Merging

When incoming entities collide with existing vault items, `importer.Commit()` and `mergePatch()` determine how fields are combined based on the chosen strategy [go/internal/importer/commit.go:66-117](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L66-L117), [go/internal/importer/commit.go:183-200](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L183-L200).

- **`update-empty-only` (Default)**: Fills only empty fields (`isEmpty(cur) && !isEmpty(v)`), and computes unions for collection fields like `tags`, `links`, and relation arrays (`commandIds`, `conceptIds`), ensuring user edits are never overwritten [go/internal/importer/commit.go:78-114](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L78-L114).
- **`overwrite`**: Overwrites existing fields with incoming values unless explicitly skipped [go/internal/importer/commit.go:74-77](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L74-L77).
- **`skip`**: Skips conflicting records entirely [go/internal/importer/commit.go:201-203](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L201-L203).
- **`keep-both`**: Ignores identity matching (`importRef` or normalized title) and duplicates records [go/internal/importer/commit.go:233-235](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L233-L235).

Sources: [go/internal/importer/commit.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go), [go/internal/importer/commit.go:66-117](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L66-L117), [go/internal/importer/commit.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go), [go/internal/importer/commit.go:183-235](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/commit.go#L183-L235)

---

## Notion Export Parsing Pipeline

Cipherkeep ingests standard Notion "Markdown & CSV" ZIP exports offline without requiring network connectivity. The parser ([go/internal/notion](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion)) handles several format quirks and normalization challenges:

- **Encoding & Normalization**: Strips UTF-8 BOM headers from CSV files, deduplicates database files, and normalizes file paths.
- **Relations & Links**: Parses relation cells and relative paths, resolving them to entity IDs or flagging them as warnings.
- **Frontmatter & Properties**: Parses property blocks under database row pages, storing unmapped keys inside `extras.notionProperties`.
- **Attachments**: Copies local media references and rewrites links.

For detailed parsing logic, see [Notion Importers](Notion-Importers).

Sources: [go/internal/importer/build.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go), [go/internal/importer/build.go:51-67](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/build.go#L51-L67)

---

## Exporters & Serialization

The server provides export utilities in [go/internal/exporter](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter) to serialize vault entities back into standard flat files and archives [go/internal/exporter/exporter.go:1-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L1-L24).

`entityFile()` in [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go) maps each collection (`commands`, `concepts`, `labs`, `projects`, `log`, `notes`, `snippets`) into well-structured Markdown with YAML frontmatter [go/internal/exporter/exporter.go:202-225](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L202-L225).

```mermaid
graph TD
  Req["Export API Request"] -->|Calls| Writer["exporter.writer go/internal/exporter/exporter.go"]
  Writer -->|Reads Collections| Repos["library.Library Repos"]
  Repos -->|Formats Entity| MD["exporter.commandMd / conceptMd"]
  MD -->|Serializes YAML Frontmatter| Out["Structured Files / ZIP Archive"]
```
*Figure 2: Export Pipeline workflow from library repositories to serialized output files.*

Sources: [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go), [go/internal/exporter/exporter.go:1-24](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L1-L24), [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go), [go/internal/exporter/exporter.go:197-225](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L197-L225)

---

## Security Guards

- **Authentication**: All import and export endpoints require a valid bearer token header, returning unauthorized errors if omitted.
- **Path Traversal Protection**: Archive extractors validate paths to prevent zip-slip vulnerabilities when handling malicious or malformed archives.
- **Data Isolation**: Private lab writeups (`writeupPrivate: true`) are strictly filtered out during public/standard exports unless `IncludePrivate: true` is explicitly provided in `exporter.Options` [go/internal/exporter/exporter.go:27-32](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L27-L32), [go/internal/exporter/exporter.go:58](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L58).

Sources: [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go), [go/internal/exporter/exporter.go:27-32](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L27-L32), [go/internal/exporter/exporter.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go), [go/internal/exporter/exporter.go:58](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/exporter.go#L58)

---

## Child Pages

- [Notion Importers](Notion-Importers) — Notion zip/markdown/CSV parsing (`internal/notion`) plus live Notion API ingestion (`internal/notionapi`) and [docs/NOTION_IMPORT.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/NOTION_IMPORT.md).
- [Exporters, CSV Safety & Generic Imports](Exporters-CSV-Safety-and-Generic-Imports) — `exporter/` JSON+CSV export, `csvx` formula-injection escaping, generic markdown-folder/JSON-backup importers, vfs zip-slip guards.
- [Starter Pack & Fixtures](Starter-Pack-and-Fixtures) — `internal/starter` seeding of starter-pack content on first launch, and the `fixtures/` tree used by tests.

---
