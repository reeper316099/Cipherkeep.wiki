# Web App (apps/web)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/package.json)
- [apps/web/src/App.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/App.tsx)

</details>



This page provides a high-level overview of the React frontend (`apps/web`), which serves as the primary user interface for Cipherkeep. Built with React, Vite, React Router, and TanStack React Query, the web application delivers an offline-local-first cybersecurity workspace equipped with rich markdown editing, command libraries, spaced repetition study engine views, security auditing tools, and interactive graph visualizations.

As a parent page, this document outlines the core structural layers of the frontend. For deeper technical details, refer to the child pages:
- [Shell, Routing & Shared Components](Shell-Routing-and-Shared-Components) — App shell, navigation, MasterDetail, Dialog, HelpDialog, keyboard shortcuts, styles.
- [API Client & Entity Layer](API-Client-and-Entity-Layer) — `lib/api.ts` fetch wrapper with bearer token, entities helpers, client-side vault state.
- [Feature Pages](Feature-Pages) — Dashboard, commands library, notes, labs, log, snippets, concepts, projects, questions, graph and study pages.
- [Import, Settings & Vault UI](Import-Settings-and-Vault-UI) — Import wizard, Notion API card, starter pack card, settings page, `VaultGate` and `SecurityCard`.

---

## Frontend Architecture & System Flow

The frontend application initializes inside `src/App.tsx`, where it wraps the router and query providers within a security barrier (`VaultGate`) to ensure sensitive data remains locked until the user authenticates with their passphrase or recovery key [apps/web/src/App.tsx:36-62](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/App.tsx#L36-L62). Theme synchronization is managed by `ThemeSync`, which observes user settings and system color schemes [apps/web/src/App.tsx:22-34](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/App.tsx#L22-L34).

The following diagram bridges the high-level application structure to code entities within `apps/web`:

```mermaid
graph TD
  A["Root Application"___] --> B["VaultGate"___]
  B --> C["HashRouter"___]
  C --> D["ThemeSync"___]
  C --> E["Shell Route"___]
  E --> F["DashboardView"___]
  E --> G["NotesView"___]
  E --> H["CommandLibraryView"___]
  E --> I["StudyView"___]
  E --> J["SettingsView"___]

  classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 4.1: High-level component routing hierarchy in `apps/web`.*

Sources: [`apps/web/src/App.tsx:1-62`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`apps/web/src/App.tsx:1-62`)

---

## Sub-Topics and Child Pages

### 4.1. Shell, Routing & Shared Components

The layout shell provides responsive navigation, sidebar toggles, and master-detail split views across all feature pages. Client-side routing is handled via `react-router-dom` using `HashRouter` to support both web and desktop environments seamlessly [apps/web/src/App.tsx:38](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/App.tsx#L38). Reusable UI components such as dialogs, command palettes, help overlays, and keyboard shortcut listeners are structured to maintain consistent ergonomics across the application.

For details, see [Shell, Routing & Shared Components](Shell-Routing-and-Shared-Components).

Sources: [`apps/web/src/App.tsx:36-62`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`apps/web/src/App.tsx:36-62`)

---

### 4.2. API Client & Entity Layer

Communication with the backend server (`@cipherkeep/server`) is centralized through custom query helpers and fetch wrappers located in the library layer. This layer handles bearer token injection for authenticated vault sessions, error handling, and client-side caching/synchronization via TanStack React Query hooks. Vault state and encryption keys are coordinated between the UI components and the storage engine.

For details, see [API Client & Entity Layer](API-Client-and-Entity-Layer).

Sources: [`apps/web/src/App.tsx:19-23`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`apps/web/src/App.tsx:19-23`)

---

### 4.3. Feature Pages

Cipherkeep includes a diverse suite of specialized feature pages tailored for cybersecurity workflows. These include the main `Dashboard`, `CommandLibrary`, markdown `NotesPage`, `LabsPage`, security operation `LogPage`, `SnippetsPage`, `ConceptsPage`, `ProjectsPage`, `QuestionsPage`, interactive `GraphPage`, and the `StudyPage` backed by spaced repetition scheduling.

For details, see [Feature Pages](Feature-Pages).

Sources: [`apps/web/src/App.tsx:4-15`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`apps/web/src/App.tsx:4-15`)

---

### 4.4. Import, Settings & Vault UI

The settings and administrative interfaces provide tools for library configuration, theme customization, security controls (`SecurityCard`), and guided vault initialization (`VaultGate`). Additionally, the `ImportPage` offers ingestion wizards supporting starter packs, Notion API integrations, and synthetic fixtures.

For details, see [Import, Settings & Vault UI](Import-Settings-and-Vault-UI).

Sources: [`apps/web/src/App.tsx:16-18`](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/`apps/web/src/App.tsx:16-18`)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
