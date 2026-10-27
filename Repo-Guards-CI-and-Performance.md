# Repo Guards, CI & Performance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitattributes)
- [.githooks/pre-commit](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.githooks/pre-commit)
- [.github/workflows/ci.yml](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/ci.yml)
- [.gitignore](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitignore)
- [.prettierrc](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.prettierrc)
- [LICENSE](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/LICENSE)
- [apps/desktop/electron-builder.yml](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml)
- [docs/PERFORMANCE.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md)
- [fixtures/synthetic/.gitkeep](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/fixtures/synthetic/.gitkeep)
- [scripts/bench.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/bench.ts)
- [scripts/check-public-repo.mjs](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs)
- [scripts/check-public-repo.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.test.ts)

</details>



This page details the repository guards, pre-commit validation hooks, continuous integration (CI) workflows, build packaging, and performance benchmarking suites utilized in Cipherkeep.

---

## 1. Public-Repo Guard & Secret Scanner

Cipherkeep enforces strict public-repository safety constraints to prevent accidental leaks of personal Notion exports, private fixtures, or sensitive credentials. The validation engine is implemented in `scripts/check-public-repo.mjs` and tested via `scripts/check-public-repo.test.ts`.

### Key Functions & Data Structures

*   `ALLOWED_PREFIXES` / `NOTION_ID`: Regex and path definitions in `[scripts/check-public-repo.mjs:7-8](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs#L7-L8)` that whitelist synthetic test fixtures and starter packs while flagging personal exports.
*   `findViolations(paths)`: Iterates over repository file paths, normalizing backslashes and ensuring disallowed extensions (`.zip`, `.csv`) or 32-hex Notion page IDs are blocked `[scripts/check-public-repo.mjs:11-24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs#L11-L24)`.
*   `findSecrets(file, text)`: Scans file contents against `SECRET_PATTERNS` to catch hardcoded AWS keys, GitHub tokens, Notion integration secrets, and private key blocks `[scripts/check-public-repo.mjs:26-42](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs#L26-L42)`.
*   `scanContents(files)`: Reads text files under a 2MB size threshold while ignoring binary files (`buf.includes(0)`) `[scripts/check-public-repo.mjs:44-57](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs#L44-L57)`.
*   `main()`: Entry point that runs either on staged files (`--staged`) or all tracked git files (`ls-files`), exiting with status `1` if violations occur `[scripts/check-public-repo.mjs:59-72](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs#L59-L72)`.

```mermaid
graph TD
    sub5[""Natural Language Space: Repository Scanning""]
    sub5 --> A[""Git Staged / Tracked Files""]
    A --> B[""findViolations(paths)""]
    B --> C{""Check Allowed Prefixes & Notion ID Regex""}
    C -- "Blocked" --> D[""Record Violation""]
    C -- "Allowed" --> E[""scanContents(files)""]
    E --> F[""findSecrets(file, text)""]
    F --> G{""Match SECRET_PATTERNS""}
    G -- "Match Found" --> D
    G -- "Clean" --> H[""Exit 0 (Success)""]
    D --> I[""Exit 1 (Failure)""]

    style sub5 fill:none
    style A fill:none
    style B fill:none
    style C fill:none
    style D fill:none
    style E fill:none
    style F fill:none
    style G fill:none
    style H fill:none
    style I fill:none
```
Sources: `[scripts/check-public-repo.mjs:1-73]`, `[scripts/check-public-repo.test.ts:1-50](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.test.ts#L1-L50)`

---

## 2. Git Hooks & Repository Configuration

Repository guards are enforced locally before commits and globally across operating systems through Git configuration and pre-commit hooks.

*   **Pre-commit Hook**: Invokes `node scripts/check-public-repo.mjs --staged` to inspect staged changes before commit acceptance `[.githooks/pre-commit:1-2](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.githooks/pre-commit#L1-L2)`.
*   **Git Attributes**: Enforces consistent line endings (`* text=auto eol=lf`) across Windows, macOS, and Linux CI runners, and marks assets like `.png`, `.zip`, and `.ico` as binary `[.gitattributes:1-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitattributes#L1-L7)`.
*   **Git Ignore**: Excludes local development state (`.dev-data/`), build artifacts (`dist/`, `release/`), and sensitive uncommitted locations (`private-fixtures/`) `[.gitignore:1-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitignore#L1-L15)`.

```mermaid
graph TD
    sub6[""Natural Language Space: Commit Lifecycle & Guard Execution""]
    sub6 --> J[""Developer runs git commit""]
    J --> K["".githooks/pre-commit""]
    K --> L[""check-public-repo.mjs --staged""]
    L --> M{""Violations or Secrets Found?""]
    M -- "Yes" --> N[""Abort Commit & Print Errors""]
    M -- "No" --> O[""Commit Accepted""]

    style sub6 fill:none
    style J fill:none
    style K fill:none
    style L fill:none
    style M fill:none
    style N fill:none
    style O fill:none
```
Sources: `[.githooks/pre-commit:1-3]`, `[.gitattributes:1-8]`, `[.gitignore:1-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitignore#L1-L15)`

---

## 3. Continuous Integration & End-to-End Workflows

GitHub Actions workflows defined in `.github/workflows/ci.yml` automate verification and end-to-end testing across matrix environments. Packaging configurations for the Electron desktop wrapper are managed in `apps/desktop/electron-builder.yml`.

### CI Pipeline Architecture

1.  **Verify Job**: Runs on `ubuntu-latest`, `windows-latest`, and `macos-latest`. Executes dependency installation (`npm ci`), public repo checks (`npm run guard`), linting (`npm run lint`), typechecking (`npm run typecheck`), and unit/integration tests (`npm test`) `[.github/workflows/ci.yml:8-25](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/ci.yml#L8-L25)`.
2.  **E2E Job**: Depends on `verify`. Builds the desktop app bundle (`npm run desktop:build`), and runs Playwright integration specs across matrix OSes (utilizing `xvfb-run` on Linux) `[.github/workflows/ci.yml:27-53](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/ci.yml#L27-L53)`.
3.  **Electron Builder**: Specifies target packages (`dmg` for macOS, `nsis` and `portable` for Windows, `AppImage`, `deb`, and `rpm` for Linux) under `apps/desktop/electron-builder.yml` `[apps/desktop/electron-builder.yml:1-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1-L45)`.

```mermaid
graph TD
    sub7[""Natural Language Space: GitHub Actions CI Pipeline""]
    sub7 --> P[""Push or Pull Request Event""]
    P --> Q[""verify Job (Matrix OSes)""]
    Q --> R[""npm ci""]
    R --> S[""npm run guard & lint & typecheck & test""]
    S --> T[""e2e Job (Matrix OSes)""]
    T --> U[""npm run desktop:build""]
    U --> V[""Playwright Test Execution (xvfb-run on Linux)""]

    style sub7 fill:none
    style P fill:none
    style Q fill:none
    style R fill:none
    style S fill:none
    style T fill:none
    style U fill:none
    style V fill:none
```
Sources: `[.github/workflows/ci.yml:1-54]`, `[apps/desktop/electron-builder.yml:1-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1-L45)`

---

## 4. Performance Engineering & Benchmarking

Cipherkeep is engineered to remain responsive with 10,000 notes and 5,000 commands on standard hardware. Performance metrics and optimization strategies are documented in `docs/PERFORMANCE.md` and verified via the benchmark script `scripts/bench.ts`.

### Benchmark Execution & Measurements

The `scripts/bench.ts` script generates a large synthetic library in a temporary directory, initializes the Fastify backend via `startServer()`, and measures query latencies for search, list pagination, graph generation, and note patching `[scripts/bench.ts:1-145](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/bench.ts#L1-L145)`.

| Measurement | Target / Result | Optimization Mechanism |
| :--- | :--- | :--- |
| **Startup (load + index + watch)** | ~5.8 s (10k notes + 5k commands) | Parallel note scanning (48 at a time) & bounded watcher start-up (capped at 1.5s) `[docs/PERFORMANCE.md:8-27](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md#L8-L27)` |
| **`GET /notes?limit=500&omit=markdown`** | 144 KB | Lean list responses omitting full markdown bodies `[docs/PERFORMANCE.md:13-26](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md#L13-L26)` |
| **Search (keyword, operators)** | 1–13 ms | MiniSearch in-memory indexing `[docs/PERFORMANCE.md:14](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md#L14)` |
| **`GET /stats/overview`** | 39 ms | Precomputed per-entity domains and cached stats aggregation `[docs/PERFORMANCE.md:15-27](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md#L15-L27)` |
| **Background Launch Backup** | Non-blocking | Streamed via `yazl` to a temporary file and renamed 3 seconds post-start `[docs/PERFORMANCE.md:23-24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md#L23-L24)` |

```mermaid
graph TD
    sub8[""Natural Language Space: Benchmark Data Flow""]
    sub8 --> W[""scripts/bench.ts""]
    W --> X[""Generate 10k Notes & 5k Commands in Temp Directory""]
    X --> Y[""startServer({ dataDir, watch: true })""]
    Y --> Z[""Execute HTTP API Calls via fetch()""]
    Z --> AA[""Print Latency Percentiles & Memory Usage""]

    style sub8 fill:none
    style W fill:none
    style X fill:none
    style Y fill:none
    style Z fill:none
    style AA fill:none
```
Sources: `[scripts/bench.ts:1-146]`, `[docs/PERFORMANCE.md:1-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PERFORMANCE.md#L1-L32)`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
