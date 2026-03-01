# Supported File Formats

The toolkit supports data files from common thin film and materials science instruments. Format detection is automatic via `parser.importAuto`, or you can call a specific parser directly.

## Magnetometry

| Format | Extension | Parser | Notes |
|---|---|---|---|
| Quantum Design VSM/DynaCool | `.dat` | `importQDVSM` | `[Header]`/`[Data]` marker format. Column shorthands: `'field'`, `'moment'`, `'temp'`, `'time'`, `'stderr'`, `'all'` |
| Quantum Design PPMS (legacy) | `.dat` | `importPPMS` | Plain CSV/TSV without markers. Auto-detects tab vs comma delimiter |
| Quantum Design MPMS SQUID | `.dat` | `importMPMS` | Thin wrapper around `importQDVSM` with MPMS-specific column shortcuts (DC/AC moment, susceptibility) |
| Lake Shore VSM/Cryostat | `.csv`, `.dat` | `importLakeShore` | Auto-detects header block. Supports `'Name (unit)'` column format |

### Auto-detection for `.dat` files

When `importAuto` encounters a `.dat` file, it tries parsers in order:
1. `importQDVSM` -- looks for `[Header]` / `[Data]` markers
2. `importPPMS` -- falls back to legacy plain CSV parsing

## X-Ray Diffraction

| Format | Extension | Parser | Notes |
|---|---|---|---|
| Rigaku SmartLab | `.raw` | `importRigaku_raw` | Binary format; magic bytes `"FI"`. Reconstructs 2theta array from header |
| PANalytical/Malvern | `.xrdml` | `importXRDML` | XML format. Multi-scan concatenation. Output in cps (default) or raw counts |
| Bruker D8 | `.brml` | `importBruker` | ZIP archive containing `RawData0.xml`. Multi-range support |
| Bruker D8 (binary) | `.raw` | `importBruker` | Binary v3 format; magic `"RAW1.01"`. Distinguished from Rigaku by magic bytes |

### Magic byte detection for `.raw` files

Both Rigaku and Bruker use `.raw` extension. `importAuto` reads the first bytes:
- `"FI"` -> Rigaku SmartLab
- `"RAW1.01"` -> Bruker v3

## Neutron Reflectometry

| Format | Extension | Parser | Notes |
|---|---|---|---|
| NCNR reductus | `.refl` | `importNCNRRefl` | JSON-style metadata headers. Supports CANDOR (polychromatic) & PBR (monochromatic) |
| NCNR PNR | `.pnr` | `importNCNRPNR` | Tab-delimited with 2 header rows. NSF/SF/combined variant auto-detection |
| NCNR refl1d output | `.datA`-`.datD` | `importNCNRDat` | Extension encodes polarization: A=`++`, B=`+-`, C=`-+`, D=`--` |

### Polarization mapping

| Extension | Polarization | Description |
|---|---|---|
| `.datA` | `++` | Non-spin-flip up-up |
| `.datB` | `+-` | Spin-flip up-down |
| `.datC` | `-+` | Spin-flip down-up |
| `.datD` | `--` | Non-spin-flip down-down |

## Generic Formats

| Format | Extension | Parser | Notes |
|---|---|---|---|
| CSV / TSV / TXT | `.csv`, `.tsv`, `.txt` | `importCSV` | Auto-detects delimiter, header row, data start, units |
| Excel | `.xlsx`, `.xls`, `.xlsm`, `.ods` | `importExcel` | Sheet selection, header/unit row detection, range support |
