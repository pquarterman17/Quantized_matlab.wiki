# Corrections & Analysis

The Corrections panel in the GUI provides a non-destructive pipeline for cleaning up raw data before export. All corrections are applied in sequence and stored per-dataset.

## Correction Pipeline

Corrections are applied in this order:

```
Raw data → Trim → X offset → Y offset → BG subtract → Smooth → Normalize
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

### Smoothing
Moving-average or Gaussian kernel smoothing. Set the **Window** size (number of points). Uses mirror-padded edges to avoid boundary artifacts. No Signal Processing Toolbox required.

### Normalization
Dropdown with options:
- **None** -- no normalization
- **Peak** -- divide by maximum value (peak = 1.0)
- **Range** -- scale to [0, 1]
- **Z-score** -- subtract mean, divide by standard deviation
- **Area** -- normalize by integrated area (trapz)

## Batch Operations

- **Apply to All:** Copy the current dataset's correction parameters (offsets, BG, smoothing) to all loaded datasets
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
ds.undoState    % snapshot for undo (corrData + all parameters)
```

Switching between datasets restores each dataset's correction state.
