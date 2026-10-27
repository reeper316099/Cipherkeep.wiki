# Feature Pages

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/features/commands/CommandLibrary.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/CommandLibrary.tsx)
- [apps/web/src/features/commands/PlaceholderBar.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/PlaceholderBar.tsx)
- [apps/web/src/features/dashboard/Dashboard.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/dashboard/Dashboard.tsx)
- [apps/web/src/features/labs/LabsPage.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/labs/LabsPage.tsx)
- [apps/web/src/features/log/LogPage.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/log/LogPage.tsx)
- [apps/web/src/features/notes/NotesPage.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/notes/NotesPage.tsx)
- [apps/web/src/features/snippets/SnippetsPage.tsx](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/snippets/SnippetsPage.tsx)

</details>



## Purpose and Scope
This section details the frontend feature pages implemented under `apps/web/src/features/`. The Cipherkeep web and desktop client organizes user workflows into dedicated modules—including the command library, markdown notes, practice labs, learning logs, code snippets, dashboard, concepts, projects, questions, graph, and study pages. These views leverage shared UI components (`MasterDetail`, `MarkdownEditor`, `EntityPicker`, `Dialog`) and query/mutation hooks (`useEntities`, `useEntityMutations`, `useOverview`) to interact with the Fastify backend API.

---

## 1. Dashboard & Overview
The Dashboard (`Dashboard`) aggregates telemetry, streak data, learning logs, and skill metrics into a unified security operations center view. It uses `useOverview` to fetch global state, `useTokens` for UI theming tokens, and `useStarterPack` to initialize seed records [apps/web/src/features/dashboard/Dashboard.tsx:88-90](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/dashboard/Dashboard.tsx#L88-L90).

The top banner displays system status and threat levels via `Banner` [apps/web/src/features/dashboard/Dashboard.tsx:33-52](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/dashboard/Dashboard.tsx#L33-L52). Activity distribution over the past year is rendered through `Heatmap`, which consumes `buildHeatGrid` to project daily action counts onto a grid of cells [apps/web/src/features/dashboard/Dashboard.tsx:54-85](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/dashboard/Dashboard.tsx#L54-L85). Skill proficiencies, CTF platform metrics, and study items due are plotted using `recharts` primitives (`RadarChart`, `BarChart`, `ResponsiveContainer`) [apps/web/src/features/dashboard/Dashboard.tsx:3-15, 94-107](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/dashboard/Dashboard.tsx#L3-L15).

```mermaid
graph TD
  A["Dashboard"] --> B["useOverview()"]
  A --> C["useTokens()"]
  A --> D["useStarterPack()"]
  B --> E["Overview API Endpoint"]
  C --> F["Theme Token Map"]
  A --> G["Heatmap"]
  G --> H["buildHeatGrid()"]
  A --> I["Recharts Visualizations"]
```
*Sources: apps/web/src/features/dashboard/Dashboard.tsx:1-199, apps/web/src/lib/heatmap.ts:1-50*

---

## 2. Command Library & Placeholders
The Command Library (`CommandLibrary`) provides a high-density, virtualized search interface for security commands, flags, and payloads [apps/web/src/features/commands/CommandLibrary.tsx:82-202](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/CommandLibrary.tsx#L82-L202).

### Virtualization & Hotkeys
List rendering uses `@tanstack/react-virtual` (`useVirtualizer`) to maintain performance across thousands of records, adapting row height based on user density settings (`useSettings`) [apps/web/src/features/commands/CommandLibrary.tsx:1-120](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/CommandLibrary.tsx#L1-L120). Global keyboard shortcuts are bound via `useHotkeys`, mapping keys like `/`, `n`, `e`, `c`, arrow keys, `j`/`k`, and `1-4` (for mastery ranking) to navigation and patch mutations (`usePatchCommand`) [apps/web/src/features/commands/CommandLibrary.tsx:148-171](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/CommandLibrary.tsx#L148-L171).

### PlaceholderBar
The `PlaceholderBar` component tracks target IPs, files, or usernames in memory (`useUI` state) so that command examples dynamically update without persisting sensitive parameters to disk [apps/web/src/features/commands/PlaceholderBar.tsx:5-11](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/PlaceholderBar.tsx#L5-L11). Users can toggle fields as sensitive or reveal masked values [apps/web/src/features/commands/PlaceholderBar.tsx:35-61](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/commands/PlaceholderBar.tsx#L35-L61).

```mermaid
graph TD
  A["CommandLibrary"] --> B["useCommands()"]
  A --> C["useVirtualizer()"]
  A --> D["useHotkeys()"]
  D --> E["CommandDetail"]
  E --> F["PlaceholderBar"]
  F --> G["useUI Store (Values & Sensitive)"]
```
*Sources: apps/web/src/features/commands/CommandLibrary.tsx:1-202, apps/web/src/features/commands/PlaceholderBar.tsx:1-68*

---

## 3. Notes & Folder Hierarchy
The Notes feature (`NotesPage`) manages markdown documents, cheat sheets, and guides using a hierarchical folder tree paired with a `MasterDetail` split view [apps/web/src/features/notes/NotesPage.tsx:47-163](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/notes/NotesPage.tsx#L47-L163).

### Folder Tree & Search
Folders are parsed dynamically from note paths using `buildFolderTree` and rendered recursively via the `Tree` component [apps/web/src/features/notes/NotesPage.tsx:17-45, 58](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/notes/NotesPage.tsx#L17-L45). Real-time filtering matches queries against titles, tags, and folder scopes [apps/web/src/features/notes/NotesPage.tsx:59-70](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/notes/NotesPage.tsx#L59-L70). 

### Note Editor & Draft State
Selected notes load via `NoteLoader` and edit via `NoteEditor`, which integrates `useDraft` to manage unsaved changes, split/preview modes (`MarkdownEditor`, `MarkdownView`), and tag/kind metadata patches [apps/web/src/features/notes/NotesPage.tsx:145-201](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/notes/NotesPage.tsx#L145-L201).

```mermaid
graph TD
  A["NotesPage"] --> B["useEntities(notes)"]
  A --> C["buildFolderTree()"]
  A --> D["MasterDetail Component"]
  D --> E["NoteLoader"]
  E --> F["NoteEditor"]
  F --> G["useDraft()"]
  F --> H["MarkdownEditor"]
  F --> I["MarkdownView"]
```
*Sources: apps/web/src/features/notes/NotesPage.tsx:1-163*

---

## 4. Labs, CTFs & Kanban Board
The Labs page (`LabsPage`) tracks participation in security platforms like TryHackMe, picoCTF, and HackTheBox [apps/web/src/features/labs/LabsPage.tsx:26-181](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/labs/LabsPage.tsx#L26-L181).

### Views & Filtering
Users can toggle between a Kanban board (`board`) and a tabular layout (`table`) [apps/web/src/features/labs/LabsPage.tsx:32](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/labs/LabsPage.tsx#L32). Filtering is handled by `filterLabs` across query terms, platforms, difficulty levels (`Easy`, `Medium`, `Hard`), and domains [apps/web/src/features/labs/LabsPage.tsx:33, 46, 99-103](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/labs/LabsPage.tsx#L33).

### Drag-and-Drop Status Transitions
Kanban columns (`LAB_STATUSES`) support HTML5 drag-and-drop events (`onDrop`), triggering status patch mutations (`statusPatch`) via `useEntityMutations('labs')` when cards change columns [apps/web/src/features/labs/LabsPage.tsx:55-56, 138-147](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/labs/LabsPage.tsx#L55-L56).

```mermaid
graph TD
  A["LabsPage"] --> B["useEntities(labs)"]
  B --> C["filterLabs()"]
  C --> D["groupByStatus()"]
  D --> E["Board View Kanban"]
  D --> F["Table View"]
  E --> G["HTML5 Drag and Drop"]
  G --> H["useEntityMutations(labs).patch"]
```
*Sources: apps/web/src/features/labs/LabsPage.tsx:1-181, apps/web/src/lib/labs.ts:1-50*

---

## 5. Learning Log & Calendar
The Learning Log (`LogPage`) records daily security study hours, topics, and takeaways [apps/web/src/features/log/LogPage.tsx:170-196](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/log/LogPage.tsx#L170-L196).

### Calendar & Time Tracking
A monthly calendar grid rendered by `Calendar` highlights active study days using `countByDate` and `monthGrid` calculations [apps/web/src/features/log/LogPage.tsx:18-74](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/log/LogPage.tsx#L18-L74). Clicking a date filters the `MasterDetail` item stream [apps/web/src/features/log/LogPage.tsx:177-181](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/log/LogPage.tsx#L177-L181).

### QuickLog
The `QuickLog` form parses raw time entries (e.g., `"2h 30m"`) into minutes via `parseTimeSpent`, and creates log entries through `useEntityMutations('log')` [apps/web/src/features/log/LogPage.tsx:77-107](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/log/LogPage.tsx#L77-L107).

```mermaid
graph TD
  A["LogPage"] --> B["useEntities(log)"]
  A --> C["Calendar Component"]
  C --> D["monthGrid()"]
  C --> E["countByDate()"]
  A --> F["QuickLog Form"]
  F --> G["parseTimeSpent()"]
  F --> H["useEntityMutations(log).create"]
```
*Sources: apps/web/src/features/log/LogPage.tsx:1-196, apps/web/src/lib/calendar.ts:1-50*

---

## 6. Code Snippets & Language Fencing
The Snippets feature (`SnippetsPage`) stores executable one-liners, scripts, and file references with copy-to-clipboard functionality [apps/web/src/features/snippets/SnippetsPage.tsx:23-132](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/snippets/SnippetsPage.tsx#L23-L132).

### Language Fencing
The `fence` utility dynamically computes markdown code block fences (using backtick sequences longer than any found within the snippet content) to safely wrap code snippets for preview and export without parsing collisions [apps/web/src/features/snippets/SnippetsPage.tsx:17-21](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/snippets/SnippetsPage.tsx#L17-L21).

### Snippet Editor
`SnippetEditor` provides code and language management, clipboard integration via `copyText`, and local draft synchronization through `useDraft` [apps/web/src/features/snippets/SnippetsPage.tsx:134-193](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/apps/web/src/features/snippets/SnippetsPage.tsx#L134-L193).

```mermaid
graph TD
  A["SnippetsPage"] --> B["useEntities(snippets)"]
  A --> C["MasterDetail"]
  C --> D["SnippetEditor"]
  D --> E["useDraft()"]
  D --> F["fence()"]
  D --> G["copyText()"]
```
*Sources: apps/web/src/features/snippets/SnippetsPage.tsx:1-132*

---

## 7. Natural Language Space to Code Entity Space Mapping
The following diagrams bridge abstract feature concepts with concrete codebase entities, classes, and routes.

### Frontend State & Entity Flow
```mermaid
graph TD
  UserAction["User Interaction"] --> ReactQuery["React Query / useEntities()"]
  ReactQuery --> ApiClient["api.ts Fetch Wrapper"]
  ApiClient --> FastifyRoutes["Fastify API Routes (@cipherkeep/server)"]
  FastifyRoutes --> JsonRepo["JsonRepo & JsonStore Persistence"]
  
  subgraph "Code Entity Space"
    ReactQuery
    ApiClient
    FastifyRoutes
    JsonRepo
  end
```
*Sources: apps/web/src/lib/api.ts:1-50, apps/web/src/lib/entities.ts:1-50, apps/web/src/features/notes/NotesPage.tsx:50*

### Feature Module Component Mapping
```mermaid
graph TD
  DashboardView["Dashboard.tsx"] --> OverviewQuery["useOverview()"]
  CommandView["CommandLibrary.tsx"] --> Virtualizer["@tanstack/react-virtual"]
  NotesView["NotesPage.tsx"] --> FolderTree["buildFolderTree()"]
  LabsView["LabsPage.tsx"] --> LabMutations["useEntityMutations(labs)"]
  LogView["LogPage.tsx"] --> CalendarGrid["monthGrid()"]
  SnippetsView["SnippetsPage.tsx"] --> Fencing["fence()"]

  subgraph "Code Symbol Mapping"
    DashboardView
    CommandView
    NotesView
    LabsView
    LogView
    SnippetsView
  end
```
*Sources: apps/web/src/features/dashboard/Dashboard.tsx:87, apps/web/src/features/commands/CommandLibrary.tsx:82, apps/web/src/features/notes/NotesPage.tsx:47, apps/web/src/features/labs/LabsPage.tsx:26, apps/web/src/features/log/LogPage.tsx:169, apps/web/src/features/snippets/SnippetsPage.tsx:23*

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
