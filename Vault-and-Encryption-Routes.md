# Vault & Encryption Routes

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/compat/vault/go/recovery.txt](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/vault/go/recovery.txt)
- [fixtures/compat/vault/go/secret.bin](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/vault/go/secret.bin)
- [fixtures/compat/vault/go/vault.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/vault/go/vault.json)
- [fixtures/compat/vault/node/recovery.txt](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/vault/node/recovery.txt)
- [fixtures/compat/vault/node/secret.bin](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/vault/node/secret.bin)
- [fixtures/compat/vault/node/vault.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/vault/node/vault.json)
- [go/cmd/bench-api/main.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/cmd/bench-api/main.go)
- [go/internal/api/encryption.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/encryption.go)
- [go/internal/api/vault.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go)
- [go/internal/vault/vault.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go)

</details>



## Purpose and Scope
This page details the implementation of Cipherkeep's optional encryption-at-rest subsystem in the Go backend ([go/internal/vault](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault) and [go/internal/api/vault.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go), [go/internal/api/encryption.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/encryption.go)). The vault subsystem uses a 256-bit master key encrypted with AES-256-GCM and wrapped under independent key-encryption keys derived via `scrypt` from user passphrases and generated recovery keys [go/internal/vault/vault.go:1-8](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L1-L8). It covers data structures, cryptographic primitives, HTTP control endpoints, 423 Locked semantics, and full-library re-encryption.

---

## 1. Vault Data Model & Core Struct (`Vault`)

The state of the encryption vault is persisted in `vault.json` at the root of the data directory (`vault.File`) [go/internal/vault/vault.go:33](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L33). The file contains only KDF parameters, salts, and the two wrapped master keys (`passphrase` and `recovery`), ensuring no user content identifiers or metadata are exposed within the file [go/internal/vault/vault.go:53-64](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L53-L64).

The `data` structure on disk holds versioning, KDF parameters, creation timestamps, and wrapped structures [go/internal/vault/vault.go:58-64](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L58-L64):
```go
type data struct {
	Version    int     `json:"version"`
	KDF        KDF     `json:"kdf"`
	Passphrase wrapped `json:"passphrase"`
	Recovery   wrapped `json:"recovery"`
	CreatedAt  string  `json:"createdAt"`
}
```

The `Vault` struct ([go/internal/vault/vault.go:67-70](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L67-L70)) provides methods for checking enablement (`Enabled`), creating a vault (`Create`), unlocking (`UnlockWithPassphrase`, `UnlockWithRecoveryKey`), modifying credentials (`SetPassphrase`), and generating recovery keys (`NewRecoveryKey`) [go/internal/vault/vault.go:83-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L83-L244).

Sources: [go/internal/vault/vault.go:1-78](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L1-L78), [go/internal/vault/vault.go:168-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L168-L244)

---

## 2. Key Derivation, Wrapping, & Recovery Keys

### Key Derivation Function (KDF)
Key derivation uses Go's `golang.org/x/crypto/scrypt` with NFKC-normalized strings ([go/internal/vault/vault.go:94-99](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L94-L99)). The default configuration parameters (`DefaultKDF`) specify `Algo = "scrypt"`, `N = 1 << 15` (32,768), `r = 8`, and `p = 1` ([go/internal/vault/vault.go:47](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L47)).

### Recovery Keys
Recovery keys are generated using random bytes and formatted into human-readable groups [go/internal/vault/vault.go:169-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L169-L194). When verifying or unlocking with recovery keys, the input is normalized via `NormalizeRecoveryKey` [go/internal/vault/vault.go:211](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L211).

### Attempt Limiting & Brute-Force Mitigation
Failed passphrase attempts are counted and restricted to prevent rapid brute-force guessing. If a verification check fails with `BAD_CREDENTIALS`, the internal attempt limiter records a failure and applies backoff rules [go/internal/api/vault.go:51-68](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L51-L68).

Sources: [go/internal/vault/vault.go:38-51](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L38-L51), [go/internal/vault/vault.go:93-99](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L93-L99), [go/internal/api/vault.go:51-68](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L51-L68)

---

## Diagram: Vault Unlock & Lock Data Flow

```mermaid
graph TD
    Client["Client Request (HTTP)"] --> Router["api.(*Server).unlock (go/internal/api/vault.go)"]
    Router --> CheckLimiter["s.limiter.Check()"]
    CheckLimiter --> VaultUnlock["vault.Vault.UnlockWithPassphrase (go/internal/vault/vault.go)"]
    VaultUnlock --> ReadVault["Read vault.json"]
    ReadVault --> DeriveKey["derive() with scrypt"]
    DeriveKey --> OpenRaw["jsonstore.OpenRaw() AES-256-GCM"]
    OpenRaw -->|Success| OpenLibrary["api.Server.openLibrary()"]
    OpenLibrary --> UnlockedState["Key Loaded in Memory & Library Open"]
    OpenRaw -->|Failure| Error["AppError 401 BAD_CREDENTIALS"]
```

Sources: [go/internal/api/vault.go:71-113](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L71-L113), [go/internal/vault/vault.go:197-203](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L197-L203)

Sources: [go/internal/api/vault.go:71-113](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L71-L113), [go/internal/vault/vault.go:197-203](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L197-L203)

---

## 3. HTTP API & Vault Lifecycle Routes

Vault controls are implemented as methods on `api.Server` ([go/internal/api/vault.go:14-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L14-L244)). When a library is encrypted and locked, data endpoints return a `423 Locked` status ([go/internal/api/vault.go:43-48](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L43-L48)).

### Locked vs. Open State Semantics
- **Locked State**: `s.lib` is `nil`, `s.key` is `nil`, and the server uses a restricted router (`s.locked`) that only permits status checks and unlock operations [go/internal/api/vault.go:120-132](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L120-L132).
- **Open State**: Once unlocked with a valid passphrase or recovery key, `s.key` holds the 32-byte master key and `s.lib` points to the active `library.Library` instance [go/internal/api/vault.go:105-111](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L105-L111).
- **423 Locked Semantics**: The helper `requireOpen()` returns an `AppError` with code `423 LOCKED` if an operation requiring an active library is invoked while locked [go/internal/api/vault.go:43-48](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L43-L48).

### Key Methods on `api.Server`
- `status()`: Returns vault state `{ enabled, locked, busy }` [go/internal/api/vault.go:14-18](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L14-L18).
- `unlock(passphrase, recoveryKey, newPassphrase)`: Unlocks the vault and opens the library storage engine [go/internal/api/vault.go:71-113](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L71-L113).
- `lockNow()`: Clears the master key from memory, closes the library, and switches to the locked handler [go/internal/api/vault.go:115-132](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L115-L132).
- `enable(passphrase, deleteOldBackups)`: Enables encryption-at-rest, recodes the library, and returns a recovery key [go/internal/api/vault.go:134-186](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L134-L186).
- `disable(passphrase)`: Decodes the library back to plaintext and removes `vault.json` [go/internal/api/vault.go:188-216](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L188-L216).

Sources: [go/internal/api/vault.go:14-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L14-L244)

---

## Diagram: Code Entity Mapping for Vault Subsystem

```mermaid
classDiagram
    class Server {
        -mu sync.RWMutex
        -lib *library.Library
        -key []byte
        -vault *vault.Vault
        -busy bool
        +status() map
        +requireOpen() (*library.Library, error)
        +unlock(p, rk, np) error
        +lockNow() error
        +enable(p, del) (string, error)
        +disable(p) error
    }

    class Vault {
        -dir string
        -kdf KDF
        +Path() string
        +Enabled() bool
        +Create(passphrase) ([]byte, string, error)
        +UnlockWithPassphrase(p) ([]byte, error)
        +UnlockWithRecoveryKey(rk) ([]byte, error)
        +SetPassphrase(key, p) error
    }

    class Codec {
        <<interface>>
        +Encode(plain []byte) ([]byte, error)
        +Decode(enc []byte) ([]byte, error)
        +Encrypting() bool
    }

    Server --> Vault : "manages keys with"
    Server --> Codec : "switches via recodeLibrary"
```

Sources: [go/internal/api/vault.go:14-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L14-L244), [go/internal/vault/vault.go:67-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L67-L244)

Sources: [go/internal/api/vault.go:14-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L14-L244), [go/internal/vault/vault.go:67-244](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/vault/vault.go#L67-L244)

---

## 4. Library Re-encryption & Plaintext Offender Protection

When encryption is enabled or disabled, the server transitions the underlying storage codecs via `recodeLibrary` ([go/internal/api/encryption.go:126-137](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/encryption.go#L126-L137)), rewriting data shards, notes ([go/internal/repo/notes.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/repo/notes.go)), loose files, and logs.

### Excluded Top-Level Paths
Per security specifications, certain top-level files and directories are never rewritten or encrypted by `recodeLooseFiles` ([go/internal/api/encryption.go:15-18](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/encryption.go#L15-L18)):
- `vault.json` (Key material and KDF metadata)
- `meta.json` (Plain metadata)
- `backups/` (Raw file backups)
- `exports/` (Export scratch space)
- `logs/` (Activity logs)

### Normalization and Safety
The `normalizeEncryption` function ensures that any switch left half-done by interrupted runs or restored backups is fully completed upon opening an encrypted library ([go/internal/api/encryption.go:140-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/encryption.go#L140-L156)). If any conversion fails midway, error rollback logic restores the previous state to prevent half-converted libraries ([go/internal/api/vault.go:173-178](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L173-L178)).

Sources: [go/internal/api/encryption.go:15-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/encryption.go#L15-L156), [go/internal/api/vault.go:152-184](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/api/vault.go#L152-L184)

---
