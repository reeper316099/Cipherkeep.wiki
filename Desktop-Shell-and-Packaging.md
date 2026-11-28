# Desktop Shell & Packaging

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/reeper316099/Cipherkeep/blob/main/.gitignore)
- [docs/PACKAGING.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/build/linux/cipherkeep.desktop](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop)
- [go/app/build/linux/nfpm.yaml](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)

</details>



## Purpose and Scope

This section provides a high-level overview of the Cipherkeep desktop shell ([go/app](https://github.com/reeper316099/Cipherkeep/blob/main/go/app)) and the cross-platform distribution pipeline [docs/PACKAGING.md:1-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L1-L22). Cipherkeep runs as a single-process Wails application, embedding the Go backend and the React UI inside a native window without a separate network port [go/app/main.go:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L3), [docs/PACKAGING.md:23-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L23-L30).

For deep technical details, see the child pages:
- [Wails Shell, Bindings & Security](Wails-Shell-Bindings-and-Security) — Window bootstrap, single-instance lock, asset server and error page, Go bindings (`Boot`, `OpenExternal`, `RevealInFolder`, `PickFolder`, `SetDataFolder`), CSP hardening, and dev entrypoints [go/app/main.go:1-140](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L140), [go/app/app.go:1-241](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L1-L241).
- [Build & Distribution](Build-and-Distribution) — Packaging scripts ([scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs)), `wails.json`, build assets, distribution targets (`dmg`, `NSIS`, `deb`, `rpm`), signing notes, and data folder layout [docs/PACKAGING.md:1-66](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L1-L66), [go/app/build/linux/nfpm.yaml:1-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L28).

Sources: [docs/PACKAGING.md:1-22](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L1-L22), [go/app/main.go:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L3)

---

## Wails Shell & In-Process Architecture

Cipherkeep uses a single-process Wails architecture [go/app/main.go:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L3), [docs/PACKAGING.md:23-25](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L23-L25). The React frontend communicates with the Go backend via in-process HTTP requests (`/api/v1/...`) handled directly by `api.Server` through the Wails asset server, avoiding any open network ports [go/app/main.go:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L3), [go/app/main.go:75-91](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L75-L91). System interactions (like file selection, revealing paths, and managing the data directory) are exposed to the UI via secure Wails bindings in `App` [go/app/app.go:150-241](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L150-L241).

```mermaid
graph TD
  MainEntry["go/app/main.go"] --> AppShell["go/app/app.go"]
  AppShell --> WailsRuntime["wails.Run"]
  WailsRuntime --> AssetServer["assetserver.Options"]
  AssetServer --> GoApiServer["api.Server"]
  GoApiServer --> ReactFrontend["apps/web"]
  
  classDef default stroke:#333,fill:#fff;
```
*Figure 1: Single-process Wails shell and in-process API integration.*

For details on window bootstrap, single-instance locks, security policies, and specific Go bindings, see [Wails Shell, Bindings & Security](Wails-Shell-Bindings-and-Security).

Sources: [go/app/main.go:1-92](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1-L92), [go/app/app.go:1-241](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L1-L241), [docs/PACKAGING.md:23-30](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L23-L30)

---

## Distribution Pipeline & Targets

The cross-platform packaging pipeline builds the web assets, compiles the Go binary, and bundles installers for macOS, Windows, and Linux [docs/PACKAGING.md:3-17](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L3-L17). Targets include macOS universal `.dmg` images, Windows NSIS installers and portable executables, and Linux `.deb`/`.rpm` packages via `nfpm` [docs/PACKAGING.md:15](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L15), [go/app/build/linux/nfpm.yaml:1-28](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L28).

```mermaid
graph TD
  PackageScript["scripts/package-app.mjs"] --> WailsConfig["wails.json"]
  WailsConfig --> BuildBin["go/app/build/bin/Cipherkeep"]
  BuildBin --> NfpmConfig["go/app/build/linux/nfpm.yaml"]
  NfpmConfig --> ReleaseTargets["DMG / NSIS / DEB / RPM"]
  
  classDef default stroke:#333,fill:#fff;
```
*Figure 2: Distribution and packaging pipeline mapping build scripts to native installers.*

For details on build scripts, platform-specific packaging configurations, signing, notarisation, and data folder directory structures, see [Build & Distribution](Build-and-Distribution).

Sources: [docs/PACKAGING.md:1-65](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L1-L65), [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27)

---
