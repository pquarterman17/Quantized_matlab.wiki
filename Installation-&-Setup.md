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

This adds the toolbox root to your MATLAB path so that all `+parser`, `+utilities`, `+plotting`, `+styles`, and `+scripts` packages are available.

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
test_parsers
test_importAuto
```

## Launching the GUI

```matlab
dataImportGUI
```

The GUI opens a `uifigure` window with file browser, plot preview, corrections panel, and export tools. See [[GUI Overview]] for details.
