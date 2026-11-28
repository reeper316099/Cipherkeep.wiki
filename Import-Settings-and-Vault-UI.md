# Import, Settings & Vault UI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/components/Shell.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx)
- [apps/web/src/features/import/ImportPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx)
- [apps/web/src/features/settings/SettingsPage.tsx](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/ARCHITECTURE.md)
- [e2e/cleanup.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/cleanup.ts)
- [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts)

</details>



## Purpose and Scope

This section covers the implementation of frontend features handling data ingestion, user preferences, and client-side cryptographic vault states within [apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web). This includes the multi-format import wizard (`ImportPage`), live ingestion cards (`NotionApiCard` and `StarterPackCard`), preference configuration (`SettingsPage`), and security boundary enforcement components (`VaultGate` and `SecurityCard`).

Sources: [apps/web/src/features/import/ImportPage.tsx:36-116](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L36-L116), [apps/web/src/features/settings/SettingsPage.tsx:17-43](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L17-L43), [apps/web/src/features/vault/VaultGate.tsx:14-29](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/VaultGate.tsx#L14-L29), [apps/web/src/features/vault/SecurityCard.tsx:14-34](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/SecurityCard.tsx#L14-L34)

---

## Import Wizard & Data Ingestion

The import workflow coordinates multi-format document intake (`.zip`, `.csv`, `.md`, `.json`) through a preview-commit-undo pipeline. `ImportPage` manages file selection, state parsing parameters, collection mapping overrides, and post-import reporting [apps/web/src/features/import/ImportPage.tsx:36-99](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L36-L99).

```mermaid
graph TD
  subgraph "Code Entity Space"
  ImportPage["ImportPage.tsx"]
  api["api.ts"]
  ServerImportRouter["Server Import Router"]
  end

  UserInput["File / CSV Collection Drop"] -->|"onFile()"| ImportPage
  ImportPage -->|"POST /import/preview (FormData)"| api
  api --> ServerImportRouter
  ServerImportRouter -->|"Preview JSON Object"| ImportPage
  ImportPage -->|"User Confirms Commit"| CommitCall["commit()"]
  CommitCall -->|"POST /import/commit"| api
  api --> ServerImportRouter
  ServerImportRouter -->|"Report Object"| ImportPage
```

Sources: [apps/web/src/features/import/ImportPage.tsx:36-99](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L36-L99), [apps/web/src/lib/api.ts:1-50](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L50)

### Key Import State Transitions

1. **File Drop / Selection (`onFile`)**: Appends the binary file and optional collection target to a `FormData` object, issuing an API call to `/import/preview` [apps/web/src/features/import/ImportPage.tsx:67-76](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L67-L76). If a plain CSV lacks a recognized collection, the API responds with a `NEEDS_COLLECTION` error code, prompting the user to select an explicit target category [apps/web/src/features/import/ImportPage.tsx:54-61](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L54-L61).
2. **Preview & Overrides**: The `Preview` interface receives item counts, unparsed entity warnings, and conflict resolutions [apps/web/src/features/import/ImportPage.tsx:8-24](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L8-L24). Users can map individual items using `overrides` records.
3. **Commit (`commit`)**: Sends the `previewId`, selected `strategy` (e.g., `update-empty-only`), and `overrides` map to `/import/commit`, invalidating React Query caches and displaying a toast notification with created/updated counts [apps/web/src/features/import/ImportPage.tsx:78-89](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L78-L89).
4. **Undo (`undo`)**: Triggers a POST request to `/import/undo/{report.id}` to roll back the transaction using pre-recorded backup states [apps/web/src/features/import/ImportPage.tsx:91-98](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L91-L98).

Sources: [apps/web/src/features/import/ImportPage.tsx:36-99](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/ImportPage.tsx#L36-L99)

---

## Notion API Integration & Starter Pack Cards

### Notion API Ingestion (`NotionApiCard`)

`NotionApiCard` provides live synchronization with remote Notion workspaces using an integration token [apps/web/src/features/import/NotionApiCard.tsx:21-23](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/NotionApiCard.tsx#L21-L23). 

* **Gate Condition**: It verifies `notionApiEnabled` from application settings before rendering input forms [apps/web/src/features/import/NotionApiCard.tsx:29](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/NotionApiCard.tsx#L29).
* **Polling Loop**: Initiates a background job via `/import/notion-api/start`, then polls `/import/notion-api/{jobId}` every 800ms while `job.state === 'running'` [apps/web/src/features/import/NotionApiCard.tsx:31-40](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/NotionApiCard.tsx#L31-L40).
* **Security Guard**: The integration token is passed only for the duration of the job initialization request and is cleared immediately in local state (`setToken('')`), ensuring it is never written to persistent store [apps/web/src/features/import/NotionApiCard.tsx:63-67](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/NotionApiCard.tsx#L63-L67).

Sources: [apps/web/src/features/import/NotionApiCard.tsx:21-147](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/import/NotionApiCard.tsx#L21-L147)

### Starter Pack Seeding (`StarterPackCard`)

The `useStarterPack` hook fetches starter content metrics from `/starter-pack` and handles seeding via `/starter-pack/load` [apps/web/src/features/StarterPackCard.tsx:13-39](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/StarterPackCard.tsx#L13-L39).

```typescript
export function useStarterPack() {
  // Fetches info and exposes load() mutation handler
}
```

* It never overwrites user content, selectively filling missing foundational records (commands, concepts, notes, labs) [apps/web/src/features/StarterPackCard.tsx:41-63](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/StarterPackCard.tsx#L41-L63).

Sources: [apps/web/src/features/StarterPackCard.tsx:1-63](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/StarterPackCard.tsx#L1-L63)

---

## Settings Page & Privacy Controls

`SettingsPage` provides centralized control over UI themes, content density, custom accent colors, study scheduling limits, editor bindings, and security flags [apps/web/src/features/settings/SettingsPage.tsx:17-43](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L17-L43).

| Setting Section | Key Configuration Properties | Behavior & Redaction Rules |
| :--- | :--- | :--- |
| **Appearance** | `theme`, `density`, `accent` | Segmented controls for light/dark/system mode, spacing densities, and live color picker swatches [apps/web/src/features/settings/SettingsPage.tsx:46-77](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L46-L77). |
| **Privacy** | `blurSensitive`, `storeFlagsInLabs`, `notionApiEnabled` | Toggles blur mode for screen sharing (`mod+shift+b` via `Shell.tsx`), labs flag exclusion, and outbound API access gates [apps/web/src/features/settings/SettingsPage.tsx:78-113](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L78-L113), [apps/web/src/components/Shell.tsx:65-69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L65-L69). |
| **Study Engine** | `studyNewPerDay` | Limits newly introduced spaced-repetition flashcards per day (0–100) [apps/web/src/features/settings/SettingsPage.tsx:115-135](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L115-L135). |
| **Editor** | `vimMode`, `sanitizePatterns` | Enables CodeMirror Vim key bindings and custom regular expressions for sanitized writeup exports [apps/web/src/features/settings/SettingsPage.tsx:136-172](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L136-L172). |

Sources: [apps/web/src/features/settings/SettingsPage.tsx:17-173](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/settings/SettingsPage.tsx#L17-L173), [apps/web/src/components/Shell.tsx:65-69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/components/Shell.tsx#L65-L69)

---

## Vault & Security UI (`VaultGate` & `SecurityCard`)

### Vault State Interception (`VaultGate`)

`VaultGate` wraps the authenticated application tree, listening for application-level lock events and checking the server's vault status [apps/web/src/features/vault/VaultGate.tsx:14-29](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/VaultGate.tsx#L14-L29).

```mermaid
graph TD
  subgraph "Code Entity Space"
  VaultGate["VaultGate.tsx"]
  api["api.ts"]
  vaultLib["vault.ts"]
  end

  AppLoad["App Mount"] --> StatusQuery["useVaultStatus()"]
  StatusQuery --> CheckLocked{"status.data?.locked"}
  CheckLocked -->|Yes| UnlockUI["UnlockScreen()"]
  CheckLocked -->|No| RenderChildren["{children}"]
  
  UnlockUI -->|"POST /vault/unlock"| api
  api --> vaultLib
  vaultLib -->|"dropCached(qc) & update query data"| StatusQuery
```

Sources: [apps/web/src/features/vault/VaultGate.tsx:14-69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/VaultGate.tsx#L14-L69), [apps/web/src/lib/api.ts:1-30](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/lib/api.ts#L1-L30)

* **Event Listener**: Binds to `LOCKED_EVENT` on the `window` object to force state eviction (`forget(true)`) if an unauthorized or lock action is broadcast [apps/web/src/features/vault/VaultGate.tsx:18-24](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/VaultGate.tsx#L18-L24).
* **Credentials Flow**: Supports both standard passphrase entry and recovery key fallback modes (with optional new passphrase setting) [apps/web/src/features/vault/VaultGate.tsx:31-69](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/VaultGate.tsx#L31-L69).
* **E2E Validation**: End-to-end tests in [e2e/vault.spec.ts](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts) verify that an encrypted library starts locked (`423 Locked`), rejects invalid passphrases, correctly uncovers plain content in `_enc` subdirectories upon a successful unlock payload, and navigates appropriately [e2e/vault.spec.ts:18-66](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L18-L66).

Sources: [apps/web/src/features/vault/VaultGate.tsx:1-146](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/VaultGate.tsx#L1-L146), [e2e/vault.spec.ts:18-66](https://github.com/reeper316099/Cipherkeep/blob/main/e2e/vault.spec.ts#L18-L66)

### Encryption Management (`SecurityCard`)

`SecurityCard` manages lifecycle operations for AES-256 encryption at rest [apps/web/src/features/vault/SecurityCard.tsx:13-14](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/SecurityCard.tsx#L13-L14).

* **Enable**: Validates that passphrases match and meet the minimum length requirement (`MIN = 10`), posts to `/vault/enable`, and captures the generated `recoveryKey` [apps/web/src/features/vault/SecurityCard.tsx:52-62](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/SecurityCard.tsx#L52-L62).
* **Rotation & Recovery**: Supports passphrase changes (`/vault/change-passphrase`), recovery key re-issuance (`/vault/recovery-key`), and encryption removal (`/vault/disable`), all wrapped in modal `Dialog` forms requiring authentication [apps/web/src/features/vault/SecurityCard.tsx:63-78](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/SecurityCard.tsx#L63-L78).

Sources: [apps/web/src/features/vault/SecurityCard.tsx:1-303](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web/src/features/vault/SecurityCard.tsx#L1-L303)

---
