# Batch Processing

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

### Example: Import and Filter

```matlab
results = scripts.batchImport('data/', 'Recursive', true);

% Keep only successful imports
good = results(cellfun(@isempty, {results.error}));
fprintf('Imported %d of %d files\n', numel(good), numel(results));

% Show failures
bad = results(~cellfun(@isempty, {results.error}));
for i = 1:numel(bad)
    fprintf('FAIL: %s — %s\n', bad(i).name, bad(i).error);
end
```

### Example: Batch Processing Pipeline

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
    [~, fn, ~] = fileparts(results(i).filepath);
    guiSaveCSV(d, fullfile('output', [fn '.csv']), [], [], 'origin');
end
```

## GUI Batch Export

The GUI's **Batch Export All CSV** button exports every loaded dataset:
- **Non-neutron datasets:** One CSV per file (`_corrected.csv` or `_export.csv`)
- **Neutron datasets:** One consolidated CSV per measurement base name (`_neutron.csv`)
- Respects the format dropdown (Standard CSV or Origin ASCII)

See [[CSV Export]] for details.
