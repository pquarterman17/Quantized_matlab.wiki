# Neutron Data Guide

The toolkit supports NCNR (NIST Center for Neutron Research) reflectometry data formats from the reductus reduction pipeline and refl1d fitting software.

## Supported Formats

| Format | Extension | Parser | Description |
|---|---|---|---|
| reductus reflectivity | `.refl` | `importNCNRRefl` | Reduced reflectivity data with JSON metadata headers |
| Polarized neutron refl. | `.pnr` | `importNCNRPNR` | Multi-polarization data (NSF/SF variants) |
| refl1d fit output | `.datA`-`.datD` | `importNCNRDat` | Fitted data with theory curves; one file per polarization |

## Quick Start

```matlab
% Single reflectivity file
data = parser.importNCNRRefl('sample.refl');

% Polarized neutron data (load all cross-sections)
dataPP = parser.importNCNRDat('sample.datA');   % ++
dataPM = parser.importNCNRDat('sample.datB');   % +-
dataMP = parser.importNCNRDat('sample.datC');   % -+
dataMM = parser.importNCNRDat('sample.datD');   % --

% Auto-detect works for all neutron formats
data = parser.importAuto('sample.refl');
data = parser.importAuto('sample.datA');
```

## Polarization Channels

Polarized neutron reflectometry measures four cross-sections:

| Channel | Extension | Polarization | Type |
|---|---|---|---|
| `++` (up-up) | `.datA` | Non-spin-flip | Sensitive to nuclear + magnetic structure |
| `+-` (up-down) | `.datB` | Spin-flip | Sensitive to in-plane magnetization |
| `-+` (down-up) | `.datC` | Spin-flip | Sensitive to in-plane magnetization |
| `--` (down-down) | `.datD` | Non-spin-flip | Sensitive to nuclear + magnetic structure |

## Data Columns

### .datA-.datD files

| Column | Label | Description |
|---|---|---|
| 1 | Q | Momentum transfer (1/Angstrom) |
| 2 | dQ | Q resolution |
| 3 | R | Reflectivity |
| 4 | dR | Reflectivity error |
| 5 | theory | Fitted theoretical curve |
| 6 | fresnel | Fresnel reflectivity |

### .refl files

| Column | Label | Description |
|---|---|---|
| 1 | Qz | Momentum transfer |
| 2 | Intensity | Reflectivity |
| 3 | dI | Intensity error |
| 4+ | dQ, etc. | Resolution and additional columns |

### .pnr files

Tab-delimited with named columns. Variants:
- **NSF:** `R++`, `R--`, `T++`, `T--` (transmission)
- **SF:** `R+-`, `R-+`, `T+-`, `T-+`
- **Combined:** all channels

## GUI Features for Neutron Data

When neutron data is loaded in `dataImportGUI`:

- **[NR] badge** appears in the dataset list
- **Auto-selects R channel** and enables **log Y** scale
- **Corrections panel** is simplified (offsets/BG disabled for reflectivity)
- **Polarization colors** are fixed for consistency:
  - `++` = blue, `--` = purple, `+-` = red, `-+` = green
- **Error bars** are plotted automatically when `dR` is present
- **Theory curves** overlay as dashed lines when the `theory` column exists
- **Spin asymmetry** can be toggled (computes `(R++ - R--) / (R++ + R--)`)

## Consolidated Neutron CSV Export

When you save a neutron dataset to CSV, all polarization channels from the same measurement are automatically consolidated into one file:

```
Q (1/A), R_pp, dR_pp, theory_pp, R_mm, dR_mm, theory_mm, R_pm, dR_pm, theory_pm, R_mp, dR_mp, theory_mp, Asymmetry, dAsymmetry, Asymmetry_theory
```

This works from:
- **Save CSV** button (when a neutron dataset is active)
- **Batch Export All CSV** (one consolidated file per measurement)
- Both Standard CSV and Origin ASCII formats

See [[CSV Export]] and [[OriginPro Integration]] for details.

## Spin Asymmetry

The spin asymmetry is computed from the non-spin-flip channels:

```
A = (R++ - R--) / (R++ + R--)
```

With propagated error:
```
dA = 2/(R++ + R--)^2 * sqrt((R-- * dR++)^2 + (R++ * dR--)^2)
```

Asymmetry is included automatically in CSV exports when both `++` and `--` channels are loaded. In the GUI, toggle the asymmetry plot mode from the corrections style dropdown.

## Example: Complete Neutron Analysis Pipeline

```matlab
% Load all polarization channels
files = {'sample.datA', 'sample.datB', 'sample.datC', 'sample.datD'};
datasets = cell(1, 4);
for i = 1:4
    datasets{i} = parser.importAuto(files{i});
end

% Plot reflectivity vs Q
figure;
polLabels = {'++', '+-', '-+', '--'};
colors = [0.12 0.47 0.71; 0.80 0.15 0.15; 0.18 0.63 0.18; 0.58 0.40 0.74];
for i = 1:4
    d = datasets{i};
    iR = find(strcmp(d.labels, 'R'), 1);
    semilogy(d.time, d.values(:, iR), 'Color', colors(i,:), 'DisplayName', polLabels{i});
    hold on;
end
legend show;
xlabel('Q (1/A)'); ylabel('Reflectivity');
```
