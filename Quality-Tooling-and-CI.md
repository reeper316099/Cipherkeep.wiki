# Quality, Tooling & CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/ci.yml)
- [.gitignore](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitignore)
- [vitest.config.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts)

</details>



## Purpose and Scope
This page provides a high-level overview of the testing infrastructure, end-to-end execution, repository security guards, continuous integration (CI) pipelines, and performance benchmarks for Cipherkeep. The tooling suite ensures cross-platform reliability, cryptographic data integrity, and strict adherence to open-source publishing guidelines across Windows, macOS, and Linux environments.

For deeper technical specifics, refer to the child pages:
- Test Infrastructure details: [Test Infrastructure](Test-Infrastructure)
- End-to-End specs and execution: [End-to-End Tests](End-to-End-Tests)
- Repository guards, CI workflows, and performance tooling: [Repo Guards, CI & Performance](Repo-Guards-CI-and-Performance)

Sources: [`vitest.config.ts:1-32`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`vitest.config.ts:1-32`), [`le.github/workflows/ci.yml:1-54`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`le.github/workflows/ci.yml:1-54`)

---

## CI Pipeline and Verification Flow
The Continuous Integration setup relies on GitHub Actions to execute cross-platform verification and end-to-end user flow testing. The pipeline is split into a multi-OS verification matrix (`verify`) followed by an Electron application test suite (`e2e`).

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["CI Workflow & Verification Concepts"]
      PR["Pull Request / Push to Main"]
      SecurityGuard["Public Repository Guard"]
      LintTypeCheck["Static Analysis & Types"]
      UnitTests["Unit & Persistence Tests"]
      E2ETests["End-to-End Desktop Flows"]
    end

    subgraph CodeEntitySpace ["Code Entities & Workflows"]
      Workflow[".github/workflows/ci.yml:7-25"] --> VerifyJob["verify Job (ubuntu, windows, macos)"]
      VerifyJob --> GuardScript["npm run guard"]
      VerifyJob --> LintScript["npm run lint"]
      VerifyJob --> TypeCheck["npm run typecheck"]
      VerifyJob --> TestRunner["npm test (vitest.config.ts)"]
      
      Workflow --> E2EJob[".github/workflows/ci.yml:27-54"]
      E2EJob --> DesktopBuild["desktop:build"]
      E2EJob --> PlaywrightRunner["npx playwright test"]
    end

    PR --> Workflow
    SecurityGuard --> GuardScript
    LintTypeCheck --> LintScript
    LintTypeCheck --> TypeCheck
    UnitTests --> TestRunner
    E2ETests --> PlaywrightRunner

    style Workflow fill:#fff,stroke:#000,stroke-width:1px
    style VerifyJob fill:#fff,stroke:#000,stroke-width:1px
    style E2EJob fill:#fff,stroke:#000,stroke-width:1px
```

Sources: [`.github/workflows/ci.yml:1-54`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`.github/workflows/ci.yml:1-54`)

---

## Test Infrastructure & Partitioning
Cipherkeep uses **Vitest** to execute unit, integration, and component tests across two distinct project configurations defined in the workspace root. The configuration separates Node-based backend packages, scripts, and desktop tests from browser-dependent React components executed via JSDOM.

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Test Execution Contexts"]
      NodeProject["Node.js Environment & Persistence Tests"]
      WebProject["Browser JSDOM Environment & UI Components"]
    end

    subgraph CodeEntitySpace ["Vitest Configuration Entities"]
      Config["vitest.config.ts:4-31"] --> NodeTestProj["Project: node (vitest.config.ts:7-19)"]
      Config --> WebTestProj["Project: web (vitest.config.ts:20-29)"]

      NodeTestProj --> NodeIncludes["packages/*/test/**/*.test.ts"]
      NodeTestProj --> ScriptIncludes["scripts/**/*.test.ts"]
      NodeTestProj --> DesktopIncludes["apps/desktop/test/**/*.test.ts"]

      WebTestProj --> WebIncludes["apps/web/test/**/*.test.{ts,tsx}"]
      WebTestProj --> WebSetup["apps/web/test/setup.ts"]
    end

    NodeProject --> NodeTestProj
    WebProject --> WebTestProj

    style Config fill:#fff,stroke:#000,stroke-width:1px
    style NodeTestProj fill:#fff,stroke:#000,stroke-width:1px
    style WebTestProj fill:#fff,stroke:#000,stroke-width:1px
```

- **Node Project**: Covers `@cipherkeep/jsonstore`, `@cipherkeep/server`, scripts, and desktop main process logic under a `node` environment with extended timeouts for cross-platform stability [vitest.config.ts:7-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L7-L19).
- **Web Project**: Covers React components inside `apps/web` utilizing `jsdom` and custom setup scripts [vitest.config.ts:20-29](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L20-L29).

For detailed coverage of test harnesses, mocking strategies, and persistence suites, see [Test Infrastructure](Test-Infrastructure).

Sources: [`vitest.config.ts:1-32`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`vitest.config.ts:1-32`)

---

## End-to-End Tests
End-to-end tests exercise the packaged desktop application flow using **Playwright**. The test suite validates app bootstrapping, workspace setup, data import pipelines, study engine interactions, and security mechanisms within a simulated or virtualized desktop environment [ci.yml:27-54](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/ci.yml#L27-L54).

For configuration details, spec layouts, and artifact collection during failures, see [End-to-End Tests](End-to-End-Tests).

Sources: [`.github/workflows/ci.yml:27-54`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`.github/workflows/ci.yml:27-54`)

---

## Repo Guards, CI & Performance
Quality enforcement extends beyond tests to include repository hygiene, public exposure prevention, pre-commit checks, and performance benchmarking scripts. The CI matrix enforces these checks across Linux, Windows, and macOS prior to permitting build and packaging steps [ci.yml:7-25](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/ci.yml#L7-L25).

For details on security guard scripts, pre-commit hooks, and performance suites, see [Repo Guards, CI & Performance](Repo-Guards-CI-and-Performance).

Sources: [`.github/workflows/ci.yml:1-25`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`.github/workflows/ci.yml:1-25`)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
