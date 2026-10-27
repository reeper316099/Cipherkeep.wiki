# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md)
- [eslint.config.js](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/eslint.config.js)
- [package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/package.json)

</details>



Cipherkeep is an offline, local-first desktop application designed for cybersecurity learning, command references, lab and CTF logs, project tracking, and spaced-repetition study [README.md:1-5]. Operating with zero telemetry, accounts, or cloud dependencies, it stores all data as plain JSON and Markdown files directly within a local directory on the user's machine [README.md:7-9]. 

This page serves as the high-level parent guide for the codebase architecture, workspace layout, and core concepts. Detailed technical specifications are delegated to child pages:
- For installation, npm scripts, and development workflows, see [Getting Started & Development Workflow](Getting-Started-and-Development-Workflow).
- For process models, runtime lifecycles, and request/data flows, see [System Architecture](System-Architecture).

Sources: [README.md:1-9](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L1-L9), [package.json:10-13](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/package.json#L10-L13)

## Monorepo Layout & Workspaces

The repository is structured as a npm-workspaces monorepo using workspace patterns defined in `package.json` [package.json:10-13]. It segregates concerns into standalone storage engines, shared business logic, backend services, frontend applications, and desktop shells [README.md:61-74].

```mermaid
graph TD
  subgraph Apps ["Applications"]
  Desktop["apps/desktop"]
  Web["apps/web"]
  end

  subgraph Packages ["Core Packages"]
  Server["packages/server"]
  JsonStore["packages/jsonstore"]
  Shared["packages/shared"]
  end

  Desktop -->|"loads UI from"| Server
  Web -->|"communicates via HTTP"| Server
  Server -->|"uses storage"| JsonStore
  Server -->|"uses types/logic"| Shared
  Web -->|"uses schemas"| Shared
  JsonStore -->|"uses types"| Shared

  classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 1: Monorepo workspace dependencies and high-level interaction channels.*

Sources: [README.md:61-74](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L61-L74), [package.json:10-13](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/package.json#L10-L13)

The monorepo packages map to distinct architectural layers:
- `packages/shared`: Exposes `APP_NAME`, Zod validation schemas, study algorithms, and Notion parsing utilities [README.md:65].
- `packages/jsonstore`: Implements a standalone JSON storage engine with atomic writes, keyed mutexes, file watching, and codec support [docs/ARCHITECTURE.md:7].
- `packages/server`: Houses the Fastify backend API (`startServer`), repositories (`JsonRepo`, `NoteRepo`), search indexing, and import/export pipelines [docs/ARCHITECTURE.md:6].
- `apps/web`: React and Vite frontend interface [docs/ARCHITECTURE.md:5].
- `apps/desktop`: Electron main process and preload script managing application windows, security policies, and binary packaging [docs/ARCHITECTURE.md:4].

Sources: [README.md:61-74](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L61-L74), [docs/ARCHITECTURE.md:3-11](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L3-L11)

## Key Concepts & Architecture Overview

Cipherkeep integrates local file-system persistence with a local loopback server architecture. The desktop main process launches a Fastify instance (`startServer`) on an ephemeral loopback port, initializing a per-launch bearer token for secure communication with the React frontend [docs/ARCHITECTURE.md:15-17].

```mermaid
graph TD
  subgraph DesktopProcess ["Electron Main Process"]
  Main["apps/desktop/src/main.ts"]
  Preload["apps/desktop/src/preload.ts"]
  end

  subgraph ServerProcess ["Fastify Backend"]
  Fastify["packages/server startServer"]
  JsonStore["packages/jsonstore JsonStore"]
  end

  subgraph Storage ["Local File System"]
  Files["Data Directory (JSON & .md)"]
  end

  Main -->|"spawns with token"| Fastify
  Main -->|"opens sandboxed window"| Preload
  Preload -->|"exposes bridge"| WebClient["apps/web"]
  WebClient -->|"HTTP API calls"| Fastify
  Fastify -->|"reads/writes atomically"| JsonStore
  JsonStore -->|"persists shards"| Files

  classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Figure 2: Runtime flow bridging Electron process boundaries to the storage layer.*

Sources: [docs/ARCHITECTURE.md:13-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L13-L32)

Key subsystems include:
- **Storage & Encryption at Rest**: Data persistence is managed via `JsonStore` and `JsonFile`, supporting optional AES-256-GCM encryption through pluggable `Codec` instances [docs/ARCHITECTURE.md:25-29].
- **Import/Export Pipelines**: Importers validate data streams into pure in-memory plans before committing changes, enabling one-click transaction rollbacks [docs/ARCHITECTURE.md:33-38].
- **Study Engine**: Computes spaced-repetition schedules, threat levels, and skill maps dynamically from user interaction data [README.md:18].

Sources: [README.md:11-33](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L11-L33), [docs/ARCHITECTURE.md:13-42](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L13-L42)

## Child Pages & Detailed Guides

To dive deeper into specific subsystems of Cipherkeep, refer to the following child pages:
- **[Getting Started & Development Workflow](Getting-Started-and-Development-Workflow)**: Installation instructions, local development commands (`npm run dev`, `npm run test`, `npm run desktop:start`), proxy configuration, and linting rules.
- **[System Architecture](System-Architecture)**: Detailed breakdown of the multi-process model, Fastify app swapping (open vs. locked states), and end-to-end data flow references.

Sources: [README.md:36-56](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md#L36-L56), [docs/ARCHITECTURE.md:13-22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/ARCHITECTURE.md#L13-L22)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
