# Advanced Figure Builder

The Figure Builder creates publication-ready multi-panel and specialty figures from loaded datasets. Access it from BosonPlotter → Tools → **Figures...** button.

<!-- screenshot: Figure Builder dialog -->

## Figure Types

### Multi-Panel
NxM grid layout with per-panel dataset/channel assignment. Supports row/column spanning and dual Y axis per panel. Linked cursor tracks across all panels on hover.

### Quick Grid
One dataset per cell, auto-tiled in a grid layout. Linked cursor across panels.

### Waterfall
Stacked offset traces with right-edge labels. Configurable vertical offset between traces.

### Overlay + Residual
Two-panel figure: top panel shows overlaid datasets, bottom panel shows A-B difference (residual).

### Normalized Overlay
Overlay datasets with normalization options: peak, range, z-score, or area normalization. Optional X alignment (shift to common peak position).

### Before / After
Side-by-side panels showing raw vs corrected data for the same dataset.

### Parameter Evolution
Track peak metrics (center, FWHM, height, area) across a series of datasets. Useful for temperature or field sweeps.

### Broken Axis
Split X or Y axis with a visible gap and diagonal break marks. Useful for data with widely separated features.

### Confidence Band
Mean±std or median±IQR shaded band computed from N repeat datasets. Uses `utilities.confidenceBand()`.

## Global Options
- **Journal templates:** APS, Nature, ACS — presets for figure dimensions, fonts, line widths
- **Error style:** Error bars or shaded band
- **Grayscale mode:** Line-style + marker cycling for B&W journals
- **Font:** Choose font family and size
- **Dimensions:** Width × height in inches/cm

## Asymmetric Error Bars
Auto-detects separate upper/lower error columns (e.g., `dR+`/`dR-`, `Rerr+`/`Rerr-`) and renders as asymmetric error bars or asymmetric shaded bands.

## Post-Generation Toolbar
Every output figure gets an annotation toolbar:
- H/V reference lines
- Shaded regions
- Text/arrow annotations
- Peak labels
- Inset zoom

Multi-Panel and Quick Grid figures also get a **linked cursor** (vertical line tracking across all panels on hover).
