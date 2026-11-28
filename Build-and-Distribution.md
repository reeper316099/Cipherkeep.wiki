# Build & Distribution

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/reeper316099/Cipherkeep/blob/main/.gitignore)
- [docs/PACKAGING.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md)
- [go/app/build/appicon.png](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/appicon.png)
- [go/app/build/darwin/Info.plist](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/darwin/Info.plist)
- [go/app/build/linux/cipherkeep.desktop](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop)
- [go/app/build/linux/nfpm.yaml](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml)
- [scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs)

</details>



This page details the build, packaging, and cross-platform distribution pipeline for Cipherkeep's desktop application following the migration to Go and Wails. It covers the packaging orchestration script ([scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs)), Wails configuration, platform targets (macOS DMG, Windows NSIS/portable, Linux .deb/.rpm/.tar.gz), build assets, signing notes, and data folder storage locations.

---

## 1. Build Orchestration ([scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs))

The desktop packaging process is driven by [scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs), which compiles the Go backend and Wails shell, embeds the React UI assets, and generates standalone installers in `./release` [scripts/package-app.mjs:1-7](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L1-L7).

Before invoking the Wails build CLI, the script reads the target version from [package.json](https://github.com/reeper316099/Cipherkeep/blob/main/package.json) (or CLI arguments) and injects it into [go/app/wails.json](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/wails.json) so that platform metadata (such as macOS `Info.plist` and Windows file properties) reflects the correct release version [scripts/package-app.mjs:26-44](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L26-L44). After building, `wails.json` is restored to its original state [scripts/package-app.mjs:105-107](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L105-L107).

```mermaid
graph TD
    A["Node CLI: scripts/package-app.mjs"] -->|Read version| B["Update wails.json cfg.info.productVersion"]
    B --> C["Detect OS Platform"]
    C -->|darwin| D["wails build -platform darwin/universal"]
    C -->|win32| E["wails build -platform windows/amd64 -nsis"]
    C -->|linux| F["wails build -platform linux/amd64 -tags webkit2_41"]
    
    classDef default stroke:#000,fill:#fff;
```
*Sources: [scripts/package-app.mjs:26-82](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L26-L82)*

---

## 2. Cross-Platform Packaging Targets

Depending on the host operating system executing [scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs), different packaging toolchains and output artifact structures are generated:

```mermaid
graph TD
    subgraph "Code Entity Space: scripts/package-app.mjs"
        PA["package-app.mjs"] -->|process.platform === 'darwin'| MAC["Universal DMG Pipeline"]
        PA -->|process.platform === 'win32'| WIN["NSIS & Portable Pipeline"]
        PA -->|process.platform === 'linux'| LIN["nfpm & Tarball Pipeline"]
        
        MAC --> D1["hdiutil create -> .dmg"]
        WIN --> D2["Cipherkeep-amd64-installer.exe & Cipherkeep.exe"]
        LIN --> D3["nfpm package (.deb, .rpm) & tar"]
    end

    classDef default stroke:#000,fill:#fff;
```
*Sources: [scripts/package-app.mjs:51-104](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L51-L104)*

### 2.1 macOS Targets
On macOS, Wails builds a universal binary (`darwin/universal`) containing both `arm64` and `x86_64` architectures [scripts/package-app.mjs:52-54](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L52-L54). If the Wails CLI encounters ad-hoc signature replacement issues, `codesign` signs the `.app` bundle explicitly, followed by verification, staging with an `/Applications` symlink, and packaging via `hdiutil` into a compressed DMG [scripts/package-app.mjs:55-73](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L55-L73).

### 2.2 Windows Targets
On Windows, Wails builds the `windows/amd64` binary with NSIS integration enabled (`-nsis`) [scripts/package-app.mjs:74-75](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L74-L75). The packaging script copies the generated installer to `Cipherkeep-<version>-windows-amd64-setup.exe` and the bare executable to `Cipherkeep-<version>-windows-amd64-portable.exe` [scripts/package-app.mjs:76-80](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L76-L80).

### 2.3 Linux Targets
On Linux, Wails builds for `linux/amd64` using the `webkit2_41` build tag [scripts/package-app.mjs:82](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L82). `nfpm` is then invoked using [go/app/build/linux/nfpm.yaml](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml) to generate `.deb` and `.rpm` packages [scripts/package-app.mjs:83-98](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L83-L98). Finally, a `.tar.gz` archive is created from the binary directory [scripts/package-app.mjs:101-103](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L101-L103).

Sources: [scripts/package-app.mjs:51-104](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L51-L104), [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27)

---

## 3. Build Assets & System Integration

The application relies on several configuration and asset files located under [go/app/build](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build):

* **`appicon.png`**: High-resolution (1024x1024) application icon used across desktop launchers and packaging metadata [go/app/build/linux/nfpm.yaml:17-18](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L17-L18).
* **`darwin/Info.plist`**: Property list template defining macOS bundle identifiers, executable names, minimum system version (`10.13.0`), and high-resolution capability [go/app/build/darwin/Info.plist:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/darwin/Info.plist#L1-L63).
* **`linux/cipherkeep.desktop`**: Freedesktop-compliant desktop entry file setting the execution name to `cipherkeep`, icon, category (`Education`), and disabling terminal execution [go/app/build/linux/cipherkeep.desktop:1-8](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop#L1-L8).
* **`linux/nfpm.yaml`**: Packaging manifest defining package metadata, maintainers, dependencies (`libgtk-3-0` / `libwebkit2gtk-4.1-0` for Debian/Ubuntu, `gtk3` / `webkit2gtk4.1` for RPM), and file installation paths [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27).

```mermaid
graph TD
    subgraph "Build Asset Files"
        AP["go/app/build/appicon.png"] --> NFPM["nfpm.yaml"]
        DESK["go/app/build/linux/cipherkeep.desktop"] --> NFPM
        PLIST["go/app/build/darwin/Info.plist"] --> WN["wails.json"]
        NFPM --> PKG["Linux .deb / .rpm Packages"]
        WN --> APP["macOS / Windows App Bundle"]
    end

    classDef default stroke:#000,fill:#fff;
```
*Sources: [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27), [go/app/build/linux/cipherkeep.desktop:1-8](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop#L1-L8), [go/app/build/darwin/Info.plist:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/darwin/Info.plist#L1-L63)*

Sources: [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27), [go/app/build/linux/cipherkeep.desktop:1-8](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop#L1-L8), [go/app/build/darwin/Info.plist:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/darwin/Info.plist#L1-L63)

---

## 4. Signing, Notarisation & Unsigned User Experience

By default, local and automated builds generated by [scripts/package-app.mjs](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs) are unsigned [docs/PACKAGING.md:6](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L6). Users will encounter platform-specific security prompts upon first execution:
* **macOS**: Gatekeeper warns that the app "can't be opened because Apple cannot check it". Users can bypass this via Right-click → Open, or by running `xattr -dr com.apple.quarantine /Applications/Cipherkeep.app` [docs/PACKAGING.md:46-47](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L46-L47).
* **Windows**: SmartScreen presents a "Windows protected your PC" dialog. Clicking "More info" followed by "Run anyway" permits execution [docs/PACKAGING.md:48](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L48).
* **Linux**: Packages installed via `.deb` or `.rpm` install normally, provided runtime dependencies (`libgtk-3-0` and `libwebkit2gtk-4.1-0`) are present [docs/PACKAGING.md:49-50](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L49-L50).

Production release pipelines can optionally integrate code signing and notarisation (such as Apple Developer ID certificates with `xcrun notarytool`, or Windows `signtool` with EV certificates) by supplying secrets through GitHub Actions [docs/PACKAGING.md:55-65](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L55-L65).

Sources: [docs/PACKAGING.md:1-65](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L1-L65)

---

## 5. Data Folder Locations & Persistence

Cipherkeep stores user notes, vault configurations, and SQLite/JSON storage shards inside a dedicated application data directory [docs/PACKAGING.md:36-43](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L36-L43):
* **Windows**: `%APPDATA%\Cipherkeep` [docs/PACKAGING.md:38](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L38)
* **macOS**: `~/Library/Application Support/Cipherkeep` [docs/PACKAGING.md:38](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L38)
* **Linux**: `$XDG_CONFIG_HOME/Cipherkeep` (or `~/.config/Cipherkeep`) [docs/PACKAGING.md:38-39](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L38-L39)

Session-specific files (window geometry, internal data-folder pointers, and webview profiles) are isolated within the hidden `.desktop-session` folder inside the data directory, ensuring they are excluded from backups [docs/PACKAGING.md:39-41](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L39-L41). The data directory location can be overridden globally using the `CIPHERKEEP_DATA_DIR` environment variable or adjusted dynamically within the application via Settings → Data folder [docs/PACKAGING.md:41-42](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L41-L42).

Sources: [docs/PACKAGING.md:36-43](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L36-L43)

---

Sources: [scripts/package-app.mjs:1-109](https://github.com/reeper316099/Cipherkeep/blob/main/scripts/package-app.mjs#L1-L109), [docs/PACKAGING.md:1-65](https://github.com/reeper316099/Cipherkeep/blob/main/docs/PACKAGING.md#L1-L65), [go/app/build/linux/nfpm.yaml:1-27](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/nfpm.yaml#L1-L27), [go/app/build/linux/cipherkeep.desktop:1-8](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/linux/cipherkeep.desktop#L1-L8), [go/app/build/darwin/Info.plist:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/build/darwin/Info.plist#L1-L63)

---
