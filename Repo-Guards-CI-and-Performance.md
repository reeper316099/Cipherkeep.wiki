# Repo Guards, CI & Performance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Cipherkeep/blob/main/.gitattributes)
- [.github/workflows/ci.yml](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml)
- [.gitleaks.toml](https://github.com/reeper316099/Cipherkeep/blob/main/.gitleaks.toml)
- [go/cmd/bench-api/rss_unix.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-api/rss_unix.go)
- [go/cmd/bench-import/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go)
- [scripts/check-public-repo.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs)
- [scripts/check-public-repo.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.test.ts)

</details>



This page details the repository guards, pre-commit validation hooks, continuous integration (CI) workflows, build packaging, and performance benchmarking suites utilized in Cipherkeep.

---

## 1. Public-Repo Guard & Secret Scanner

Cipherkeep enforces strict public-repository safety constraints to prevent accidental leaks of personal Notion exports, private fixtures, or sensitive credentials. The validation engine is implemented in [scripts/check-public-repo.mjs:1-72](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L1-L72) and tested via [scripts/check-public-repo.test.ts:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.test.ts#L1-L50). Gitleaks configuration and test allowlists are managed in [.gitleaks.toml:1-15](https://github.com/reeper316099/Cipherkeep/blob/main/.gitleaks.toml#L1-L15).

### Key Functions & Data Structures

*   `ALLOWED_PREFIXES` / `NOTION_ID`: Regex and path definitions in [scripts/check-public-repo.mjs:7-8](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L7-L8) that whitelist synthetic test fixtures ([fixtures/synthetic](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/synthetic)), compatibility fixtures ([fixtures/compat](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat)), and starter packs (`starter-pack/`) while blocking personal exports.
*   `findViolations(paths)`: Iterates over repository file paths, normalizing backslashes and ensuring disallowed extensions (`.zip`, `.csv`) or 32-hex Notion page IDs are blocked [scripts/check-public-repo.mjs:11-24](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L11-L24).
*   `findSecrets(file, text)`: Scans file contents against `SECRET_PATTERNS` to catch hardcoded AWS keys (`AKIA...`), GitHub tokens (`ghp_...`), Notion integration secrets (`ntn_...`, `secret_...`), API secret keys (`sk-...`), and private key blocks [scripts/check-public-repo.mjs:26-42](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L26-L42).
*   `scanContents(files)`: Reads text files under a 2MB size threshold while ignoring binary files (`buf.includes(0)`) [scripts/check-public-repo.mjs:44-57](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L44-L57).
*   `main()`: Entry point that runs either on staged files (`--staged`) or all tracked git files (`ls-files`), exiting with status `1` if violations occur [scripts/check-public-repo.mjs:59-72](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L59-L72).
*   `[[allowlists]]`: Configures Gitleaks in [.gitleaks.toml:10-15](https://github.com/reeper316099/Cipherkeep/blob/main/.gitleaks.toml#L10-L15) to allow test artifacts like mock vault responses and test helper strings in [apps/web/test/vault.test.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/test/vault.test.tsx) and [scripts/check-public-repo.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.test.ts).

```mermaid
graph TD
    sub5["Natural Language Space: Repository Scanning"]
    sub5 --> A["Git Staged / Tracked Files: check-public-repo.mjs:main()"]
    A --> B["findViolations(paths)"]
    B --> C{"Check ALLOWED_PREFIXES & NOTION_ID"}
    C -- "Blocked" --> D["Record Violation"]
    C -- "Allowed" --> E["scanContents(files)"]
    E --> F["findSecrets(file, text)"]
    F --> G{"Match SECRET_PATTERNS"}
    G -- "Match Found" --> D
    G -- "Clean" --> H["Exit 0 (Success)"]
    D --> I["Exit 1 (Failure)"]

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
Sources: [scripts/check-public-repo.mjs:1-73](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs#L1-L73), [scripts/check-public-repo.test.ts:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.test.ts#L1-L50), [.gitleaks.toml:1-15](https://github.com/reeper316099/Cipherkeep/blob/main/.gitleaks.toml#L1-L15)

---

## 2. Git Hooks & Repository Configuration

Repository guards are enforced locally before commits and globally across operating systems through Git configuration and attributes.

*   **Git Attributes**: Enforces consistent line endings (`* text=auto eol=lf`) across Windows, macOS, and Linux CI runners, and marks assets like `.png`, `.ico`, `.icns`, `.woff2`, and `.zip` as binary [.gitattributes:1-7](https://github.com/reeper316099/Cipherkeep/blob/main/.gitattributes#L1-L7).
*   **Pre-commit Validation**: Invokes `node scripts/check-public-repo.mjs --staged` to inspect staged changes before commit acceptance.

```mermaid
graph TD
    sub6["Natural Language Space: Commit Lifecycle & Guard Execution"]
    sub6 --> J["Developer runs git commit"]
    J --> K[".githooks/pre-commit"]
    K --> L["check-public-repo.mjs --staged"]
    L --> M{"Violations or Secrets Found?"}
    M -- "Yes" --> N["Abort Commit & Print Errors"]
    M -- "No" --> O["Commit Accepted"]

    style sub6 fill:none
    style J fill:none
    style K fill:none
    style L fill:none
    style M fill:none
    style N fill:none
    style O fill:none
```
Sources: [.gitattributes:1-7](https://github.com/reeper316099/Cipherkeep/blob/main/.gitattributes#L1-L7)

---

## 3. Continuous Integration & Release Workflows

GitHub Actions workflows defined in [.github/workflows/ci.yml:1-127](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L1-L127) and [.github/workflows/release.yml:1-81](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml#L1-L81) automate verification, Go unit tests, app packaging, and smoke tests across cross-platform matrix environments.

### CI Pipeline Architecture

1.  **Verify Job**: Runs on `ubuntu-latest`, `windows-latest`, and `macos-latest`. Executes dependency installation (`npm ci`), public repo checks (`npm run guard`), linting (`npm run lint`), typechecking (`npm run typecheck`), and contract/unit tests (`npm test`) [.github/workflows/ci.yml:8-29](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L8-L29).
2.  **Go Backend Job**: Runs `go vet`, formatting checks (`gofmt`), and race-detector-enabled Go unit tests (`go test -race -count=1 ./...`) inside the `go` working directory across all three operating systems [.github/workflows/ci.yml:31-51](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L31-L51).
3.  **App & Smoke Test Job**: Builds the Go + Wails app installers via [scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs) and executes headless smoke tests ([scripts/smoke-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs)) to verify that the core binary and UI initialization succeed without crashing [.github/workflows/ci.yml:54-95](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L54-L95).
4.  **End-to-End (E2E) Job**: Drives the app's UI and Go API together using Playwright across WebKit (macOS/Linux) and Chromium (Windows/Linux) [.github/workflows/ci.yml:99-127](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L99-L127).
5.  **Release Workflow**: Pushing a tag (`v*`) triggers [.github/workflows/release.yml:1-81](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml#L1-L81), which builds cross-platform installers, computes installer sizes, and attaches them to a draft GitHub release.

```mermaid
graph TD
    sub7["Natural Language Space: GitHub Actions CI Pipeline"]
    sub7 --> P["Push or Pull Request Event"]
    P --> Q["verify Job (Node + Guard + Tests)"]
    P --> SF["go Job (go vet + gofmt + go test -race)"]
    Q --> R["app Job (scripts/package-app.mjs)"]
    SF --> R
    R --> S["Smoke Test (scripts/smoke-app.mjs)"]
    S --> T["e2e Job (Playwright WebKit / Chromium)"]

    style sub7 fill:none
    style P fill:none
    style Q fill:none
    style SF fill:none
    style R fill:none
    style S fill:none
    style T fill:none
```
Sources: [.github/workflows/ci.yml:1-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L1-L128), [.github/workflows/release.yml:1-81](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml#L1-L81)

---

## 4. Performance Engineering & Benchmarking

Cipherkeep is engineered to remain responsive with thousands of notes, commands, and structured entities. Performance metrics and optimization strategies are benchmarked in-process via Go benchmark commands ([go/cmd/bench-import](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import), [go/cmd/bench-api](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-api)).

### Benchmark Execution & Measurements

The [go/cmd/bench-import/main.go:1-141](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L1-L141) benchmark tool measures the in-process execution times of parsing zip archives (`importer.FromZip`), planning Notion imports (`importer.PlanNotion`), committing data (`importer.Commit`), re-importing identical exports, and exporting Markdown vaults, JSON, and CSV data across multiple rounds. Resident set size (RSS) memory consumption is captured via OS primitives or [go/cmd/bench-api/rss_unix.go:1-18](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-api/rss_unix.go#L1-L18).

| Measurement | Target / Behavior | Optimization Mechanism |
| :--- | :--- | :--- |
| **ZIP Read & Notion Import Plan** | Sub-second for large exports | In-memory VFS parsing and ID normalization [go/cmd/bench-import/main.go:90-95](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L90-L95) |
| **Commit (Create Items & Write Files)** | Batch atomic shard writes | Mutex-keyed file locking in `jsonstore` and batched shard serialization [go/cmd/bench-import/main.go:97-104](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L97-L104) |
| **Re-import (No Changes)** | Idempotent skip | `importRef` tracking prevents redundant writes [go/cmd/bench-import/main.go:110-112](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L110-L112) |
| **Markdown / JSON / CSV Exports** | Streamed serialization | Efficient memory utilization and buffer sizing [go/cmd/bench-import/main.go:116-132](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L116-L132) |
| **Peak RSS Memory** | Bounded footprint | Tracked via `rss_unix.go` and `ps` process interrogation [go/cmd/bench-import/main.go:140](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L140), [go/cmd/bench-api/rss_unix.go:1-18](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-api/rss_unix.go#L1-L18) |

```mermaid
graph TD
    sub8["Natural Language Space: Benchmark Data Flow"]
    sub8 --> W["go run ./cmd/bench-import <dataset-dir> <library-dir>"]
    W --> X["importer.FromZip(zipBuf)"]
    X --> Y["importer.PlanNotion(vfs, ...)"]
    Y --> Z["importer.Commit(dst, plan, ...)"]
    Z --> AA["exporter.Markdown / CSV / JSON"]
    AA --> AB["Print Latency Percentiles & peak RSS MB"]

    style sub8 fill:none
    style W fill:none
    style X fill:none
    style Y fill:none
    style Z fill:none
    style AA fill:none
    style AB fill:none
```
Sources: [go/cmd/bench-import/main.go:1-142](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-import/main.go#L1-L142), [go/cmd/bench-api/rss_unix.go:1-18](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-api/rss_unix.go#L1-L18)

---
