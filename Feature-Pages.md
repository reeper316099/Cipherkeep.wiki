# Feature Pages

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/features/labs/LabsPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx)
- [apps/web/src/features/log/LogPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx)
- [apps/web/src/lib/queries.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts)
- [apps/web/src/lib/wails-bridge.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts)
- [apps/web/src/main.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/main.tsx)
- [apps/web/test/wails-bridge.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/test/wails-bridge.test.ts)
- [apps/web/vite.config.ts](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/vite.config.ts)

</details>



## Purpose and Scope
This section details the frontend feature pages implemented under [apps/web/src/features](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features). The Cipherkeep web and desktop client organizes user workflows into dedicated modules—including the command library, markdown notes, practice labs, learning logs, code snippets, dashboard, concepts, projects, questions, graph, and study pages. These views leverage shared UI components (`MasterDetail`, `MarkdownEditor`, `EntityPicker`, `Dialog`) and query/mutation hooks (`useQueries`, `useEntities`, `useEntityMutations`) to interact with the backend API.

---

## 1. Dashboard & Overview
The Dashboard (`Dashboard`) aggregates telemetry, streak data, learning logs, and skill metrics into a unified security operations center view. It uses `useOverview` to fetch global state, `useSettings` for configuration parameters, and mutation hooks to initialize seed records [apps/web/src/lib/queries.ts:30-35](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L30-L35).

The top banner displays system status and threat levels. Activity distribution over the past year is rendered through `Heatmap`, which consumes `buildHeatGrid` to project daily action counts onto a grid of cells. Skill proficiencies, CTF platform metrics, and study items due are plotted using `recharts` primitives (`RadarChart`, `BarChart`, `ResponsiveContainer`).

```mermaid
graph TD
  A["Dashboard"] --> B["useOverview()"]
  A --> C["useSettings()"]
  A --> D["useSaveSettings()"]
  A --> E["Heatmap"]
  E --> F["buildHeatGrid()"]
  A --> G["RechartsVisualizations"]
```
*Sources: [apps/web/src/lib/queries.ts:30-64](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L30-L64)*

---

## 2. Command Library & Placeholders
The Command Library (`CommandLibrary`) provides a high-density, virtualized search interface for security commands, flags, and payloads.

### Virtualization & Hotkeys
List rendering uses `@tanstack/react-virtual` (`useVirtualizer`) to maintain performance across thousands of records, adapting row height based on user density settings (`useSettings`) [apps/web/src/lib/queries.ts:30-35](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L30-L35). Global keyboard shortcuts are bound via `useHotkeys`, mapping keys like `/`, `n`, `e`, `c`, arrow keys, `j`/`k`, and `1-4` (for mastery ranking) to navigation and patch mutations (`usePatchCommand`) [apps/web/src/lib/queries.ts:67-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L67-L88).

### PlaceholderBar
The `PlaceholderBar` component tracks target IPs, files, or usernames in memory (`useUI` state) so that command examples dynamically update without persisting sensitive parameters to disk. Users can toggle fields as sensitive or reveal masked values.

```mermaid
graph TD
  A["CommandLibrary"] --> B["useCommands()"]
  A --> C["useVirtualizer()"]
  A --> D["useHotkeys()"]
  D --> E["CommandDetail"]
  E --> F["PlaceholderBar"]
  F --> G["useUIStoreValues"]
```
*Sources: [apps/web/src/lib/queries.ts:15-20](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L15-L20), [apps/web/src/lib/queries.ts:67-88](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L67-L88)*

---

## 3. Notes & Folder Hierarchy
The Notes feature (`NotesPage`) manages markdown documents, cheat sheets, and guides using a hierarchical folder tree paired with a `MasterDetail` split view.

### Folder Tree & Search
Folders are parsed dynamically from note paths using `buildFolderTree` and rendered recursively via the `Tree` component. Real-time filtering matches queries against titles, tags, and folder scopes.

### Note Editor & Draft State
Selected notes load via note loader hooks and edit via `NoteEditor`, which integrates `useDraft` to manage unsaved changes, split/preview modes (`MarkdownEditor`, `MarkdownView`), and tag/kind metadata patches.

```mermaid
graph TD
  A["NotesPage"] --> B["useEntitiesNotes"]
  A --> C["buildFolderTree"]
  A --> D["MasterDetailComponent"]
  D --> E["NoteLoader"]
  E --> F["NoteEditor"]
  F --> G["useDraft"]
  F --> H["MarkdownEditor"]
  F --> I["MarkdownView"]
```
*Sources: [apps/web/src/lib/queries.ts:41-49](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L41-L49)*

---

## 4. Labs, CTFs & Kanban Board
The Labs page (`LabsPage`) tracks participation in security platforms like TryHackMe, picoCTF, and HackTheBox [apps/web/src/features/labs/LabsPage.tsx:1-135](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L1-L135).

### Views & Filtering
Users can toggle between a Kanban board (`board`) and a tabular layout (`table`) [apps/web/src/features/labs/LabsPage.tsx:32](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L32). Filtering is handled by `filterLabs` across query terms, platforms, difficulty levels (`Easy`, `Medium`, `Hard`), and domains [apps/web/src/features/labs/LabsPage.tsx:33](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L33), [apps/web/src/features/labs/LabsPage.tsx:46](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L46), [apps/web/src/features/labs/LabsPage.tsx:99-103](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L99-L103).

### Drag-and-Drop Status Transitions
Kanban columns (`LAB_STATUSES`) support HTML5 drag-and-drop events (`onDrop`), triggering status patch mutations (`statusPatch`) via `useEntityMutations('labs')` when cards change columns [apps/web/src/features/labs/LabsPage.tsx:55-56](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L55-L56), [apps/web/src/features/labs/LabsPage.tsx:138-147](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L138-L147).

```mermaid
graph TD
  A["LabsPage"] --> B["useEntitiesLabs"]
  B --> C["filterLabs"]
  C --> D["groupByStatus"]
  D --> E["BoardViewKanban"]
  D --> F["TableView"]
  E --> G["HTML5DragAndDrop"]
  G --> H["useEntityMutationsLabsPatch"]
```
*Sources: [apps/web/src/features/labs/LabsPage.tsx:26-147](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L26-L147)*

---

## 5. Learning Log & Calendar
The Learning Log (`LogPage`) records daily security study hours, topics, and takeaways [apps/web/src/features/log/LogPage.tsx:1-196](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L1-L196).

### Calendar & Time Tracking
A monthly calendar grid rendered by `Calendar` highlights active study days using `countByDate` and `monthGrid` calculations [apps/web/src/features/log/LogPage.tsx:18-74](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L18-L74). Clicking a date filters the `MasterDetail` item stream [apps/web/src/features/log/LogPage.tsx:177-181](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L177-L181).

### QuickLog
The `QuickLog` form parses raw time entries (e.g., `"2h 30m"`) into minutes via `parseTimeSpent`, and creates log entries through `useEntityMutations('log')` [apps/web/src/features/log/LogPage.tsx:77-107](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L77-L107).

```mermaid
graph TD
  A["LogPage"] --> B["useEntitiesLog"]
  A --> C["CalendarComponent"]
  C --> D["monthGrid"]
  C --> E["countByDate"]
  A --> F["QuickLogForm"]
  F --> G["parseTimeSpent"]
  F --> H["useEntityMutationsLogCreate"]
```
*Sources: [apps/web/src/features/log/LogPage.tsx:1-107](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L1-L107), [apps/web/src/features/log/LogPage.tsx:169-196](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L169-L196)*

---

## 6. Code Snippets & Language Fencing
The Snippets feature (`SnippetsPage`) stores executable one-liners, scripts, and file references with copy-to-clipboard functionality.

### Language Fencing
The `fence` utility dynamically computes markdown code block fences (using backtick sequences longer than any found within the snippet content) to safely wrap code snippets for preview and export without parsing collisions.

### Snippet Editor
`SnippetEditor` provides code and language management, clipboard integration via `copyText`, and local draft synchronization through `useDraft`.

```mermaid
graph TD
  A["SnippetsPage"] --> B["useEntitiesSnippets"]
  A --> C["MasterDetail"]
  C --> D["SnippetEditor"]
  D --> E["useDraft"]
  D --> F["fence"]
  D --> G["copyText"]
```
*Sources: [apps/web/src/lib/queries.ts:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L1-L50)*

---

## 7. Concepts, Projects, Questions, Graph & Study Pages
Cipherkeep includes dedicated views for advanced cybersecurity study and knowledge organization:

- **Concepts (`ConceptsPage`)**: Tracks core terminology, definitions, and interlinked markdown guides, utilizing `useConcepts` [apps/web/src/lib/queries.ts:21-26](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L21-L26) to fetch domain records.
- **Projects (`ProjectsPage`)**: Organizes multi-phase penetration testing engagements and red-team operations into tasks and deliverables.
- **Questions (`QuestionsPage`)**: Manages practice quiz questions, flashcards, and self-assessment items linked to specific study categories.
- **Graph (`GraphPage`)**: Renders an interactive node-link network visualization of wiki links (`[[link]]`) across notes, concepts, and commands.
- **Study (`StudyPage`)**: Implements spaced repetition intervals, streak heatmaps, and skill maps to optimize retention of security concepts.

```mermaid
graph TD
  A["ConceptsPage"] --> B["useConcepts()"]
  C["QuestionsPage"] --> D["useQuestions()"]
  E["GraphPage"] --> F["useBacklinks()"]
  G["StudyPage"] --> H["useStudyStats()"]
  I["ProjectsPage"] --> J["useEntities('projects')"]
```
*Sources: [apps/web/src/lib/queries.ts:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L1-L50)*

---

## 8. Natural Language Space to Code Entity Space Mapping

### Frontend State & Entity Flow
```mermaid
graph TD
  UserAction["UserInteraction"] --> ReactQuery["useQuery / useMutation"]
  ReactQuery --> ApiClient["api() Fetch Wrapper"]
  ApiClient --> WailsBridge["window.cipherkeep / Wails Runtime"]
  WailsBridge --> GoBackend["Go HTTP API /api/v1"]
  GoBackend --> JsonStore["jsonstore Storage Engine"]

  subgraph "Code Entity Space"
    ReactQuery
    ApiClient
    WailsBridge
    GoBackend
    JsonStore
  end
```
*Sources: [apps/web/src/lib/queries.ts:1-64](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L1-L64), [apps/web/src/lib/wails-bridge.ts:1-86](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/wails-bridge.ts#L1-L86)*

### Feature Module Component Mapping
```mermaid
graph TD
  DashboardView["Dashboard.tsx"] --> OverviewQuery["useOverview()"]
  CommandView["CommandLibrary.tsx"] --> Virtualizer["useVirtualizer()"]
  NotesView["NotesPage.tsx"] --> FolderTree["buildFolderTree()"]
  LabsView["LabsPage.tsx"] --> LabMutations["useEntityMutations('labs')"]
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
*Sources: [apps/web/src/lib/queries.ts:15-35](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/queries.ts#L15-L35), [apps/web/src/features/labs/LabsPage.tsx:26-65](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/labs/LabsPage.tsx#L26-L65), [apps/web/src/features/log/LogPage.tsx:18-74](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/log/LogPage.tsx#L18-L74)*

---
