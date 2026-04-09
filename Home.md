# Thin Film Toolkit (MATLAB)

A scientific data analysis toolbox for importing, processing, and visualizing magnetometry, X-ray diffraction, neutron reflectometry, SIMS depth profiles, and electron microscopy data from laboratory instruments.

**No external toolboxes required** -- uses MATLAB built-ins only. Requires **R2021b+** for named arguments.

---

## Quick Start

```matlab
setupToolbox                                % add toolbox to MATLAB path (run once)
data = parser.importAuto('sample.dat');     % auto-detect format and import
BosonPlotter                                  % interactive data GUI
FermiViewer                                  % electron microscopy image viewer
materialsCalcGUI                             % materials calculator (13 tabs)
```

## Wiki Contents

### Getting Started
- [[Installation & Setup]]
- [[Supported File Formats]]

### Data Import
- [[Auto-Detection (importAuto)|Auto-Detection]]
- [[Parser Reference]]
- [[Unified Data Struct]]

### Interactive GUI
- [[GUI Overview]]
- [[Corrections & Analysis]]
- [[Peak Fitting]]
- [[Advanced Figure Builder]]

### EM Image Viewer
- [[EM Image Viewer Overview]]
- [[Imaging Utilities]]
- [[EDS Composite Mode]]

### Materials Calculator
- [[Materials Calculator Overview]]

### Specialized Guides
- [[SIMS Guide]]
- [[Neutron Data Guide]]

### Data Processing
- [[Utilities Reference]]
- [[Plotting Helpers]]
- [[Batch Processing]]

### Export & Integration
- [[CSV Export]]

### Development
- [[Running Tests]]
- [[Design Decisions]]
- [[Contributing]]

---

## Supported Instruments

| Instrument / Format | File Types | Parser |
|---|---|---|
| Quantum Design VSM/DynaCool | `.dat` | `importQDVSM` |
| Quantum Design PPMS (legacy) | `.dat` | `importPPMS` |
| Quantum Design MPMS SQUID | `.dat` | `importMPMS` |
| Lake Shore VSM/Cryostat | `.csv`, `.dat` | `importLakeShore` |
| Rigaku SmartLab | `.raw` | `importRigaku_raw` |
| PANalytical/Malvern (1D + 2D area detector) | `.xrdml` | `importXRDML` |
| Bruker D8 | `.brml`, `.raw` | `importBruker` |
| NCNR Reflectometer | `.refl`, `.pnr`, `.datA`-`.datD` | `importNCNR*` |
| SIMS depth profile | `.csv` | `importSIMS` |
| TIFF images (FEI/Thermo Fisher metadata) | `.tif`, `.tiff` | `importTIFF` |
| Gatan DigitalMicrograph | `.dm3`, `.dm4` | `importDM3` |
| Headerless binary images | `.raw` | `importRawImage` |
| Generic lab data | `.csv`, `.tsv`, `.txt` | `importCSV` |
| Spreadsheets | `.xlsx`, `.xls`, `.ods` | `importExcel` |
