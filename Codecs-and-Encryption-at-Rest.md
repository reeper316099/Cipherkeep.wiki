# Codecs & Encryption at Rest

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [fixtures/compat/KEY.hex](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/KEY.hex)
- [fixtures/compat/go/backups/20260101T000000-compat.zip](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/backups/20260101T000000-compat.zip)
- [fixtures/compat/go/encrypted/activity/2026-01.jsonl](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/activity/2026-01.jsonl)
- [fixtures/compat/go/encrypted/data/commands/a.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/data/commands/a.json)
- [fixtures/compat/go/plain/data/commands/a.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/plain/data/commands/a.json)
- [fixtures/compat/node/backups/20260101T000000-compat.zip](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/node/backups/20260101T000000-compat.zip)
- [go/internal/jsonstore/atomic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/atomic.go)
- [go/internal/jsonstore/misc_test.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/misc_test.go)
- [go/internal/jsonstore/store.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go)

</details>



## Purpose & Scope
This page details the implementation of at-rest encryption and codec abstraction within the Go-based storage engine ([go/internal/jsonstore](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore)). It covers plain versus AES-256-GCM codecs, the `CodecHolder` pattern, `CKENC1B` binary and `CKENC1:` line-based file layouts, library-wide recoding routines (`RewriteAll`, `RewritePlaintext`), and compatibility guarantees tested against Node-era fixtures.

---

## 1. Codec Abstraction (`Store` & `CodecHolder`)

Cipherkeep abstracts persistence serialization behind codec implementations managed by `Store` [go/internal/jsonstore/store.go:36-53](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L36-L53). Every read and write operation through the JSON store passes through the active codec container (`CodecHolder`), which handles transformation between plaintext structures and encrypted ciphertexts.

The store holds a reference to a `CodecHolder` and exposes methods to rewrite or recode files when encryption states change at runtime [go/internal/jsonstore/store.go:40](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L40), [go/internal/jsonstore/store.go:143-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L143-L194).

```mermaid
graph TD
    sub5["Natural Language Space: Runtime Codec Management"]
    sub5 --> NL1["Active Vault State"] --> NL2["Ciphertext Store"]

    subgraph Code Entity Space
        CH["CodecHolder (go/internal/jsonstore/store.go:40)"]
        Store["Store (go/internal/jsonstore/store.go:37)"]
        RA["RewriteAll (go/internal/jsonstore/store.go:143)"]
        RP["RewritePlaintext (go/internal/jsonstore/store.go:171)"]
    end

    Store -->|delegates via| CH
    Store -->|executes| RA
    Store -->|executes| RP
```

Sources: [go/internal/jsonstore/store.go:37-53](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L37-L53), [go/internal/jsonstore/store.go:143-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L143-L194)

---

## 2. Binary and Line Encrypted Formats (`CKENC1B` & `CKENC1:`)

When encryption is enabled, Cipherkeep uses standardized binary and line-oriented formats to store encrypted database shards, attachments, and activity logs.

- **Binary File Format (`CKENC1B`)**: Binary shards and JSON files are prefixed with the magic header `CKENC1B`, followed by the cryptographic initialization vector (IV), GCM authentication tag, and encrypted ciphertext [fixtures/compat/go/encrypted/data/commands/a.json:1](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/data/commands/a.json#L1).
- **Line Format (`CKENC1:`)**: Append-only logs (such as activity JSONL files) use line-by-line encryption where each line is prefixed with `CKENC1:` followed by a Base64-encoded payload containing the IV, tag, and ciphertext [fixtures/compat/go/encrypted/activity/2026-01.jsonl:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/activity/2026-01.jsonl#L1-L3).

```mermaid
graph LR
    subgraph Binary Format
        BM["CKENC1B (Magic Header)"] --> IV["Crypto IV (12b)"] --> TAG["GCM Tag (16b)"] --> CT["Ciphertext"]
    end
    subgraph Line Format
        LP["CKENC1: (Line Prefix)"] --> B64["Base64 Payload"]
    end
```

Sources: [fixtures/compat/go/encrypted/data/commands/a.json:1](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/data/commands/a.json#L1), [fixtures/compat/go/encrypted/activity/2026-01.jsonl:1-4](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/activity/2026-01.jsonl#L1-L4)

---

## 3. Library-Wide Recoding and Normalization (`RewriteAll` & `RewritePlaintext`)

When a user switches encryption states or restores a backup, the store coordinates file recoding to transition data between plaintext and AES-256-GCM ciphertexts [go/internal/jsonstore/store.go:143-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L143-L194).

### Key Functions
- `Store.RewriteAll()`: Iterates through all open files registered in `s.files` and rewrites every file through the current active codec [go/internal/jsonstore/store.go:143-156](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L143-L156).
- `Store.RewritePlaintext()`: Scans open files on disk, checks if they are unencrypted using `IsEncrypted(raw)`, and rewrites unencrypted remnants through the codec (used after restoring a plaintext backup into an encrypted library) [go/internal/jsonstore/store.go:171-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L171-L194).

```mermaid
graph TD
    sub6["Natural Language Space: Library Recoding Pipeline"]
    sub6 --> NS1["Vault State Change or Backup Restore"] --> NS2["Re-encrypt Shards"]

    subgraph Code Entity Space
        RA["Store.RewriteAll (go/internal/jsonstore/store.go:143)"]
        RP["Store.RewritePlaintext (go/internal/jsonstore/store.go:171)"]
        IE["IsEncrypted (go/internal/jsonstore/store.go:186)"]
        AnyF["anyFile.rewrite (go/internal/jsonstore/store.go:33)"]
    end

    RA -->|iterates and calls| AnyF
    RP -->|checks| IE
    RP -->|rewrites unencrypted| AnyF
```

Sources: [go/internal/jsonstore/store.go:30-34](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L30-L34), [go/internal/jsonstore/store.go:143-194](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/jsonstore/store.go#L143-L194)

---

## 4. Compatibility Tests Against Node-Era Fixtures

To ensure seamless migration from the legacy Node/Electron architecture to the Go/Wails implementation, Cipherkeep maintains cross-platform compatibility test fixtures [fixtures/compat](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat).

These fixtures include:
- Plaintext reference files ([fixtures/compat/go/plain/data/commands/a.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/plain/data/commands/a.json)) [fixtures/compat/go/plain/data/commands/a.json:1-31](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/plain/data/commands/a.json#L1-L31).
- Encrypted binary shards ([fixtures/compat/go/encrypted/data/commands/a.json](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/data/commands/a.json)) [fixtures/compat/go/encrypted/data/commands/a.json:1-2](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/data/commands/a.json#L1-L2).
- Encrypted activity logs ([fixtures/compat/go/encrypted/activity/2026-01.jsonl](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/activity/2026-01.jsonl)) [fixtures/compat/go/encrypted/activity/2026-01.jsonl:1-3](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/activity/2026-01.jsonl#L1-L3).
- Known encryption keys ([fixtures/compat/KEY.hex](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/KEY.hex)) [fixtures/compat/KEY.hex:1](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/KEY.hex#L1).
- Node-era vs Go-era backup archives ([fixtures/compat/go/backups/20260101T000000-compat.zip](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/backups/20260101T000000-compat.zip), [fixtures/compat/node/backups/20260101T000000-compat.zip](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/node/backups/20260101T000000-compat.zip)) [fixtures/compat/go/backups/20260101T000000-compat.zip:1](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/backups/20260101T000000-compat.zip#L1), [fixtures/compat/node/backups/20260101T000000-compat.zip:1](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/node/backups/20260101T000000-compat.zip#L1).

Sources: [fixtures/compat/KEY.hex:1-2](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/KEY.hex#L1-L2), [fixtures/compat/go/plain/data/commands/a.json:1-31](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/plain/data/commands/a.json#L1-L31), [fixtures/compat/go/encrypted/data/commands/a.json:1-2](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/data/commands/a.json#L1-L2), [fixtures/compat/go/encrypted/activity/2026-01.jsonl:1-4](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/go/encrypted/activity/2026-01.jsonl#L1-L4)

---
