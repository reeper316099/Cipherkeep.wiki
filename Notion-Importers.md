# Notion Importers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/README.md](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md)
- [go/go.sum](https://github.com/reeper316099/Cipherkeep/blob/main/go/go.sum)
- [go/internal/api/server.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/server.go)
- [go/internal/notion/command.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/command.go)
- [go/internal/notion/markdown.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/markdown.go)
- [go/internal/notion/relations.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/relations.go)
- [go/internal/notionapi/fetch.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go)
- [go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)

</details>



## Purpose and Scope

The Notion Importers subsystem handles both offline Notion exports (ZIP archives containing Markdown files and CSV database sheets parsed by [go/internal/notion](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion)) and live ingestion via the official Notion REST API ([go/internal/notionapi](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi)). It parses complex Notion hierarchical structures, repairs broken Markdown tables, normalizes callouts, extracts commands, concepts, and logs, and builds an in-memory virtual file system (`importer.VirtualFS`) that plugs directly into Cipherkeep's import and commit pipeline.

Sources: [go/README.md:15-20](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L15-L20), [go/internal/notionapi/fetch.go:29-33](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L29-L33)

---

## Notion Export Parsing ([go/internal/notion](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion))

The `internal/notion` package parses static exports exported from Notion workspaces. Notion exports often contain formatting quirks, such as line breaks within table cells, over-escaped brackets, and unique HTML callout blocks (`<aside>` and `<details>`).

### Key Modules and Normalization Pipeline

- `markdown.go`: Implements `NormalizeBody`, `RepairTables`, `ConvertHTMLBlocks`, and `MapOutsideFences` to clean up Notion Markdown before section extraction [go/internal/notion/markdown.go:51-197](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/markdown.go#L51-L197).
- `command.go`: Parses command pages, extracting command descriptions, examples, and risk classifications (`safe`, `caution`, `destructive`) [go/internal/notion/command.go:31-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/command.go#L31-L194).
- `relations.go`: Parses relation cells (`ParseRelationCell`) and lists (`SplitList`) to map cross-references between pages [go/internal/notion/relations.go:11-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/relations.go#L11-L74).

```mermaid
graph TD
    NaturalLanguageSpace["Notion Export Markdown / HTML Blocks"] --> CodeEntitySpace["go/internal/notion Parsers"]

    subgraph CodeEntitySpace["Parsing and Normalization Pipeline"]
        CodeEntitySpace --> NormBody["NormalizeBody(md string) [go/internal/notion/markdown.go:190]"]
        NormBody --> ConvHTML["ConvertHTMLBlocks [go/internal/notion/markdown.go:135]"]
        ConvHTML --> RepairTbl["RepairTables [go/internal/notion/markdown.go:161]"]
        RepairTbl --> Unesc["unescapeBrackets [go/internal/notion/markdown.go:76]"]
        CodeEntitySpace --> ParseCmd["ParseExamples & ClassifyRisk [go/internal/notion/command.go:97,176]"]
        CodeEntitySpace --> ParseRel["ParseRelationCell [go/internal/notion/relations.go:29]"]
    end
```

Sources: [go/internal/notion/markdown.go:135-197](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/markdown.go#L135-L197), [go/internal/notion/command.go:97-176](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/command.go#L97-L176), [go/internal/notion/relations.go:29-64](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/relations.go#L29-L64)

Sources: [go/internal/notion/markdown.go:51-197](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/markdown.go#L51-L197), [go/internal/notion/command.go:31-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/command.go#L31-L194), [go/internal/notion/relations.go:11-74](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion/relations.go#L11-L74)

---

## Live Notion API Ingestion ([go/internal/notionapi](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi))

The `internal/notionapi` package connects directly to the Notion REST API using a user-provided integration token. It queries accessible databases and pages, recursively fetches block children up to 8 levels deep, converts blocks to Markdown, and constructs database CSV files.

### Key Functions and Data Flow

- `FetchExport`: Coordinates the listing of data sources and pages via `listAll`, reads child blocks via `getChildren`, and generates Markdown pages and CSV tables inside an `importer.VirtualFS` [go/internal/notionapi/fetch.go:66-245](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L66-L245).
- `BlocksToMarkdown`: Transforms Notion block arrays into standard Markdown syntax.

```mermaid
graph TD
    NaturalLanguageSpace["Notion Workspace API Objects"] --> CodeEntitySpace["go/internal/notionapi fetch.go"]

    subgraph CodeEntitySpace["API Ingestion & VFS Pipeline"]
        CodeEntitySpace --> ListAll["listAll(ctx, c, filterValue) [go/internal/notionapi/fetch.go:35]"]
        ListAll --> GetChildren["getChildren(ctx, id) [go/internal/notionapi/fetch.go:138]"]
        GetChildren --> BlocksConv["BlocksToMarkdown [go/internal/notionapi/fetch.go:184]"]
        BlocksConv --> BuildVFS["Construct importer.VirtualFS [go/internal/notionapi/fetch.go:134]"]
        BuildVFS --> GenCSV["Generate Database CSV Files [go/internal/notionapi/fetch.go:205]"]
    end
```

Sources: [go/internal/notionapi/fetch.go:35-245](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L35-L245)

Sources: [go/internal/notionapi/fetch.go:66-245](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L66-L245)

---

## Security & Import Guards

Both offline zip parsing and live API ingestion are protected by strict security boundaries:
- **Virtual File System Sandboxing**: ZIP archives and API-generated files are unpacked into a virtual file system (`importer.VirtualFS`) to prevent directory traversal ("zip-slip") attacks.
- **Token Memory Isolation**: Live integration tokens accepted via API requests reside strictly in ephemeral memory for the duration of the ingestion job and are never written to disk or logged.

Sources: [go/README.md:15-20](https://github.com/reeper316099/Cipherkeep/blob/main/go/README.md#L15-L20), [go/internal/notionapi/fetch.go:66-69](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notionapi/fetch.go#L66-L69)

---
