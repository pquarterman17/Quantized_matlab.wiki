# GUI Overview

`dataImportGUI` is the interactive frontend for the toolkit. It combines file browsing, data preview, corrections, peak analysis, and export into a single `uifigure` window.

```matlab
dataImportGUI
```

## Layout

The GUI is organized into three horizontal rows:

```
┌──────────────────────────────────────────────────────────────┐
│  Row 1: Toolbar — file browser, dataset list, channel        │
│         selectors, plot options, axes controls                │
├──────────────────────────────────────────────────────────────┤
│  Row 2: Plot Preview — interactive axes with zoom, pan,      │
│         annotations, cursor readout                          │
├───────────────────┬────────────┬──────────────┬──────────────┤
│  Row 3: Correct.  │ Axes &     │ Peak         │ Save /       │
│  Panel            │ Appearance │ Analysis     │ Export       │
└───────────────────┴────────────┴──────────────┴──────────────┘
```

Row 2/3 border is **resizable** -- drag the horizontal border to allocate more space to the plot or the analysis panels. The vertical border between the Corrections panel and Axes panel is also draggable.

## Importing Data

**File browser:** Click **Browse** or drag-and-drop files onto the GUI (R2023a+). Multiple files can be loaded simultaneously.

**Auto-detection:** The GUI uses the same `importAuto` logic as the command line. Format is determined from extension and file content.

**Dataset list:** All loaded files appear in a searchable, multi-select listbox. Each entry shows:
- Parser badge: `[XRD]`, `[MAG]`, `[NR]`, `[DAT]`
- Filename (or custom legend name if set)

## Plot Preview

- **X/Y channel selectors:** Choose which columns to plot from the loaded data
- **Plot style:** Line, scatter, or line+points
- **Log scale:** Toggle log X and/or log Y independently
- **Second Y-axis:** Select additional columns for the right Y-axis
- **Waterfall mode:** Stack multiple datasets with configurable vertical offset
- **Colormap:** Choose from 18+ colormaps (jet, parula, viridis, plasma, etc.) for multi-dataset plots
- **Zoom:** Click-drag a rectangle to zoom in; double-click to reset
- **Annotations:** Toggle annotation mode, click on the plot to add text labels

## Dataset Management

- **Search/filter:** Type in the search box to filter the dataset list
- **Multi-select:** Hold Ctrl/Shift to select multiple datasets for overlay plotting
- **Merge:** Combine selected datasets into one
- **Visibility toggle:** Hide/show individual datasets without removing them
- **Legend names:** Set custom display names per dataset
- **Dataset colors:** Pick line color per dataset
- **Reorder:** Drag datasets in the list to change plot order

## Panels

### Corrections & Analysis
See [[Corrections & Analysis]] for:
- X/Y offset, background subtraction, smoothing
- Data trimming, normalization
- Undo, batch-apply, show raw toggle

### Peak Analysis
See [[Peak Fitting]] for:
- Peak detection (auto or manual pick)
- Lorentzian fitting
- Peak table with center, FWHM, height, area

### Axes & Appearance
- Axis limit overrides (min/max for X, Y, Y2)
- Custom axis labels and title
- Tick notation format (auto, scientific, fixed, exponent suppression)
- Legend name and color per dataset
- Right Y-axis controls (toggle, label, format, color)

### Save / Export
See [[CSV Export]], [[OriginPro Integration]], [[HDF5 Export]] for:
- CSV format selector (Standard / Origin ASCII)
- Save CSV, Browse, Batch Export
- Export to Figure (full MATLAB toolbar)
- Copy Plot to Clipboard (image)
- Copy Data to Clipboard (tab-delimited, Origin-ready)
- Send to Origin (COM automation with clipboard fallback)
- Save/Export Figure (PNG, PDF, SVG, TIFF)
- HDF5 export
- Session save/load (.mat)

## Keyboard & Mouse Shortcuts

| Action | Gesture |
|---|---|
| Zoom in | Click-drag rectangle on plot |
| Reset zoom | Double-click on plot |
| Add annotation | Enable annotation mode checkbox, then click on plot |
| Delete annotation | Right-click on annotation |
| Resize panels | Drag the borders between panels |

## Session Persistence

Click **Save Session** to write all loaded datasets, corrections, peaks, axis limits, and UI settings to a `.mat` file. **Load Session** restores everything. Session files are typically ~100-300 KB per loaded dataset.
