# Starter Pack & Fixtures

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/synthetic/notion-export/Lab Dashboard 65acf0a7ced564a4880cf946224e60b7.md](fixtures/synthetic/notion-export/Lab Dashboard 65acf0a7ced564a4880cf946224e60b7.md)
- [packages/server/src/starter.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts)
- [packages/server/test/starter.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts)
- [starter-pack/README.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/starter-pack/README.md)
- [starter-pack/commands.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/starter-pack/commands.json)

</details>



### Purpose and Scope
This page details the implementation of Cipherkeep's built-in starter pack seeding mechanism and the synthetic Notion export fixtures used across backend import and parser tests. The starter pack provides out-of-the-box cybersecurity commands, core concepts adhering to a strict 13-section layout, markdown notes, and hands-on labs. The synthetic Notion fixtures validate the robustness of the Notion zip and CSV/markdown import pipelines.

---

## 1. Starter Pack Architecture & Seeding

The starter pack ships directly inside the application bundle as a collection of static JSON files located in the workspace root (`starter-pack/`). On first launch or via manual import triggers, the backend reads these files and constructs an import execution plan via `planStarter()` [packages/server/src/starter.ts:66-181](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L66-L181).

The starter content comprises:
- **45 commands** containing syntax, options, categorized risk levels (`safe`, `caution`, `destructive`), and tested shell examples [packages/server/test/starter.test.ts:19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L19), [starter-pack/commands.json:1-1095](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/starter-pack/commands.json#L1-L1095).
- **10 concepts** structured around a mandatory 13-section template, complete with questions and inter-entity relations [packages/server/src/starter.ts:104-128](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L104-L128).
- **4 notes** providing cheat sheets and operational guides [packages/server/src/starter.ts:130-146](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L130-L146).
- **3 labs** mapping out practical exercises with associated commands and concepts [packages/server/src/starter.ts:148-170](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L148-L170).

Each generated import item is stamped with `STARTER_TAG` (`'starter'`) and a deterministic reference prefix (`STARTER_REF_PREFIX`, `'starter:'`) to ensure idempotency and prevent overwriting user modifications [packages/server/src/starter.ts:15-16](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L15-L16), [starter-pack/README.md:13-14](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/starter-pack/README.md#L13-L14).

### Diagram: Starter Pack Plan Generation Flow

```mermaid
graph TD
    subcode["Code Entity Space"]
    C_CMDS["commandsData (starter-pack/commands.json)"] -->|parsed| F_PLAN["planStarter()"]
    C_CONC["conceptsData (starter-pack/concepts.json)"] -->|parsed| F_PLAN
    C_NOTES["notesData (starter-pack/notes.json)"] -->|parsed| F_PLAN
    C_LABS["labsData (starter-pack/labs.json)"] -->|parsed| F_PLAN
    F_PLAN -->|generates items| V_PLAN["Plan (PlanItem[])"]
    V_PLAN -->|validated by| F_SCHEMAS["inputSchemas(collection).create.parse()"]
    V_PLAN -->|referenced via| S_TAG["STARTER_REF_PREFIX ('starter:')"]
```
*Sources: [packages/server/src/starter.ts:7-181](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L7-L181), [packages/server/test/starter.test.ts:10-35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L10-L35)_*

---

## 2. Test Infrastructure & Validation

The integrity, schema compliance, and shell-validity of the starter pack are strictly enforced by test suites located in `packages/server/test/starter.test.ts` [packages/server/test/starter.test.ts:1-165](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L1-L165).

Key validation checks include:
1. **Schema Compliance**: Every generated `PlanItem` input must successfully validate against the application's Zod input schemas via `inputSchemas(it.collection).create.parse(it.input)` [packages/server/test/starter.test.ts:25-29](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L25-L29).
2. **Reference Stability**: References must use the `starter:` prefix and remain strictly unique across all items [packages/server/test/starter.test.ts:30-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L30-L32).
3. **Risk Level Constraints**: Commands are validated for proper risk categorization (`safe`, `caution`, `destructive`), ensuring only `rm` is flagged as `destructive` [packages/server/test/starter.test.ts:51-53](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L51-L53).
4. **Shell Syntax Validation (`bash -n`)**: On non-Windows platforms, command examples are extracted, placeholder tokens are replaced with dummy variables, and validated using a dry-run `bash -n` execution check [packages/server/test/starter.test.ts:88-102](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L88-L102).
5. **Concept Template Ordering**: Concepts are checked to verify they maintain the exact 13-section key order [packages/server/test/starter.test.ts:124-145](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L124-L145).

Sources: [packages/server/test/starter.test.ts:1-165](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L1-L165), [starter-pack/README.md:13-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/starter-pack/README.md#L13-L15)

---

## 3. Synthetic Notion Export Fixtures

To test Notion workspace ingestion without depending on live API tokens or brittle external downloads, the codebase includes a suite of synthetic Notion export fixtures located under `fixtures/synthetic/notion-export/`.

These fixtures replicate actual Notion export artifacts, including hierarchical Markdown documents with internal backlinks, CSV database exports, and frontmatter metadata.

### Diagram: Synthetic Notion Import Pipeline

```mermaid
graph TD
    subcode["Code Entity Space"]
    F_FIX["fixtures/synthetic/notion-export/Lab Dashboard.md"] -->|ingested by| S_IMPORTER["NotionImporter / ZipParser"]
    S_IMPORTER -->|parses markdown & relation CSVs| P_PREVIEW["ImportPreview (Plan)"]
    P_PREVIEW -->|commits via| REPO_NOTE["NoteRepo / JsonRepo"]
    REPO_NOTE -->|persists to| DS_STORE["JsonStore Storage Engine"]
```
*Sources: [fixtures/synthetic/notion-export/Lab Dashboard 65acf0a7ced564a4880cf946224e60b7.md:1-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/fixtures/synthetic/notion-export/Lab%20Dashboard%2065acf0a7ced564a4880cf946224e60b7.md#L1-L32), [packages/server/src/starter.ts:66-181](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L66-L181)_*

---

## Summary of Files & Modules

| File Path | Role & Description |
| :--- | :--- |
| `packages/server/src/starter.ts` | Implements `planStarter()`, `starterCounts()`, and maps JSON files to import plan items. |
| `packages/server/test/starter.test.ts` | Vitest test suite enforcing schema validity, risk checks, and `bash -n` syntax linting. |
| `starter-pack/*.json` | Source raw datasets for commands, concepts, notes, and labs. |
| `fixtures/synthetic/notion-export/` | Synthetic markdown and CSV files mimicking real Notion workspace exports for testing. |

Sources: [packages/server/src/starter.ts:1-181](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/starter.ts#L1-L181), [packages/server/test/starter.test.ts:1-165](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/starter.test.ts#L1-L165), [starter-pack/README.md:1-18](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/starter-pack/README.md#L1-L18)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
