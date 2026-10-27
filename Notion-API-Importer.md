# Notion API Importer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/import/notion-api.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/notion-api.ts)
- [packages/server/test/notion-api.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/notion-api.test.ts)

</details>



## Purpose and Scope

The Notion API Importer provides live ingestion from a Notion workspace using a user-provided integration token. It communicates exclusively with `api.notion.com` during an active import session when explicitly enabled via application settings. The integration reads accessible data sources and pages, transforms them into an in-memory representation of a Notion export package (CSV databases and Markdown pages), and hands the result over to the standard Cipherkeep import pipeline (`preview`, `merge`, and `undo`). The integration token resides strictly in memory for the job duration and is never persisted to disk or logged.

Sources: [packages/server/src/import/notion-api.ts:4-11](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/notion-api.ts#L4-L11), [packages/server/test/notion-api.test.ts:167-193](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/notion-api.test.ts#L167-L193)

---

## NotionClient & Request Rate-Limiting

The `NotionClient` class manages interactions with the Notion API endpoints (`https://api.notion.com/v1`) using version `2026-03-11`. It enforces a polite client rate limit (~3 requests per second) and handles transient failures, exponential backoff, and `Retry-After` headers.

### Key Classes and Error Taxonomy

- `NotionApiError`: Custom error class capturing failure states such as `'BAD_TOKEN'`, `'RATE_LIMITED'`, `'UNAVAILABLE'`, `'CANCELLED'`, and `'FAILED'`.
- `NotionClient`: Performs HTTP `GET` and `POST` requests, handling throttling intervals via `minIntervalMs`, respect for `Retry-After` on HTTP `429` responses, and cancellation via `AbortSignal`.

```mermaid
graph TD
    Start["User Request"] --> CheckEnable["Check notionApiEnabled Setting"]
    CheckEnable -->|Disabled| Throw403["Throw 403 Forbidden"]
    CheckEnable -->|Enabled| InitClient["Initialize NotionClient"]
    
    subgraph NotionClient_Execution ["NotionClient Execution Pipeline"]
        InitClient --> CheckSignal["Check AbortSignal"]
        CheckSignal -->|Aborted| ErrCancel["NotionApiError: CANCELLED"]
        CheckSignal -->|Active| RateThrottle["Enforce minIntervalMs (350ms)"]
        RateThrottle --> DoFetch["Execute FetchFn to api.notion.com"]
        DoFetch -->|Network Error| RetryLogic["Exponential Backoff & Retry (Max 3)"]
        RetryLogic -->|Exhausted| ErrUnavail["NotionApiError: UNAVAILABLE"]
        DoFetch -->|HTTP 200 OK| ParseJSON["Parse Response JSON"]
        DoFetch -->|HTTP 401| ErrToken["NotionApiError: BAD_TOKEN"]
        DoFetch -->|HTTP 429| RateLimitHandle["Honor Retry-After Header"]
        RateLimitHandle --> RateThrottle
    end

    Sources: [packages/server/src/import/notion-api.ts:18-95](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/notion-api.ts#L18-L95), [packages/server/test/notion-api.test.ts:168-183](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/notion-api.test.ts#L168-L183)
```

Sources: [packages/server/src/import/notion-api.ts:12-95](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/notion-api.ts#L12-L95)

---

## Rich Text and Block Transformation Engine

Notion's internal JSON block structure and rich text formatting arrays are parsed and converted into standard Markdown documents and tabular database records.

### Transformation Functions

- `richTextToMarkdown(rt)`: Iterates over rich text items (`RichText[]`), processing annotations (`bold`, `italic`, `strikethrough`, `code`) and hyperlink attributes (`href`) to output standard Markdown text strings.
- `renderBlocks(...)`: Recursively evaluates block types (such as `paragraph`, `heading_2`, `bulleted_list_item`, `code`, `image`), supporting nested child blocks up to a maximum depth of 8 levels.

```mermaid
graph TD
    NaturalLanguageSpace ["Notion Block JSON Structure"] --> CodeEntitySpace ["richTextToMarkdown & renderBlocks"]

    subgraph CodeEntitySpace ["Conversion Pipeline"]
        CodeEntitySpace --> ProcessRichText["richTextToMarkdown(rt: RichText[])"]
        ProcessRichText --> ApplyAnnotations["Apply Annotations: bold, italic, code, strikethrough, href"]
        CodeEntitySpace --> ProcessBlocks["renderBlocks(blocks: Block[], getChildren, stats, depth)"]
        ProcessBlocks --> MatchType{"Switch block.type"}
        MatchType -->|paragraph| OutPara["Push Paragraph Text"]
        MatchType -->|heading_n| OutHead["Push Markdown Header"]
        MatchType -->|bulleted_list_item| OutList["Push List Item & Recurse Children"]
        MatchType -->|code| OutCode["Push Fenced Code Block"]
    end

    Sources: [packages/server/src/import/notion-api.ts:109-192](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/notion-api.ts#L109-L192)
```

Sources: [packages/server/src/import/notion-api.ts:109-192](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/import/notion-api.ts#L109-L192)

---

## Server Integration and Security Controls

The Fastify server exposes endpoints to initiate and inspect the Notion API import job. Security controls verify that `notionApiEnabled` is active in server settings before permitting connection attempts.

### Security Guarantees

- **Opt-In Enforcement**: Attempts to start an import without `notionApiEnabled` set to `true` yield a `403` status with error code `NOTION_API_DISABLED`.
- **Ephemeral Token Handling**: The bearer token is accepted in the request body for the `start` endpoint, retained solely in memory within the active request context/job runner, and excluded from log output and persistent storage.

Sources: [packages/server/test/notion-api.test.ts:167-188](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/notion-api.test.ts#L167-L188)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
