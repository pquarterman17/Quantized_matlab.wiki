# Installation & Setup

## Requirements

- **MATLAB R2021b or later** (for `arguments` blocks with name-value pairs)
- No external toolboxes needed

## Installation

1. Clone or download the repository:
   ```
   git clone https://github.com/pquarterman17/Thin-Film-Plotting-ToolKit.git
   ```

2. In MATLAB, navigate to the toolbox directory and run:
   ```matlab
   setupToolbox
   ```

This adds the toolbox root to your MATLAB path so that all `+parser`, `+utilities`, `+plotting`, `+styles`, `+scripts`, `+imaging`, and `+calc` packages are available.

## Setup Options

```matlab
setupToolbox                          % add to path for this session only
setupToolbox('Permanent', true)       % save to pathdef.m (persists across sessions)
setupToolbox('Verbose', true)         % print confirmation message
setupToolbox('Remove', true)          % remove toolbox from path
```

## Verify Installation

```matlab
% Quick check -- should return a struct without errors
data = parser.importCSV('test_datasets/simple.csv');
disp(data.labels)

% Run all tests
runAllTests(Group="parser")   % fast parser smoke tests (~5 s)
runAllTests                   % full test suite (~2 min)
```

## Launching the GUIs

```matlab
BosonPlotter        % interactive data browser, corrections, peak fitting, export
FermiViewer        % electron microscopy image viewer (TIFF/DM3/DM4/RAW)
materialsCalcGUI   % materials calculator (13 tabs: units, crystal, XRD, SLD, ...)
xrdConvertGUI      % standalone batch XRD file converter
```

`BosonPlotter` opens a `uifigure` window with a file browser, plot preview, corrections panel, peak analysis window, and export tools. See [[GUI Overview]] for details.

`FermiViewer` supports contrast adjustment, filters, measurements, FFT, EDS composite mode, and multi-frame TIFF stacks. See [[EM Image Viewer Overview]] for details.

`materialsCalcGUI` provides 13 calculation tabs covering unit conversions, crystal structure, X-ray/neutron SLD, superconductor parameters, and more. See [[Materials Calculator Overview]] for details.
