# EM Image Viewer Overview

`FermiViewer` is the electron-microscopy image viewer shipped with the Quantized MATLAB toolbox. It is a standalone `uifigure` application — independent from `BosonPlotter` — designed for fast inspection, measurement, contrast work, and light analysis of TEM/STEM/SEM images without any external MATLAB toolboxes.

```matlab
FermiViewer                % launch interactively
api = FermiViewer();       % headless API for scripts and tests
```

If you are looking for the exhaustive feature reference, see [[EM Image Viewer]]. This page is the short orientation.

---

## What it is for

- **Quick look** at TIFF / DM3 / DM4 / RAW micrographs, including multi-page TIFF stacks and FEI/Thermo Fisher metadata.
- **Measurements** — calibrated distance, angle, polyline length, line profile, ROI statistics — all with draggable endpoints and an undo stack.
- **Contrast and filtering** — window/level, auto/percentile, CLAHE, Gaussian, median, unsharp mask, Butterworth, plane levelling.
- **Analysis** — FFT with draggable mask, lattice measurement, diffraction spot indexing, EELS tools, EDS composite mode, particle analysis.
- **Publication output** — scale bars, colormaps, figure-panel builder, GIF export, and copy-to-clipboard.

## What it is *not*

- Not a reflectometry or 1-D plot GUI — use [[GUI Overview|BosonPlotter]] for that.
- Not a replacement for DigitalMicrograph or Velox — it is a fast local viewer, not a full DM script environment.
- Not dependent on the Image Processing or Statistics Toolboxes. Every algorithm has a built-in-only implementation.

## Architecture at a glance

```
                ┌──────────────┐
  file on disk ─▶   parser     ─▶ unified data struct
                └──────────────┘         │
                                         ▼
                               ┌───────────────────┐
                               │ appData.images{…} │
                               └───────────────────┘
                                         │
                rawPixels ─▶ filteredPixels ─▶ displayImg
                                         │
                                         ▼
                                   main axes (ax)
```

- **`rawPixels`** — untouched pixel data from the parser.
- **`filteredPixels`** — result of any spatial filters (Gaussian, CLAHE, etc.).
- **`displayImg`** — what the axes actually shows (after contrast stretch / colormap / EDS composite).

The triad `displayImage() / clearDisplay() / setToolsEnabled()` is the single entry point for refreshing the GUI after any state change. See the architecture doc for full details.

## Launching

| Goal | Command |
|---|---|
| Interactive viewer | `FermiViewer` |
| Scripted / headless | `api = FermiViewer();` then `api.loadImages({...})`, `api.setContrast(...)`, etc. |
| Load one file immediately | `FermiViewer('path/to/image.dm4')` |
| From BosonPlotter | Use the *Open in EM Viewer* button on an imaging-compatible dataset |

## Supported formats (short list)

| Extension | Notes |
|---|---|
| `.tif`, `.tiff` | 8/16/32-bit, multi-page stacks, FEI/Thermo Fisher tag 34682 auto-parsed |
| `.dm3`, `.dm4` | Gatan DigitalMicrograph; pixel calibration + ImageTags metadata |
| `.raw` | Headerless binary; dimensions must be supplied explicitly (no GUI auto-open) |

Full parser details: [[Parser Reference]] and [[Supported File Formats]].

## Where to go next

- [[EM Image Viewer]] — full feature reference (contrast, filters, measurements, FFT, EDS, EELS, diffraction, stack navigator, export).
- [[Imaging Utilities]] — the `+imaging` package that powers the viewer's algorithms (also callable directly from scripts).
- [[EDS Composite Mode]] — focused guide to multi-channel false-colour compositing.
- [[Unified Data Struct]] — the `.time / .values / .labels / .units / .metadata` contract shared across the toolbox.
- [[Running Tests]] — the `em`, `emgui`, `eds`, `eels`, `eels_adv`, `diff_sim`, `diffindex` groups cover this GUI.
