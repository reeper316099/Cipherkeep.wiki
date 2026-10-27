# Test Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/test/vault.test.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/test/vault.test.tsx)
- [packages/jsonstore/test/store.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts)
- [packages/server/test/api.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts)
- [packages/server/test/persistence.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts)
- [packages/server/test/study.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/study.test.ts)
- [packages/shared/test/study.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/test/study.test.ts)
- [vitest.config.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts)

</details>



The test infrastructure of Cipherkeep relies on [Vitest](https://vitest.dev/) configured as a monorepo workspace supporting both Node.js backend tests and DOM-based web frontend tests. It features an isolated server test harness for Fastify backend integration, file-system persistence and live-reload test cases, and React component tests using [Testing Library](https://testing-library.com/).

---

## Vitest Multi-Project Configuration

The root configuration file [vitest.config.ts:1-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L1-L32) defines a multi-project Vitest workspace splitting the test suite into two primary environments:

1. **`node` project**: Runs backend, script, and desktop tests (`packages/*/test/**/*.test.ts`, `scripts/**/*.test.ts`, `apps/desktop/test/**/*.test.ts`) in a Node.js environment with a `testTimeout` of `30,000` ms to accommodate slower CI runners [vitest.config.ts:6-18](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L6-L18).
2. **`web` project**: Runs React web application tests (`apps/web/test/**/*.test.{ts,tsx}`) using the `jsdom` environment, incorporating `@vitejs/plugin-react` and global setup files [vitest.config.ts:20-29](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L20-L29).

```mermaid
graph TD
    RootConfig["vitest.config.ts"] --> NodeProject["Node Project: environment: 'node'"]
    RootConfig --> WebProject["Web Project: environment: 'jsdom'"]
    NodeProject --> ServerTests["packages/server/test/**/*.test.ts"]
    NodeProject --> JsonStoreTests["packages/jsonstore/test/**/*.test.ts"]
    NodeProject --> SharedTests["packages/shared/test/**/*.test.ts"]
    WebProject --> WebTests["apps/web/test/**/*.test.{ts,tsx}"]
    WebProject --> SetupFile["apps/web/test/setup.ts"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [vitest.config.ts:1-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L1-L32)*

---

## Server Test Harness & API Integration Testing

Backend integration tests use a test harness exported by `packages/server/test/helpers.ts` (leveraged in [packages/server/test/api.test.ts:6-12](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L6-L12) and [packages/server/test/persistence.test.ts:6-6](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L6-L6)). The harness bootstraps an ephemeral Fastify server instance bound to a temporary directory, creating a distinct data directory for each test suite to ensure complete isolation.

The API test suite validates:
* **Authentication Guards**: Rejects requests lacking bearer tokens or supplying invalid ones across all entity routes [packages/server/test/api.test.ts:14-33](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L14-L33).
* **Host Header Validation**: Rejects non-loopback `Host` header values (e.g., `evil.example`) with `403 Forbidden` status [packages/server/test/api.test.ts:35-54](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L35-L54).
* **Unified Error Payloads**: Asserts standard error response structures containing error codes, request IDs, and validation details [packages/server/test/api.test.ts:63-76](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L63-L76).
* **CRUD Operations**: Exercises full lifecycle operations (create, read, list, patch, delete, bulk update/delete) across collections defined in `COLLECTIONS` [packages/server/test/api.test.ts:78-127](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L78-L127).

```mermaid
graph TD
    TestFile["api.test.ts / persistence.test.ts"] -->|Calls| Harness["harness(autoWatch, tmpDir)"]
    Harness -->|Boots| FastifyServer["Fastify Server Instance"]
    Harness -->|Creates| TmpDataDir["Temp Data Directory (os.tmpdir)"]
    FastifyServer -->|Validates| AuthMiddleware["Auth & Host Guards"]
    FastifyServer -->|Executes| Repositories["NoteRepo / JsonRepo / SearchIndex"]
    Repositories -->|Persists via| JsonStore["JsonStore / JsonFile"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [packages/server/test/persistence.test.ts:1-68](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L1-L68), [packages/server/test/api.test.ts:1-127](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L1-L127)*

---

## Persistence and Live-Reload Tests

The persistence test suite (`packages/server/test/persistence.test.ts`) verifies durability across restarts, single-instance lock enforcement, and real-time live-reload capabilities when JSON shards or Markdown notes are edited externally on disk.

### Key Behaviors Tested
* **Restart Survival & Locking**: Asserts that opening a second harness instance on an active data directory rejects with `{ code: 'LOCKED' }`, and subsequent restarts successfully recover stored records [packages/server/test/persistence.test.ts:18-33](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L18-L33).
* **JSON Shard Live Reload**: Writes changes directly to shard files (e.g., `data/commands/file-system.json`), awaits the event bus `reload` event (`h.s.ctx.bus.once('reload', ...)`), and confirms API updates and search index sync [packages/server/test/persistence.test.ts:35-47](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L35-L47).
* **Malformed Edit Protection**: Writes invalid JSON syntax to shard files, asserts an `invalid` event is emitted with line number metadata, and verifies that the in-memory store retains the last valid state without corruption [packages/server/test/persistence.test.ts:49-53](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L49-L53).
* **Markdown Note Watcher**: Modifies `.md` note files on disk and asserts that the `NoteRepo` fires an `upsert` event updating the index [packages/server/test/persistence.test.ts:54-61](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L54-L61).

---

## Web Component and UI Unit Testing

Web component tests (`apps/web/test/**/*.test.{ts,tsx}`) run inside `jsdom` using `@testing-library/react` and `@testing-library/user-event`. They mock global fetch interactions to test user flows such as vault unlocking, recovery key workflows, and security settings management.

For example, `apps/web/test/vault.test.tsx` tests the `VaultGate` and `SecurityCard` components:
* Mocks `fetch` requests to `/vault/unlock` and `/vault/enable`.
* Simulates incorrect passphrases to verify inline error alerts and state clearing [apps/web/test/vault.test.tsx:13-43](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/test/vault.test.tsx#L13-L43).
* Verifies recovery key workflows and the explicit confirmation checkbox requirement before completing encryption enablement [apps/web/test/vault.test.tsx:74-110](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/test/vault.test.tsx#L74-L110).

---

## Storage Engine Tests (`@cipherkeep/jsonstore`)

Low-level storage guarantees are tested directly in `packages/jsonstore/test/store.test.ts`. These tests validate:
* **Concurrent Writers**: Serialized updates across 25 concurrent promises without temporary file leaks or corruption [packages/jsonstore/test/store.test.ts:33-46](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L33-L46).
* **Atomic Transactions**: Multi-file transaction rollbacks when subsequent writes throw validation errors [packages/jsonstore/test/store.test.ts:139-165](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L139-L165).
* **Quarantine & Backup Recovery**: Corrupting active JSON files triggers automatic quarantine (moving files to `.quarantine/`) and restoration of the most recent valid backup managed by `BackupManager` [packages/jsonstore/test/store.test.ts:82-100](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L82-L100).
* **Path Traversal Protection**: Rejects file operations attempting directory traversal (`../evil.json`) with `PATH_TRAVERSAL` error codes [packages/jsonstore/test/store.test.ts:167-172](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L167-L172).

Sources:
- [packages/jsonstore/test/store.test.ts:1-173](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/store.test.ts#L1-L173)
- [packages/server/test/persistence.test.ts:1-68](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/persistence.test.ts#L1-L68)
- [packages/server/test/api.test.ts:1-127](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/api.test.ts#L1-L127)
- [apps/web/test/vault.test.tsx:1-110](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/test/vault.test.tsx#L1-L110)
- [vitest.config.ts:1-32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/vitest.config.ts#L1-L32)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
