# GUI Overview

<!-- screenshot: BosonPlotter main window -->

`BosonPlotter` is the interactive frontend for the toolkit. It combines file browsing, data preview, corrections, peak analysis, figure building, and export into a single `uifigure` window.

```matlab
BosonPlotter    % launch the interactive GUI
```

## Layout

The GUI is organized into three horizontal rows:

```
┌──────────────────────────────────────────────────────────────┐
│  Row 1: Toolbar — file browser, dataset list, channel        │
│         selectors, plot options, axes controls               │
├──────────────────────────────────────────────────────────────┤
│  Row 2: Plot Preview — interactive axes with zoom, pan,      │
│         annotations, cursor readout                          │
├───────────────────┬────────────┬──────────────┬──────────────┤
│  Row 3: Correct.  │ Axes &     │ (Peak panel  │ Save /       │
│  Panel            │ Appearance │  in peakFig) │ Export       │
└───────────────────┴────────────┴──────────────┴──────────────┘
```

Row 2/3 border is **resizable** — drag the horizontal border to allocate more space to the plot or the analysis panels. The vertical border between the Corrections panel and Axes panel is also draggable.

For 2D XRDML area-detector data, the right side of Row 3 gains a **2D Map panel** in place of the standard channel selectors.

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
- **Second Y-axis:** Select additional columns for the right Y-axis with independent label, format, and color controls
- **Waterfall mode:** Stack multiple datasets with configurable vertical offset and right-edge labels
- **Colormap:** Choose from 18+ colormaps (jet, parula, viridis, plasma, etc.) for multi-dataset plots
- **Overlay mode:** Enable the **Overlay** checkbox to plot all selected datasets on shared axes with a unified legend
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
- Transform/derivative dropdown (None, dY/dX, d²Y/dX², ∫Y dx, dlog/dlog)
- Data trimming, normalization (including area normalization)
- Undo, batch-apply, show raw toggle

### Peak Analysis
Peak detection and fitting live in a **separate uifigure window** (`peakFig`). See [[Peak Fitting]] for:
- Auto Find, Add Peak, and Click-Remove buttons (remain in corrections panel)
- **Peaks...** button opens the peak window on demand
- Peak table, fitting controls, export, and crystallography tools inside `peakFig`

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

## Advanced Tools

### Data Cursor
Click the **Cursor** button to enter cursor mode. Click on any plotted point to snap to the nearest data point and display (x, y) coordinates. Click a second point to display the delta (Δx, Δy) between the two points. Click again to reset.

### Dataset Math
Open via **Math...** button. Combines two loaded datasets using element-wise operations with automatic interpolation to a common x-grid:

| Operation | Description |
|---|---|
| `A+B` | Sum |
| `A-B` | Difference |
| `A*B` | Product |
| `A/B` | Ratio |
| `(A-B)/(A+B)` | Asymmetry |

The result is appended as a new dataset. Interpolation method is selectable (linear, pchip, spline).

### Multi-Dataset Overlay
Enable the **Overlay** checkbox and select any combination of datasets from the list. All selected datasets are drawn on shared axes with a unified legend. Each dataset retains its own corrections and color.

### Plot Templates
Open via **Templates...** button. Save the current axis limits, corrections, labels, and scale as a named preset to a `.mat` file. Load a template to apply those settings to the currently active dataset. Useful for reproducing figure formatting across sessions.

### Batch Figure Export
Open via **Batch Figs...** button. Exports every loaded dataset as an individual figure file (PNG, PDF, SVG, or EPS) using the selected journal template. Auto-contrast and axis formatting are applied per dataset. Output filenames mirror the dataset names.

## Advanced Figure Builder

<!-- screenshot: Figure Builder dialog -->

Open via **Tools → Figures...** button. A popup dialog with 8 figure types for publication-ready output.

| Figure Type | Description |
|---|---|
| **Multi-Panel** | NxM grid with per-panel dataset and channel selection, row/col span, dual Y axis support |
| **Quick Grid** | One dataset per cell, auto-tiled layout |
| **Waterfall** | Stacked offset traces with right-edge labels |
| **Overlay + Residual** | Two-panel: data overlay on top, A−B difference below |
| **Normalized Overlay** | Peak, range, z-score, or area normalization with optional X alignment |
| **Before / After** | Side-by-side raw vs corrected comparison |
| **Parameter Evolution** | Track peak metrics (center, FWHM, height, area) across ordered datasets |
| **Broken Axis** | Split X or Y axis at a gap with diagonal break marks |
| **Confidence Band** | Mean±std or median±IQR shaded band from N repeat datasets |

**Global options:** journal templates (APS, Nature, ACS), error style (bars or shaded band), grayscale mode (cycles line style and marker instead of color), font family, figure dimensions.

**Post-generation toolbar** on every output figure: horizontal/vertical reference lines, shaded regions, text and arrow annotations, peak labels, inset zoom box.

**Multi-Panel and Quick Grid** figures additionally provide a linked cursor — a vertical tracking line that moves across all panels simultaneously on mouse hover.

**Asymmetric error bars:** The Figure Builder auto-detects separate upper/lower error columns (e.g., `dR+`/`dR−`, `Rerr+`/`Rerr−`) and renders them as asymmetric error bars or asymmetric shaded bands.

## 2D Map Panel (XRDML Area-Detector Data)

When a PANalytical XRDML file containing multi-frame area-detector data is loaded, the right column of the corrections row switches to a **2D Map panel** with:

- **Intensity scale:** Linear or Log₁₀
- **Colorbar min/max:** Override the auto-scaled range
- **Colormap selector:** 10 options — parula, viridis, plasma, inferno, hot, jet, turbo, gray, bone, copper
- **Q-space toggle:** Switch between angle-space (ω vs 2θ) and reciprocal-space (Qx vs Qz) display when wavelength is present in the file
- **Profile extraction:** Click on the map to extract a row (rocking curve) or column (2θ scan) into the standard 1D plot

The 1D plot panel simultaneously shows the integrated profile (sum across detector strips) as a fallback view.

## Keyboard & Mouse Shortcuts

| Action | Shortcut |
|---|---|
| Open file | Ctrl+O |
| Save figure | Ctrl+S |
| Undo | Ctrl+Z |
| Auto-contrast (EM viewer) | A |
| Fit to window | F |
| Zoom in / out | + / − |
| Zoom in (plot) | Click-drag rectangle |
| Reset zoom | Double-click on plot |
| Add annotation | Enable annotation mode checkbox, then click on plot |
| Delete annotation | Right-click on annotation |
| Resize panels | Drag the borders between panels |

## Session Persistence

Click **Save Session** to write all loaded datasets, corrections, peaks, axis limits, and UI settings to a `.mat` file. **Load Session** restores everything. Session files are typically ~100–300 KB per loaded dataset.
