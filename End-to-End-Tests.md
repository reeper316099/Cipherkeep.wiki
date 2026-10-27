# End-to-End Tests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [e2e/a11y.spec.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/a11y.spec.ts)
- [e2e/app.spec.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts)
- [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts)
- [playwright.config.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/playwright.config.ts)

</details>



This page details the end-to-end (E2E) testing suite for Cipherkeep. The test harness relies on Playwright (`@playwright/test`) combined with Electron's automation capabilities (`_electron as electron`) to validate application flows, security sandboxing, accessibility compliance across multiple themes, and vault encryption behavior.

---

## 1. Playwright Test Configuration

The E2E suite is governed by a central configuration file located at `playwright.config.ts`. It establishes test timeouts, execution concurrency, and reporting parameters.

* **Test Directory:** Configured to target the `e2e` folder `[playwright.config.ts:4-4](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/playwright.config.ts#L4-L4)`.
* **Timeouts:** Global test timeout is set to 180 seconds (`180_000` ms), with standard expect assertions timing out at 15 seconds (`15_000` ms) `[playwright.config.ts:5-6]`.
* **Concurrency & Workers:** Execution is forced to run serially using a single worker (`workers: 1`) to prevent data directory contention across electron instances `[playwright.config.ts:7-7](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/playwright.config.ts#L7-L7)`.
* **Retries & Tracing:** CI runs are configured with a single retry (`retries: 1`), and trace files are retained on failure (`trace: 'retain-on-failure'`) `[playwright.config.ts:8-10](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/playwright.config.ts#L8-L10)`.

```mermaid
graph TD
    A["playwright.config.ts"] --> B["testDir: e2e"]
    A --> C["timeout: 180000ms"]
    A --> D["workers: 1"]
    A --> E["trace: retain-on-failure"]

    style A fill:#fff,stroke:#000,stroke-width:1px
    style B fill:#fff,stroke:#000,stroke-width:1px
    style C fill:#fff,stroke:#000,stroke-width:1px
    style D fill:#fff,stroke:#000,stroke-width:1px
    style E fill:#fff,stroke:#000,stroke-width:1px
```

*Sources: [playwright.config.ts:1-11]*

---

## 2. Main Application Flow & Persistence

The primary test suite in `e2e/app.spec.ts` exercises a complete user lifecycle: first run bootstrap, security sandboxing checks, importing Notion archive backups, interacting with command search and the command palette, executing spaced repetition study sessions, logging labs, and verifying session persistence across application restarts.

### Electron Launch & Sandboxing Verification
The test helper `launch()` provisions temporary directories for `CIPHERKEEP_DATA_DIR`, `HOME`, and user profile environment variables before spawning the Electron executable `[e2e/app.spec.ts:25-41](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L25-L41)`. 

Once loaded, the test suite evaluates the security posture inside the renderer process:
* Verifies that `window.cipherkeep.token` exists and exceeds 20 characters `[e2e/app.spec.ts:78-78](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L78-L78)`.
* Ensures Node.js integration globals (`require`, `process`) are undefined in the renderer `[e2e/app.spec.ts:79-80](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L79-L80)`.
* Confirms HTTP requests to `/api/v1/health` fail without a bearer token (`401`) and succeed with one (`200`) `[e2e/app.spec.ts:69-72, 81-82](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L69-L72)`.
* Asserts that external network requests (`https://example.com/`) are blocked `[e2e/app.spec.ts:73-76, 92-92](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L73-L76)`.

### End-to-End Workflow Steps
1. **Import Pipeline:** Programmatically creates a zip archive from synthetic Notion fixtures using `adm-zip`, injects it via the UI file input, and validates import counts `[e2e/app.spec.ts:96-105](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L96-L105)`.
2. **Commands & Placeholders:** Navigates to the commands page, filters by query, fills in template placeholders, and copies the resulting string to the clipboard to verify integration with `app.evaluate(({ clipboard }) => ...)` `[e2e/app.spec.ts:107-117](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L107-L117)`.
3. **Command Palette:** Triggers the shortcut (`${MOD}+k`), queries a command, and presses `Enter` to copy the primary example `[e2e/app.spec.ts:119-124](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L119-L124)`.
4. **Study Engine Review:** Initiates a review session, loops through flashcards via keyboard navigation (`Space`, rating keys), and completes the session `[e2e/app.spec.ts:126-144](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L126-L144)`.
5. **Lab Logging:** Creates a new lab entry, marks it as completed, saves changes, and checks that dashboard metrics update accordingly `[e2e/app.spec.ts:145-160](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/app.spec.ts#L145-L160)`.

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["User Workflow Steps"]
        NL1["Launch Electron App"]
        NL2["Import Notion ZIP Archive"]
        NL3["Search and Copy Command"]
        NL4["Execute Study Review"]
        NL5["Log Security Lab"]
    end

    subgraph CodeEntitySpace ["Code Implementation"]
        CE1["electron.launch() / launch()"]
        CE2["page.getByLabel('Choose file to import').setInputFiles()"]
        CE3["page.keyboard.press() / clipboard.readText()"]
        CE4["page.getByRole('button', { name: /Start review/ })"]
        CE5["page.getByRole('button', { name: '+ New lab' })"]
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

*Sources: [e2e/app.spec.ts:1-161]*

---

## 3. Accessibility & Theme Compliance

Accessibility auditing is implemented in `e2e/a11y.spec.ts`. Because Playwright cannot easily instantiate auxiliary windows inside Electron for traditional Axe builder bindings, the test injects `axe-core` directly into the active renderer window context `[e2e/a11y.spec.ts:34-36]`.

### Audit Execution Process
* **Target Routes:** The audit iterates through an array of key application routes (`PAGES`) including `/`, `/study`, `/commands`, `/concepts`, `/labs`, `/projects`, `/log`, `/notes`, `/snippets`, `/questions`, `/graph`, `/settings`, and `/import` `[e2e/a11y.spec.ts:16-30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/a11y.spec.ts#L16-L30)`.
* **Theme Switching:** For each route, the document theme attribute is explicitly toggled between `dark` and `light` (`document.documentElement.dataset.theme = t`) `[e2e/a11y.spec.ts:83-86](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/a11y.spec.ts#L83-L86)`.
* **WCAG Ruleset:** `axe.run` executes with a strict focus on `wcag2a` and `wcag2aa` compliance tags `[e2e/a11y.spec.ts:37-42](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/a11y.spec.ts#L37-L42)`. Any rule violations cause test failure `[e2e/a11y.spec.ts:94-96](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/a11y.spec.ts#L94-L96)`.
* **Navigation Check:** Verifies that pressing `Tab` correctly focuses the "Skip to main content" skip link `[e2e/a11y.spec.ts:79-82](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/a11y.spec.ts#L79-L82)`.

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Accessibility Testing Flow"]
        NL1["Initialize Electron Shell"]
        NL2["Select Starter Pack"]
        NL3["Toggle Theme (Dark / Light)"]
        NL4["Navigate Routes (PAGES)"]
        NL5["Run WCAG 2.0/2.1 Audit"]
    end

    subgraph CodeEntitySpace ["Code Implementation"]
        CE1["electron.launch()"]
        CE2["page.getByRole('button', { name: 'Start with the starter pack' })"]
        CE3["page.evaluate(t => document.documentElement.dataset.theme = t)"]
        CE4["page.evaluate(r => window.location.hash = `#${r}`)"]
        CE5["audit() -> page.evaluate(axe.source) & axe.run(document, ...)"]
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

*Sources: [e2e/a11y.spec.ts:1-101]*

---

## 4. Vault & Encryption at Rest

Vault security and cryptographic persistence are tested in `e2e/vault.spec.ts`. This suite verifies that sensitive records are securely encrypted on disk when the vault is enabled and that authentication correctly gates access upon relaunch.

### Test Workflow
1. **Note Creation:** Launches the application, creates a test note via a direct API request (`POST /api/v1/notes`) with plaintext content (`ZEBRA-E2E-BODY`) `[e2e/vault.spec.ts:37-41](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L37-L41)`.
2. **Vault Activation:** Calls `/api/v1/vault/enable` with a test passphrase (`correct horse battery`) `[e2e/vault.spec.ts:42-46](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L42-L46)`.
3. **Filesystem Inspection:** Asserts that the underlying storage layout moves notes into a `data/notes/_enc` directory and that raw file contents on disk do not contain the plaintext body string `[e2e/vault.spec.ts:49-52](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L49-L52)`.
4. **App Relaunch & Authentication:** Closes the Electron instance and relaunches it against the same data directory `[e2e/vault.spec.ts:53-55](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L53-L55)`.
5. **Passphrase Validation:** 
   * Verifies that the app displays a locked state heading `[e2e/vault.spec.ts:56-56](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L56-L56)`.
   * Enters an incorrect passphrase and asserts that an error alert appears (`not right`) `[e2e/vault.spec.ts:57-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L57-L59)`.
   * Enters the correct passphrase to unlock the vault, clearing the lock screen and rendering the encrypted note successfully in the UI `[e2e/vault.spec.ts:60-64](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/e2e/vault.spec.ts#L60-L64)`.

```mermaid
sequenceDiagram
    participant Test as vault.spec.ts
    participant API as /api/v1/vault/enable
    participant Disk as FileSystem (data/notes/_enc)
    participant UI as Electron Renderer

    Test->>API: POST /api/v1/notes (Plaintext Note)
    Test->>API: POST /api/v1/vault/enable (Passphrase)
    API-->>Disk: Recode library to ciphertext
    Test->>Disk: Assert _enc directory exists & plaintext absent
    Test->>UI: Relaunch application instance
    UI-->>Test: Render Locked Vault Screen
    Test->>UI: Fill wrong passphrase -> Click Unlock
    UI-->>Test: Display error alert ("not right")
    Test->>UI: Fill correct passphrase -> Click Unlock
    UI-->>Test: Dismiss lock screen & display decrypted note
```

*Sources: [e2e/vault.spec.ts:1-69]*

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
