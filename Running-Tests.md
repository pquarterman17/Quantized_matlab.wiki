# Running Tests

The toolkit includes a complete automated test suite with 11 suites covering all parsers, the GUI, and the batch XRD converter.

## Quick Run

```matlab
setupToolbox              % ensure path is set (run once)
runAllTests               % run all 11 suites (~2 min)
```

## runAllTests

The master runner at the project root handles group filtering, per-suite timing, and CI-friendly error propagation.

```matlab
runAllTests                      % all 11 suites
runAllTests(Group="parser")      % fast parser checks only (~5 s, no GUI)
runAllTests(Group="batch")       % batch import + XRD converter
runAllTests(Group="xrd2d")       % 2D area-detector parser + edge cases
runAllTests(Group="gui")         % headless GUI API tests (~60 s)
```

## Test Groups

| Group | Command | Speed | What it covers |
|-------|---------|-------|----------------|
| `parser` | `runAllTests(Group="parser")` | Fast (~5 s) | All parsers, importAuto dispatch, edge cases, CSV round-trip |
| `batch` | `runAllTests(Group="batch")` | Fast (~10 s) | batchImport, batchConvertXRD, XRD converter edge cases |
| `xrd2d` | `runAllTests(Group="xrd2d")` | Fast (~10 s) | 2D XRDML parser, Q-space, shapes, cuts, session round-trip |
| `gui` | `runAllTests(Group="gui")` | Medium (~60 s) | GUI API: load, correct, peaks, session, 2D map, colormaps |
| `all` | `runAllTests` | Medium (~2 min) | Everything above, in order |

## Individual Suites

All test scripts are in `tests/`. They can also be run directly:

```matlab
run tests/test_parsers               % smoke tests for all +parser functions
run tests/test_importAuto            % importAuto dispatch and format detection
run tests/test_parsers_edge_cases    % error handling: empty files, truncated binaries
run tests/test_data_roundtrip        % CSV export round-trip: import → write → re-import
run tests/test_batch_processing      % batchImport + batchConvertXRD integration
run tests/test_batch_xrd_converter   % XRD converter edge cases
run tests/test_xrdml_2d              % 2D XRDML: is2D detection, matrix shape, Q-space
run tests/test_xrdml_2d_edge         % edge cases: minimal/large grids, cuts, session
run tests/test_gui_harness           % GUI API: load, correct, peak-find, undo, session
run tests/test_gui_2d                % GUI 2D map: plot types, H-cut, V-cut, multi-cut
run tests/test_gui_phase4            % GUI: Q-space toggle, contour levels, colormap
```

## Suite Reference

| Suite | Group | Description |
|-------|-------|-------------|
| `test_parsers.m` | parser | Smoke tests for all `+parser` functions |
| `test_importAuto.m` | parser | `parser.importAuto` dispatch and format detection |
| `test_parsers_edge_cases.m` | parser | Error handling: empty files, truncated binaries, missing files |
| `test_data_roundtrip.m` | parser | CSV export round-trip: import → writeXRDcsv → re-import → compare |
| `test_batch_processing.m` | batch | `batchImport` and `batchConvertXRD` integration tests |
| `test_batch_xrd_converter.m` | batch | `xrdConvertGUI` and batch XRD converter edge cases |
| `test_xrdml_2d.m` | xrd2d | 2D XRDML parser: is2D detection, matrix shape, Q-space, backward compat |
| `test_xrdml_2d_edge.m` | xrd2d | Edge cases: minimal/large/asymmetric grids, zero BG, boundary cuts, session |
| `test_gui_harness.m` | gui | GUI programmatic API: load, correct, peak-find, undo, session save/load |
| `test_gui_2d.m` | gui | GUI 2D map: load, plot types, H-cut, V-cut, multi-cut accumulation |
| `test_gui_phase4.m` | gui | GUI Phase 4: Q-space toggle, contour levels, colormap, mixed 1D+2D |

## Test Data

Test datasets are in `+test_datasets/` organized by format:

```
+test_datasets/
├── CSV/          — synthetic and real CSV/TSV files
├── PPMS/         — Quantum Design PPMS .dat files
├── Rigaku/       — SmartLab .raw binary files
├── Excel/        — .xlsx test workbooks
├── XRDML/        — PANalytical .xrdml files (1D and 2D area-detector)
└── NCNR/         — Neutron .refl, .pnr, .datA-.datD files
    ├── PNR_NoSpinFlip/
    └── Reflectivity/
```

**SKIP** in test output means the test file is not available in `+test_datasets/`. This is normal for instrument-specific formats where real data cannot be distributed.

## CI / Scripted Use

`runAllTests` throws an error if any suite fails, making it CI-friendly:

```matlab
% In a batch/CI script — exit code reflects pass/fail
try
    runAllTests
catch
    exit(1)
end
```
