# Desktop App & Packaging

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/desktop/package.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/package.json)
- [docs/PACKAGING.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PACKAGING.md)

</details>



## Purpose and Scope

This section provides a high-level overview of the Cipherkeep desktop application architecture, wrapping the local-first backend and frontend into a secure Electron shell [docs/PACKAGING.md:1-19] and defining the packaging and distribution pipeline [docs/PACKAGING.md:1-15]. 

Cipherkeep runs entirely offline as a desktop application across major operating systems by embedding a local Fastify server inside the Electron main process, communicating over a secure localhost loopback with a sandboxed renderer process [docs/PACKAGING.md:16-19].

For deep technical details, see the child pages:
- [Electron Main, Preload & Security](Electron-Main-Preload-and-Security) — Main process bootstrap, window management, IPC bridges, and security hardening [docs/PACKAGING.md:16-19].
- [Build & Distribution](Build-and-Distribution) — Bundling scripts, `electron-builder` configuration, and CI release workflows [docs/PACKAGING.md:6-14].

Sources: [apps/desktop/package.json:1-24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/package.json#L1-L24), [docs/PACKAGING.md:1-38](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PACKAGING.md#L1-L38)

---

## Desktop Shell & Process Architecture

The desktop wrapper initializes by starting the `@cipherkeep/server` API instance locally on an ephemeral port with a random per-launch bearer token [docs/PACKAGING.md:18]. The Electron `BrowserWindow` loads the built web UI from this secure local origin [docs/PACKAGING.md:18]. Communication between the sandboxed renderer and the main process is strictly restricted through a preload bridge and strict security policies [docs/PACKAGING.md:18].

```mermaid
graph TD
  DesktopMain["apps/desktop/src/main.ts"] --> FastifyServer["@cipherkeep/server"]
  DesktopMain --> BrowserWindow["BrowserWindow"]
  BrowserWindow --> PreloadScript["apps/desktop/src/preload.ts"]
  PreloadScript --> WebFrontend["apps/web"]
  
  subclassDef default stroke:#333,fill:#fff;
```
*Figure 1: High-level process architecture of the Cipherkeep desktop application shell.*

Sources: [docs/PACKAGING.md:16-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PACKAGING.md#L16-L19)

---

## Distribution Pipeline & Targets

The distribution pipeline compiles the web UI, bundles the Electron main and preload scripts, and packages the result into OS-specific installers using `electron-builder` [docs/PACKAGING.md:6-18]. 

```mermaid
graph TD
  BuildScript["apps/desktop/scripts/build.mjs"] --> ElectronBuilderConfig["electron-builder.yml"]
  ElectronBuilderConfig --> TargetOS["NSIS / DMG / AppImage"]
  TargetOS --> ReleaseCI[".github/workflows/release.yml"]
  
  subclassDef default stroke:#333,fill:#fff;
```
*Figure 2: Packaging and release pipeline mapping build scripts to distribution targets.*

Supported targets include Windows (NSIS and portable `.exe`), macOS (universal `.dmg` supporting arm64 and x86_64), and Linux (AppImage, `.deb`, and `.rpm`) [docs/PACKAGING.md:14]. Automated workflows handle continuous integration testing and draft releases upon tagging [docs/PACKAGING.md:14].

Sources: [apps/desktop/package.json:15-19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/package.json#L15-L19), [docs/PACKAGING.md:1-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/PACKAGING.md#L1-L15)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
