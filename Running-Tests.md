# Running Tests

The toolkit includes a complete automated test suite covering all parsers, GUI, EM tools, calculation modules, and the batch XRD converter.

## Quick Run

```matlab
setupToolbox              % ensure path is set (run once)
runAllTests               % run all suites (~2 min)
```

## runAllTests

The master runner at the project root handles group filtering, per-suite timing, and CI-friendly error propagation.

```matlab
runAllTests                              % all suites
runAllTests(Group="parser")              % fast parser checks only (~5 s, no GUI)
runAllTests(Group="batch")               % batch import + XRD converter
runAllTests(Group="xrd2d")               % 2D area-detector parser + edge cases
runAllTests(Group="gui")                 % headless BosonPlotter API tests (~60 s)
runAllTests(Group="sims")                % SIMS depth profile parser
runAllTests(Group="em")                  % EM image parsers + imaging utilities
runAllTests(Group="emgui")               % headless FermiViewer API tests
runAllTests(Group="eds")                 % EDS multi-channel composite
runAllTests(Group="xrayneutron")         % X-ray/Neutron calculation module
runAllTests(Group="superconductor")      % superconductor calculation module
runAllTests(Group="cif")                 % CIF parser and crystal cache
runAllTests(Group="eels")                % EELS analysis utilities
runAllTests(Group="diffindex")           % Diffraction pattern indexing
runAllTests(Group="edsquant")            % EDS quantification
runAllTests(Group="eels_adv")            % EELS advanced (Fourier-log, ELNES, KK)
runAllTests(Group="diff_sim")            % Diffraction simulation, VDF, ZAF correction
```

## Test Groups

| Group | Command | Speed | What it covers |
|-------|---------|-------|----------------|
| `parser` | `runAllTests(Group="parser")` | Fast (~5 s) | All parsers, importAuto, edge cases, round-trip |
| `batch` | `runAllTests(Group="batch")` | Fast (~10 s) | batchImport, batchConvertXRD |
| `xrd2d` | `runAllTests(Group="xrd2d")` | Fast (~10 s) | 2D XRDML parser + edge cases |
| `gui` | `runAllTests(Group="gui")` | Medium (~60 s) | Headless BosonPlotter API tests |
| `sims` | `runAllTests(Group="sims")` | Fast | SIMS depth profile parser |
| `em` | `runAllTests(Group="em")` | Fast | EM image parsers + imaging utilities |
| `emgui` | `runAllTests(Group="emgui")` | Medium | Headless FermiViewer API tests |
| `eds` | `runAllTests(Group="eds")` | Fast | EDS multi-channel composite |
| `xrayneutron` | `runAllTests(Group="xrayneutron")` | Fast | X-ray/Neutron calc module |
| `superconductor` | `runAllTests(Group="superconductor")` | Fast | Superconductor calc module |
| `cif` | `runAllTests(Group="cif")` | Fast | CIF parser and crystal cache |
| `eels` | `runAllTests(Group="eels")` | Fast | EELS analysis utility tests |
| `diffindex` | `runAllTests(Group="diffindex")` | Fast | Diffraction indexing tests |
| `edsquant` | `runAllTests(Group="edsquant")` | Fast | EDS quantification tests |
| `eels_adv` | `runAllTests(Group="eels_adv")` | Fast | EELS advanced (Fourier-log, ELNES, Kramers-Kronig) |
| `diff_sim` | `runAllTests(Group="diff_sim")` | Fast | Diffraction simulation, VDF, ZAF correction |
| `all` | `runAllTests` | ~2 min | Everything |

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
run tests/test_xrdml_2d_edge         % edge cases: missing wavelength, malformed XML, single-frame
run tests/test_gui_harness           % BosonPlotter API: load, correct, peak-find, undo, session
run tests/test_gui_2d                % BosonPlotter 2D map: plot types, H-cut, V-cut, multi-cut
run tests/test_gui_phase4            % BosonPlotter phase-4 features: annotations, Y2, waterfall, session
run tests/test_sims_parser           % SIMS depth profile parser (synthetic data)
run tests/test_em_parsers            % EM image parsers: importTIFF + importRawImage + importDM3
run tests/test_imaging_utils         % imaging utilities: contrast, filter, FFT, profile
run tests/test_em_gui_harness        % FermiViewer API tests (requires display)
run tests/test_eds_composite         % EDS multi-channel composite mode (10 tests)
run tests/test_calc_xrayneutron      % X-ray/Neutron calculation module
run tests/test_superconductor        % superconductor calculation module
run tests/test_cif_parser            % CIF parser and crystal cache
run tests/test_eels                  % EELS utilities (synthetic data)
run tests/test_diffraction_index     % Diffraction indexing (synthetic spots)
run tests/test_eds_quantification    % EDS quantification (synthetic maps)
run tests/test_eels_advanced         % EELS advanced: deconvolution, ELNES, KK
run tests/test_diffraction_sim       % Diffraction sim, VDF, ZAF correction
```

## Suite Reference

| Suite | Group | Description |
|-------|-------|-------------|
| `test_parsers.m` | parser | Smoke tests for all `+parser` functions |
| `test_importAuto.m` | parser | `parser.importAuto` dispatch and format detection |
| `test_parsers_edge_cases.m` | parser | Error handling: empty files, truncated binaries, missing files |
| `test_data_roundtrip.m` | parser | CSV export round-trip: import → writeXRDcsv → re-import → compare |
| `test_batch_processing.m` | batch | `batchImport` and `batchConvertXRD` integration tests |
| `test_batch_xrd_converter.m` | batch | XRD converter edge cases |
| `test_xrdml_2d.m` | xrd2d | 2D XRDML parser: is2D detection, matrix shape, Q-space, backward compat |
| `test_xrdml_2d_edge.m` | xrd2d | Edge cases: minimal/large/asymmetric grids, missing wavelength, malformed XML |
| `test_gui_harness.m` | gui | BosonPlotter programmatic API: load, correct, peak-find, undo, session save/load |
| `test_gui_2d.m` | gui | BosonPlotter 2D map: load, plot types, H-cut, V-cut, multi-cut accumulation |
| `test_gui_phase4.m` | gui | BosonPlotter phase-4: annotations, Y2 axis, waterfall, session round-trip |
| `test_sims_parser.m` | sims | SIMS depth profile parser with synthetic paired and shared-depth data |
| `test_em_parsers.m` | em | EM image parsers: importTIFF, importRawImage, importDM3 (synthetic data) |
| `test_imaging_utils.m` | em | Imaging utilities: adjustContrast, applyGaussian, applyMedian, computeFFT, lineProfile |
| `test_em_gui_harness.m` | emgui | Headless FermiViewer API tests: load, contrast, profile, rotate, EDS (12 tests) |
| `test_eds_composite.m` | eds | EDS multi-channel composite: false-color blending, channel controls (10 tests) |
| `test_calc_xrayneutron.m` | xrayneutron | X-ray/Neutron SLD, Q-conversion, and attenuation calculations |
| `test_superconductor.m` | superconductor | London depth, critical fields, and Tc calculations |
| `test_cif_parser.m` | cif | CIF parser and crystal cache: read, cache hit/miss, d-spacing |
| `test_eels.m` | eels | EELS background subtraction, edge table, thickness map, ZLP alignment, elemental map extraction |
| `test_diffraction_index.m` | diffindex | Diffraction spot detection, phase matching, zone axis identification, ring overlay |
| `test_eds_quantification.m` | edsquant | Cliff-Lorimer quantification, k-factor table, atomic%/weight% maps, composition profile |
| `test_eels_advanced.m` | eels_adv | EELS Fourier-log deconvolution, ELNES extraction, Kramers-Kronig analysis |
| `test_diffraction_sim.m` | diff_sim | Kinematic diffraction simulation, virtual dark-field imaging, ZAF correction |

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
