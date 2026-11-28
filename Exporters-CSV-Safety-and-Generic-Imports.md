# Exporters, CSV Safety & Generic Imports

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/csvx/csvx.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx/csvx.go)
- [go/internal/exporter/csv.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/csv.go)
- [go/internal/importer/generic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go)
- [go/internal/importer/vfs.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go)

</details>



## Purpose and Scope
This page covers the implementation details of the export and import subsystem in Cipherkeep ([go/internal/exporter](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter), [go/internal/importer](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer), and [go/internal/csvx](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx)). Specifically, it details the generation of JSON and CSV data structures, CSV safety guards preventing formula injection via `csvx`, generic markdown folder and JSON backup importers, and the virtual file system (`VirtualFS`) equipped with zip-slip security checks.

---

## 1. Exporters and CSV Unparsing
The exporter package creates portable data backups and spreadsheet-compatible reports. It relies heavily on [go/internal/csvx](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx) to handle custom quoting, delimiter guessing, and formatting compatible with tools like PapaParse [go/internal/csvx/csvx.go:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx/csvx.go#L1-L5).

### Key Functions
- `csvUnparse(fields []string, rows [][]string) string`: A thin wrapper around `csvx.Unparse` [go/internal/exporter/csv.go:1-5](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/csv.go#L1-L5) that turns tabular headers and rows into a string with `\n` line breaks.
- `csvx.Unparse`: Formats fields and rows, quoting values that contain commas, quotes, line breaks, or leading/trailing spaces [go/internal/csvx/csvx.go:181-213](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx/csvx.go#L181-L213).

```
+------------------------------------+
|         Go Exporter Layer          |
|      (go/internal/exporter)        |
+------------------------------------+
                  |
                  v Calls
+------------------------------------+
|         CSVX Formatter             |
|       (go/internal/csvx)           |
+------------------------------------+
| - Unparse(fields, rows)            |
| - Parse(text, options)             |
| - guessDelimiter(text)             |
+------------------------------------+
```

Sources:
- [go/internal/exporter/csv.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/exporter/csv.go)
- [go/internal/csvx/csvx.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx/csvx.go)

---

## 2. CSV Safety & Formula-Injection Mitigation
Spreadsheet applications (such as Microsoft Excel or LibreOffice Calc) interpret cells starting with specific characters (`=`, `+`, `-`, `@`) as executable formulas. To prevent CSV formula injection vulnerabilities when importing or handling data, Cipherkeep implements special guards.

### Escaping and Unguarding Cells
- **Guarded Expressions**: When exporting cells that start with potentially dangerous symbols, an apostrophe prefix (`'`) is prepended [go/internal/importer/generic.go:48-56](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go#L48-L56).
- **Unguarding**: `UnguardCell` strips the leading single quote if a cell matches the regex pattern `^'[=+\-@]` [go/internal/importer/generic.go:48-56](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go#L48-L56):

```go
var guarded = regexp.MustCompile(`^'[=+\-@]`)

func UnguardCell(s string) string {
	if guarded.MatchString(s) {
		return s[1:]
	}
	return s
}
```

```
+-----------------------+      Export       +------------------------+
| Raw Cell Content      |------------------>| Guarded Cell ('=SUM..) |
| e.g. "=SUM(A1:A2)"    |                   +------------------------+
+-----------------------+                               |
                                                        v Import via PlanCSV
                                            +------------------------+
                                            | UnguardCell strips `'` |
                                            | -> "=SUM(A1:A2)"       |
                                            +------------------------+
```

Sources:
- [go/internal/importer/generic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go)
- [go/internal/csvx/csvx.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/csvx/csvx.go)

---

## 3. Generic Markdown Folder and CSV Importers (`PlanCSV`)
The importer module ([go/internal/importer](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer)) constructs import plans (`*Plan`) that are reviewed and committed by the user. 

### `PlanCSV` Execution Flow
1. **Source Discovery**: Scans the virtual file system (`VirtualFS`) for `.csv` file extensions [go/internal/importer/generic.go:86-95](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go#L86-L95).
2. **Schema Mapping**: Parses headers, normalizes them, and matches them against target domain collections (e.g., `commands`, `notes`) [go/internal/importer/generic.go:96-137](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go#L96-L137).
3. **Cell Parsing**: Reads each row using `readCell()`, converting cell values into appropriate types (`KindNumber`, `KindBoolean`, `KindStrings`, `KindJSON`) [go/internal/importer/generic.go:138-167](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go#L138-L167).

```
+-------------------------------------------------------------------------+
|                  importer.PlanCSV() Execution Flow                      |
+-------------------------------------------------------------------------+
  VirtualFS Paths ---> Filter .csv ---> Parse Headers via csvx.Parse()
                                                  |
  +-----------------------------------------------+
  v
  Match Schema Fields ---> Read Cells (Number/Bool/JSON) ---> Build PlanItems
```

Sources:
- [go/internal/importer/generic.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/generic.go)

---

## 4. Virtual File System (`VirtualFS`) & Zip-Slip Guards
Imports often arrive as ZIP archives or directories. `VirtualFS` maintains an in-memory normalisation layer that guards against path traversal attacks (Zip-Slip) and excess resource consumption [go/internal/importer/vfs.go:25-50](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L25-L50).

### Security and Resource Guards
- **Zip-Slip Protection**: The `Add` method splits paths by `/`, discarding entries containing `..` components or upward traversal paths [go/internal/importer/vfs.go:35-50](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L35-L50).
- **Metadata Filters**: macOS metadata directories (`__MACOSX/`) and `.DS_Store` files are automatically dropped [go/internal/importer/vfs.go:46-48](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L46-L48).
- **Size and Count Limits**: 
  - `MaxBytes = 500 * 1024 * 1024` (500 MB limit) [go/internal/importer/vfs.go:21](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L21)
  - `MaxFiles = 50_000` files maximum [go/internal/importer/vfs.go:22](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L22)

```
+--------------------------------------------------------------------------+
|                 VirtualFS Ingestion & Security Checks                    |
+--------------------------------------------------------------------------+
  Archive / Folder ---> FromZip() / FromFolder() ---> readZip() / WalkDir()
                                                          |
                 +----------------------------------------+
                 v
         importer.VirtualFS.Add(p, data)
           - Normalizes Unicode (NFC)
           - Replaces backslashes with forward slashes
           - Drops ".." (Zip-Slip guard)
           - Drops __MACOSX / .DS_Store
           - Enforces MaxBytes & MaxFiles limits
```

### Key Functions in `vfs.go`
- `VirtualFS.Add(p string, data []byte)`: Sanitizes paths and filters malicious segments [go/internal/importer/vfs.go:35-50](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L35-L50).
- `FromZip(buf []byte) (*VirtualFS, error)`: Unpacks zip buffers recursively up to two levels deep with cumulative size checks [go/internal/importer/vfs.go:69-112](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L69-L112).
- `FromFolder(dir string) (*VirtualFS, error)`: Walks local directories, ignoring symlinks and enforcing size constraints [go/internal/importer/vfs.go:115-148](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go#L115-L148).

Sources:
- [go/internal/importer/vfs.go](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/importer/vfs.go)

---
