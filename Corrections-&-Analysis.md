# Corrections & Analysis

The Corrections panel in `BosonPlotter` provides a non-destructive pipeline for cleaning up raw data before export. All corrections are applied in sequence and stored per-dataset.

## Correction Pipeline

Corrections are applied in this order:

```
Raw data → Trim → X offset → Y offset → BG subtract → Smooth → Transform → Normalize
```

Each step is independent. You can apply any combination.

## Available Corrections

### Data Trim
Crop the x-axis range. Set **X Trim Min** and/or **X Trim Max** to restrict data to a specific region. Applied as the first step before all other corrections.

### X/Y Offset
Shift data along either axis:
- **X Offset:** adds a constant to all x values (e.g., correct a 2theta zero error)
- **Y Offset:** adds a constant to all y values (additive for most data; multiplicative for neutron reflectivity)

### Background Subtraction
Two modes:
1. **Linear background:** Set slope and intercept manually. The function `y_corrected = y - (slope * x + intercept)` is applied.
2. **Background file:** Load a separate measurement as the background reference. The GUI interpolates the background data onto the current x-grid using `interp1` (linear, extrapolate to zero) and subtracts it.

**One-click BG:** The "Set Active as BG" button uses the currently selected dataset as the background reference for all other datasets.

**Polynomial background estimation** is also available programmatically via `utilities.estimateBackground`, which fits a polynomial to user-specified baseline regions and returns the estimated background curve for subtraction.

### Smoothing
Moving-average or Gaussian kernel smoothing. Set the **Window** size (number of points). Uses mirror-padded edges to avoid boundary artifacts. No Signal Processing Toolbox required.

### Transform / Derivative

The **Transform** dropdown applies a mathematical operation to the (already smoothed) y-data. Five options:

| Option | Description |
|---|---|
| **None** | No transform — display y-data as-is |
| **dY/dX** | First numerical derivative; useful for finding inflection points and transition temperatures |
| **d²Y/dX²** | Second numerical derivative; sharpens peak positions |
| **∫Y dx** | Cumulative trapezoidal integral; useful for converting dM/dH → M(H) |
| **dlog/dlog** | Logarithmic derivative d(log Y)/d(log X); slope gives the local power-law exponent |

Transforms are computed by `utilities.derivative`, `utilities.cumulativeIntegral`, and `utilities.logDerivative` respectively. Optional pre-smoothing is available for noisy derivatives.

### Normalization
Dropdown with options:
- **None** — no normalization
- **Peak** — divide by maximum value (peak = 1.0)
- **Range** — scale to [0, 1]
- **Z-score** — subtract mean, divide by standard deviation
- **Area** — normalize by integrated area (`trapz`); useful when comparing spectra with different acquisition times or beam currents

## Batch Operations

- **Apply to All:** Copy the current dataset's correction parameters (offsets, BG, smoothing, transform, normalization) to all loaded datasets. When working with Excel files that contain multiple sheets, a sheet-selection dialog appears so you can choose which sheets the corrections apply to.
- **Undo:** Revert the most recent correction (one level of undo per dataset)
- **Reset:** Clear all corrections and return to raw data
- **Show Raw:** Toggle overlay of the raw (uncorrected) data in a desaturated color behind the corrected curve

## Region Statistics

When using the zoom box to select a region, the GUI displays statistics for the selected area:
- Mean, standard deviation, minimum, maximum of the y-values within the selected x-range

## Per-Dataset Storage

Each dataset independently stores:
```matlab
ds.corrData     % corrected data struct (or empty if no corrections)
ds.xOff         % x offset value
ds.yOff         % y offset value
ds.bgSlope      % background slope
ds.bgInt        % background intercept
ds.xTrimMin     % x-axis trim minimum
ds.xTrimMax     % x-axis trim maximum
ds.axLims       % per-dataset axis limit strings (restored on dataset switch)
ds.undoState    % snapshot for undo (corrData + all parameters)
```

Switching between datasets restores each dataset's correction state, including axis zoom levels.
