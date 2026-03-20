# Batch Processing

The toolkit provides two batch workflows: general-purpose file import (`batchImport`) and XRD-specific format conversion (`batchConvertXRD`).

---

## scripts.batchConvertXRD

Batch-convert XRD files (`.xrdml`, `.brml`, `.raw`) to CSV. Supports standard CSV and Origin ASCII output formats.

```matlab
results = scripts.batchConvertXRD(input)
results = scripts.batchConvertXRD(input, Format='standard', OutputDir='csv_out/')
```

`input` can be a folder path (auto-discovers all XRD files) or a string/cell array of explicit file paths.

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Format` | string | `'standard'` | `'standard'` (CSV) or `'origin'` (Origin ASCII with 3-row header) |
| `Intensity` | string | `'both'` | `'cps'`, `'counts'`, or `'both'` (two columns) |
| `OutputDir` | string | same as input | Directory for output files |
| `Recursive` | logical | `false` | Search subdirectories for XRD files |
| `IncludeMetadata` | logical | `true` | Prepend `#`-prefixed metadata lines to output |
| `Verbose` | logical | `true` | Print progress to command window |
| `ProgressFcn` | function handle | `[]` | Callback `@(k, n, fname)` for GUI progress bars |

**Output:** struct array with fields:

| Field | Description |
|---|---|
| `.name` | Source filename |
| `.outputFile` | Full path of written CSV |
| `.error` | Error message (or `''` on success) |

### Example: Convert a folder

```matlab
results = scripts.batchConvertXRD('xrd_data/', ...
    Format='standard', Intensity='both', OutputDir='csv_out/');

nOk  = sum(cellfun(@isempty, {results.error}));
nErr = sum(~cellfun(@isempty, {results.error}));
fprintf('Converted: %d OK, %d errors\n', nOk, nErr);
```

### Example: Origin ASCII with CPS only

```matlab
results = scripts.batchConvertXRD('xrd_data/', ...
    Format='origin', Intensity='cps', OutputDir='origin_out/');
```

### Example: With a progress callback (for GUI integration)

```matlab
progress = @(k, n, fname) fprintf('  [%d/%d] %s\n', k, n, fname);
results = scripts.batchConvertXRD('xrd_data/', ProgressFcn=progress);
```

### Interactive GUI

Launch the standalone batch converter GUI:

```matlab
xrdConvertGUI
```

The GUI provides: folder/file picker, format and intensity dropdowns, output directory selection, metadata toggle, progress log, and a results summary.

---

## utilities.writeXRDcsv

Write a single parsed XRD dataset to CSV. This is what `batchConvertXRD` calls internally.

```matlab
utilities.writeXRDcsv(data, outputFile)
utilities.writeXRDcsv(data, outputFile, Format='origin', Intensity='cps')
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Format` | string | `'standard'` | `'standard'` or `'origin'` |
| `Intensity` | string | `'both'` | `'cps'`, `'counts'`, or `'both'` |
| `IncludeMetadata` | logical | `true` | Prepend `#`-prefixed metadata header |

### Standard CSV format

```
# Source: scan.xrdml
# Sample: La2NiO4
# Wavelength: 1.5406 Ang
# Date: 2026-01-15
2-Theta (deg),Intensity (cps),Intensity (counts)
10.000,1234.5,3703
10.020,1256.7,3770
...
```

### Origin ASCII format

Three-row header block (Long Name / Units / Designation) for direct import into OriginPro:

```
# Source: scan.xrdml
2-Theta	Intensity	Intensity
deg	cps	counts
X	Y1	Y2
10.000	1234.5	3703
...
```

---

## scripts.batchImport

Walk a directory tree and import all supported files automatically.

```matlab
results = scripts.batchImport('measurements/')
results = scripts.batchImport('measurements/', 'Recursive', true)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Recursive` | logical | `false` | Search subdirectories |

**Output:** struct array with fields:

| Field | Description |
|---|---|
| `.name` | Filename |
| `.filepath` | Full path |
| `.data` | Parsed data struct (or `[]` on error) |
| `.error` | Error message string (or `''` on success) |

### Example: Import and filter

```matlab
results = scripts.batchImport('data/', 'Recursive', true);

% Keep only successful imports
good = results(cellfun(@isempty, {results.error}));
fprintf('Imported %d of %d files\n', numel(good), numel(results));
```

### Example: Batch processing pipeline

```matlab
results = scripts.batchImport('vsm_runs/');

for i = 1:numel(results)
    if ~isempty(results(i).error), continue; end
    d = results(i).data;

    % Normalize, smooth, convert units
    d.values = utilities.normalize(d.values, 'Method', 'peak');
    d.values = utilities.smoothData(d.values, 'Window', 5);
    [d.time, ~] = utilities.convertUnits(d.time, 'Oe', 'T');

    % Export as Origin ASCII
    [~, fn] = fileparts(results(i).filepath);
    utilities.writeXRDcsv(d, fullfile('output', [fn '.csv']), Format='origin');
end
```

## scripts.quickPlot

Auto-detect and plot one or more data files with type-aware defaults.

```matlab
% Single file — auto-detects data type, labels axes, picks scale
scripts.quickPlot('scan.xrdml')

% Overlay multiple files with normalization
scripts.quickPlot({'vsm1.dat', 'vsm2.dat'}, 'Normalize', true)

% Subplots layout with log Y
scripts.quickPlot({'a.dat', 'b.dat'}, 'Layout', 'subplots', 'LogY', true)

% Save to file
scripts.quickPlot('refl.refl', 'SaveAs', 'reflectivity.pdf')
```

Type-aware defaults: XRD → 2θ/Intensity, Magnetometry → Field/Moment, Reflectometry → Q/R (log), SIMS → Depth/Concentration.

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `LogY` | logical | `false` | Use logarithmic Y scale |
| `Normalize` | logical | `false` | Normalize all traces before plotting |
| `SaveAs` | string | `''` | Save figure to this path (extension determines format) |
| `Title` | string | `''` | Override figure title |
| `XLabel` | string | auto | Override X-axis label |
| `YLabel` | string | auto | Override Y-axis label |
| `Layout` | string | `'overlay'` | `'overlay'` (all on one axes) or `'subplots'` (one per file) |
| `Theme` | struct | `styles.default()` | Visual theme struct |

---

## GUI Batch Export

The GUI's **Batch Export All CSV** button exports every loaded dataset in one click. See [[CSV Export]] for details.
