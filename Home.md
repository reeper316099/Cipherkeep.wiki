# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Cipherkeep/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md)
- [e2e/cleanup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts)
- [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts)
- [package-lock.json](https://github.com/reeper316099/Cipherkeep/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/Cipherkeep/blob/main/package.json)
- [vitest.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts)

</details>



Cipherkeep is an offline, local-first desktop application designed for cybersecurity learning notes, command references, lab and CTF logs, project tracking, and spaced-repetition study [README.md:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L1-L5). Operating with zero telemetry, accounts, or cloud dependencies, all user data resides as plain JSON and Markdown files within a local directory on the host machine [README.md:7-10](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L7-L10). 

Following the migration from Node/Electron to a **Go + Wails + React** architecture, the application runs as a streamlined single-process desktop binary embedding the frontend assets and executing the backend logic natively [docs/ARCHITECTURE.md:15-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L22).

Sources: [README.md:1-10](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L1-L10), [docs/ARCHITECTURE.md:1-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L1-L22)

## Repository Layout & Workspace Structure

The repository is structured around a Go backend module and a TypeScript/React workspace layout managed via npm workspaces [package.json:10-13](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L10-L13), [README.md:73-88](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L73-L88). 

### Monorepo Component Architecture

```mermaid
graph TD
  subgraph group_go["Go Backend (go/)"]
  node_app["go/app<br/>[Wails Shell]"]
  node_server["go/cmd/ck-server<br/>[Loopback Server]"]
  node_api["go/internal/api<br/>[Server & Routes]"]
  node_jsonstore["go/internal/jsonstore<br/>[Storage Engine]"]
  end

  subgraph group_web["Web App (apps/web)"]
  node_ui["apps/web<br/>[React UI Bundle]"]
  node_bridge["lib/wails-bridge.ts<br/>[window.cipherkeep]"]
  end

  subgraph group_shared["Shared & Docs"]
  node_shared["packages/shared<br/>[Schemas & Helpers]"]
  node_fixtures["fixtures/<br/>[Compat & Synthetic Data]"]
  node_docs["docs/<br/>[Architecture & Guides]"]
  end

  node_ui -->|"invokes desktop bridge"| node_bridge
  node_bridge -->|"Wails bindings"| node_app
  node_ui -->|"HTTP requests (/api/v1)"| node_api
  node_api -->|"persists via"| node_jsonstore
  node_ui -.->|"imports"| node_shared
  node_server -->|"hosts API for dev/tests"| node_api

  classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 1: High-level mapping of repository packages and code entities.*

Sources: [README.md:73-88](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L73-L88), [docs/ARCHITECTURE.md:1-13](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L1-L13)

The major code directories are organized as follows:
- `go/`: Contains the backend Go modules, including the Wails desktop shell ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app)), internal domain logic and repositories ([go/internal](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal)), and the loopback development server ([go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server)) [docs/ARCHITECTURE.md:4-7](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L4-L7).
- [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web): The React and Vite frontend interface [docs/ARCHITECTURE.md:8](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L8).
- [packages/shared](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared): Pure TypeScript constants, Zod schemas, study algorithms, and wiki-link parsers shared by the web app and test harnesses [docs/ARCHITECTURE.md:9](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L9).
- `fixtures/`: Synthetic Notion exports and compatibility libraries used for parity tests against legacy data [README.md:83-84](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L83-L84).
- `docs/`: Comprehensive technical documentation covering system architecture, data formats, security, and migration history [README.md:92-101](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L92-L101).

Sources: [README.md:73-88](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L73-L88), [docs/ARCHITECTURE.md:1-13](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L1-L13)

## Single-Process Wails Architecture

Cipherkeep utilizes Wails v2 to bind a native system web view directly to an in-process Go backend [docs/ARCHITECTURE.md:17-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L17-L22). There is no external network port exposed during normal desktop execution; frontend requests to `/api/v1` are intercepted and routed directly to `api.Server` handlers within the same process [docs/ARCHITECTURE.md:17-20](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L17-L20).

### Runtime Request & Event Flow

```mermaid
graph TD
  subgraph group_runtime["Runtime Process (Wails Desktop)"]
  node_webview["Web View<br/>[apps/web]"]
  node_bridge["Wails Bridge<br/>[wails-bridge.ts]"]
  node_goshell["Go App Shell<br/>[go/app/app.go]"]
  node_apiserver["API Server<br/>[go/internal/api/server.go]"]
  node_vault["Vault Manager<br/>[go/internal/vault]"]
  node_store["JSON Store<br/>[go/internal/jsonstore/store.go]"]
  end

  node_webview -->|"fetch(/api/v1/...)"| node_apiserver
  node_webview -->|"desktop actions"| node_bridge
  node_bridge -->|"window.cipherkeep"| node_goshell
  node_apiserver -->|"guards handlers"| node_vault
  node_apiserver -->|"reads/writes"| node_store
  node_apiserver -.->|"Wails Events / SSE"| node_webview

  classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 2: Runtime flow showing frontend communication via in-process API handlers and Wails bindings.*

Sources: [docs/ARCHITECTURE.md:15-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L30), [go/app/app.go:1-40](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L1-L40)

Key runtime characteristics include:
- **Open vs. Locked Handlers**: `api.Server` manages an instance lock on the data directory and serves either the full **open** API handler or a restricted **locked** handler (`423 Locked`) when an encrypted library requires a passphrase [docs/ARCHITECTURE.md:23-26](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L23-L26).
- **Event Dispatching**: Background file watchers and storage changes emit live updates to the frontend via Wails events in production or Server-Sent Events (SSE) on the loopback development server [docs/ARCHITECTURE.md:28-29](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L28-L29).

Sources: [docs/ARCHITECTURE.md:15-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L30)

## Child Pages & Detailed Guides

Detailed technical documentation for specific subsystems is organized into the following child pages:
- **[Getting Started & Development Workflow](Getting-Started-and-Development-Workflow)** — Prerequisites, workspace setup, Vite proxy rules, and development scripts (`npm run dev`, `npm run app:dev`, `npm test`) [package.json:14-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L14-L33), [README.md:53-68](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L53-L68).
- **[System Architecture](System-Architecture)** — In-depth breakdown of the single-process Wails model, `api.Server` routing, repository design, and event subscription models [docs/ARCHITECTURE.md:15-42](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L42).
- **[Go Migration History](Go-Migration-History)** — Phased documentation detailing the transition from Node/Electron to Go/Wails (phases 0 through 7), addressing storage parity and performance cutovers [README.md:89-91](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L89-L91).

Sources: [README.md:53-101](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L53-L101), [package.json:14-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L14-L33), [docs/ARCHITECTURE.md:15-42](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md#L15-L42)

---
