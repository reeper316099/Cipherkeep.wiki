# Shell, Routing & Shared Components

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/Dialog.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Dialog.tsx)
- [apps/web/src/components/HelpDialog.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/HelpDialog.tsx)
- [apps/web/src/components/MasterDetail.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/MasterDetail.tsx)
- [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Shell.tsx)
- [apps/web/src/styles/base.css](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/styles/base.css)
- [apps/web/src/styles/components.css](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/styles/components.css)

</details>



This page documents the application shell, navigation architecture, routing structure, and reusable layout/modal components of the Cipherkeep React frontend (`apps/web`). It details how the root `Shell` component coordinates top-level application state, global keyboard shortcuts, desktop menu events, responsive grid layout, theme management, and sensitive-content masking, alongside shared primitives like `MasterDetail`, `Dialog`, and `HelpDialog`.

---

## 1. App Shell & Navigation Layout

The root layout of the Cipherkeep web application is driven by the `Shell` component (`apps/web/src/components/Shell.tsx:46-187`). It establishes an CSS grid layout containing a primary sidebar, a top status bar, a main content pane hosting react-router's `Outlet`, and global overlay components [apps/web/src/styles/components.css:2-6, apps/web/src/components/Shell.tsx:93-185](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/styles/components.css:2-6,%20apps/web/src/components/Shell.tsx#L93-L185).

```mermaid
graph TD
  sub5["apps/web/src/components/Shell.tsx"]
  sub1["Apps/Web/Src/Components/Shell.tsx"] --> sub2["NavLink[] / NAV"]
  sub2 --> sub3["Sidebar Nav"]
  sub1 --> sub4["Topbar Banner & Controls"]
  sub1 --> sub6["React Router Outlet"]
  sub1 --> sub7["Global Overlays (Palette, HelpDialog, CommandEditor, Toasts)"]
  
  classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 1: App Shell Component & UI Hierarchy*

Sources: `apps/web/src/components/Shell.tsx`, `apps/web/src/styles/components.css`

The sidebar navigation list (`NAV`) maps statically defined routes (such as Home, Review, Commands, Concepts, Labs, Projects, Learning Log, Notes, Snippets, Questions, and Graph) to `NavLink` components, enriching items with live entity counts fetched via the query layer [apps/web/src/components/Shell.tsx:32-44, apps/web/src/components/Shell.tsx:102-119](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Shell.tsx:32-44,%20apps/web/src/components/Shell.tsx#L102-L119). The topbar displays an active threat banner computed from recent practice metrics, theme toggles, and screen-sharing blur controls [apps/web/src/components/Shell.tsx:134-176](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Shell.tsx#L134-L176).

---

## 2. MasterDetail Layout Component

Many feature pages (such as the command library and note explorer) rely on the reusable `MasterDetail` component (`apps/web/src/components/MasterDetail.tsx:5-88`). It implements a high-performance split view featuring a virtualized list on the left and an inspection/editing detail view on the right.

```mermaid
graph TD
  MD["MasterDetail<T> apps/web/src/components/MasterDetail.tsx"] --> Left["lib-left (Virtualizer apps/web/src/components/MasterDetail.tsx:33)"]
  MD --> Right["detail pane / detail-empty apps/web/src/components/MasterDetail.tsx:78"]
  Left --> Tools["tools ReactNode"]
  Left --> List["lib-list (Keyboard nav & virtual items)"]
  List --> Rows["row row-tall apps/web/src/components/MasterDetail.tsx:64"]
  
  classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 2: MasterDetail Layout Structure and Virtualization Flow*

Sources: `apps/web/src/components/MasterDetail.tsx`

### Key Properties & Virtualization
- Uses `@tanstack/react-virtual` (`useVirtualizer`) to maintain smooth rendering performance over large data collections [apps/web/src/components/MasterDetail.tsx:1-3, apps/web/src/components/MasterDetail.tsx:33-38].
- Manages keyboard arrow navigation (`ArrowUp`/`ArrowDown`) via the `onMove` callback handler [apps/web/src/components/MasterDetail.tsx:49-54].
- Handles empty dataset states and optional footer rendering elements [apps/web/src/components/MasterDetail.tsx:56, apps/web/src/components/MasterDetail.tsx:76].

---

## 3. Dialog & Help System

Modals in Cipherkeep are governed by the accessible `Dialog` primitive (`apps/web/src/components/Dialog.tsx:7-88`), which provides focus trapping, backdrop click dismissal, and focus restoration.

```mermaid
graph TD
  Dialog["Dialog apps/web/src/components/Dialog.tsx"] --> Stack["openDialogs symbol array apps/web/src/components/Dialog.tsx:4"]
  Dialog --> Trap["Tab Key Focus Trap apps/web/src/components/Dialog.tsx:44"]
  Dialog --> Esc["Escape Key Handler apps/web/src/components/Dialog.tsx:26"]
  HelpDialog["HelpDialog apps/web/src/components/HelpDialog.tsx"] --> Dialog
  
  classDef default fill:#fff,stroke:#333,stroke-width:2px;
```
*Diagram 3: Dialog Modal Management & Help System*

Sources: `apps/web/src/components/Dialog.tsx`, `apps/web/src/components/HelpDialog.tsx`

### Stack-Based Escape Handling
To support nested or overlapping dialogs correctly, `Dialog` registers instances onto a module-scoped `openDialogs` symbol stack [apps/web/src/components/Dialog.tsx:4, apps/web/src/components/Dialog.tsx:23-25]. When the `Escape` key is pressed, only the topmost dialog in the stack handles the event and closes [apps/web/src/components/Dialog.tsx:26-31].

`HelpDialog` (`apps/web/src/components/HelpDialog.tsx:16-44`) consumes `Dialog` to render a structured grid of keyboard shortcuts mapped across the application.

---

## 4. Keyboard Shortcuts & Desktop Menu Integration

Global keyboard bindings are orchestrated in `Shell.tsx` using `useHotkeys` [apps/web/src/components/Shell.tsx:4, apps/web/src/components/Shell.tsx:59-73]. 

| Shortcut | Action | Code Reference |
| :--- | :--- | :--- |
| `Mod+K` | Toggle Command Palette | [apps/web/src/components/Shell.tsx:61](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Shell.tsx#L61) |
| `?` / `Shift+?` | Open Help Dialog | [apps/web/src/components/Shell.tsx:62-63](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Shell.tsx#L62-L63) |
| `Mod+Shift+B` | Toggle sensitive-content blur mode | [apps/web/src/components/Shell.tsx:65-69](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/components/Shell.tsx#L65-L69) |

### Desktop Native Menu Bridge
When running inside the Electron desktop shell, native window menu commands are captured through the context bridge listener `window.cipherkeep?.onMenu` and translated directly into router navigations or dialog toggles [apps/web/src/components/Shell.tsx:76-88].

Sources: `apps/web/src/components/Shell.tsx`

---

## 5. Styling Architecture & Sensitive Content Blur

The UI styling system relies on CSS variables defined across base and component stylesheets (`apps/web/src/styles/base.css`, `apps/web/src/styles/components.css`).

### Blur Mode Implementation
To facilitate safe screen sharing during cybersecurity demonstrations, Cipherkeep includes a global blur mode (`blurSensitive`) [apps/web/src/components/Shell.tsx:65-69, apps/web/src/styles/base.css:74-82]. When active, elements tagged with `[data-sensitive]` have an CSS filter blur applied unless hovered or focused:

```css
.blur-sensitive [data-sensitive] {
  filter: blur(7px);
  transition: filter var(--dur);
}
.blur-sensitive [data-sensitive]:hover,
.blur-sensitive [data-sensitive]:focus-within,
.blur-sensitive [data-sensitive]:focus {
  filter: none;
}
```

Sources: `apps/web/src/styles/base.css`, `apps/web/src/styles/components.css`, `apps/web/src/components/Shell.tsx`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
