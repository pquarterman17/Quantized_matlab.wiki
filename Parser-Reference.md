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

## importSIMS

SIMS depth profile CSV files with paired or shared-depth column layouts.

```matlab
data = parser.importSIMS(filepath)
```

Auto-detects whether each element has its own depth column (paired layout) or all elements share a single depth column. When depth vectors differ, all concentration profiles are resampled onto a common depth grid via interpolation. The original per-element depth and concentration vectors are preserved in `data.metadata.parserSpecific.originalDepths` and `.originalConcentrations`.

**Output:** `data.time` = depth grid (nm), `data.values` = [N×M] concentration matrix, `data.labels` = element names.

---

## importTIFF

TIFF image importer supporting 8/16/32-bit grayscale and RGB images, multi-page stacks, and FEI/Thermo Fisher tag-34682 metadata.

```matlab
data = parser.importTIFF(filepath)
```

The pixel data is stored in `data.metadata.parserSpecific.imageData`:

```matlab
img = data.metadata.parserSpecific.imageData;
img.pixels      % [H×W] or [H×W×3] numeric array
img.pixelSize   % calibrated pixel size (NaN if unknown)
img.pixelUnit   % unit string (e.g., 'nm', 'um')
img.calibrated  % logical — true when FEI metadata was parsed
img.nFrames     % number of frames (> 1 for multi-page TIFFs)
```

Multi-page TIFFs load all frames; `img.pixels` becomes [H×W×nFrames] in that case.

---

## importRawImage

Headerless binary image importer. Dimensions must be specified explicitly — this parser is **not auto-dispatchable** via `importAuto`.

```matlab
data = parser.importRawImage(filepath, 'Width', 1024, 'Height', 768, 'BitDepth', 16)
```

**Required options:**

| Name | Type | Description |
|---|---|---|
| `Width` | int | Image width in pixels |
| `Height` | int | Image height in pixels |
| `BitDepth` | int | Bits per pixel: `8`, `16`, or `32` |

Pixel data is stored in `data.metadata.parserSpecific.imageData` using the same layout as `importTIFF`.

---

## importDM3

Gatan DigitalMicrograph DM3/DM4 binary image parser. Reads the recursive tag tree, extracts pixel calibration, and preserves `ImageTags` metadata.

```matlab
data = parser.importDM3(filepath)
```

Handles both DM3 (v3) and DM4 (v4) files — auto-dispatched by `importAuto` from the `.dm3` / `.dm4` extension.

```matlab
img = data.metadata.parserSpecific.imageData;
img.pixels      % [H×W] numeric array (calibrated intensity values)
img.pixelSize   % calibrated pixel size
img.pixelUnit   % unit string (e.g., 'nm')
img.calibrated  % logical
```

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
