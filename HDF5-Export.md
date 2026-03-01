# HDF5 Export

Export data to a self-describing HDF5 file that preserves raw data, corrections, peaks, and full metadata in a single portable file.

## GUI Usage

Click **Export HDF5...** in the Save / Export panel. A save dialog opens with a default `.h5` filename based on the source file.

The exported file includes:
- Raw data (time, values, labels, units)
- Corrected data (if corrections have been applied)
- Correction parameters (offsets, background slope/intercept)
- Peak fits (if any peaks have been detected/fitted)
- Full metadata

## Script Usage

```matlab
data = parser.importAuto('sample.dat');

% Basic export
utilities.exportHDF5(data, 'sample.h5');

% With corrections and peaks
utilities.exportHDF5(data, 'sample.h5', ...
    'CorrData',     correctedData, ...
    'Corrections',  struct('xOff', 0.5, 'yOff', 0, 'bgSlope', 1e-3, 'bgInt', 0), ...
    'IncludePeaks', true, ...
    'Peaks',        peakArray);
```

## File Structure

```
sample.h5
├── /raw/
│   ├── time        [Nx1 double]
│   ├── values      [NxM double]
│   ├── labels      [1xM string]
│   └── units       [1xM string]
├── /corrected/     (if CorrData provided)
│   ├── time
│   ├── values
│   ├── labels
│   └── units
├── /corrections/   (if Corrections provided)
│   ├── xOff        [scalar]
│   ├── yOff        [scalar]
│   ├── bgSlope     [scalar]
│   └── bgInt       [scalar]
├── /peaks/         (if IncludePeaks)
│   ├── center      [Px1 double]
│   ├── fwhm        [Px1 double]
│   ├── height      [Px1 double]
│   └── area        [Px1 double]
└── /metadata/
    ├── filename    [string]
    ├── source      [string]
    ├── importDate  [string]
    ├── parserName  [string]
    └── ...         (all metadata fields)
```

## Reading HDF5 in Other Languages

### Python
```python
import h5py
with h5py.File('sample.h5', 'r') as f:
    time = f['raw/time'][:]
    values = f['raw/values'][:]
    labels = [s.decode() for s in f['raw/labels'][:]]
```

### MATLAB
```matlab
time   = h5read('sample.h5', '/raw/time');
values = h5read('sample.h5', '/raw/values');
info   = h5info('sample.h5');
```

HDF5 is a good archival format since it's language-agnostic, self-describing, and compresses well for large datasets.
