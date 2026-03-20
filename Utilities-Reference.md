# Utilities Reference

The `+utilities` package provides 15 data processing functions that work with the [[Unified Data Struct]] or raw numeric arrays. No external toolboxes required.

---

## utilities.normalize

Normalize data columns independently.

```matlab
out = utilities.normalize(y)                          % default: range [0,1]
out = utilities.normalize(y, 'Method', 'peak')        % peak = 1.0
out = utilities.normalize(y, 'Method', 'zscore')      % zero mean, unit variance
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Method` | string | `'range'` | Normalization method: `'range'`, `'peak'`, `'zscore'` |

**Methods:**
- `'range'` — scale each column to [0, 1]: `(y - min) / (max - min)`
- `'peak'` — divide each column by its maximum: `y / max(y)`
- `'zscore'` — subtract mean, divide by std: `(y - mean) / std`

NaN values are ignored in all calculations. Each column is normalized independently.

---

## utilities.smoothData

Smooth data using a moving window kernel. No Signal Processing Toolbox required.

```matlab
out = utilities.smoothData(y)                          % default: moving average, window=5
out = utilities.smoothData(y, 'Window', 9)             % 9-point window
out = utilities.smoothData(y, 'Method', 'gaussian')    % Gaussian kernel
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Window` | int | `5` | Kernel width (number of points; must be odd) |
| `Method` | string | `'moving'` | Kernel type: `'moving'` (box) or `'gaussian'` |

Uses mirror-padded edges to avoid boundary artifacts. Implemented with `conv()` for efficiency.

---

## utilities.convertUnits

Convert between common laboratory units.

```matlab
[out, outUnit] = utilities.convertUnits(value, fromUnit, toUnit)
```

**Supported conversions:**

| Category | Units |
|---|---|
| Magnetic field | `'Oe'`, `'T'`, `'mT'`, `'kOe'`, `'A/m'` |
| Magnetic moment | `'emu'`, `'A*m^2'`, `'J/T'`, `'memu'`, `'uemu'` |
| Temperature | `'K'`, `'C'`, `'F'` |
| Angle | `'deg'`, `'rad'`, `'mrad'` |
| Length | `'m'`, `'cm'`, `'mm'`, `'um'`, `'nm'`, `'A'` (Angstrom) |

**Example:**

```matlab
H_Oe = 50000;
[H_T, unit] = utilities.convertUnits(H_Oe, 'Oe', 'T');
% H_T = 5.0, unit = 'T'

[T_C, ~] = utilities.convertUnits(300, 'K', 'C');
% T_C = 26.85
```

---

## utilities.derivative

Compute numerical first or second derivative of Y with respect to X, with optional pre-smoothing.

```matlab
dydx   = utilities.derivative(x, y)                        % dY/dX (first derivative)
d2ydx2 = utilities.derivative(x, y, 'Order', 2)            % d²Y/dX² (second derivative)
dydx   = utilities.derivative(x, y, 'PreSmooth', 5)        % smooth before differentiating
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Order` | int | `1` | Derivative order: `1` or `2` |
| `PreSmooth` | int | `0` | Window size for Gaussian pre-smoothing (0 = disabled) |

Uses central differences on the interior and one-sided differences at the boundaries. Non-uniform x spacing is handled correctly.

**Example:**

```matlab
% Locate the field at which susceptibility is maximum
dMdH = utilities.derivative(data.time, data.values);
[~, idx] = max(dMdH);
Hc = data.time(idx);
```

---

## utilities.cumulativeIntegral

Compute the cumulative trapezoidal integral ∫Y dx, returning a vector the same length as Y.

```matlab
intY = utilities.cumulativeIntegral(x, y)
```

The first output point is always 0. Uses the trapezoidal rule via `cumsum` of trapezoid areas — no toolbox required.

**Example:**

```matlab
% Integrate a reflectivity curve to get integrated intensity
intR = utilities.cumulativeIntegral(data.time, data.values);
totalIntensity = intR(end);
```

---

## utilities.logDerivative

Compute the logarithmic derivative d(log Y)/d(log X), useful for detecting power-law behavior (e.g., Q⁻⁴ Porod decay in reflectometry).

```matlab
dlogy = utilities.logDerivative(x, y)
dlogy = utilities.logDerivative(x, y, 'PreSmooth', 3)    % smooth before differentiating
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `PreSmooth` | int | `0` | Gaussian smoothing window applied to log(Y) before differentiation |

Both X and Y must be positive. Returns NaN at points where X or Y is non-positive.

**Example:**

```matlab
% Check Porod regime: expect slope ≈ -4
slope = utilities.logDerivative(Q, R, 'PreSmooth', 5);
plot(Q, slope);
yline(-4, '--', 'Porod');
```

---

## utilities.datasetAlgebra

Combine two datasets using arithmetic operations. Interpolates the second dataset onto the x-grid of the first.

```matlab
result = utilities.datasetAlgebra(dsA, dsB, 'A-B')
result = utilities.datasetAlgebra(dsA, dsB, 'A+B')
result = utilities.datasetAlgebra(dsA, dsB, 'A*B')
result = utilities.datasetAlgebra(dsA, dsB, 'A/B')
result = utilities.datasetAlgebra(Rup, Rdown, '(A-B)/(A+B)')           % asymmetry
result = utilities.datasetAlgebra(dsA, dsB, 'A/B', 'InterpMethod', 'pchip')
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `InterpMethod` | string | `'linear'` | Interpolation method: `'linear'`, `'pchip'`, `'spline'`, `'nearest'` |

Inputs `dsA` and `dsB` are unified data structs (`.time`, `.values`, …). The output is a new data struct on `dsA.time`. The `(A-B)/(A+B)` operation is the spin asymmetry formula used in polarized neutron reflectometry.

**Example:**

```matlab
% Compute spin asymmetry from two polarization channels
asym = utilities.datasetAlgebra(Rup, Rdown, '(A-B)/(A+B)', 'InterpMethod', 'pchip');
plot(asym.time, asym.values);
ylabel('Spin Asymmetry');
```

---

## utilities.confidenceBand

Compute a confidence band (mean ± std or median ± IQR) from N repeat datasets, all on a common x-grid.

```matlab
band = utilities.confidenceBand({d1, d2, d3, d4, d5})
band = utilities.confidenceBand({d1, d2, d3}, 'Method', 'mean')
band = utilities.confidenceBand({d1, d2, d3}, 'Method', 'median')
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Method` | string | `'mean'` | `'mean'` (±std) or `'median'` (±IQR) |

**Returns** a struct with fields:
- `.x` — common x-axis vector
- `.center` — mean or median curve
- `.upper` — center + std (or + 0.5·IQR)
- `.lower` — center − std (or − 0.5·IQR)

All input datasets are interpolated onto the x-grid of the first dataset.

**Example:**

```matlab
band = utilities.confidenceBand({d1, d2, d3, d4, d5}, 'Method', 'mean');
fill([band.x; flipud(band.x)], [band.upper; flipud(band.lower)], ...
     'b', 'FaceAlpha', 0.2, 'EdgeColor', 'none');
hold on;
plot(band.x, band.center, 'b-', 'LineWidth', 1.5);
```

---

## utilities.estimateBackground

Estimate a polynomial background under a curve, useful for XRD and spectroscopy data before peak fitting.

```matlab
bg = utilities.estimateBackground(x, y)
bg = utilities.estimateBackground(x, y, 'Order', 3)     % cubic polynomial
bg = utilities.estimateBackground(x, y, 'Order', 1)     % linear baseline
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Order` | int | `2` | Polynomial order (1 = linear, 2 = quadratic, 3 = cubic, …) |

Fits the polynomial to the lower envelope of the data using iterative sigma clipping to exclude peak regions. Returns a vector the same length as `y`.

**Example:**

```matlab
bg = utilities.estimateBackground(data.time, data.values, 'Order', 2);
corrected = data.values - bg;
plot(data.time, corrected);
```

---

## utilities.findPeaksRobust

Detect peaks with prominence filtering. No Signal Processing Toolbox required.

```matlab
[pks, locs] = utilities.findPeaksRobust(y)
[pks, locs] = utilities.findPeaksRobust(y, 'MinProminence', 0.1)
[pks, locs] = utilities.findPeaksRobust(y, 'MinProminence', 0.05, 'MinDistance', 10)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `MinProminence` | double | `0.05` | Minimum peak prominence as fraction of data range |
| `MinDistance` | int | `1` | Minimum spacing between peaks (in samples) |

Returns `pks` (peak values) and `locs` (sample indices). Prominence is computed as the height above the highest valley between a peak and any taller neighbor.

**Example:**

```matlab
[pks, locs] = utilities.findPeaksRobust(intensity, 'MinProminence', 0.08);
hold on;
plot(twoTheta(locs), intensity(locs), 'rv', 'MarkerFaceColor', 'r');
```

---

## utilities.pseudoVoigt

Evaluate a pseudo-Voigt peak shape function (eta-weighted sum of Gaussian and Lorentzian). Useful for XRD peak fitting without the Curve Fitting Toolbox.

```matlab
yfit = utilities.pseudoVoigt(x, center, fwhm, height, eta)
```

**Inputs:**

| Name | Description |
|---|---|
| `x` | x-axis vector |
| `center` | Peak center position |
| `fwhm` | Full width at half maximum |
| `height` | Peak amplitude |
| `eta` | Mixing parameter: 0 = pure Gaussian, 1 = pure Lorentzian |

`eta` is clamped to [0, 1].

**Example:**

```matlab
x = linspace(20, 25, 500);
yfit = utilities.pseudoVoigt(x, 22.5, 0.15, 1000, 0.5);
plot(x, yfit);
xlabel('2\theta (deg)');
```

---

## utilities.writeXRDcsv

Export XRD data to CSV in standard or OriginPro ASCII format.

```matlab
utilities.writeXRDcsv(data, 'scan.csv')
utilities.writeXRDcsv(data, 'scan.csv', Format='standard')
utilities.writeXRDcsv(data, 'scan.csv', Format='origin', Intensity='cps')
utilities.writeXRDcsv(data, 'scan.csv', Intensity='both')
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Format` | string | `'standard'` | Output format: `'standard'` or `'origin'` |
| `Intensity` | string | `'counts'` | Intensity column to export: `'counts'`, `'cps'`, or `'both'` |

The `'origin'` format adds a units row and a long-name row compatible with OriginPro import. See [[OriginPro Integration]] for full details.

**Example:**

```matlab
data = parser.importXRDML('scan.xrdml');
utilities.writeXRDcsv(data, 'scan.csv', Format='origin', Intensity='cps');
```

---

## utilities.exportHDF5

Export data to a self-describing HDF5 file with full metadata.

```matlab
utilities.exportHDF5(data, 'output.h5')
utilities.exportHDF5(data, 'output.h5', ...
    'CorrData',     correctedData, ...
    'Corrections',  struct('xOff', 0.5, 'yOff', 0, 'bgSlope', 0, 'bgInt', 0), ...
    'IncludePeaks', true, ...
    'Peaks',        peakArray)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `CorrData` | struct | `[]` | Corrected data struct |
| `Corrections` | struct | `[]` | Correction parameters (offsets, BG) |
| `IncludePeaks` | logical | `false` | Write peak data |
| `Peaks` | struct array | `[]` | Peak parameters |

**HDF5 structure:**
```
/raw/time          — x-axis data
/raw/values        — y-axis matrix
/raw/labels        — channel names
/raw/units         — unit strings
/corrected/...     — same layout (if CorrData provided)
/corrections/...   — offset and BG parameters
/peaks/...         — fitted peak parameters
/metadata/...      — all metadata fields
```

---

## utilities.toOrigin

Send data to OriginPro via COM automation. See [[OriginPro Integration]] for full documentation.

```matlab
ok = utilities.toOrigin(data)
ok = utilities.toOrigin(data, 'SheetName', 'M_vs_H', 'LogY', true)
```

Returns `true` on success, `false` if Origin is not available (never throws).
