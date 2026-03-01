# CSV Export

The toolkit supports exporting data as standard CSV or Origin-formatted ASCII. Both paths work from the GUI and from scripts.

## Format Options

### Standard CSV

Single header row combining label and unit:

```
Magnetic Field (Oe),Moment (emu),M. Std. Err. (emu)
50000,0.00234,1.2e-06
...
```

### Origin ASCII

Three header rows for OriginPro auto-import:

```
Magnetic Field,Moment,M. Std. Err.        ← Long Name
Oe,emu,emu                                ← Units
X,Y,yEr                                   ← Column Designations
50000,0.00234,1.2e-06
...
```

See [[OriginPro Integration]] for importing these files into Origin.

## GUI Export

### Single Dataset
1. Select a dataset in the list
2. Choose **Standard CSV** or **Origin ASCII** from the format dropdown
3. The save path is auto-filled (editable, or use **Browse**)
4. Click **Save CSV**

**No corrections required** -- if no corrections have been applied, the raw data is exported. When corrections exist, both corrected and raw columns are included (suffixed `[corr]` / `[raw]`).

### Batch Export
Click **Batch Export All CSV** to export every loaded dataset in one click:
- Corrected datasets: `filename_corrected.csv`
- Uncorrected datasets: `filename_export.csv`
- Neutron datasets: consolidated as `basename_neutron.csv` (see below)

### Neutron Consolidated Export

When saving neutron PNR data, all polarization channels from the same measurement are automatically consolidated into a single CSV:

```
Q (1/A),R_pp,dR_pp,theory_pp,R_mm,dR_mm,theory_mm,R_pm,dR_pm,theory_pm,R_mp,dR_mp,theory_mp,Asymmetry,dAsymmetry,Asymmetry_theory
```

Column naming:
- `R_pp` = reflectivity for `++` (up-up) polarization
- `dR_mm` = error bar for `--` (down-down)
- `theory_pm` = theoretical curve for `+-` (up-down)
- `Asymmetry` = spin asymmetry `(R++ - R--) / (R++ + R--)`
- `dAsymmetry` = propagated error

This works for both Standard CSV and Origin ASCII formats.

## Script Export

```matlab
data = parser.importAuto('sample.dat');

% Standard CSV
guiSaveCSV(data, 'output.csv');

% Origin ASCII
guiSaveCSV(data, 'output.csv', [], [], 'origin');

% Corrected + raw columns
guiSaveCSV(correctedData, 'output.csv', rawData);

% With asymmetry data
guiSaveCSV(correctedData, 'output.csv', rawData, asymData, 'origin');
```

### Function Signature

```matlab
guiSaveCSV(d, fp)                       % data only, standard format
guiSaveCSV(d, fp, dRaw)                 % + raw columns appended
guiSaveCSV(d, fp, dRaw, asymData)       % + spin asymmetry columns
guiSaveCSV(d, fp, dRaw, asymData, fmt)  % fmt = 'standard' | 'origin'
```

| Argument | Description |
|---|---|
| `d` | Data struct to export (corrected or raw) |
| `fp` | Output file path |
| `dRaw` | Optional raw data struct (appended with `[raw]` suffix) |
| `asymData` | Optional struct with `.headers` and `.values` for asymmetry columns |
| `fmt` | `'standard'` (default) or `'origin'` |
