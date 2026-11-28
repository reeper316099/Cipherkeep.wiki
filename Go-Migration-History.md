# Go Migration History

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-migration/README.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/README.md)
- [docs/go-migration/phase-0-baseline-and-scaffold.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md)
- [docs/go-migration/phase-1-storage-engine.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-1-storage-engine.md)
- [docs/go-migration/phase-2-domain-search-study.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md)
- [docs/go-migration/phase-3-import-export.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-3-import-export.md)
- [docs/go-migration/phase-4-api-and-vault.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-4-api-and-vault.md)
- [docs/go-migration/phase-5-wails-shell-and-ui.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-5-wails-shell-and-ui.md)
- [docs/go-migration/phase-6-packaging-and-ci.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-6-packaging-and-ci.md)
- [docs/go-migration/phase-7-parity-and-cutover.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md)
- [e2e/a11y.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts)
- [go/cmd/ck-server/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go)
- [go/go.mod](https://github.com/reeper316099/Cipherkeep/blob/main/go/go.mod)

</details>



The purpose of this document is to detail the phased migration of Cipherkeep from a Node/Electron architecture to a Go/Wails architecture, covering Phases 0 through 7 as documented under [docs/go-migration](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration). This architectural shift replaced the Node runtime and Electron process tree with a single native Go binary embedding the React frontend via Wails, drastically reducing memory overhead and installer size while preserving data format compatibility and core logic.

Sources: [docs/go-migration/README.md:1-62](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/README.md#L1-L62), [docs/go-migration/phase-0-baseline-and-scaffold.md:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md#L1-L27)

---

## 1. Migration Strategy and Architectural Shifts (Phases 0 & 1)

Phase 0 established the quantitative baseline for the legacy Node + Electron implementation, capturing installer sizes, idle memory consumption, cold-start latencies, and benchmark profiles for a 10,000-note library ([docs/go-migration/phase-0-baseline-and-scaffold.md:28-76](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md#L28-L76)). Phase 1 initiated the Go code base by establishing the module structure under `go/` and porting the core data layer.

To eliminate the Node runtime without rewriting the user interface, the application architecture transitioned from an external Fastify server accessed via HTTP loops to an in-process `http.Handler` mounted directly on the Wails asset server ([docs/go-migration/phase-0-baseline-and-scaffold.md:17-27](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md#L17-L27)).

```mermaid
graph TD
  subgraph "NodeElectronArchitecture"
    A1["apps/desktop"] --> B1["packages/server"]
    B1 --> C1["packages/jsonstore"]
  end
  subgraph "GoWailsArchitecture"
    A2["go/app"] --> B2["go/internal/api"]
    B2 --> C2["go/internal/jsonstore"]
    B2 --> D2["go/internal/search"]
  end
  A1 -.->|"ReplacedBy"| A2
  B1 -.->|"ReplacedBy"| B2
  C1 -.->|"PortedTo"| C2
```
*Figure 1: Architectural evolution from Node/Electron subsystems to Go package equivalents.*

Sources: [docs/go-migration/README.md:1-33](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/README.md#L1-L33), [docs/go-migration/phase-0-baseline-and-scaffold.md:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md#L1-L27), [docs/go-migration/phase-1-storage-engine.md:1-11](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-1-storage-engine.md#L1-L11)

---

## 2. Domain, Search, Study Engines & Storage (Phases 1 & 2)

Phase 1 implemented the storage engine in [go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore), replicating atomic writes (temp file, fsync, rename), per-file mutex locking, stable JSON serialization matching JavaScript UTF-16 sorting, encryption codecs (`CKENC1B`), instance locking (`lock_unix`/`lock_windows`), and filesystem watching (`fsnotify`) ([docs/go-migration/phase-1-storage-engine.md:1-28](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-1-storage-engine.md#L1-L28)).

Phase 2 ported the domain model ([go/internal/domain](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/domain)), shard and Markdown repositories ([go/internal/repo](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo)), a custom BM25 text-search engine ([go/internal/search](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/search)), link and graph mapping ([go/internal/links](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/links)), and the spaced-repetition study engine ([go/internal/study](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/study)) ([docs/go-migration/phase-2-domain-search-study.md:1-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L1-L23)).

Sources: [docs/go-migration/phase-1-storage-engine.md:1-28](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-1-storage-engine.md#L1-L28), [docs/go-migration/phase-2-domain-search-study.md:1-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L1-L23)

---

## 3. Importers, API Layer & Vault Security (Phases 3 & 4)

Phase 3 ported data import and export pipelines under [go/internal/importer](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer), [go/internal/notion](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/notion), [go/internal/csvx](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx), and [go/internal/exporter](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter), featuring preview/commit/undo flows and strict zip-slip guards ([docs/go-migration/phase-3-import-export.md:1-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-3-import-export.md#L1-L23)).

Phase 4 delivered the HTTP API layer ([go/internal/api](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api)) and vault encryption ([go/internal/vault](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault)), supporting both loopback development via [go/cmd/ck-server/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go) and in-process routing for Wails ([docs/go-migration/phase-4-api-and-vault.md:1-17](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-4-api-and-vault.md#L1-L17)).

```mermaid
graph TD
  subgraph "APIAndVaultCodeSpace"
    S["go/cmd/ck-server/main.go"] --> A["go/internal/api/server.go"]
    A --> V["go/internal/vault/vault.go"]
    A --> R["go/internal/repo/notes.go"]
    V --> C["go/internal/jsonstore/codec.go"]
  end
```
*Figure 2: Code entity layout for server entrypoint, API routing, vault control, and underlying JSON storage.*

Sources: [docs/go-migration/phase-3-import-export.md:1-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-3-import-export.md#L1-L23), [docs/go-migration/phase-4-api-and-vault.md:1-17](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-4-api-and-vault.md#L1-L17), [go/cmd/ck-server/main.go:29-64](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L29-L64)

---

## 4. Desktop Shell, Packaging & Cut-Over (Phases 5, 6, & 7)

Phase 5 encapsulated the Go backend and React frontend into the Wails desktop shell ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app), [go/internal/desktop](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/desktop)), establishing [apps/web/src/lib/wails-bridge.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts) to bridge frontend requests to native bindings ([docs/go-migration/phase-5-wails-shell-and-ui.md:1-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-5-wails-shell-and-ui.md#L1-L19)).

Phase 6 built cross-platform installers and CI distribution pipelines via [scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs), [scripts/smoke-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs), and [go/app/build/linux/nfpm.yaml](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml) ([docs/go-migration/phase-6-packaging-and-ci.md:1-26](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-6-packaging-and-ci.md#L1-L26)).

Phase 7 finalized feature parity checks against Node reference fixtures ([fixtures/compat/node-app](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/node-app)), expanded Playwright end-to-end tests across WebKit and Chromium, and purged the legacy Electron code (`apps/desktop`), Fastify server (`packages/server`), and TypeScript jsonstore (`packages/jsonstore`) ([docs/go-migration/phase-7-parity-and-cutover.md:1-37](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L1-L37)).

Sources: [docs/go-migration/phase-5-wails-shell-and-ui.md:1-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-5-wails-shell-and-ui.md#L1-L19), [docs/go-migration/phase-6-packaging-and-ci.md:1-26](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-6-packaging-and-ci.md#L1-L26), [docs/go-migration/phase-7-parity-and-cutover.md:1-37](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L1-L37)

---

## 5. Final Performance and Comparative Metrics

The migration yielded substantial reductions in binary sizes, memory overhead, and launch latencies compared to the legacy Node + Electron release.

| Metric | Node + Electron | Go + Wails | Result | Phase |
| :--- | :--- | :--- | :--- | :--- |
| macOS installer (universal dmg) | 231.4 MB | 15.1 MB | **About 15x smaller** | 6 |
| Windows setup / portable | 112.9 / 112.6 MB | 9.1 / 18.1 MB | **About 12x and 6x smaller** | 6 |
| Linux deb / rpm | 101.9 / 90.3 MB | 7.5 / 7.8 MB | **About 13x and 12x smaller** | 6 |
| Launch to first screen, empty library | 593 ms | 513 ms | Go about 14% faster | 5 |
| Launch to first screen, 10k library | 4,384 ms | 1,482 ms | **About 3x faster** | 5 |
| Idle memory, empty library | 510 MB | 257 MB | **About half** | 5 |
| Idle memory, 10k library | 896 MB | 481 MB | **About half** | 5 |

Sources: [docs/go-migration/README.md:78-98](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/README.md#L78-L98), [docs/go-migration/phase-6-packaging-and-ci.md:70-78](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-6-packaging-and-ci.md#L70-L78)

---
