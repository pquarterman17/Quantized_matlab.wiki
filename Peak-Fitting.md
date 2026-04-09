# Peak Fitting

<!-- screenshot: Peak Analysis window -->

`BosonPlotter` provides interactive peak detection and fitting, primarily designed for XRD Bragg peaks but usable for any peaked data. Peak analysis is split between the main corrections panel (where you interact with the plot) and a **dedicated Peak Analysis window** (`peakFig`) that holds the table, fitting controls, export buttons, and crystallography tools.

## Workflow

1. **Load data** (XRD, magnetometry, or any data with peaks)
2. **Detect or pick peaks** using the buttons in the corrections panel:
   - **Auto Find:** Prominence-based automatic peak detection across the visible x-range
   - **Add Peak:** Click-to-place mode — click directly on the plot to drop a peak marker
   - **Click-Remove:** Click on an existing marker to delete that peak
3. **Open the Peak Analysis window:** Click **Peaks...** in the corrections panel (the window also opens automatically after Auto Find)
4. **Fit peaks** inside the peak window: Lorentzian fitting refines center, FWHM, height, and area
5. **Review and export:** Peak table inside the window shows all parameters; export to CSV or clipboard

Closing the Peak Analysis window hides it (`Visible='off'`) rather than destroying it. Peaks and markers on the main axes are unaffected. Click **Peaks...** to bring it back.

## Peak Mode

`appData.peakMode` tracks the active analysis context:

| Mode | Description |
|---|---|
| `'xrd'` | XRD Bragg peak mode — d-spacing and crystallite size tools visible |
| `'reflectometry'` | Neutron/X-ray reflectometry mode — Kiessig fringe and thickness tools visible |
| `'none'` | Generic peak fitting — crystallography tools hidden |

`configurePeakWindowForMode(mode)` shows and hides the appropriate controls inside `peakFig` when the mode changes (e.g., on dataset switch). `showPeakWindow()` refreshes the table and brings the window to front.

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

## Pseudo-Voigt Model

For peaks requiring a mixed Gaussian–Lorentzian shape (e.g., instrument-broadened XRD peaks or spectroscopy lines), `utilities.pseudoVoigt` provides an eta-weighted profile:

```matlab
y = utilities.pseudoVoigt(x, x0, fwhm, height, eta);
% eta = 0 → pure Gaussian; eta = 1 → pure Lorentzian
```

This function is available for scripted fitting workflows but is not yet exposed as a GUI fitting option.

## Peak Detection Utilities

### `utilities.findPeaksRobust`
Prominence-based peak detection that works without the Signal Processing Toolbox. Called internally by Auto Find.

```matlab
peaks = utilities.findPeaksRobust(x, y, 'MinProminence', 50, 'MinWidth', 0.05);
```

Returns a struct array with `.center`, `.height`, `.prominence`, `.width` fields.

### `utilities.estimateBackground`
Polynomial background estimation for XRD and spectroscopy data. Fits a polynomial to user-specified baseline regions and returns a smooth background curve for subtraction before peak fitting.

```matlab
bg = utilities.estimateBackground(x, y, 'BaselineRegions', [20 25; 60 65], 'Order', 2);
yCorrected = y - bg;
```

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

- **Zoom first:** Zoom into the peak region before Auto Find for better results on crowded spectra
- **Baseline:** Apply background subtraction before peak fitting for accurate heights and areas — use `utilities.estimateBackground` for polynomial baseline removal
- **Multiple peaks:** Each dataset maintains its own independent peak list; switching datasets switches the peak table in `peakFig`
- **Delete peaks:** Use Click-Remove mode in the corrections panel, or right-click a peak marker on the plot
- **Derivatives:** Use the dY/dX or d²Y/dX² transform (Corrections panel) to sharpen peak positions before Auto Find on broad or overlapping peaks
