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
