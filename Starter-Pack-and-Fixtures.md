# Starter Pack & Fixtures

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/compat/importers/expected.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/expected.json)
- [fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png)
- [fixtures/compat/importers/library/meta.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json)

</details>



### Purpose and Scope
This page details the implementation of Cipherkeep's built-in starter pack seeding mechanism ([go/internal/starter](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/starter)) responsible for populating default content on first launch, as well as the test fixtures tree (`fixtures/`), which contains synthetic Notion exports, compatibility test suites, parser parity fixtures, importer test assets, and vault library snapshots used across backend and integration tests.

---

## 1. Starter Pack Architecture & Seeding ([go/internal/starter](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/starter))

On first launch or when explicitly triggered, the backend initializes default content from the workspace `starter-pack/` directory. The Go package parses these JSON assets—comprising commands, concepts, notes, and labs—and constructs an import execution plan. 

Each generated import item is stamped with a deterministic reference prefix (`STARTER_REF_PREFIX`, `'starter:'`) and tag (`'starter'`) to ensure idempotency across launches and prevent accidental overwriting of user modifications.

### Diagram: Starter Pack Seeding & Planning Flow

```mermaid
graph TD
    subcode["Code Entity Space"]
    C_CMDS["commands.json (starter-pack/)"] -->|parsed| F_PLAN["starter.PlanStarter()"]
    C_CONC["concepts.json (starter-pack/)"] -->|parsed| F_PLAN
    C_NOTES["notes.json (starter-pack/)"] -->|parsed| F_PLAN
    C_LABS["labs.json (starter-pack/)"] -->|parsed| F_PLAN
    F_PLAN -->|generates items| V_PLAN["PlanItem Structs"]
    V_PLAN -->|validated against| F_SCHEMAS["domain validation schemas"]
    V_PLAN -->|referenced via| S_TAG["STARTER_REF_PREFIX ('starter:')"]
```
*Sources: [fixtures/compat/importers/library/meta.json:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json#L1-L5)_*

---

## 2. Test Fixtures Tree (`fixtures/`)

Cipherkeep maintains a structured `fixtures/` directory containing synthetic datasets and export archives to test importer resilience, parser parity, and backwards compatibility without requiring external network access or live API tokens.

### 2.1 Compatibility & Importer Fixtures ([fixtures/compat/importers](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers))
The [fixtures/compat/importers](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers) tree contains complex test vectors verifying Notion export parsing, Markdown frontmatter properties, relation lists, dates, headings, and code block formatting.
- `expected.json`: Houses expected structural outputs for parser unit tests, mapping raw Markdown snippets and Notion properties to validated Go struct representations [fixtures/compat/importers/expected.json:1-347](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/expected.json#L1-L347).
- `library/meta.json`: Provides a serialized library metadata fixture (`appName: "Cipherkeep"`, `dataVersion: 1`) used to test storage version upgrades and library bootstrapping [fixtures/compat/importers/library/meta.json:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json#L1-L5).
- `library/attachments/`: Contains binary test assets and diagrams (such as `diagram.png`) to validate attachment ingestion and storage handling [fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png#L1-L3).

### Diagram: Importer Fixture Test Execution Pipeline

```mermaid
graph TD
    subcode["Code Entity Space"]
    F_EXP["fixtures/compat/importers/expected.json"] -->|asserts correctness| T_IMPORTER["Importer Unit Tests"]
    F_META["fixtures/compat/importers/library/meta.json"] -->|boots test environment| L_BOOT["library.Open()"]
    F_ATT["fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png"] -->|verifies binary handling| R_NOTE["Notes Repository"]
```
*Sources: [fixtures/compat/importers/expected.json:1-15](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/expected.json#L1-L15), [fixtures/compat/importers/library/meta.json:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json#L1-L5), [fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png#L1-L3)_*

---

## Summary of Files & Modules

| File Path | Role & Description |
| :--- | :--- |
| `starter-pack/*.json` | Raw JSON datasets containing default cybersecurity commands, core concepts, notes, and labs. |
| [fixtures/compat/importers/expected.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/expected.json) | Expected test outputs for Notion parser and markdown transformation routines [fixtures/compat/importers/expected.json:1-347](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/expected.json#L1-L347). |
| [fixtures/compat/importers/library/meta.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json) | Baseline library metadata fixture ensuring backwards compatibility with version 1 data formats [fixtures/compat/importers/library/meta.json:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json#L1-L5). |
| [fixtures/compat/importers/library/attachments](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/attachments) | Binary attachment fixtures and test images for importer and vault storage verification [fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png#L1-L3). |

Sources: [fixtures/compat/importers/expected.json:1-347](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/expected.json#L1-L347), [fixtures/compat/importers/library/meta.json:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/meta.json#L1-L5), [fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/importers/library/attachments/f3ee19a6/diagram.png#L1-L3)

---
