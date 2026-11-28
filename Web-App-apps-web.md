# Web App (apps/web)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/package.json](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json)
- [apps/web/src/App.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx)
- [apps/web/src/components/HelpDialog.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts)
- [eslint.config.js](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js)

</details>



This page provides a high-level overview of the React frontend ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)), which serves as the primary user interface for Cipherkeep. Built with React, Vite, React Router, and TanStack React Query, the web application delivers an offline-local-first cybersecurity workspace equipped with rich markdown editing, command libraries, spaced repetition study engine views, security auditing tools, and interactive graph visualizations.

As a parent page, this document outlines the core structural layers of the frontend. For deeper technical details, refer to the child pages:
- [Shell, Routing & Shared Components](Shell-Routing-and-Shared-Components) — App.tsx, Shell, navigation, MasterDetail, Dialog, HelpDialog, keyboard shortcuts, blur mode, themes and styles.
- [API Client, Queries & Wails Bridge](API-Client-Queries-and-Wails-Bridge) — `lib/api.ts` fetch wrapper with bearer token, `lib/queries.ts` React Query hooks, `wails-bridge.ts` window.cipherkeep bindings, vite.config proxy, client-side vault state.
- [Feature Pages](Feature-Pages) — Dashboard/Home, commands, notes, labs, log, snippets, concepts, projects, questions, graph and study pages and their data flows.
- [Import, Settings & Vault UI](Import-Settings-and-Vault-UI) — Import wizard and Notion API card, StarterPackCard, SettingsPage (data folder move, backups), VaultGate unlock screen and security card.
- [Shared TypeScript Package (packages/shared)](Shared-TypeScript-Package-packages-shared) — [packages/shared](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared) schemas, constants, sanitize, wikilinks, questions and study helpers shared by the web app and tests.

Sources: [apps/web/src/App.tsx:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L1-L63)

---

## Frontend Architecture & System Flow

The frontend application initializes inside `src/App.tsx`, where it wraps the router and query providers within a security barrier (`VaultGate`) to ensure sensitive data remains locked until the user authenticates with their passphrase or recovery key [apps/web/src/App.tsx:36-62](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L36-L62). Theme synchronization is managed by `ThemeSync`, which observes user settings and system color schemes [apps/web/src/App.tsx:22-34](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L22-L34). Communication with the backend is managed by `api()` in `lib/api.ts`, which injects bearer tokens and handles `423 Locked` events [apps/web/src/lib/api.ts:28-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L28-L88).

The following diagram bridges the high-level application structure to code entities within [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web):

```mermaid
graph TD
  Root["App"] --> Gate["VaultGate"]
  Gate --> Router["HashRouter"]
  Router --> Sync["ThemeSync"]
  Router --> ShellRoute["Shell"]
  ShellRoute --> Dash["Dashboard"]
  ShellRoute --> Cmd["CommandLibrary"]
  ShellRoute --> Notes["NotesPage"]
  ShellRoute --> Settings["SettingsPage"]
  ApiModule["api"] --> Fetch["fetch"]
  Notes -.-> ApiModule
  Cmd -.-> ApiModule

  classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 4.1: Component routing and API interaction flow in [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web).*

Sources: [apps/web/src/App.tsx:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L1-L63), [apps/web/src/lib/api.ts:28-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L28-L88)

---

## Sub-Topics and Child Pages

### 4.1. Shell, Routing & Shared Components

The layout shell provides responsive navigation, sidebar toggles, and master-detail split views across all feature pages. Client-side routing is handled via `react-router-dom` using `HashRouter` to support both web and desktop environments seamlessly [apps/web/src/App.tsx:38](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L38). Reusable UI components such as dialogs, command palettes, help overlays (`HelpDialog`), and keyboard shortcut listeners are structured to maintain consistent ergonomics across the application [apps/web/src/components/HelpDialog.tsx:1-44](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx#L1-L44).

For details, see [Shell, Routing & Shared Components](Shell-Routing-and-Shared-Components).

Sources: [apps/web/src/App.tsx:36-62](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L36-L62), [apps/web/src/components/HelpDialog.tsx:1-44](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx#L1-L44)

---

### 4.2. API Client, Queries & Wails Bridge

Communication with the backend server is centralized through custom query helpers and fetch wrappers located in `lib/api.ts`. This layer handles bearer token injection for authenticated vault sessions (`base()`), error handling (`ApiError`), binary blob fetching (`apiBlob`), export downloads (`downloadExport`), and client-side vault unlocking events (`LOCKED_EVENT`) [apps/web/src/lib/api.ts:28-112](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L28-L112). It also coordinates Wails desktop bindings (`window.cipherkeep`) when running inside the desktop shell [apps/web/src/lib/api.ts:3-25](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L3-L25).

For details, see [API Client, Queries & Wails Bridge](API-Client-Queries-and-Wails-Bridge).

Sources: [apps/web/src/lib/api.ts:1-170](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L170)

---

### 4.3. Feature Pages

Cipherkeep includes a diverse suite of specialized feature pages tailored for cybersecurity workflows. These include the main `Dashboard`, `CommandLibrary`, markdown `NotesPage`, `LabsPage`, security operation `LogPage`, `SnippetsPage`, `ConceptsPage`, `ProjectsPage`, `QuestionsPage`, interactive `GraphPage`, and the `StudyPage` backed by spaced repetition scheduling, all wired through `App.tsx` routes [apps/web/src/App.tsx:4-55](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L4-L55).

For details, see [Feature Pages](Feature-Pages).

Sources: [apps/web/src/App.tsx:4-63](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L4-L63)

---

### 4.4. Import, Settings & Vault UI

The settings and administrative interfaces provide tools for library configuration, theme customization (`useSettings`), security controls, and guided vault initialization (`VaultGate`). Additionally, the `ImportPage` offers ingestion wizards supporting starter packs, Notion API integrations, and synthetic fixtures [apps/web/src/App.tsx:16-19](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L16-L19).

For details, see [Import, Settings & Vault UI](Import-Settings-and-Vault-UI).

Sources: [apps/web/src/App.tsx:16-19](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L16-L19)

---

### 4.5. Shared TypeScript Package (packages/shared)

The frontend consumes shared schemas, constants, sanitization rules, wiki-link parsers, question helpers, and study logic from `@cipherkeep/shared`, ensuring strict type safety and code parity between the web app, Node layers, and test suites [apps/web/package.json:13](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json#L13).

For details, see [Shared TypeScript Package (packages/shared)](Shared-TypeScript-Package-packages-shared).

Sources: [apps/web/package.json:1-46](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json#L1-L46)

---
