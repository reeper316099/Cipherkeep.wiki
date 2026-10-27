# Codecs & Encryption at Rest

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/codec.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/codec.ts)
- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/src/store.ts)
- [packages/jsonstore/test/codec.test.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/jsonstore/test/codec.test.ts)
- [packages/server/src/encryption.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/encryption.ts)

</details>



## Purpose & Scope
This page details the implementation of at-rest encryption and codec abstraction within the Cipherkeep storage engine (`@cipherkeep/jsonstore`) and server package (`@cipherkeep/server`). It covers the `Codec` interface, `PlainCodec`, `AesGcmCodec`, `CodecHolder`, error taxonomies (`EncryptionError`), binary and line-based encryption formats, and library-wide recoding and normalization pipelines.

---

## 1. Codec Abstraction (`Codec` & `CodecHolder`)

Cipherkeep abstracts persistence serialization behind the `Codec` interface `[packages/jsonstore/src/codec.ts:18-28]`. Every read and write operation through `JsonStore` passes through a codec, which handles byte-level transformation, string conversions, and line-level encoding for append-only logs.

The base `Codec` contract defines methods for raw buffers, UTF-8 strings, and log lines `[packages/jsonstore/src/codec.ts:18-28]`:
- `encode(data: Uint8Array): Buffer`
- `decode(raw: Uint8Array): Buffer`
- `encodeText(text: string): Buffer`
- `decodeText(raw: Uint8Array): string`
- `encodeLine(text: string): string`
- `decodeLine(line: string): string`

Two concrete implementations inherit from `BaseCodec` `[packages/jsonstore/src/codec.ts:70-82]`:
1. `PlainCodec`: Acts as the default implementation where `encrypting` is `false`. It performs identity operations on bytes and strings, but throws an `EncryptionError('ENCRYPTED')` if it encounters encrypted content when unkeyed `[packages/jsonstore/src/codec.ts:84-100]`.
2. `AesGcmCodec`: Implements AES-256-GCM authenticated encryption where `encrypting` is `true`. It expects a 32-byte key `[packages/jsonstore/src/codec.ts:102-126]`.

To allow runtime swapping of encryption states (such as unlocking or locking the vault) without breaking object references held by repositories and stores, `CodecHolder` wraps an inner `Codec` instance and delegates calls dynamically `[packages/jsonstore/src/codec.ts:128-151]`.

```mermaid
graph TD
    sub5[""Natural Language Space: Runtime Codec Management""]
    sub5 --> NL1[""Active Vault State""] --> NL2[""Ciphertext Store""]

    subgraph Code Entity Space
        CH[""CodecHolder (packages/jsonstore/src/codec.ts:128)""]
        PC[""PlainCodec (packages/jsonstore/src/codec.ts:84)""]
        AG[""AesGcmCodec (packages/jsonstore/src/codec.ts:102)""]
        JS[""JsonStore (packages/jsonstore/src/store.ts:42)""]
    end

    JS -->|reads/writes via| CH
    CH -->|delegates to| PC
    CH -->|delegates to| AG
    CH -->|swapped via| CH1[""codec.set(new AesGcmCodec(...)) (packages/server/src/encryption.ts:61)""]
```

Sources: `packages/jsonstore/src/codec.ts:18-151`, `packages/jsonstore/src/store.ts:42-56`, `packages/server/src/encryption.ts:60-65`

---

## 2. Binary and Line Encrypted Formats

When `AesGcmCodec` encrypts data at rest, it uses standardized formats for files versus append-only log files (`.jsonl`) `[packages/jsonstore/src/codec.ts:10-12]`:

- **Binary File Format**: Consists of an 8-byte magic header `BYTES_MAGIC` (`CKENC1B\0`), a 12-byte cryptographic IV (`IV_LEN`), a 16-byte GCM authentication tag (`TAG_LEN`), followed by the encrypted ciphertext `[packages/jsonstore/src/codec.ts:10-16, 110-116]`. A fresh random IV is generated for every write via `sealRaw` `[packages/jsonstore/src/codec.ts:8, 50-55]`.
- **Line Format (Append-Only Logs)**: Prefixed with `LINE_PREFIX` (`CKENC1:`), followed by a Base64-encoded payload containing the concatenation of the IV, GCM tag, and ciphertext `[packages/jsonstore/src/codec.ts:11-12, 117-125]`.

```mermaid
graph LR
    subgraph Binary Format
        BM[""BYTES_MAGIC (8b)""] --> IV[""IV (12b)""] --> TAG[""GCM Tag (16b)""] --> CT[""Ciphertext""]
    end
    subgraph Line Format
        LP[""LINE_PREFIX (CKENC1:)""] --> B64[""Base64(IV + Tag + Ciphertext)""]
    end
```

Sources: `packages/jsonstore/src/codec.ts:10-126`

---

## 3. Encryption Errors & Fail-Closed Behavior

When decoding fails or when an encrypted store is accessed without providing the decryption key, the storage engine throws an `EncryptionError` `[packages/jsonstore/src/codec.ts:36-47]`. 

The error taxonomy defines two primary error codes:
1. `ENCRYPTED`: Thrown when data is encrypted on disk but the store currently holds a `PlainCodec` (i.e., the vault is locked) `[packages/jsonstore/src/codec.ts:37-45]`.
2. `DECRYPT_FAILED`: Thrown when authentication fails due to a wrong key, file truncation, or tampering during `openRaw` decryption `[packages/jsonstore/src/codec.ts:37-45, 58-68]`.

### Fail-Closed Protections
To prevent data loss, the `JsonStore` and `JsonFile` implementations ensure that locked or wrongly-keyed files are never treated as corrupt. They are never quarantined or overwritten with default schemas `[packages/jsonstore/src/store.ts:195-199]`:

```mermaid
sequenceDiagram
    participant Store as JsonStore (store.ts)
    participant File as JsonFile (store.ts)
    participant Codec as CodecHolder (codec.ts)

    Store->>File: load()
    File->>Codec: decodeText(raw)
    alt Vault is Locked / Wrong Key
        Codec-->>File: throws EncryptionError (ENCRYPTED / DECRYPT_FAILED)
        File-->>Store: Reject Promise (Do not quarantine or reset defaults)
    else Key matches
        Codec-->>File: Return decrypted plaintext
        File-->>Store: Successful load
    end
```

Sources: `packages/jsonstore/src/codec.ts:36-68`, `packages/jsonstore/src/store.ts:185-205`

---

## 4. Library-Wide Recoding and Normalization

When a user enables, disables, or unlocks encryption in Cipherkeep, the server coordinates a library-wide migration across JSON shards, markdown notes, loose files, and audit logs `[packages/server/src/encryption.ts:26-79]`.

### Key Functions
- `recodeLibrary(ctx, from, to)`: Switches the active codec on `ctx.codec`, rewrites all open JSON store shards via `ctx.store.rewriteAll()`, invokes markdown note re-encryption (`NoteRepo.recode()`), and recodes loose attachments and metadata files `[packages/server/src/encryption.ts:59-65]`.
- `recodeLooseFiles(ctx, from, to)`: Walks the data directory, ignoring protected top-level items (like `vault.json`, `meta.json`, and backup dirs), and translates loose files or append-only `.jsonl` logs line-by-line under file-level mutexes `[packages/server/src/encryption.ts:8-57]`.
- `normalizeEncryption(ctx)`: Executed on startup when an encrypted library is opened. It finishes any interrupted encryption transitions, recodes unencrypted markdown notes, and ensures plaintext remnants are removed `[packages/server/src/encryption.ts:67-79]`.

```mermaid
graph TD
    sub6[""Natural Language Space: Encryption State Transition""]
    sub6 --> NS1[""Unlock or Toggle Vault""] --> NS2[""Migrate All Files""]

    subgraph Code Entity Space
        RL[""recodeLibrary (packages/server/src/encryption.ts:60)""]
        NR[""NoteRepo.recode() (packages/server/src/notes.ts)""]
        RLF[""recodeLooseFiles (packages/server/src/encryption.ts:26)""]
        NE[""normalizeEncryption (packages/server/src/encryption.ts:68)""]
        SA[""ctx.store.rewriteAll() (packages/jsonstore/src/store.ts:64)""]
    end

    RL --> SA
    RL --> NR
    RL --> RLF
    NE -->|startup check| NR
    NE -->|startup check| RLF
```

Sources: `packages/server/src/encryption.ts:1-79`, `packages/jsonstore/src/store.ts:64-66`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
