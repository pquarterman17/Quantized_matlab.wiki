# Thin Film Toolkit (MATLAB)

A scientific data analysis toolbox for importing, processing, and visualizing magnetometry, X-ray diffraction, and neutron reflectometry data from laboratory instruments.

**No external toolboxes required** -- uses MATLAB built-ins only. Requires **R2021b+** for named arguments.

**Under Development**

Direct porting to Origin using COM protocols to improved creation of production quality figures

A fully python based version is under development.

---

## Quick Start

```matlab
setupToolbox                                % add toolbox to MATLAB path (run once)
data = parser.importAuto('sample.dat');     % auto-detect format and import
dataImportGUI                               % launch interactive GUI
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

### Data Processing
- [[Utilities Reference]]
- [[Plotting Helpers]]
- [[Batch Processing]]

### Export & Integration
- [[CSV Export]]
- [[OriginPro Integration]]
- [[HDF5 Export]]

### Neutron Reflectometry
- [[Neutron Data Guide]]

### Development
- [[Running Tests]]
- [[Design Decisions]]
- [[Contributing]]

---

## Supported Instruments

| Instrument | File Types | Parser |
|---|---|---|
| Quantum Design VSM/DynaCool | `.dat` | `importQDVSM` |
| Quantum Design PPMS (legacy) | `.dat` | `importPPMS` |
| Quantum Design MPMS SQUID | `.dat` | `importMPMS` |
| Lake Shore VSM/Cryostat | `.csv`, `.dat` | `importLakeShore` |
| Rigaku SmartLab | `.raw` | `importRigaku_raw` |
| PANalytical/Malvern | `.xrdml` | `importXRDML` |
| Bruker D8 | `.brml`, `.raw` | `importBruker` |
| NCNR Reflectometer | `.refl`, `.pnr`, `.datA-.datD` | `importNCNR*` |
| Generic lab data | `.csv`, `.tsv`, `.txt` | `importCSV` |
| Spreadsheets | `.xlsx`, `.xls`, `.ods` | `importExcel` |
