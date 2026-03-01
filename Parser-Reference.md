# Parser Reference

All parsers live in the `+parser` package and return the [[Unified Data Struct]]. See [[Supported File Formats]] for format details.

---

## importAuto

Auto-detect file format and dispatch to the correct parser.

```matlab
data = parser.importAuto(filepath)
[data, parserName] = parser.importAuto(filepath)
```

See [[Auto-Detection]] for full details.

---

## importCSV

Universal CSV/TSV/TXT importer with automatic detection of delimiters, headers, and units.

```matlab
data = parser.importCSV(filepath)
data = parser.importCSV(filepath, 'Delimiter', ',', 'HeaderRow', 1)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Delimiter` | char | auto-detect | Column separator: `','`, `'\t'`, `';'`, `' '` |
| `HeaderRow` | int | auto-detect | Row number containing column names |
| `DataStartRow` | int | auto-detect | First row of numeric data |
| `XColumn` | int/string | 1 | Column to use as x-axis |
| `YColumns` | int array/string | all others | Columns to use as y-axis |
| `UnitRow` | int | auto-detect | Row containing unit strings |
| `SkipLines` | int | 0 | Lines to skip at start of file |

**Auto-detection heuristics:**
- Delimiter: counts occurrences of `,`, `\t`, `;` in first 20 lines
- Header: first row where >50% of fields are non-numeric
- Data start: first row where >50% of fields are numeric
- Units: row with entries matching common unit patterns (parenthesized text)

---

## importExcel

Excel spreadsheet importer (`.xlsx`, `.xls`, `.xlsm`, `.ods`).

```matlab
data = parser.importExcel(filepath)
data = parser.importExcel(filepath, 'Sheet', 'Run3', 'HeaderRow', 1)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Sheet` | string/int | 1 | Sheet name or index |
| `Range` | string | auto | Cell range (e.g., `'A1:D100'`) |
| `HeaderRow` | int | auto-detect | Row containing column names |
| `UnitRow` | int | auto-detect | Row containing `(unit)` strings |
| `XColumn` | int/string | 1 | X-axis column |
| `YColumns` | int array | all others | Y-axis columns |

---

## importQDVSM

Quantum Design VSM/DynaCool magnetometry (`.dat` with `[Header]`/`[Data]` markers).

```matlab
data = parser.importQDVSM(filepath)
data = parser.importQDVSM(filepath, 'XAxis', 'field', 'YAxis', 'moment')
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `XAxis` | string | `'field'` | X-axis column shorthand |
| `YAxis` | string/cell | `'moment'` | Y-axis column(s) shorthand |

**Column shorthands:**

| Shorthand | Maps to |
|---|---|
| `'field'` | Magnetic Field (Oe) |
| `'moment'` | Moment (emu) |
| `'temp'` / `'temperature'` | Temperature (K) |
| `'time'` | Time Stamp (sec) |
| `'stderr'` | M. Std. Err. (emu) |
| `'all'` | All numeric columns except x-axis |

---

## importPPMS

Legacy Quantum Design PPMS plain CSV format (no `[Header]`/`[Data]` markers).

```matlab
data = parser.importPPMS(filepath)
data = parser.importPPMS(filepath, 'XAxis', 'field', 'YAxis', {'moment', 'stderr'})
```

Same options and column shorthands as `importQDVSM`. Auto-detects tab vs comma delimiter. Skips the leading "Comment" column that older PPMS files include.

---

## importMPMS

Quantum Design MPMS SQUID magnetometer (`.dat`). Thin wrapper around `importQDVSM` with MPMS-specific column shortcuts.

```matlab
data = parser.importMPMS(filepath)
data = parser.importMPMS(filepath, 'YAxis', 'susceptibility')
```

**Additional shorthands:**

| Shorthand | Maps to |
|---|---|
| `'dc_moment'` | DC Moment Fixed Ctr (emu) |
| `'ac_moment'` | AC Moment (emu) |
| `'susceptibility'` | AC Susceptibility (emu/Oe) |

---

## importLakeShore

Lake Shore VSM / cryostat CSV or DAT files.

```matlab
data = parser.importLakeShore(filepath)
data = parser.importLakeShore(filepath, 'XAxis', 'field', 'YAxis', 'moment')
```

**Options:** Same `XAxis`/`YAxis` pattern. Auto-detects the header block by scanning the first 100 lines for rows where >50% of columns are non-numeric text. Extracts column names and units from `"Name (unit)"` format.

---

## importRigaku_raw

Rigaku SmartLab binary `.raw` files (magic bytes `"FI"`).

```matlab
data = parser.importRigaku_raw(filepath)
data = parser.importRigaku_raw(filepath, 'UseCountsPerSec', true)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `UseCountsPerSec` | logical | `false` | Normalize counts by dwell time |

Reconstructs the 2theta angle array from the binary header. Warns on multi-range files (only first range is imported).

---

## importXRDML

PANalytical/Malvern `.xrdml` XML format.

```matlab
data = parser.importXRDML(filepath)
data = parser.importXRDML(filepath, 'Intensity', 'counts')
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Intensity` | string | `'cps'` | Output intensity: `'cps'` (counts/sec) or `'counts'` (raw) |

Handles multi-scan files by concatenating scans. Extracts wavelength, anode type, detector, and sample name from XML metadata.

---

## importBruker

Bruker D8 `.brml` (ZIP+XML) and `.raw` v3 binary format.

```matlab
data = parser.importBruker(filepath)
```

**Dual-path parser:**
- `.brml`: Unzips archive, parses `RawData0.xml`
- `.raw`: Reads v3 binary format (magic `"RAW1.01"`)

Sanity checks: header size (332 bytes expected), angle range [-10, 180]deg, step size [0.0001, 5]deg, nSteps < 1M. Warns on unsupported v4 format.

---

## importNCNRRefl

NCNR reductus reflectometry `.refl` files.

```matlab
data = parser.importNCNRRefl(filepath)
```

Parses JSON-style metadata headers (`# "key": value`) and space-delimited data. Supports CANDOR (polychromatic) and PBR (monochromatic) instruments.

---

## importNCNRPNR

NCNR polarized neutron reflectometry `.pnr` files.

```matlab
data = parser.importNCNRPNR(filepath)
```

Tab-delimited with 2 header rows (names, units). Auto-detects variant:
- **NSF (non-spin-flip):** `R++`, `R--`, `T++`, `T--` columns
- **SF (spin-flip):** `R+-`, `R-+`, `T+-`, `T-+` columns
- **Combined:** all polarization channels

---

## importNCNRDat

NCNR refl1d output files `.datA` through `.datD`.

```matlab
data = parser.importNCNRDat(filepath)
```

Extension determines polarization: `.datA`=`++`, `.datB`=`+-`, `.datC`=`-+`, `.datD`=`--`. Extracts intensity and background from comment lines. Columns: Q, dQ, R, dR, theory, fresnel.

---

## createDataStruct

Low-level helper that validates and assembles the unified output struct. All parsers call this internally.

```matlab
data = parser.createDataStruct(timeVec, valuesMatrix, ...
    'Labels', {'Moment', 'Error'}, ...
    'Units',  {'emu', 'emu'}, ...
    'Metadata', metaStruct)
```

See [[Unified Data Struct]] for the output format.
