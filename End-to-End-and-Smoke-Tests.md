# End-to-End & Smoke Tests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md)
- [docs/go-migration/phase-7-parity-and-cutover.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md)
- [e2e/a11y.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts)
- [e2e/app.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts)
- [e2e/cleanup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts)
- [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts)
- [scripts/smoke-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs)

</details>



## Purpose and Scope
This page details the end-to-end (E2E) and smoke testing infrastructure for Cipherkeep. Following the migration from Electron to Go and Wails, the test harness drives the exact UI bundle embedded in the desktop application, served by the Go backend via Playwright across **WebKit** and **Chromium**. Additionally, headless binary validation is performed via [scripts/smoke-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs) to ensure the built desktop executable behaves correctly across operating systems.

---

## 1. Playwright E2E Harness & Go Server Integration

The E2E test suite executes against a locally spawned instance of the Go server (`go-app` harness) rather than an Electron wrapper. Playwright orchestrates browser contexts in WebKit and Chromium.

* **Browser Coverage:** Runs on WebKit (the engine for macOS and Linux webviews) and Chromium (matching Windows' WebView2) [docs/go-migration/phase-7-parity-and-cutover.md:20-25](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L20-L25).
* **Server Lifecycle:** Test files launch a temporary Go server instance backed by a temporary data directory (`CIPHERKEEP_DATA_DIR`) before opening the application page [e2e/app.spec.ts:23-27](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L23-L27), [e2e/vault.spec.ts:22-26](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L22-L26).
* **Cleanup Utilities:** Robust cleanup helpers in [e2e/cleanup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts) handle directory removal with retries to account for file locking constraints on various platforms [e2e/cleanup.ts:4-10](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts#L4-L10).

```mermaid
graph TD
    subgraph NaturalLanguageSpace["Test Orchestration"]
        NL1["Spawn Go Server with Temp Data Dir"]
        NL2["Launch Playwright Browser Context"]
        NL3["Open App Frontend against Go Server"]
    end

    subgraph CodeEntitySpace["Code Implementation"]
        CE1["startGo(dataDir) [e2e/go-app.ts]"]
        CE2["browser.newContext() [e2e/app.spec.ts]"]
        CE3["openApp(context, server) [e2e/go-app.ts]"]
    end

    NL1 --> CE1
    NL2 --> CE2
    NL3 --> CE3

    style NaturalLanguageSpace fill:#fff,stroke:#000,stroke-width:1px
    style CodeEntitySpace fill:#fff,stroke:#000,stroke-width:1px
    style NL1 fill:#fff,stroke:#000,stroke-width:1px
    style NL2 fill:#fff,stroke:#000,stroke-width:1px
    style NL3 fill:#fff,stroke:#000,stroke-width:1px
    style CE1 fill:#fff,stroke:#000,stroke-width:1px
    style CE2 fill:#fff,stroke:#000,stroke-width:1px
    style CE3 fill:#fff,stroke:#000,stroke-width:1px
```

Sources: [docs/go-migration/phase-7-parity-and-cutover.md:20-27](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L20-L27), [e2e/app.spec.ts:23-27](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L23-L27), [e2e/cleanup.ts:4-10](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts#L4-L10)

---

## 2. Main Application Workflow & Session Persistence

The primary application test suite in [e2e/app.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts) verifies a full user session, security sandboxing, import pipelines, command copying, spaced repetition study, lab logging, and restart survival [e2e/app.spec.ts:34-140](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L34-L140).

### Security Sandboxing & Token Checks
Upon launch, the test suite verifies that:
* The Wails runtime exposes `window.cipherkeep.token` [e2e/app.spec.ts:41-42](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L41-L42).
* Unauthenticated API requests to `/api/v1/health` return `401 Unauthorized`, while requests with the proper `Authorization: Bearer` header return `200 OK` [e2e/app.spec.ts:43-46](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L43-L46).
* External network requests are blocked (`remote: 'blocked'`) [e2e/app.spec.ts:47-50](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L47-L50).

### Workflow Verification
1. **Notion Import:** Generates a zip archive from synthetic Notion fixtures ([fixtures/synthetic/notion-export](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/synthetic/notion-export)), uploads it via the UI file input, and verifies import success [e2e/app.spec.ts:56-66](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L56-L66).
2. **Commands & Placeholders:** Searches for a command, fills template placeholders, copies the syntax, and verifies clipboard content [e2e/app.spec.ts:69-76](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L69-L76).
3. **Command Palette:** Triggers the command palette shortcut (`${MOD}+k`), queries a command, and presses `Enter` to copy the primary example [e2e/app.spec.ts:78-83](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L78-L83).
4. **Study Engine:** Completes five flashcard reviews via keyboard navigation (`Space`, rating keys) [e2e/app.spec.ts:85-102](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L85-L102).
5. **Lab Logging & Restart:** Creates a lab, marks it completed, restarts the application instance, and verifies state persistence across restart [e2e/app.spec.ts:104-138](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L104-L138).

```mermaid
graph TD
    subgraph NaturalLanguageSpace["E2E User Flows"]
        NL1["Verify Security & Token"]
        NL2["Import Notion ZIP Archive"]
        NL3["Search and Copy Command Syntax"]
        NL4["Execute Study Review Session"]
        NL5["Log Security Lab & Restart"]
    end

    subgraph CodeEntitySpace["Code Implementation"]
        CE1["fetch('/api/v1/health') [e2e/app.spec.ts]"]
        CE2["setInputFiles(zipPath) [e2e/app.spec.ts]"]
        CE3["page.keyboard.press() [e2e/app.spec.ts]"]
        CE4["page.getByRole('button', { name: /Start review/ }) [e2e/app.spec.ts]"]
        CE5["quit() & launch() [e2e/app.spec.ts]"]
    end

    NL1 --> CE1
    NL2 --> CE2
    NL3 --> CE3
    NL4 --> CE4
    NL5 --> CE5

    style NaturalLanguageSpace fill:#fff,stroke:#000,stroke-width:1px
    style CodeEntitySpace fill:#fff,stroke:#000,stroke-width:1px
    style NL1 fill:#fff,stroke:#000,stroke-width:1px
    style NL2 fill:#fff,stroke:#000,stroke-width:1px
    style NL3 fill:#fff,stroke:#000,stroke-width:1px
    style NL4 fill:#fff,stroke:#000,stroke-width:1px
    style NL5 fill:#fff,stroke:#000,stroke-width:1px
    style CE1 fill:#fff,stroke:#000,stroke-width:1px
    style CE2 fill:#fff,stroke:#000,stroke-width:1px
    style CE3 fill:#fff,stroke:#000,stroke-width:1px
    style CE4 fill:#fff,stroke:#000,stroke-width:1px
    style CE5 fill:#fff,stroke:#000,stroke-width:1px
```

Sources: [e2e/app.spec.ts:34-140](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/app.spec.ts#L34-L140)

---

## 3. Accessibility & Theme Compliance

Accessibility auditing is implemented in [e2e/a11y.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts), ensuring strict WCAG 2 A and AA compliance across all application pages and themes [e2e/a11y.spec.ts:29-42](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L29-L42).

### Audit Process
* **Starter Pack Bootstrap:** Automatically initializes the starter pack on first run and verifies command search accessibility [e2e/a11y.spec.ts:63-69](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L63-L69).
* **Keyboard Navigation:** Checks that pressing `Tab` (or `Alt+Tab` on WebKit) correctly reaches the "Skip to main content" link [e2e/a11y.spec.ts:74-86](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L74-L86).
* **Multi-Theme Iteration:** Iterates through `dark` and `light` themes (`document.documentElement.dataset.theme = t`) across all 13 application routes (`PAGES`) [e2e/a11y.spec.ts:10-24](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L10-L24), [e2e/a11y.spec.ts:88-101](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L88-L101).
* **Axe Integration:** Injects `axe-core` into the active page context and asserts zero violations against `wcag2a` and `wcag2aa` rule sets [e2e/a11y.spec.ts:30-42](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L30-L42), [e2e/a11y.spec.ts:98-101](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L98-L101).

Sources: [e2e/a11y.spec.ts:1-108](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L1-L108)

---

## 4. Vault & Encryption at Rest E2E

Vault encryption behavior is validated in [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts), confirming that encrypted libraries remain locked on startup, reject invalid passphrases, and successfully unlock with correct credentials [e2e/vault.spec.ts:18-66](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L18-L66).

### Test Flow
1. **Setup & Encryption:** Creates a test note via API, then calls `/api/v1/vault/enable` with a passphrase to encrypt the library at rest [e2e/vault.spec.ts:28-43](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L28-L43).
2. **Filesystem Check:** Asserts notes are stored in `data/notes/_enc` and plaintext is absent from raw disk files [e2e/vault.spec.ts:44-47](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L44-L47).
3. **Relaunch & Locked State:** Relaunches the app against the same data directory and verifies that the locked state heading is visible [e2e/vault.spec.ts:50-53](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L50-L53).
4. **Authentication:** Submits an incorrect passphrase to verify error reporting (`not right`), then submits the correct passphrase to unlock and render notes successfully [e2e/vault.spec.ts:54-61](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L54-L61).

Sources: [e2e/vault.spec.ts:1-67](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L1-L67)

---

## 5. Headless Binary Smoke Validation

The smoke testing script located at [scripts/smoke-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs) validates the compiled Go + Wails binary in a headless environment (such as CI) without requiring an interactive desktop session [scripts/smoke-app.mjs:1-8](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs#L1-L8).

### Execution Steps
1. **Headless Startup:** Spawns the built application binary with `CIPHERKEEP_DATA_DIR` set to a temporary directory, `CIPHERKEEP_API_LOG` capturing API request traces, and `CIPHERKEEP_START_HIDDEN=1` [scripts/smoke-app.mjs:26-45](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs#L26-L45).
2. **Initial Screen Validation:** Waits for the UI to request `GET /api/v1/stats/overview` and validates that no API error status codes (`4xx` or `5xx`) occurred [scripts/smoke-app.mjs:49-57](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs#L49-L57).
3. **Live Watcher Verification:** Waits for the app to log `WATCHING`, writes a note directly to disk by hand, and verifies that the UI successfully refetches metadata/stats in response to the live filesystem event [scripts/smoke-app.mjs:59-79](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs#L59-L79).
4. **Shutdown & Lock Release:** Sends `SIGTERM` (or process tree termination on Windows) and asserts that the library lock file (`.lock`) is properly released upon exit [scripts/smoke-app.mjs:81-93](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs#L81-L93).

Sources: [scripts/smoke-app.mjs:1-100](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/smoke-app.mjs#L1-L100)

---
