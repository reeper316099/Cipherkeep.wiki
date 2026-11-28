# Quality, Tooling & CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml)
- [README.md](https://github.com/reeper316099/Cipherkeep/blob/main/README.md)
- [vitest.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts)

</details>



## Purpose and Scope
This page provides a high-level overview of the testing infrastructure, end-to-end execution, repository security guards, continuous integration (CI) pipelines, and performance benchmarks for Cipherkeep. The tooling suite ensures cross-platform reliability, cryptographic data integrity, and strict adherence to open-source publishing guidelines across Windows, macOS, and Linux environments [.github/workflows/ci.yml:1-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L1-L128).

For deeper technical specifics, refer to the child pages:
- Test Infrastructure details: [Test Infrastructure](Test-Infrastructure)
- End-to-End specs and execution: [End-to-End & Smoke Tests](End-to-End-and-Smoke-Tests)
- Repository guards, CI workflows, and performance tooling: [Repo Guards, CI & Performance](Repo-Guards-CI-and-Performance)

Sources: [vitest.config.ts:1-38](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L1-L38), [.github/workflows/ci.yml:1-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L1-L128)

---

## CI Pipeline and Verification Flow
The Continuous Integration setup relies on GitHub Actions to execute cross-platform verification, Go backend checks with the race detector enabled, Wails application packaging, smoke testing, and Playwright end-to-end user flow testing across a multi-OS matrix (`ubuntu-latest`, `windows-latest`, `macos-latest`) [.github/workflows/ci.yml:7-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L7-L128).

Title: "CI Pipeline and Verification Matrix"
```mermaid
graph TD
    subgraph NaturalLanguageSpace["CI Workflow & Verification Concepts"]
      PR["Pull Request / Push to Main"]
      SecurityGuard["Public Repository Guard"]
      BackendTests["Go Vet, Gofmt & Race Detector Tests"]
      AppPackaging["Wails Cross-Platform Build & Smoke Test"]
      E2ETests["End-to-End Desktop Flows"]
    end

    subgraph CodeEntitySpace["Code Entities & Workflows"]
      Workflow[".github/workflows/ci.yml:1-128"] --> VerifyJob["verify Job (.github/workflows/ci.yml:8-29)"]
      Workflow --> GoJob["go Job (.github/workflows/ci.yml:31-51)"]
      Workflow --> AppJob["app Job (.github/workflows/ci.yml:54-95)"]
      Workflow --> E2EJob["e2e Job (.github/workflows/ci.yml:99-128)"]

      VerifyJob --> GuardScript["npm run guard"]
      VerifyJob --> TestRunner["npm test"]
      GoJob --> GoTestRace["go test -race ./..."]
      AppJob --> PackageScript["node scripts/package-app.mjs"]
      AppJob --> SmokeScript["node scripts/smoke-app.mjs"]
      E2EJob --> PlaywrightRunner["npx playwright test"]
    end

    PR --> Workflow
    SecurityGuard --> GuardScript
    BackendTests --> GoTestRace
    AppPackaging --> PackageScript
    AppPackaging --> SmokeScript
    E2ETests --> PlaywrightRunner

    style Workflow fill:#fff,stroke:#000,stroke-width:1px
    style VerifyJob fill:#fff,stroke:#000,stroke-width:1px
    style GoJob fill:#fff,stroke:#000,stroke-width:1px
    style AppJob fill:#fff,stroke:#000,stroke-width:1px
    style E2EJob fill:#fff,stroke:#000,stroke-width:1px
```

Sources: [.github/workflows/ci.yml:1-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L1-L128), [.github/workflows/release.yml:1-82](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml#L1-L82)

---

## Test Infrastructure & Partitioning
Cipherkeep uses **Vitest** to execute unit, integration, and API contract tests across three distinct project configurations defined in the workspace root [vitest.config.ts:4-38](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L4-L38). The configuration separates Node-based packages/scripts, the API contract test suite against a running Go server, and browser-dependent React components executed via JSDOM [vitest.config.ts:6-36](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L6-L36).

Title: "Vitest Multi-Project Architecture"
```mermaid
graph TD
    subgraph NaturalLanguageSpace["Test Execution Contexts"]
      NodeProject["Node.js Environment & Persistence Tests"]
      ContractProject["API Contract & Server Integration Tests"]
      WebProject["Browser JSDOM Environment & UI Components"]
    end

    subgraph CodeEntitySpace["Vitest Configuration Entities"]
      Config["vitest.config.ts:4-38"] --> NodeTestProj["Project: node (vitest.config.ts:7-15)"]
      Config --> ContractTestProj["Project: contract (vitest.config.ts:16-25)"]
      Config --> WebTestProj["Project: web (vitest.config.ts:26-36)"]

      NodeTestProj --> NodeIncludes["packages/*/test/**/*.test.ts"]
      ContractTestProj --> ContractIncludes["tests/contract/**/*.test.ts"]
      WebTestProj --> WebIncludes["apps/web/test/**/*.test.ts"]
    end

    NodeProject --> NodeTestProj
    ContractProject --> ContractTestProj
    WebProject --> WebTestProj

    style Config fill:#fff,stroke:#000,stroke-width:1px
    style NodeTestProj fill:#fff,stroke:#000,stroke-width:1px
    style ContractTestProj fill:#fff,stroke:#000,stroke-width:1px
    style WebTestProj fill:#fff,stroke:#000,stroke-width:1px
```

- **Node Project**: Covers workspace packages and script utilities in a Node environment [vitest.config.ts:7-15](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L7-L15).
- **Contract Project**: Drives the API contract harness, vault endpoints, and UI-serving tests against a live instance of the Go server [vitest.config.ts:16-25](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L16-L25).
- **Web Project**: Covers React components inside [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web) utilizing `jsdom` [vitest.config.ts:26-36](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L26-L36).

For detailed coverage of test harnesses, mocking strategies, and persistence suites, see [Test Infrastructure](Test-Infrastructure).

Sources: [vitest.config.ts:4-38](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L4-L38)

---

## End-to-End & Smoke Tests
End-to-end tests exercise the packaged desktop application flow using **Playwright** across WebKit and Chromium engines [.github/workflows/ci.yml:99-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L99-L128). Headless binary validation is also performed via [scripts/smoke-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs) during CI build phases to ensure the packaged application successfully bootstraps and responds to API calls [.github/workflows/ci.yml:54-95](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L54-L95).

For configuration details, spec layouts, and artifact collection during failures, see [End-to-End & Smoke Tests](End-to-End-and-Smoke-Tests).

Sources: [.github/workflows/ci.yml:54-128](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L54-L128)

---

## Repo Guards, CI & Performance
Quality enforcement extends beyond tests to include repository hygiene, public exposure prevention (`check-public-repo.mjs`), pre-commit hooks, Gitleaks configuration ([.gitleaks.toml](https://github.com/reeper316099/Cipherkeep/blob/main/.gitleaks.toml)), and performance benchmarking scripts (`go/cmd/bench-*`) documented in [docs/PERFORMANCE.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PERFORMANCE.md). The CI matrix enforces these checks across Linux, Windows, and macOS prior to permitting build and packaging steps [.github/workflows/ci.yml:8-29](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L8-L29).

For details on security guard scripts, pre-commit hooks, release pipelines, and performance suites, see [Repo Guards, CI & Performance](Repo-Guards-CI-and-Performance).

Sources: [.github/workflows/ci.yml:8-29](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/ci.yml#L8-L29), [.github/workflows/release.yml:1-82](https://github.com/reeper316099/Cipherkeep/blob/main/.github/workflows/release.yml#L1-L82)

---
