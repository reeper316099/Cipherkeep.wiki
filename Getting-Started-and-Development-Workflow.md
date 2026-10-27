# Getting Started & Development Workflow

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.githooks/pre-commit](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.githooks/pre-commit)
- [.prettierrc](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.prettierrc)
- [LICENSE](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/LICENSE)
- [README.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/README.md)
- [eslint.config.js](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/eslint.config.js)
- [fixtures/synthetic/.gitkeep](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/fixtures/synthetic/.gitkeep)
- [package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/package.json)
- [packages/server/src/index.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/index.ts)

</details>



## Purpose & Scope
This page details the installation procedures, monorepo workspace layout, core `npm` scripts, development server mechanics, API proxy architecture, and static analysis configurations for Cipherkeep. It serves as the primary technical reference for setting up a local development environment and understanding the build and test lifecycle.

Sources: `README.md:1-94`, `package.json:1-49`

---

## Monorepo Workspaces & Package Layout

Cipherkeep is structured as a npm-workspaces monorepo containing reusable storage packages, an API server, a web frontend, and an Electron desktop shell. 

```mermaid
graph TD
    sub5[""apps/desktop""]
    sub4[""apps/web""]
    sub3[""packages/server""]
    sub2[""packages/jsonstore""]
    sub1[""packages/shared""]

    sub3 --> sub2
    sub3 --> sub1
    sub4 --> sub1
    sub5 --> sub3
    sub5 --> sub4
```
*Figure 1.1.1: Monorepo Package Dependencies and Workspace Topology.*

Sources: `README.md:61-74`, `package.json:10-13`

The repository maps packages and runtimes to specific directories:

| Path | Purpose | Code Entity / Package |
| :--- | :--- | :--- |
| `packages/shared` | Core schemas, study engine math, Notion parsing routines | `@cipherkeep/shared` |
| `packages/jsonstore` | Standalone JSON storage engine (atomic writes, keyed mutexes, codecs) | `@cipherkeep/jsonstore` |
| `packages/server` | Fastify API, search index, importers/exporters, vault encryption | `@cipherkeep/server` |
| `apps/web` | React frontend application shell and feature components | `@cipherkeep/web` |
| `apps/desktop` | Electron main process, preload bridge, and security policies | `@cipherkeep/desktop` |
| `starter-pack/` | MIT-licensed default cybersecurity notes and command datasets | N/A |

Sources: `README.md:61-74`, `package.json:10-13`

---

## Installation & Prerequisites

Cipherkeep requires Node.js version 20 or higher (`package.json:7-9`). To initialize the local development environment:

```bash
git clone https://github.com/reeper316099/Cipherkeep.git
cd Cipherkeep
npm install
```

The installation step resolves workspace dependencies across `packages/*` and `apps/*` via npm workspaces (`package.json:10-13`).

Sources: `README.md:36-48`, `package.json:7-13`

---

## Development Scripts & Lifecycle Workflow

All project tasks are orchestrated via npm scripts defined in `package.json`. The following table outlines available commands and their operational parameters:

| Script | Command | Description |
| :--- | :--- | :--- |
| `npm run dev` | `concurrently ...` | Boots Fastify API server on `:5174` (`.dev-data/`) and Vite web dev server on `:5173` |
| `npm test` | `vitest run` | Executes unit and integration test suites using Vitest |
| `npm run test:watch` | `vitest` | Runs Vitest in interactive watch mode |
| `npm run typecheck` | `tsc -p ...` | Validates TypeScript types across root, web, and desktop configurations |
| `npm run lint` | `eslint .` | Runs ESLint analysis across the codebase |
| `npm run format` | `prettier --write .` | Formats all source files with Prettier |
| `npm run bench` | `tsx scripts/bench.ts` | Executes performance benchmarks (tested with 10k notes, 5k commands) |
| `npm run desktop:start` | `desktop:build && start` | Compiles web assets and launches the Electron desktop shell |
| `npm run e2e` | `desktop:build && playwright test`| Builds the desktop bundle and executes Playwright E2E specs |
| `npm run guard` | `node scripts/check-public-repo.mjs` | Scans staged or repository files for accidental secrets/private exports |

Sources: `package.json:14-33`, `README.md:45-56`

---

## Development Server, API Proxy & Security Tokens

During local web development (`npm run dev`), the Vite frontend server proxies `/api` routes to the Fastify backend running at `http://localhost:5174`, appending a shared development bearer token (`CIPHERKEEP_TOKEN=dev-token`) (`package.json:25-27`).

```mermaid
graph TD
    subgraph Client[""apps/web""]
        Browser[""Browser Vite Server localhost:5173""]
    end

    subgraph Server[""packages/server""]
        FastifyAPI[""startServer() on port 5174""]
        ContextInit[""createContext()""]
        JsonStore[""JsonStore / InstanceLock""]
    end

    Browser -->|"/api/* with Bearer Token"| FastifyAPI
    FastifyAPI --> ContextInit
    ContextInit --> JsonStore
```
*Figure 1.1.2: Development Proxy and Server Bootstrap Data Flow.*

Sources: `README.md:58-60`, `packages/server/src/index.ts:38-70`, `package.json:25-27`

In `packages/server/src/index.ts`, `startServer()` initializes the Fastify application instance, generates an ephemeral or configured cryptographic bearer token, acquires an instance lock via `acquireInstanceLock(dataDir)`, and instantiates the `Vault` and `Context` handlers:

```typescript
export async function startServer(opts: {
  dataDir: string;
  token?: string;
  port?: number;
  watch?: boolean;
  logger?: boolean;
  staticDir?: string;
  kdf?: KdfParams;
  notionFetch?: FetchFn;
}): Promise<RunningServer> {
  const token = opts.token ?? randomBytes(32).toString('base64url');
  const dataDir = path.resolve(opts.dataDir);
  await fs.mkdir(dataDir, { recursive: true });
  const lock: InstanceLock = await acquireInstanceLock(dataDir);
  const vault = new Vault(dataDir, opts.kdf);
  // ...
}
```

Sources: `packages/server/src/index.ts:38-65`

In packaged desktop builds (`apps/desktop`), the Electron main process spawns the server internally, passing a randomized per-launch authentication token and dynamic port allocation over the Electron IPC preload bridge (`README.md:58-60`).

Sources: `README.md:58-60`, `packages/server/src/index.ts:38-70`

---

## Linting, Formatting & Repository Guards

Code quality and style consistency are enforced via ESLint (`eslint.config.js`), Prettier (`.prettierrc`), and custom repository guards (`scripts/check-public-repo.mjs`).

### ESLint Configuration
ESLint is configured using `@eslint/js` and `typescript-eslint`, with specific browser globals and React hooks enabled for `apps/web/**/*.ts` (`eslint.config.js:1-33`). Unused variables starting with an underscore are ignored (`eslint.config.js:30`):

```javascript
export default tseslint.config(
  {
    ignores: [
      '**/dist/**',
      '**/node_modules/**',
      'private-fixtures/**',
      'coverage/**',
      'apps/desktop/web/**',
      'release/**',
      'playwright-report/**',
      'test-results/**',
    ],
  },
  js.configs.recommended,
  ...tseslint.configs.recommended,
  { languageOptions: { globals: globals.node } },
  {
    files: ['apps/web/**/*.{ts,tsx}'],
    languageOptions: { globals: { ...globals.browser } },
    plugins: { 'react-hooks': reactHooks },
    rules: reactHooks.configs.recommended.rules,
  },
  {
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    },
  },
);
```
Sources: `eslint.config.js:1-33`

### Prettier Configuration
Formatting rules enforce single quotes, trailing commas, and a print width of 100 characters (`.prettierrc:1`):
```json
{ "singleQuote": true, "trailingComma": "all", "printWidth": 100 }
```
Sources: `.prettierrc:1`

### Repository Security Guards
To prevent accidental commits of personal data, API keys, or private notes outside authorized fixtures, a pre-commit git hook runs the public repo check script (`.githooks/pre-commit:1-3`):
```sh
#!/bin/sh
node scripts/check-public-repo.mjs --staged
```
Sources: `.githooks/pre-commit:1-3`, `README.md:85-89`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
