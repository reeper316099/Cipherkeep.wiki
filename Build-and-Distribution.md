# Build & Distribution

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.gitattributes)
- [.github/workflows/release.yml](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml)
- [apps/desktop/build/icon.png](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.png)
- [apps/desktop/build/icon.svg](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.svg)
- [apps/desktop/electron-builder.yml](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml)
- [apps/desktop/scripts/build.mjs](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs)
- [apps/desktop/tsconfig.json](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/tsconfig.json)
- [scripts/check-public-repo.mjs](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs)
- [scripts/check-public-repo.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.test.ts)

</details>



This page details the build, packaging, and distribution pipeline for Cipherkeep's desktop application (`apps/desktop`). It covers the compilation script (`build.mjs`), cross-platform packaging configuration (`electron-builder.yml`), asset and icon resources, and the automated GitHub Actions release workflow.

---

## 1. Build Orchestration and esbuild Compilation (`build.mjs`)

The desktop packaging process begins by compiling the Electron main process and preload script, and copying the built React frontend assets into the desktop package layout. This is orchestrated by `apps/desktop/scripts/build.mjs` [apps/desktop/scripts/build.mjs:1-40](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L1-L40).

Before building, the script validates that the web frontend has already been built by checking for the existence of `index.html` in the web distribution directory [apps/desktop/scripts/build.mjs:8-12](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L8-L12). It then clears any existing `dist/` and `web/` directories within `apps/desktop` [apps/desktop/scripts/build.mjs:13-14](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L13-L14).

Using `esbuild`, two main bundles are generated under Node 22 CommonJS format (`platform: 'node'`, `format: 'cjs'`, `target: 'node22'`) with bundling enabled (`bundle: true`) [apps/desktop/scripts/build.mjs:16-25](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L16-L25). `electron` is marked as external [apps/desktop/scripts/build.mjs:30,36](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L30):
1. **Main Process**: Compiles `src/main.ts` into `dist/main.cjs` [apps/desktop/scripts/build.mjs:26-31](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L26-L31).
2. **Preload Script**: Compiles `src/preload.ts` into `dist/preload.cjs` [apps/desktop/scripts/build.mjs:32-37](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L32-L37).

Finally, the compiled web assets from `../web/dist` are copied recursively into `apps/desktop/web` [apps/desktop/scripts/build.mjs:38-39](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L38-L39).

```mermaid
graph TD
    A["CheckWebDist"] -->|Exists| B["CleanDistDirs"]
    B --> C["BuildMainProcess"]
    B --> D["BuildPreloadScript"]
    C -->|esbuild src/main.ts| E["dist/main.cjs"]
    D -->|esbuild src/preload.ts| F["dist/preload.cjs"]
    B --> G["CopyWebAssets"]
    G -->|../web/dist| H["apps/desktop/web/"]
    
    classDef default stroke:#000,fill:#fff;
```
*Sources: [apps/desktop/scripts/build.mjs:1-40](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/scripts/build.mjs#L1-L40)*

---

## 2. Electron Builder Configuration & Targets (`electron-builder.yml`)

Once the build artifacts are prepared in `apps/desktop/dist/` and `apps/desktop/web/`, `electron-builder` packages the application into standalone binaries and installers. The configuration resides in `apps/desktop/electron-builder.yml` [apps/desktop/electron-builder.yml:1-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1-L45).

### Global Configuration
* **`appId`**: `dev.cipherkeep.app` [apps/desktop/electron-builder.yml:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1)
* **`productName`**: `Cipherkeep` [apps/desktop/electron-builder.yml:2](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L2)
* **`directories.output`**: `../../release` (places generated installers in the repository root `release/` directory) [apps/desktop/electron-builder.yml:4-5](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L4-L5)
* **`asar`**: Enabled (`true`) to archive application source code into an ASAR archive [apps/desktop/electron-builder.yml:11](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L11)

### Platform-Specific Targets

```mermaid
graph TD
    subgraph "electron-builder.yml Targets"
        HB["electron-builder"] --> MAC["macOS"]
        HB --> WIN["Windows"]
        HB --> LIN["Linux"]
        
        MAC --> T1["dmg (universal)"]
        WIN --> T2["nsis setup"]
        WIN --> T3["portable"]
        LIN --> T4["AppImage"]
        LIN --> T5["deb"]
        LIN --> T6["rpm"]
    end

    classDef default stroke:#000,fill:#fff;
```
*Sources: [apps/desktop/electron-builder.yml:1-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1-L45)*

* **macOS (`mac`)**: Builds universal DMG packages (`target: dmg`, `arch: universal`). Unsigned builds are supported by default (`identity: null`, `hardenedRuntime: false`) [apps/desktop/electron-builder.yml:15-24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L15-L24).
* **Windows (`win`)**: Produces standard NSIS installer setups (`nsis`) and standalone executables (`portable`) [apps/desktop/electron-builder.yml:25-34](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L25-L34).
* **Linux (`linux`)**: Builds `AppImage`, `deb`, and `rpm` packages with the executable name set to `cipherkeep` [apps/desktop/electron-builder.yml:35-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L35-L45).

Sources: [apps/desktop/electron-builder.yml:1-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1-L45)

---

## 3. Icons & Build Resources

Application icons and build resources are stored in `apps/desktop/build/`. 
* **`icon.svg`**: Vector graphic definition of the Cipherkeep application icon featuring a distinct gradient container and terminal chevron motif [apps/desktop/build/icon.svg:1-12](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.svg#L1-L12).
* **`icon.png`**: Rasterized multi-resolution icon asset utilized during packaging across operating systems.

```mermaid
graph TD
    subgraph "Build Resources"
        SVG["apps/desktop/build/icon.svg"] --> PNG["apps/desktop/build/icon.png"]
        PNG --> EB["electron-builder"]
        EB --> ICO["Platform Icons .ico/.icns/.png"]
    end

    classDef default stroke:#000,fill:#fff;
```
*Sources: [apps/desktop/build/icon.svg:1-12](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.svg#L1-L12), [apps/desktop/build/icon.png:1-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.png#L1-L15)*, [apps/desktop/electron-builder.yml:1-45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/electron-builder.yml#L1-L45)

Sources: [apps/desktop/build/icon.svg:1-12](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.svg#L1-L12), [apps/desktop/build/icon.png:1-15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/build/icon.png#L1-L15)

---

## 4. Release Automation Workflow (`release.yml`)

Automated distribution is managed via GitHub Actions when pushing a version tag matching `v*` (e.g., `v0.1.0`) [.github/workflows/release.yml:1-6](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L1-L6).

### Workflow Execution Steps
1. **Matrix Strategy**: Spawns jobs across `macos-latest`, `windows-latest`, and `ubuntu-latest` runners [.github/workflows/release.yml:14-18](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L14-L18).
2. **Environment Setup**: Installs Node.js (version 22) with npm caching enabled [.github/workflows/release.yml:21-24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L21-L24).
3. **Linux Packaging Dependencies**: Installs `rpm`, `fakeroot`, and `dpkg` when running on Linux [.github/workflows/release.yml:25-27](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L25-L27).
4. **Guards & Quality Checks**: Executes repository hygiene checks (`npm run guard`) and test suites (`npm test`) before packaging [.github/workflows/release.yml:28-30](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L28-L30).
5. **Compilation & Packaging**: Runs `npm run desktop:build` followed by `npx electron-builder --config electron-builder.yml --publish never` [.github/workflows/release.yml:31-34](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L31-L34).
6. **Artifact Upload**: Uploads generated installers (`.dmg`, `.exe`, `.AppImage`, `.deb`, `.rpm`) as workflow artifacts [.github/workflows/release.yml:35-44](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L35-L44).
7. **Draft Release Publication**: A final `publish` job downloads all matrix artifacts and publishes a draft GitHub release using `softprops/action-gh-release` [.github/workflows/release.yml:46-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L46-L59).

```mermaid
graph TD
    TAG["Push Tag v*"] --> GH["GitHub Actions Release Workflow"]
    GH --> MATRIX["Matrix Build (macOS, Windows, Linux)"]
    
    subgraph "Build Job"
        MATRIX --> CK["npm ci"]
        CK --> GUARD["npm run guard (check-public-repo.mjs)"]
        GUARD --> TEST["npm test (Vitest)"]
        TEST --> DB["npm run desktop:build (build.mjs)"]
        DB --> EB["npx electron-builder"]
        EB --> ART["Upload Installers Artifacts"]
    end
    
    ART --> PUB["Publish Job (action-gh-release)"]
    PUB --> DRAFT["Create Draft GitHub Release"]

    classDef default stroke:#000,fill:#fff;
```
*Sources: [.github/workflows/release.yml:1-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L1-L59), [scripts/check-public-repo.mjs:1-72](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/scripts/check-public-repo.mjs#L1-L72)*

Sources: [.github/workflows/release.yml:1-59](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/.github/workflows/release.yml#L1-L59)

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
