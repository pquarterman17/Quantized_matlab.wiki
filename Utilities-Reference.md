# Utilities Reference

The `+utilities` package provides data processing functions that work with the [[Unified Data Struct]] or raw numeric arrays.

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
- `'range'` -- scale each column to [0, 1]: `(y - min) / (max - min)`
- `'peak'` -- divide each column by its maximum: `y / max(y)`
- `'zscore'` -- subtract mean, divide by std: `(y - mean) / std`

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
