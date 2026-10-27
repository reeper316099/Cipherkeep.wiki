# Electron Main, Preload & Security

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/desktop/src/main.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts)
- [apps/desktop/src/menu.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/menu.ts)
- [apps/desktop/src/preload.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts)
- [apps/desktop/src/security.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts)
- [apps/desktop/test/desktop.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/test/desktop.test.ts)

</details>



### Purpose and Scope
This page details the Electron desktop shell architecture of Cipherkeep. It covers the main process bootstrap lifecycle (`apps/desktop/src/main.ts`), the native application menu system (`apps/desktop/src/menu.ts`), the secure context-bridged preload script (`apps/desktop/src/preload.ts`), and the security hardening policies enforced across network, storage, and IPC layers (`apps/desktop/src/security.ts`).

Sources: `[apps/desktop/src/main.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L1)- [apps/desktop/src/54](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/54)`, `[apps/desktop/src/preload.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L1)- [apps/desktop/src/31](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/31)`, `[apps/desktop/src/security.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts#L1)- [apps/desktop/src/105](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/105)`

---

## 1. Main Process Bootstrap & Lifecycle

The Electron application bootstraps in `apps/desktop/src/main.ts`. It establishes paths, sets up global error logging handlers for `uncaughtException` and `unhandledRejection`, manages window state persistence, and spawns the integrated Fastify backend server from `@cipherkeep/server`.

### Path and Session Management
The application resolves its data directory using standard OS paths, overridden optionally by the `CIPHERKEEP_DATA_DIR` environment variable [apps/desktop/src/main.ts:42](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L42). To keep user data folders tidy and file-watchable, internal Electron state (Chromium profiles, single-instance sockets, window state) is segregated into a hidden subfolder called `.electron-session` (`SESSION_DIR`) [apps/desktop/src/main.ts:36](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L36)- [apps/desktop/src:39](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L39).

```mermaid
graph TD
  Start["app.on('ready')"] --> CheckEnv["Check CIPHERKEEP_DATA_DIR"]
  CheckEnv --> SetUserData["app.setPath('userData', path.join(defaultUserData, SESSION_DIR))"]
  SetUserData --> InitServer["startServer() from @cipherkeep/server"]
  InitServer --> CreateWin["createWindow()"]
  CreateWin --> LoadURL["win.loadURL(origin + '/')"]

  style Start fill:#fff,stroke:#333,stroke-width:2px
  style InitServer fill:#fff,stroke:#333,stroke-width:2px
  style CreateWin fill:#fff,stroke:#333,stroke-width:2px
```
Sources: `[apps/desktop/src/main.ts:35](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L35)- [apps/desktop/src:78](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L78)`, `[apps/desktop/src/main.ts:105](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L105)- [apps/desktop/src:156](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L156)`

---

## 2. Security Hardening Policies

Cipherkeep implements aggressive security hardening to prevent common Electron vulnerabilities (such as arbitrary remote code execution, prototype pollution via IPC, and insecure navigation).

### WebPreferences & Isolation
When `createWindow()` initializes the `BrowserWindow`, strict security flags are enforced:
- `contextIsolation: true`: Ensures the preload script and the renderer website execute in separate JavaScript contexts.
- `nodeIntegration: false`: Prevents the renderer from directly accessing Node.js APIs.
- `sandbox: true`: Enables Chromium-level sandboxing for the renderer process.
- `webSecurity: true`: Enforces standard same-origin policies.

Sources: `[apps/desktop/src/main.ts:119](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L119)- [apps/desktop/src:128](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L128)`

### Validation Guards (`security.ts`)
The `apps/desktop/src/security.ts` module provides pure validation functions used by both the main process and test suites:
- `isSafeExternalUrl(raw)`: Validates that external URLs restricted to `http:`, `https:`, and `mailto:` protocols do not contain embedded credentials [apps/desktop/src/security.ts:5](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts#L5)- [apps/desktop/src:13](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L13).
- `allowRequest(raw, origin)`: Enforces that the window only communicates with its loopback origin (`origin`), dropping all external or mismatched requests [apps/desktop/src/security.ts:23](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts#L23)- [apps/desktop/src:24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L24).
- `isRevealablePath(p)`: Ensures paths passed to file manager reveal utilities are absolute, bounded, and null-byte free [apps/desktop/src/security.ts:26](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts#L26)- [apps/desktop/src:34](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L34).
- `validateNewDataDir(target, current)`: Validates target directories when moving the data folder, verifying that the target is absolute, does not nest with the current directory, and is either empty or contains a valid `meta.json` file [apps/desktop/src/security.ts:45](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts#L45)- [apps/desktop/src:65](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L65).

```mermaid
graph TD
  InputURL["Raw External URL"] --> CheckURL["isSafeExternalUrl()"]
  CheckURL --> ProtocolCheck{"Protocol HTTP/HTTPS/Mailto?"}
  ProtocolCheck -- Yes --> CredCheck{"Has Username/Password?"}
  ProtocolCheck -- No --> Reject["Return false"]
  CredCheck -- Yes --> Reject
  CredCheck -- No --> Accept["Return true"]

  style InputURL fill:#fff,stroke:#333,stroke-width:2px
  style CheckURL fill:#fff,stroke:#333,stroke-width:2px
  style Accept fill:#fff,stroke:#333,stroke-width:2px
```
Sources: `[apps/desktop/src/security.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/security.ts#L1)- [apps/desktop/src:65](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L65)`, `[apps/desktop/test/desktop.test.ts:15](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/test/desktop.test.ts#L15)- [apps/desktop/test:103](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/test#L103)`

---

## 3. Preload Token & Port Bridge

The sandboxed preload script (`apps/desktop/src/preload.ts`) connects the Electron main process to the React frontend via `contextBridge.exposeInMainWorld` [apps/desktop/src/preload.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L1)- [apps/desktop/src:13](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L13).

### Bootstrap Data Handshake
Upon startup, the preload script synchronously invokes `ipcRenderer.sendSync('ck:bootstrap')` to fetch critical bootstrap parameters [apps/desktop/src/preload.ts:11](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L11):
- `apiBase`: The base URL for API requests.
- `token`: The authentication bearer token generated by the local Fastify server.
- `platform`: Operating system platform (`process.platform`).
- `version`: Application version.
- `dataDir`: Active absolute data directory path.

The `cipherkeep` API object exposed to the renderer includes:
- `openExternal(url)` [apps/desktop/src/preload.ts:19](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L19)
- `revealInFolder(p)` [apps/desktop/src/preload.ts:20](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L20)
- `openDataFolder()` [apps/desktop/src/preload.ts:21](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L21)
- `pickFolder()` [apps/desktop/src/preload.ts:22](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L22)
- `setDataFolder(target, copy)` [apps/desktop/src/preload.ts:24](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L24)
- `onMenu(cb)` [apps/desktop/src/preload.ts:26](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L26)

Sources: `[apps/desktop/src/preload.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/preload.ts#L1)- [apps/desktop/src:31](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L31)`, `[apps/desktop/src/main.ts:182](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L182)- [apps/desktop/src:192](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L192)`

---

## 4. Native Application Menu System

The native menu template defined in `apps/desktop/src/menu.ts` coordinates platform-specific layouts (macOS vs Windows/Linux) and keyboard shortcut accelerators (`CmdOrCtrl+N`, `CmdOrCtrl+Shift+I`, etc.) [apps/desktop/src/menu.ts:26](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/menu.ts#L26)- [apps/desktop/src:117](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L117).

### Menu Actions & Renderer Dispatch
When a user selects a menu item (e.g., navigating to `/commands` or opening the command palette), the menu action callback invokes `d.send(action)` [apps/desktop/src/menu.ts:82](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/menu.ts#L82)- [apps/desktop/src:102](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L102). The main process captures this and forwards it to the active `BrowserWindow` via `win.webContents.send('ck:menu', action)` [apps/desktop/src/main.ts:158](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L158)- [apps/desktop/src:175](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L175).

Sources: `[apps/desktop/src/menu.ts:1](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/menu.ts#L1)- [apps/desktop/src:118](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L118)`, `[apps/desktop/src/main.ts:158](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src/main.ts#L158)- [apps/desktop/src:175](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/desktop/src#L175)`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
