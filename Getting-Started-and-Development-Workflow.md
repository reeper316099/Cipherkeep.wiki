# Getting Started & Development Workflow

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.githooks/pre-commit](https://github.com/reeper316099/Cipherkeep/blob/main/.githooks/pre-commit)
- [.prettierignore](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierignore)
- [.prettierrc](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierrc)
- [LICENSE](https://github.com/reeper316099/Cipherkeep/blob/main/LICENSE)
- [apps/web/package.json](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts)
- [eslint.config.js](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js)
- [fixtures/synthetic/.gitkeep](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/synthetic/.gitkeep)
- [go/internal/jsonstore/backup.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/backup.go)
- [package-lock.json](https://github.com/reeper316099/Cipherkeep/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/Cipherkeep/blob/main/package.json)

</details>



## Purpose & Scope
This page outlines the prerequisites, monorepo workspace layout, core `npm` scripts, development server mechanics, Vite dev proxying to the Go backend ([go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server)), and static analysis configurations for Cipherkeep. It serves as the primary technical reference for setting up a local development environment and understanding the Go + Wails + React architecture.

Sources: [package.json:1-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L1-L33), [package-lock.json:1-14](https://github.com/reeper316099/Cipherkeep/blob/main/package-lock.json#L1-L14)

---

## Prerequisites & Monorepo Layout

Cipherkeep is structured as an npm workspaces monorepo combining a Go backend (`go/`), a Wails desktop shell ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app)), a shared TypeScript package ([packages/shared](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared)), and a React web frontend ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)).

Prerequisites:
- **Node.js**: `>=20` [package.json:7-9](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L7-L9)
- **Go**: Required for compiling [go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server) and the Wails backend.
- **Wails CLI**: Required for building and developing the desktop application via `app:dev` and `app:build`.

```mermaid
graph TD
    subgraph Go["go/ (Backend & Wails Shell)"]
        Server["go/cmd/ck-server"]
        WailsApp["go/app (Wails Desktop Shell)"]
    end

    subgraph Web["apps/web (React Frontend)"]
        Vite["Vite Dev Server"]
    end

    subgraph Shared["packages/shared"]
        SharedPkg["@cipherkeep/shared schemas & types"]
    end

    Vite -->|"/api/* proxy"| Server
    WailsApp -->|Embedded UI & IPC bindings| Server
    Web --> SharedPkg
```
*Figure 1.1.1: Monorepo Package Dependencies and Architecture Topology.*

Sources: [package.json:10-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L10-L33), [package-lock.json:1-14](https://github.com/reeper316099/Cipherkeep/blob/main/package-lock.json#L1-L14)

| Directory | Purpose | Code Entity / Runtimes |
| :--- | :--- | :--- |
| `go/` | Go backend, storage engine (`jsonstore`), search, API handlers, and CLI ([go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server)) | [go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server) |
| [go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app) | Wails desktop application shell, main window bindings, and IPC | [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go), [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go) |
| [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web) | React frontend application shell, routing, components, and API client | `@cipherkeep/web` [apps/web/src/lib/api.ts:1-26](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L26) |
| [packages/shared](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared) | Core TypeScript schemas, constants, sanitation, and study helpers | `@cipherkeep/shared` |
| `scripts/` | Repository guards, packaging scripts, and smoke tests | [scripts/check-public-repo.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/check-public-repo.mjs) |

Sources: [package.json:10-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L10-L33), [apps/web/src/lib/api.ts:1-26](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L26)

---

## Installation & Setup

To clone and initialize the monorepo workspace:

```bash
git clone https://github.com/reeper316099/Cipherkeep.git
cd Cipherkeep
npm install
```

The installation step links workspace packages via npm workspaces [package.json:10-13](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L10-L13).

Sources: [package.json:1-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L1-L33)

---

## Development Scripts & Lifecycle Workflow

All development tasks and lifecycle actions are orchestrated through npm scripts in [package.json](https://github.com/reeper316099/Cipherkeep/blob/main/package.json):

| Script | Command | Description |
| :--- | :--- | :--- |
| `npm run dev` | `concurrently ...` | Boots Go backend [go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server) on port `5174` (`.dev-data/`) and Vite dev server for [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web) |
| `npm run dev:api` | `go run ./cmd/ck-server ...` | Runs the Go backend server standalone with dev token |
| `npm run dev:web` | `npm run dev --workspace @cipherkeep/web` | Runs the Vite frontend development server |
| `npm test` | `vitest run` | Executes unit and contract test suites using Vitest |
| `npm run typecheck` | `tsc -p ...` | Validates TypeScript types across root and web configs |
| `npm run lint` | `eslint .` | Runs ESLint static analysis across the monorepo |
| `npm run format` | `prettier --write .` | Formats all files with Prettier |
| `npm run app:dev` | `cd go/app && wails dev` | Launches the Wails desktop development environment |
| `npm run app:build` | `cd go/app && wails build` | Compiles the standalone Wails desktop application binary |
| `npm run app:package` | `node scripts/package-app.mjs` | Packages the desktop build for distribution |
| `npm run app:smoke` | `node scripts/smoke-app.mjs` | Runs headless binary validation checks |
| `npm run e2e` | `playwright test` | Executes end-to-end browser and API tests |
| `npm run guard` | `node scripts/check-public-repo.mjs` | Scans repository or staged files for accidental secrets |

Sources: [package.json:14-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L14-L33)

---

## Development Server, Vite Proxy & API Architecture

During local web development via `npm run dev` [package.json:24-26](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L24-L26), the Vite frontend development server proxies `/api` requests to the Go backend running via [go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server) on `http://localhost:5174`, injecting the development bearer token (`dev-token`).

```mermaid
graph TD
    subgraph Browser["Browser / Vite Dev Server (apps/web)"]
        ApiTs["api.ts api<T>() fetch wrapper"]
    end

    subgraph GoServer["Go Backend (go/cmd/ck-server)"]
        HttpServer["http.go / routes.go /api/v1"]
        JsonStore["jsonstore storage engine"]
    end

    ApiTs -->|"/api/v1/* with Authorization: Bearer dev-token"| HttpServer
    HttpServer --> JsonStore
```
*Figure 1.1.2: Development Server Proxy and API Request Data Flow.*

Sources: [package.json:24-26](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L24-L26), [apps/web/src/lib/api.ts:44-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L44-L88)

In [apps/web/src/lib/api.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts), the client checks `window.cipherkeep` for native Wails bindings or falls back to the Vite proxy `/api/v1` endpoint with bearer token headers:

```typescript
function base(): { url: string; headers: Record<string, string> } {
  const b = window.cipherkeep;
  return b
    ? {
        url: `${b.apiBase}/api/v1`,
        headers: b.token ? { authorization: `Bearer ${b.token}` } : {},
      }
    : { url: '/api/v1', headers: {} };
}
```

Sources: [apps/web/src/lib/api.ts:44-52](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L44-L52)

In packaged desktop builds ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app)), Wails embeds the compiled React frontend assets ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web) built for Wails) and routes API requests in-process or via loopback handlers with runtime authentication bindings [package.json:27-29](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L27-L29) [apps/web/package.json:9](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json#L9).

Sources: [package.json:27-29](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L27-L29), [apps/web/package.json:9](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/package.json#L9)

---

## Linting, Formatting & Repository Guards

Code quality and security guards are enforced through ESLint ([eslint.config.js](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js)), Prettier ([.prettierrc](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierrc)), and pre-commit hooks ([.githooks/pre-commit](https://github.com/reeper316099/Cipherkeep/blob/main/.githooks/pre-commit)).

### ESLint Configuration
ESLint utilizes `@eslint/js` and `typescript-eslint`, ignoring build artifacts, test output, and generated Wails directories [eslint.config.js:1-18](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js#L1-L18). Browser globals and React hooks are applied to `apps/web/**/*.ts` [eslint.config.js:23-27](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js#L23-L27). Unused variables starting with an underscore are ignored [eslint.config.js:30](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js#L30):

```javascript
export default tseslint.config(
  {
    ignores: [
      '**/dist/**',
      '**/node_modules/**',
      'private-fixtures/**',
      'coverage/**',
      'go/app/build/**', // generated by the Wails CLI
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

Sources: [eslint.config.js:1-33](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js#L1-L33)

### Prettier Configuration
Formatting rules enforce single quotes, trailing commas, and a print width of 100 characters [.prettierrc:1](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierrc#L1):
```json
{ "singleQuote": true, "trailingComma": "all", "printWidth": 100 }
```

Sources: [.prettierrc:1](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierrc#L1)

### Repository Security Guards
A pre-commit git hook runs the public repository check script to prevent committing sensitive test fixtures or accidental secrets [.githooks/pre-commit:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/.githooks/pre-commit#L1-L3) [package.json:21](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L21):
```sh
#!/bin/sh
node scripts/check-public-repo.mjs --staged
```

Sources: [.githooks/pre-commit:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/.githooks/pre-commit#L1-L3), [package.json:21](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L21)

---
Sources: [package.json:1-33](https://github.com/reeper316099/Cipherkeep/blob/main/package.json#L1-L33), [apps/web/src/lib/api.ts:1-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L88), [eslint.config.js:1-33](https://github.com/reeper316099/Cipherkeep/blob/main/eslint.config.js#L1-L33), [.prettierrc:1](https://github.com/reeper316099/Cipherkeep/blob/main/.prettierrc#L1), [.githooks/pre-commit:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/.githooks/pre-commit#L1-L3)

---
