# Vault & Encryption Routes

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/SECURITY.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/SECURITY.md)
- [packages/server/src/vault-routes.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/vault-routes.ts)
- [packages/server/src/vault.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/vault.ts)
- [packages/server/test/vault.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/test/vault.test.ts)

</details>



## Purpose and Scope
This page details the implementation of Cipherkeep's optional encryption-at-rest subsystem, managed by `@cipherkeep/server`. The vault subsystem uses a 256-bit master key encrypted with AES-256-GCM and wrapped under independent key-encryption keys derived via scrypt from user passphrases and generated recovery keys `[packages/server/src/vault.ts:8-15]`. It covers data structures, cryptographic primitives, HTTP control endpoints, and lifecycle state management (`locked` vs `open`).

---

## 1. Vault Data Model & Core Class (`Vault`)

The state of the encryption vault is persisted in `vault.json` at the root of the data directory (`VAULT_FILE`). The file contains only KDF parameters, salts, and the two wrapped master keys (`passphrase` and `recovery`), ensuring no user content identifiers or metadata are exposed within the file `[packages/server/src/vault.ts:11-15]`.

The Zod validation schema (`VaultSchema`) enforces a version 1 structure containing KDF settings, wrapped keys, and a creation timestamp `[packages/server/src/vault.ts:31-38]`:

```ts
const VaultSchema = z.object({
  version: z.literal(1),
  kdf: Kdf,
  passphrase: Wrap,
  recovery: Wrap,
  createdAt: z.string(),
});
```

The `Vault` class (`[packages/server/src/vault.ts:83-179]`) provides methods for checking enablement (`isEnabled`), creating a vault (`create`), unlocking (`unlockWithPassphrase`, `unlockWithRecoveryKey`), modifying credentials (`setPassphrase`), generating recovery keys (`newRecoveryKey`), and wiping the vault file (`remove`).

Sources: `[packages/server/src/vault.ts:8-179]`, `[docs/SECURITY.md:30-41]`

---

## 2. Key Derivation, Wrapping, & Attempt Limiting

### Key Derivation Function (KDF)
Key derivation uses Node.js `scrypt` with NFKC-normalized strings (`[packages/server/src/vault.ts:42-47]`). The default configuration parameters (`DEFAULT_KDF`) specify `N = 2^15`, `r = 8`, and `p = 1` (`[packages/server/src/vault.ts:40]`).

### Recovery Keys
Recovery keys are generated using 20 random bytes encoded in Crockford Base32 (excluding ambiguous characters like `I`, `L`, `O`, `U`), formatted into 8 groups separated by dashes for readability (`[packages/server/src/vault.ts:50-66]`):
```ts
const ALPHABET = '0123456789ABCDEFGHJKMNPQRSTVWXYZ';
```
The `normalizeRecoveryKey` function cleans user input by converting it to uppercase, stripping non-alphanumeric characters, and mapping look-alikes (`O` to `0`, `I`/`L` to `1`) (`[packages/server/src/vault.ts:69-75]`).

### Brute-Force Mitigation (`AttemptLimiter`)
To protect against rapid passphrase guessing attacks, `AttemptLimiter` (`[packages/server/src/vault.ts:182-199]`) allows 5 free failed attempts, then imposes an exponential backoff starting at 1 second and doubling up to 30 seconds (`[packages/server/src/vault.ts:192-193]`):
```ts
export class AttemptLimiter {
  private failures = 0;
  private until = 0;
  // ...
}
```

Sources: `[packages/server/src/vault.ts:40-75]`, `[packages/server/src/vault.ts:182-199]`, `[docs/SECURITY.md:36-41]`

---

## Diagram: Vault Unlock & Lock Data Flow

```mermaid
graph TD
    Client["Client Request (HTTP)"] --> Router["registerVaultRoutes (packages/server/src/vault-routes.ts)"]
    Router --> CheckBody["Zod Request Validation"]
    CheckBody --> VaultCtrl["VaultControls Interface"]
    VaultCtrl --> VaultClass["Vault Class (packages/server/src/vault.ts)"]
    VaultClass --> ReadVault["Read vault.json"]
    ReadVault --> DeriveKey["derive() with scrypt"]
    DeriveKey --> OpenRaw["openRaw() AES-256-GCM"]
    OpenRaw -->|Success| UnlockedState["Key Loaded in Memory (Unlocked)"]
    OpenRaw -->|Failure| Error["EncryptionError / AppError (401/423)"]

    Sources: [packages/server/src/vault-routes.ts:1-61], [packages/server/src/vault.ts:42-124]
```

---

## 3. HTTP API & Vault Lifecycle Routes

Fastify routes for vault controls are registered via `registerVaultRoutes` (`[packages/server/src/vault-routes.ts:19-61]`). The available endpoints differ based on whether the server mode is `locked` or `open`.

### Vault Controls Interface (`VaultControls`)
```ts
export interface VaultControls {
  status(): { enabled: boolean; locked: boolean; busy: boolean };
  busy(): boolean;
  unlock(a: { passphrase?: string; recoveryKey?: string; newPassphrase?: string }): Promise<void>;
  lock(): Promise<void>;
  enable(a: { passphrase: string; deleteOldBackups: boolean }): Promise<{ recoveryKey: string }>;
  disable(a: { passphrase: string }): Promise<void>;
  changePassphrase(a: { current: string; next: string }): Promise<void>;
  newRecoveryKey(a: { passphrase: string }): Promise<{ recoveryKey: string }>;
}
```

### Endpoints Table

| Method | Path | Mode | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/vault` | Both | Returns current vault status `{ enabled, locked, busy }` (`[packages/server/src/vault-routes.ts:24]`) |
| `POST` | `/vault/unlock` | Locked | Unlocks the vault using either a `passphrase` or `recoveryKey` (`[packages/server/src/vault-routes.ts:26-37]`) |
| `POST` | `/vault/enable` | Open | Enables encryption-at-rest, returns a one-time recovery key (`[packages/server/src/vault-routes.ts:40-45]`) |
| `POST` | `/vault/disable` | Open | Disables encryption-at-rest using the current passphrase (`[packages/server/src/vault-routes.ts:46-49]`) |
| `POST` | `/vault/change-passphrase` | Open | Re-wraps the master key under a new passphrase (`[packages/server/src/vault-routes.ts:50-53]`) |
| `POST` | `/vault/recovery-key` | Open | Generates and returns a new recovery key (`[packages/server/src/vault-routes.ts:54-56]`) |
| `POST` | `/vault/lock` | Open | Clears the master key from memory and locks the app (`[packages/server/src/vault-routes.ts:57-60]`) |

Sources: `[packages/server/src/vault-routes.ts:1-61]`

---

## Diagram: Code Entity Mapping for Vault Subsystem

```mermaid
classDiagram
    class VaultControls {
        <<interface>>
        +status()
        +unlock(a)
        +lock()
        +enable(a)
        +disable(a)
        +changePassphrase(a)
        +newRecoveryKey(a)
    }

    class Vault {
        -dataDir: string
        -kdf: KdfParams
        +file: string
        +isEnabled()
        +create(passphrase)
        +unlockWithPassphrase(passphrase)
        +unlockWithRecoveryKey(recoveryKey)
        +setPassphrase(key, passphrase)
        +newRecoveryKey(key)
        +remove()
    }

    class AttemptLimiter {
        -failures: number
        -until: number
        +check()
        +fail()
        +ok()
    }

    class registerVaultRoutes {
        <<function>>
        +registerVaultRoutes(api, v, mode)
    }

    registerVaultRoutes --> VaultControls : "delegates to"
    VaultControls <|.. ServerContext : "implemented by"
    Vault --> AttemptLimiter : "guards with"

    Sources: [packages/server/src/vault-routes.ts:5-14], [packages/server/src/vault.ts:83-199]
```

---

## 4. Library Re-encryption & Plaintext Offender Protection

When encryption is enabled (`/vault/enable`), the server transitions the underlying storage codecs from plain JSON codecs to encrypted codecs (`@cipherkeep/jsonstore`), rewriting data shards, notes (`data/notes/_enc/<id>.md`), attachments, and logs.

### Excluded Paths
Per security specs (`[docs/SECURITY.md:30-31]`), the following files and directories remain unencrypted on disk:
- `meta.json` (App name and version)
- `vault.json` (Salts and wrapped keys)
- `exports/` folder
- `logs/` folder

### Backup Sanitation
When encryption is turned on, old plaintext backups are deleted (governed by `deleteOldBackups: true`) to ensure no unencrypted copies of the data remain on the file system (`[packages/server/test/vault.test.ts:134]`).

Sources: `[docs/SECURITY.md:26-44]`, `[packages/server/test/vault.test.ts:117-158]`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
