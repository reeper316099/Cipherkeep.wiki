# Wails Shell, Bindings & Security

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-migration/README.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/README.md)
- [docs/go-migration/phase-6-packaging-and-ci.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-6-packaging-and-ci.md)
- [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go)
- [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go)
- [go/app/proc_unix.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_unix.go)
- [go/app/proc_windows.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_windows.go)
- [go/app/wails.json](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/wails.json)
- [go/cmd/ck-server/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go)
- [go/internal/library/library.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/library/library.go)

</details>



### Purpose and Scope
This page details the Wails desktop shell architecture of Cipherkeep following its migration from Electron. It covers the window bootstrap lifecycle and asset server in [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go), the Go-to-frontend runtime bindings implemented by the `App` struct in [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go), platform-specific process helpers (`proc_unix.go` and `proc_windows.go`), and the developer entrypoint [go/cmd/ck-server/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go).

Sources: [go/app/main.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L1), [go/app/main.go:140](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L140), [go/app/app.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L1), [go/app/app.go:241](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L241), [go/cmd/ck-server/main.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L1), [go/cmd/ck-server/main.go:94](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L94)

---

## 1. Wails Desktop Bootstrap & Asset Server

The desktop application entrypoint is defined in [go/app/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go). It initializes the application directories, starts the in-process API server via `api.New()`, configures the Wails asset server, and handles locking errors by rendering an inline fallback HTML error page [go/app/main.go:59](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L59)- [go/app/main.go:91](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L91).

### Asset Server and In-Process Routing
Unlike the legacy Electron setup which used a separate Node/Fastify server communicating over a loopback TCP port, Wails embeds the React frontend assets ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)) using Go's `embed.FS` [go/app/main.go:38](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L38)- [go/app/main.go:49](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L49). The Wails asset server directly delegates `/api/v1/*` requests to the in-process `api.Server` instance (`as.Handler = h`), avoiding network ports entirely and reducing memory overhead [go/app/main.go:85](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L85)- [go/app/main.go:91](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L91).

If `api.New()` returns an error (such as a `CodeLocked` violation where another instance holds the data folder lock), the application catches the error, sets up an inline `errorPage()` filesystem containing an explanatory message, and prevents the main UI from loading until the lock is released [go/app/main.go:78](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L78)- [go/app/main.go:84](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L84).

```mermaid
graph TD
  Start["main()"] --> ResolveDir["desktop.ResolveDataDir()"]
  ResolveDir --> InitAPI["api.New(o)"]
  InitAPI --> CheckErr{"Error opening library?"}
  CheckErr -- Yes --> ErrLock{"Is CodeLocked?"}
  ErrLock -- Yes --> RenderLock["errorPage(Locked message)"]
  ErrLock -- No --> RenderGeneric["errorPage(Generic error)"]
  CheckErr -- No --> EmbedUI["uiAssets() via embed.FS"]
  RenderLock --> RunWails["wails.Run()"]
  RenderGeneric --> RunWails
  EmbedUI --> SetHandler["as.Handler = srv"]
  SetHandler --> RunWails

  style Start fill:#fff,stroke:#333,stroke-width:2px
  style InitAPI fill:#fff,stroke:#333,stroke-width:2px
  style RunWails fill:#fff,stroke:#333,stroke-width:2px
```
Sources: [go/app/main.go:59](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L59), [go/app/main.go:132](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L132)

---

## 2. Shell Bindings & Event Bridging ([go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go))

The `App` struct in [go/app/app.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go) serves as the bridge between the Wails runtime and the frontend React application. Exported methods on `App` are exposed to the UI via Wails-generated bindings (`window.go.main.App.*`), replacing the legacy Electron context bridge [go/app/app.go:22](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L22)- [go/app/app.go:34](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L34).

### Exported Runtime Bindings
- `Boot()`: Returns system platform, application version, and the active data directory path [go/app/app.go:152](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L152)- [go/app/app.go:153](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L153).
- `OpenExternal(url)`: Validates safe URLs using `desktop.IsSafeExternalURL()` before delegating to `runtime.BrowserOpenURL()` [go/app/app.go:155](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L155)- [go/app/app.go:162](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L162).
- `RevealInFolder(p)`: Validates paths via `desktop.IsRevealablePath()` and spawns platform-specific file manager commands (`open -R`, `explorer /select`, `xdg-open`) [go/app/app.go:164](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L164)- [go/app/app.go:182](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L182).
- `OpenDataFolder()`: Opens the active data directory in the native file explorer [go/app/app.go:184](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L184)- [go/app/app.go:196](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L196).
- `PickFolder()`: Triggers a native directory selection dialog (`runtime.OpenDirectoryDialog`) [go/app/app.go:198](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L198)- [go/app/app.go:208](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L208).
- `SetDataFolder(target, copyData)`: Validates target directories, safely copies existing vault contents if requested, updates pointer references, and schedules a clean application restart [go/app/app.go:210](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L210)- [go/app/app.go:240](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L240).

### Event Forwarding
Instead of Server-Sent Events (SSE) over a loopback port, the backend library event subscription (`library.Library.Subscribe()`) is hooked into Wails runtime emissions (`wr.EventsEmit(ctx, "ck:event", e.Kind)`) [go/app/app.go:107](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L107)- [go/app/app.go:138](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L138).

```mermaid
graph TD
  LibSub["lib.Subscribe()"] --> GoRoutine["Background Event Goroutine"]
  GoRoutine --> ReadEvent["Read Event e from channel"]
  ReadEvent --> EmitWails["wr.EventsEmit(ctx, 'ck:event', e.Kind)"]
  EmitWails --> ReactUI["React Frontend Window listener"]

  style LibSub fill:#fff,stroke:#333,stroke-width:2px
  style EmitWails fill:#fff,stroke:#333,stroke-width:2px
  style ReactUI fill:#fff,stroke:#333,stroke-width:2px
```
Sources: [go/app/app.go:107](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L107), [go/app/app.go:138](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L138), [go/app/app.go:152](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L152), [go/app/app.go:240](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L240)

---

## 3. Platform Process Helpers & Single-Instance Lock

When relocating data folders or restarting via `SetDataFolder()`, the application uses helper mechanisms to ensure the previous process has fully exited before releasing file locks.

### Process Liveness Checks
- [go/app/proc_unix.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_unix.go): Uses `syscall.Signal(0)` via `os.FindProcess()` to verify if a PID is still active on POSIX platforms [go/app/proc_unix.go:10](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_unix.go#L10)- [go/app/proc_unix.go:13](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_unix.go#L13).
- [go/app/proc_windows.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_windows.go): Uses `windows.OpenProcess()` with `SYNCHRONIZE` and `windows.WaitForSingleObject()` to poll process termination state on Windows [go/app/proc_windows.go:5](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_windows.go#L5)- [go/app/proc_windows.go:13](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_windows.go#L13).

The `waitForParent()` function checks `os.Getenv("CIPHERKEEP_WAIT_PID")` on startup, blocking until the parent process terminates or a 15-second deadline expires [go/app/main.go:144](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L144)- [go/app/main.go:154](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L154).

Additionally, Wails' built-in `SingleInstanceLock` option enforces a single active instance per user session using the unique identifier `io.github.reeper316099.cipherkeep`, restoring and focusing the existing window via `a.secondInstance()` when a second launch is attempted [go/app/main.go:120](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L120)- [go/app/main.go:123](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L123), [go/app/app.go:95](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L95)- [go/app/app.go:103](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L103).

Sources: [go/app/main.go:120](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L120), [go/app/main.go:154](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/main.go#L154), [go/app/app.go:95](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L95), [go/app/app.go:103](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/app.go#L103), [go/app/proc_unix.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_unix.go#L1), [go/app/proc_unix.go:13](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_unix.go#L13), [go/app/proc_windows.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_windows.go#L1), [go/app/proc_windows.go:13](https://github.com/reeper316099/Cipherkeep/blob/main/go/app/proc_windows.go#L13)

---

## 4. Development Entrypoint (`ck-server`)

For development workflows and running contract/integration test suites against the Go backend without spinning up the Wails window GUI, the [go/cmd/ck-server](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server) command provides a standalone loopback HTTP server [go/cmd/ck-server/main.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L1)- [go/cmd/ck-server/main.go:7](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L7).

It accepts flags for data directory (`-data`), port (`-port`), authentication token (`-token`), watching (`-watch`), and static asset serving (`-static`) [go/cmd/ck-server/main.go:30](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L30)- [go/cmd/ck-server/main.go:38](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L38). Upon startup, it writes a single JSON line to `stdout` (`{"url": ..., "token": ...}`) for parent harness coordination, and listens for shutdown signals via `os.Stdin` or `SIGINT`/`SIGTERM` [go/cmd/ck-server/main.go:5](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L5)- [go/cmd/ck-server/main.go:84](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L84).

Sources: [go/cmd/ck-server/main.go:1](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L1), [go/cmd/ck-server/main.go:94](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/ck-server/main.go#L94)

---
