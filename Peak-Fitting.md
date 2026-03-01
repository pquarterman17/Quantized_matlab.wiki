# Peak Fitting

The Peak Analysis panel provides interactive peak detection and Lorentzian fitting, primarily designed for XRD Bragg peaks but usable for any peaked data.

## Workflow

1. **Load XRD data** (or any data with peaks)
2. **Detect or pick peaks:**
   - **Auto-detect:** Finds peaks automatically using prominence-based detection
   - **Pick mode:** Click directly on the plot to place peak markers manually
3. **Fit peaks:** Lorentzian model fit refines center, FWHM, height, and area
4. **Review:** Peak table shows all parameters; peaks are drawn as markers on the plot

## Peak Table Columns

| Column | Description |
|---|---|
| Center | Peak position (x-axis units) |
| FWHM | Full width at half maximum |
| Height | Peak height above baseline |
| Area | Analytical integral of the fitted profile |
| Status | `'detected'`, `'fitted'`, or `'manual'` |

## Lorentzian Model

Peaks are fitted to a Lorentzian (Cauchy) profile:

```
I(x) = H * (w/2)^2 / ((x - x0)^2 + (w/2)^2)
```

where:
- `x0` = center position
- `w` = FWHM
- `H` = peak height

The analytical area is: `A = pi * H * w / 2`

This model is appropriate for XRD Bragg peaks, which typically exhibit Lorentzian line shapes due to crystallite size broadening.

## Peak Persistence

Peaks are stored per-dataset in `ds.peaks` as a struct array:

```matlab
ds.peaks(i).center     % fitted center position
ds.peaks(i).fwhm       % fitted FWHM
ds.peaks(i).height     % fitted height
ds.peaks(i).area       % analytical integral
ds.peaks(i).status     % 'detected', 'fitted', 'manual'
```

Peaks are saved with sessions (Save Session) and exported with HDF5.

## Tips

- **Zoom first:** Zoom into the peak region before auto-detect for better results
- **Baseline:** Apply background subtraction before peak fitting for accurate heights
- **Multiple peaks:** Each dataset maintains its own independent peak list
- **Delete peaks:** Right-click on a peak marker to remove it
