# Unified Data Struct

Every parser returns a struct with the same fields. This guarantees that GUI code, plotting helpers, and export functions work identically regardless of which instrument produced the data.

## Fields

```matlab
data.time       % [Nx1] numeric vector or datetime array — the x-axis
data.values     % [NxM] numeric matrix — M data channels, N points each
data.labels     % {1xM} cell array of strings — channel names
data.units      % {1xM} cell array of strings — unit for each channel
data.metadata   % struct — source file info and instrument parameters
```

## Metadata Fields

Every parser populates these core metadata fields:

```matlab
data.metadata.filename       % string — full path to source file
data.metadata.source         % string — short description (e.g., 'sample_MvsH.dat')
data.metadata.importDate     % datetime — when the file was imported
data.metadata.parserName     % string — parser function name (e.g., 'importQDVSM')
data.metadata.xColumnName    % string — x-axis label (e.g., 'Magnetic Field')
data.metadata.xColumnUnit    % string — x-axis unit (e.g., 'Oe')
```

### Parser-specific metadata

Additional instrument details are stored in `data.metadata.parserSpecific`:

```matlab
% XRD parsers
data.metadata.parserSpecific.wavelength     % X-ray wavelength (Angstrom)
data.metadata.parserSpecific.anode          % anode material ('Cu', 'Co', ...)
data.metadata.parserSpecific.detector       % detector name

% QD magnetometry
data.metadata.parserSpecific.sampleName     % from [Header] block
data.metadata.parserSpecific.fieldRange     % [min, max] field (Oe)

% Neutron reflectometry
data.metadata.parserSpecific.polarization   % '++', '+-', '-+', '--', or ''
data.metadata.parserSpecific.xUnit          % '1/A' for Q
data.metadata.parserSpecific.intensity      % scaling factor
data.metadata.parserSpecific.background     % background level
```

### 2D area-detector extension (`importXRDML` only)

When a PANalytical XRDML file contains multi-frame area-detector data, `data.metadata.parserSpecific` gains additional fields:

```matlab
data.metadata.parserSpecific.is2D           % logical — true for area-detector files, false for 1D

% 2D map struct (only present when is2D == true)
map = data.metadata.parserSpecific.map2D;
map.intensity   % [N×M] double — N Omega frames × M detector pixels (cps or counts)
map.axis1       % [N×1] scanned motor positions (e.g. Omega, deg)
map.axis1Name   % string — motor name (e.g. 'Omega')
map.axis1Unit   % string — motor unit (e.g. 'deg')
map.axis2       % [1×M] detector strip positions (2Theta, deg)
map.axis2Name   % string — detector axis name (e.g. '2Theta')
map.axis2Unit   % string — detector axis unit (e.g. 'deg')
map.Qx          % [N×M] double — reciprocal-space Qx grid (Å⁻¹); present when wavelength available
map.Qz          % [N×M] double — reciprocal-space Qz grid (Å⁻¹); present when wavelength available

% 1D fallback: data.time / data.values hold the integrated profile sum(intensity, 1)'
```

### EM image extension (`importTIFF`, `importDM3`, `importRawImage`)

EM image parsers store pixel data and calibration in `data.metadata.parserSpecific.imageData`:

```matlab
img = data.metadata.parserSpecific.imageData;
img.pixels      % [H×W] or [H×W×3] numeric array — raw pixel intensities
img.pixelSize   % scalar — calibrated pixel size (NaN when unknown)
img.pixelUnit   % string — calibration unit (e.g., 'nm', 'um', 'A')
img.calibrated  % logical — true when instrument metadata provided a pixel size
img.nFrames     % integer — number of frames (> 1 for multi-page TIFF stacks)
```

`data.time` and `data.values` hold a linearised summary (pixel index / mean row intensity) so that generic toolkit functions remain compatible, but image analysis should operate directly on `img.pixels`.

## Example: Accessing Data

```matlab
data = parser.importQDVSM('sample.dat', 'XAxis', 'field', 'YAxis', {'moment', 'stderr'});

% x-axis
H = data.time;                      % [Nx1] field values in Oe

% y-channels
M    = data.values(:, 1);           % Moment (emu)
dM   = data.values(:, 2);           % Std error (emu)

% labels
data.labels                          % {'Moment', 'M. Std. Err.'}
data.units                           % {'emu', 'emu'}

% metadata
data.metadata.parserName             % 'importQDVSM'
data.metadata.xColumnUnit            % 'Oe'
```

## Example: Creating a Custom Struct

If you have data from a custom source, you can build a compatible struct using `parser.createDataStruct`:

```matlab
x = linspace(0, 90, 500)';
y = [sind(x), cosd(x)];

data = parser.createDataStruct(x, y, ...
    'Labels',   {'sin(x)', 'cos(x)'}, ...
    'Units',    {'', ''}, ...
    'Metadata', struct( ...
        'filename',    'synthetic.mat', ...
        'source',      'generated', ...
        'importDate',  datetime('now'), ...
        'parserName',  'custom', ...
        'xColumnName', 'Angle', ...
        'xColumnUnit', 'deg'));
```

This struct will work with all toolkit functions: `utilities.normalize`, `plotting.formatAxes`, the GUI, and all export paths.

## Design Rationale

- **`.time` for x-axis**: Named for historical reasons (earliest parsers were time-series). Holds any independent variable (field, angle, Q, temperature).
- **`.values` as a matrix**: Enables vectorized operations across channels. Column index matches the `labels` and `units` cell arrays.
- **Separate `.labels` and `.units`**: Allows formatting like `"Moment (emu)"` at display time without parsing strings.
- **`.metadata` as a struct**: Extensible without breaking existing code. Parsers add instrument-specific fields under `.parserSpecific`.
