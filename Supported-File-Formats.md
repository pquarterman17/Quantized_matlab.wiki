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
| PANalytical/Malvern | `.xrdml` | `importXRDML` | XML format. 1D scan and 2D area-detector mode. Multi-scan concatenation. Output in cps (default) or raw counts. For 2D data, `data.metadata.parserSpecific.map2D` contains a `.Qx`/`.Qz` reciprocal-space grid (Å⁻¹) alongside angle-space axes |
| Bruker D8 | `.brml` | `importBruker` | ZIP archive containing `RawData0.xml`. Multi-range support |
| Bruker D8 (binary) | `.raw` | `importBruker` | Binary v3 format; magic `"RAW1.01"`. Distinguished from Rigaku by magic bytes |

### Magic byte detection for `.raw` files

Both Rigaku and Bruker use `.raw` extension. `importAuto` reads the first bytes:
- `"FI"` -> Rigaku SmartLab
- `"RAW1.01"` -> Bruker v3

### 2D area-detector output (importXRDML)

When the XRDML file contains multi-frame area-detector data, `data.metadata.parserSpecific` gains:

| Field | Description |
|---|---|
| `.is2D` | `true` for area-detector files; `false` for 1D scans |
| `.map2D.intensity` | `[N x M]` matrix (N Omega frames x M detector pixels), cps or counts |
| `.map2D.axis1` / `.axis1Name` / `.axis1Unit` | Scanned motor positions (e.g. Omega, deg) |
| `.map2D.axis2` / `.axis2Name` / `.axis2Unit` | Detector strip positions (2Theta, deg) |
| `.map2D.Qx`, `.map2D.Qz` | `[N x M]` reciprocal-space grids (Å⁻¹); present when wavelength is available in the file |

`data.time` and `data.values` always contain the integrated 1D profile as a fallback.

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

## SIMS Depth Profiles

| Format | Extension | Parser | Notes |
|---|---|---|---|
| SIMS depth profile | `.csv` | `importSIMS` | Paired or shared-depth column layout; per-element grid merging via interpolation. `data.time` = depth grid (nm); `data.values` = concentration matrix. Original per-element depth vectors preserved in `data.metadata.parserSpecific.originalDepths` |

## Electron Microscopy

| Format | Extension | Parser | Notes |
|---|---|---|---|
| TIFF images | `.tif`, `.tiff` | `importTIFF` | 8/16/32-bit grayscale or RGB; multi-page stacks; FEI/Thermo Fisher tag 34682 metadata parsed automatically |
| Headerless binary images | `.raw` | `importRawImage` | Requires explicit `Width`, `Height`, `BitDepth` arguments -- not auto-dispatchable via `importAuto` |
| Gatan DigitalMicrograph | `.dm3`, `.dm4` | `importDM3` | Recursive tagged binary format; pixel calibration extracted automatically; ImageTags metadata preserved in `data.metadata.parserSpecific` |

Image data is returned in `data.metadata.parserSpecific.imageData` with fields:
- `.pixels` -- `[H x W]` or `[H x W x 3]` numeric array
- `.pixelSize`, `.pixelUnit` -- calibration (when available in file metadata)
- `.calibrated` -- `true` if pixel size was read from the file

## Generic Formats

| Format | Extension | Parser | Notes |
|---|---|---|---|
| CSV / TSV / TXT | `.csv`, `.tsv`, `.txt` | `importCSV` | Auto-detects delimiter, header row, data start, units |
| Excel | `.xlsx`, `.xls`, `.xlsm`, `.ods` | `importExcel` | Sheet selection, header/unit row detection, range support |
