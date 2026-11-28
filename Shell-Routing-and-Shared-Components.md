# Shell, Routing & Shared Components

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/App.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx)
- [apps/web/src/components/HelpDialog.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx)
- [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx)
- [apps/web/src/features/import/ImportPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx)
- [apps/web/src/features/settings/SettingsPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx)

</details>



This page documents the application shell, routing architecture, navigation structure, and reusable layout/modal components of the Cipherkeep React frontend ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)). It details how the root `App` component and `Shell` coordinate top-level routing, vault gating, theme synchronization, global keyboard shortcuts, desktop menu events, responsive grid layout, and sensitive-content masking.

---

## 1. App Routing & Root Architecture

The root entry point of the React application is located in [apps/web/src/App.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx). It establishes a client-side routing context using `HashRouter`, wraps the application inside the `VaultGate` security boundary, synchronizes user theme configurations, and maps URL paths to feature components [apps/web/src/App.tsx:36-62](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L36-L62).

```mermaid
graph TD
  App["App apps/web/src/App.tsx"] --> HashRouter["HashRouter apps/web/src/App.tsx:38"]
  HashRouter --> VaultGate["VaultGate apps/web/src/App.tsx:39"]
  VaultGate --> ThemeSync["ThemeSync apps/web/src/App.tsx:22"]
  VaultGate --> Routes["Routes apps/web/src/App.tsx:41"]
  Routes --> ShellRoute["Route element Shell apps/web/src/App.tsx:42"]
  ShellRoute --> Dashboard["Dashboard index apps/web/src/App.tsx:43"]
  ShellRoute --> FeatureRoutes["Commands, Concepts, Labs, Notes, etc. apps/web/src/App.tsx:44-55"]

  classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 1: Root Component Tree and Routing Architecture*

### Theme Synchronization
The `ThemeSync` component observes settings changes via `useSettings()` and applies theme styles [apps/web/src/App.tsx:22-34](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L22-L34). When the theme is set to `system`, it attaches a media query listener to `(prefers-color-scheme: dark)` to dynamically update the document root theme [apps/web/src/App.tsx:27-31](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx#L27-L31).

Sources: [apps/web/src/App.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/App.tsx)

---

## 2. App Shell & Navigation Layout

The root layout of the authenticated dashboard is governed by the `Shell` component ([apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx)). It structures an CSS grid layout containing a primary sidebar, a top status bar displaying a live threat banner, a main content pane hosting react-router's `Outlet`, and global overlay components [apps/web/src/components/Shell.tsx:93-185](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L93-L185).

```mermaid
graph TD
  Shell["Shell apps/web/src/components/Shell.tsx:46"] --> Sidebar["Sidebar NAV apps/web/src/components/Shell.tsx:97"]
  Shell --> Topbar["Topbar Banner & Controls apps/web/src/components/Shell.tsx:134"]
  Shell --> Outlet["React Router Outlet apps/web/src/components/Shell.tsx:178"]
  Shell --> Overlays["Global Overlays Palette, HelpDialog, CommandEditor, Toasts apps/web/src/components/Shell.tsx:181"]
  Sidebar --> NavLinks["NavLink items Home, Review, Commands, etc. apps/web/src/components/Shell.tsx:103"]
  Topbar --> ThreatBanner["Threat Level Indicator apps/web/src/components/Shell.tsx:135"]
  Topbar --> Controls["Blur & Theme Toggles apps/web/src/components/Shell.tsx:151"]

  classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 2: App Shell Component & UI Hierarchy*

The sidebar navigation list (`NAV`) maps statically defined routes to `NavLink` components, enriching items with live entity counts fetched via the query layer [apps/web/src/components/Shell.tsx:32-44](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L32-L44), [apps/web/src/components/Shell.tsx:102-119](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L102-L119). The topbar displays an active threat banner computed from recent practice metrics, theme toggles, and screen-sharing blur controls [apps/web/src/components/Shell.tsx:134-176](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L134-L176).

Sources: [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx), [apps/web/src/styles/components.css](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/styles/components.css)

---

## 3. Dialog, Help System & Modals

Modals in Cipherkeep are governed by the accessible `Dialog` primitive, which provides focus trapping, backdrop click dismissal, and focus restoration.

### Stack-Based Escape Handling
To support nested or overlapping dialogs correctly, `Dialog` registers instances onto a module-scoped symbol stack. When the `Escape` key is pressed, only the topmost dialog in the stack handles the event and closes.

`HelpDialog` ([apps/web/src/components/HelpDialog.tsx:16-44](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx#L16-L44)) consumes `Dialog` to render a structured grid of keyboard shortcuts mapped across the application, such as command palette triggers (`Ctrl/⌘ + K`), search focus (`/`), quick editing (`E`), and help dialog toggling (`?`) [apps/web/src/components/HelpDialog.tsx:3-14](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx#L3-L14).

Sources: [apps/web/src/components/Dialog.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Dialog.tsx), [apps/web/src/components/HelpDialog.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/HelpDialog.tsx)

---

## 4. Keyboard Shortcuts, Hotkeys & Desktop Menu

Global keyboard bindings are orchestrated in `Shell.tsx` using `useHotkeys` [apps/web/src/components/Shell.tsx:4](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L4), [apps/web/src/components/Shell.tsx:59-73](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L59-L73). 

| Shortcut | Action | Code Reference |
| :--- | :--- | :--- |
| `Mod+K` | Toggle Command Palette | [apps/web/src/components/Shell.tsx:61](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L61) |
| `?` / `Shift+?` | Open Help Dialog | [apps/web/src/components/Shell.tsx:62-63](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L62-L63) |
| `Mod+Shift+B` | Toggle sensitive-content blur mode | [apps/web/src/components/Shell.tsx:65-69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L65-L69) |

### Desktop Native Menu Bridge
When running inside the desktop shell, native window menu commands are captured through the context bridge listener `window.cipherkeep?.onMenu` and translated directly into router navigations, command palette toggles, or new command creation workflows [apps/web/src/components/Shell.tsx:76-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L76-L88).

Sources: [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx)

---

## 5. Styling Architecture, Themes & Sensitive Content Blur

The UI styling system relies on CSS variables defined across base and component stylesheets ([apps/web/src/styles/base.css](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/styles/base.css), [apps/web/src/styles/components.css](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/styles/components.css)). The `SettingsPage` component ([apps/web/src/features/settings/SettingsPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx)) exposes controls for customizing appearance parameters including theme mode (`dark`, `light`, `system`), layout density, and accent colour swatches [apps/web/src/features/settings/SettingsPage.tsx:47-77](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L47-L77).

### Blur Mode Implementation
To facilitate safe screen sharing during cybersecurity demonstrations, Cipherkeep includes a global blur mode (`blurSensitive`) managed through settings and toggled via topbar controls [apps/web/src/components/Shell.tsx:65-69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L65-L69), [apps/web/src/features/settings/SettingsPage.tsx:80-87](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L80-L87). When active, elements tagged with `[data-sensitive]` have a CSS filter blur applied unless hovered or focused.

Sources: [apps/web/src/styles/base.css](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/styles/base.css), [apps/web/src/styles/components.css](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/styles/components.css), [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx), [apps/web/src/features/settings/SettingsPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx)

---
