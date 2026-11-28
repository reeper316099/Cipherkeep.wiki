# Test Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Cipherkeep/blob/main/README.md)
- [docs/go-migration/phase-7-parity-and-cutover.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md)
- [e2e/a11y.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts)
- [go/internal/api/api_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go)
- [vitest.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts)

</details>



The test infrastructure of Cipherkeep encompasses a multi-project [Vitest](https://vitest.dev/) workspace covering backend/script utilities, API contract tests against the Go backend, React component tests in a `jsdom` environment, Go unit tests executed with race detection (`go test -race`), and historical parity/compat fixtures proving compatibility with earlier Node-era releases [README.md:63-64](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L63-L64), [vitest.config.ts:1-38](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L1-L38).

---

## Vitest Multi-Project Configuration

The root configuration file [vitest.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts) defines a multi-project Vitest workspace splitting the test suite into three distinct environments:

1. **`node` project**: Executes backend package tests and script checks (`packages/*/test/**/*.test.ts`, `scripts/**/*.test.ts`) within a Node.js environment with a extended test timeout of `30,000` ms [vitest.config.ts:6-14](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L6-L14).
2. **`contract` project**: Runs API contract, vault, and UI-serving tests (`tests/contract/**/*.test.ts`) against a live Go test server bootstrapped via global setup ([tests/contract/setup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/tests/contract/setup.ts)) with a `60,000` ms timeout [vitest.config.ts:16-25](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L16-L25).
3. **`web` project**: Runs React frontend unit tests (`apps/web/test/**/*.test.{ts,tsx}`) inside `jsdom` using `@vitejs/plugin-react` and setup files [vitest.config.ts:26-36](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L26-L36).

```mermaid
graph TD
    RootConfig["vitest.config.ts"] --> NodeProject["node Project: environment: 'node'"]
    RootConfig --> ContractProject["contract Project: environment: 'node' + globalSetup"]
    RootConfig --> WebProject["web Project: environment: 'jsdom' + @vitejs/plugin-react"]
    NodeProject --> PackageTests["packages/*/test/**/*.test.ts"]
    NodeProject --> ScriptTests["scripts/**/*.test.ts"]
    ContractProject --> ContractTests["tests/contract/**/*.test.ts"]
    WebProject --> WebTests["apps/web/test/**/*.test.{ts,tsx}"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [vitest.config.ts:1-38](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L1-L38)*

---

## Contract Test Harness & Go Server Integration

The API contract test suite (`tests/contract/**/*.test.ts`) validates the HTTP interface, authentication guarantees, vault operations, and static asset serving against the running Go server [vitest.config.ts:16-25](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L16-L25). 

Key behaviors verified by the contract harness include:
* **Bearer Token & Loopback Validation**: Asserts that requests lacking tokens or originating from non-loopback hosts are rejected with appropriate HTTP status codes (`401 Unauthorized`, `403 Forbidden`) [go/internal/api/api_test.go:110-129](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L110-L129).
* **Unified Error Responses**: Verifies that malformed requests, unknown routes, or method mismatches return structured JSON errors with request IDs and error codes [go/internal/api/api_test.go:141-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L141-L156).
* **Vault & Encryption Semantics**: Exercises passphrase verification, scrypt key derivation parameters, recovery key mechanisms, and locked state handling [README.md:65](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L65).

```mermaid
graph TD
    ContractTests["tests/contract/**/*.test.ts"] -->|Spawns / Drives| GoServer["go/cmd/ck-server / internal/api"]
    GoServer -->|Validates| AuthMiddleware["Loopback & Bearer Token Guard"]
    GoServer -->|Invokes| ApiRouter["api.New / http.Handler"]
    ApiRouter -->|Executes| VaultRoute["api/vault.go / Encryption Engine"]
    ApiRouter -->|Executes| DataRepo["jsonstore / NoteRepo / SearchIndex"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [README.md:63-65](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L63-L65), [go/internal/api/api_test.go:1-139](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L1-L139), [vitest.config.ts:16-25](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L16-L25)*

---

## Go Backend Unit Tests & Race Detection

Backend unit tests in Go (`go test ./...`) complement the contract tests by validating low-level storage mechanics, cryptographic codecs, search indexing, and in-process handler invocation without network ports [README.md:64](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L64), [go/internal/api/api_test.go:26-29](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L26-L29).

### In-Process Handler and Race Testing
* **In-Process Handler (`TestInProcessHandlerNeedsNoPortNoTokenAndAnyHost`)**: Validates that the desktop shell can invoke the HTTP handler directly without opening a TCP socket or requiring launch tokens, preventing external socket exposure [go/internal/api/api_test.go:87-108](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L87-L108).
* **Race Condition Detection**: The Go test suite is executed with race detection enabled (`go test -race ./...`) to catch concurrency violations across background file watchers, repository sharding mutexes, and event pub/sub systems [README.md:64](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L64).

```mermaid
graph TD
    GoTestCommand["go test -race ./..."] --> InternalApiPkg["go/internal/api (api_test.go)"]
    InternalApiPkg -->|Tests| InProcHandler["TestInProcessHandlerNeedsNoPortNoTokenAndAnyHost"]
    InternalApiPkg -->|Tests| LoopbackGuard["TestLoopbackModeRequiresTheTokenAndALoopbackHost"]
    InternalApiPkg -->|Tests| ErrorValidation["TestUnknownRoutesAndWrongMethodsGetTheJSON404"]
    InternalApiPkg -->|Tests| EncryptionGuard["plaintextOffenders / Encrypted Vault Checks"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [README.md:64](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L64), [go/internal/api/api_test.go:87-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/api_test.go#L87-L156)*

---

## Web Component & UI Unit Testing

Web component tests (`apps/web/test/**/*.test.{ts,tsx}`) run inside `jsdom` using `@testing-library/react`. They validate user interfaces, state management, search query bars, theme switching, and vault unlock workflows [vitest.config.ts:26-36](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L26-L36). Accessibility audits are further driven via automated `axe-core` checks across all app routes in both dark and light themes [e2e/a11y.spec.ts:30-102](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L30-L102).

*Sources: [e2e/a11y.spec.ts:30-102](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/a11y.spec.ts#L30-L102), [vitest.config.ts:26-36](https://github.com/reeper316099/Cipherkeep/blob/main/vitest.config.ts#L26-L36)*

---

## Parity & Compatibility Fixtures

To ensure absolute fidelity and regression-free migration from historical Node-era releases to the Go backend, Cipherkeep relies on dedicated test fixtures:
* **[fixtures/compat](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat)**: Stores libraries and expected outputs generated by the legacy Node application (including starter packs, Notion imports, nested markdown structures, attachments, and encrypted vaults) [README.md:84](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L84), [docs/go-migration/phase-7-parity-and-cutover.md:13-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L13-L19). The Go test suite verifies that opening these libraries produces identical read results, byte-for-byte attachment recovery, and valid decryption [docs/go-migration/phase-7-parity-and-cutover.md:13-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L13-L19).
* **[fixtures/synthetic](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/synthetic)**: Provides synthetic Notion-style exports used across contract and end-to-end import pipeline tests [README.md:83](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L83).

```mermaid
graph TD
    CompatFixtures["fixtures/compat (Node-Era Libraries)"] -->|Loaded by| GoTestRunner["go test ./... (jsonstore / vault)"]
    GoTestRunner -->|Asserts Identical Output| ParityVerification["Phase 7 Parity Checks"]
    SyntheticFixtures["fixtures/synthetic (Fake Notion Export)"] -->|Tested by| ImporterPipeline["go/internal/importer & Contract Tests"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [README.md:83-84](https://github.com/reeper316099/Cipherkeep/blob/main/README.md#L83-L84), [docs/go-migration/phase-7-parity-and-cutover.md:13-19](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-7-parity-and-cutover.md#L13-L19)*

---
