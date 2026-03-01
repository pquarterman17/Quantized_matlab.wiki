# Running Tests

The toolkit includes two test scripts that validate all parsers against real and synthetic test data.

## Quick Run

```matlab
setupToolbox          % ensure path is set
test_parsers          % run all parser tests
test_importAuto       % run auto-detection tests
```

Both scripts print PASS/FAIL/SKIP for each test section and a summary at the end.

## test_parsers

Tests all individual parser functions across 11 sections:

| Test | Parser | Description |
|---|---|---|
| 1 | `importCSV` | CSV with explicit column selection |
| 2 | `importCSV` | CSV with auto-detection of delimiter, headers, units |
| 3 | `importPPMS` | Legacy PPMS: field/moment, multi-channel, `'all'` shorthand |
| 4 | `importQDVSM` | Format mismatch detection (expected error) |
| 5 | `importRigaku_raw` | Rigaku binary .raw file |
| 6 | `importExcel` | Synthetic .xlsx with headers and units |
| 7 | `importXRDML` | PANalytical XML (cps, counts, importAuto dispatch) |
| 8 | `importBruker` | Bruker .brml and .raw (SKIP if no test files) |
| 9 | `importMPMS` | MPMS SQUID (SKIP if no test files) |
| 10 | `importLakeShore` | Lake Shore VSM (SKIP if no test files) |
| 11 | `importNCNR*` | NCNR .refl, .pnr, .datA, importAuto dispatch |

**SKIP** means the test file is not available in the `+test_datasets/` directory. This is normal for instrument-specific formats where real data files cannot be distributed.

## test_importAuto

Tests the auto-detection dispatch logic:

| Test | Description |
|---|---|
| 1 | PPMS `.dat` -> `importPPMS` (default columns) |
| 2 | PPMS `.dat` -> `importPPMS` (`'all'` channels) |
| 3 | Excel `.xlsx` synthetic file |
| 4 | CSV `.csv` synthetic file |
| 5 | Rigaku `.raw` binary |
| 6 | Unknown `.xyz` extension (expected error) |

## Test Data Location

Test datasets are in `+test_datasets/` organized by format:

```
+test_datasets/
├── CSV/          — synthetic and real CSV/TSV files
├── PPMS/         — Quantum Design PPMS .dat files
├── Rigaku/       — SmartLab .raw binary files
├── Excel/        — .xlsx test workbooks
├── XRDML/        — PANalytical .xrdml files
└── NCNR/         — Neutron .refl, .pnr, .datA-.datD files
    ├── PNR_NoSpinFlip/
    └── Reflectivity/
```

## Adding Tests

To add a test for a new parser:

1. Place a test data file in the appropriate `+test_datasets/` subdirectory
2. Add a new test section in `test_parsers.m` following the pattern:

```matlab
%% TEST N: ParserName
try
    data = parser.importNewFormat('test_datasets/sample.ext');
    assert(~isempty(data.time), 'No x-axis data');
    assert(size(data.values, 2) > 0, 'No y channels');
    fprintf('  PASS: importNewFormat basic import\n');
    nPass = nPass + 1;
catch ME
    fprintf('  FAIL: importNewFormat — %s\n', ME.message);
    nFail = nFail + 1;
end
```
