# Auto-Detection (importAuto)

`parser.importAuto` examines a file's extension and content to select the correct parser automatically. This is the recommended entry point for most workflows.

## Usage

```matlab
data = parser.importAuto('sample.dat');
[data, parserName] = parser.importAuto('sample.dat');   % also returns parser used
```

The second output `parserName` is a string like `'importQDVSM'` or `'importCSV'`, useful for logging or conditional logic.

## Detection Logic

| Extension | Detection Method | Parser Selected |
|---|---|---|
| `.xrdml` | Extension match | `importXRDML` |
| `.brml` | Extension match | `importBruker` |
| `.raw` | Magic bytes: `"FI"` = Rigaku, `"RAW1.01"` = Bruker | `importRigaku_raw` or `importBruker` |
| `.xlsx`, `.xls`, `.xlsm`, `.ods`, `.xlsb` | Extension match | `importExcel` |
| `.csv`, `.tsv`, `.txt` | Extension match | `importCSV` |
| `.refl` | Extension match | `importNCNRRefl` |
| `.pnr` | Extension match | `importNCNRPNR` |
| `.datA`, `.datB`, `.datC`, `.datD` | Extension match | `importNCNRDat` |
| `.dat` | Try `importQDVSM` first; on failure fall back to `importPPMS` | `importQDVSM` or `importPPMS` |
| `.tif`, `.tiff` | Extension match | `importTIFF` |
| `.dm3`, `.dm4` | Extension match | `importDM3` |
| `.sims` | Extension match | `importSIMS` |

## Passing Options Through

`importAuto` forwards any extra name-value arguments to the selected parser:

```matlab
% These options are passed to importQDVSM
data = parser.importAuto('vsm.dat', 'XAxis', 'field', 'YAxis', 'moment');

% These options are passed to importXRDML
data = parser.importAuto('scan.xrdml', 'Intensity', 'counts');
```

## Error Handling

If no parser matches the extension, `importAuto` throws:
```
No parser for extension ".xyz".
Supported: .raw  .xrdml  .xlsx/.xls/.xlsm  .csv/.tsv/.txt  .refl  .pnr  .datA/B/C/D  .dat  .tif/.tiff  .dm3/.dm4  .sims
```

## Examples

```matlab
% Simple auto-detect
data = parser.importAuto('measurements/sample_MvsH.dat');

% Batch import with auto-detect
files = dir('data/*.dat');
for i = 1:numel(files)
    fp = fullfile(files(i).folder, files(i).name);
    [d, pName] = parser.importAuto(fp);
    fprintf('%s -> %s (%d points)\n', files(i).name, pName, numel(d.time));
end
```
