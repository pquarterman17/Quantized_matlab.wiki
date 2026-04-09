# Contributing

## Adding a New Parser

1. **Create the parser file** in `+parser/`:
   ```
   +parser/importNewFormat.m
   ```

2. **Follow the function template:**
   ```matlab
   function data = importNewFormat(filepath, options)
       arguments
           filepath  (1,1) string {mustBeFile}
           options.XAxis   (1,1) string = "auto"
           options.YAxis          = "auto"
       end

       % ... read and parse the file ...

       data = parser.createDataStruct(xValues, yMatrix, ...
           'Labels',   channelNames, ...
           'Units',    channelUnits, ...
           'Metadata', struct( ...
               'filename',    filepath, ...
               'source',      filename, ...
               'importDate',  datetime('now'), ...
               'parserName',  'importNewFormat', ...
               'xColumnName', xName, ...
               'xColumnUnit', xUnit, ...
               'parserSpecific', instrumentMeta));
   end
   ```

3. **Register in `+parser/resolveParser.m`:** Add an entry to the extension dispatch table in `resolveParser.m`. This is the single source-of-truth for the `importAuto` dispatch — do not edit `importAuto.m` directly.

4. **Register in `BosonPlotter.m`:** Add a `case` to the `switch ext` block in the `guiImport()` nested function inside `BosonPlotter.m`. Also update the `uigetfile` filter list in `BosonPlotter.m` if the new extension is not already covered.

5. **Add a parser badge** (optional): Update `getParserBadge()` in `BosonPlotter.m` to return an appropriate badge (e.g., `[XRD]`, `[MAG]`, `[NR]`).

6. **Write a test:** Add a section to `test_parsers.m` with at least a basic import + struct validation.

7. **Add a test file** (if distributable) to `+test_datasets/YourFormat/`.

---

## Mandatory Rules

These four rules are enforced globally and apply to every contribution.

### 1. struct-contract

Always return parser output via `parser.createDataStruct()`. Never construct the output struct manually with ad-hoc field assignments.

```matlab
% CORRECT
data = parser.createDataStruct(x, y, 'Labels', labels, 'Units', units, 'Metadata', meta);

% WRONG — do not do this
data.time   = x;
data.values = y;
data.labels = labels;
```

The unified struct must have: `.time`, `.values`, `.labels`, `.units`, `.metadata`. `createDataStruct` validates field consistency and will error on missing or malformed inputs.

### 2. dual-registration

Every new parser must be registered in **both** places — missing either is the #1 integration bug in this codebase:

1. `+parser/resolveParser.m` — the extension dispatch table used by `importAuto`
2. The `guiImport` section of `BosonPlotter.m` — the GUI file import handler

Also update the `uigetfile` filter list in `BosonPlotter.m` if file extension filters are present.

### 3. test-after-implement

After implementing a feature or fixing a bug in a `.m` file, run the relevant test group before considering the work done:

```matlab
runAllTests(Group="parser")    % after parser changes
runAllTests(Group="gui")       % after BosonPlotter changes
runAllTests(Group="em")        % after imaging/EM changes
```

Do not skip testing even for apparently trivial changes.

### 4. no-eval

Never use `eval()`, `evalc()`, or `feval()` with dynamically constructed strings. These are code injection vectors. Use dispatch tables (`containers.Map` or `switch`/`case`) or function handles instead.

```matlab
% CORRECT — function handle dispatch table
parsers = containers.Map({'csv', 'dat'}, {@parser.importCSV, @parser.importQDVSM});
fn = parsers(ext);
data = fn(filepath);

% WRONG — do not do this
eval(['data = parser.import' formatName '(filepath);']);
```

---

## Conventions

- **Function names:** PascalCase (`importNewFormat`)
- **Variables:** camelCase (`colIdx`, `rawMatrix`)
- **Named arguments:** use `arguments` blocks (R2021b+)
- **No external toolboxes:** only MATLAB built-ins
- **Docstrings:** every public function gets Syntax, Inputs, Outputs, Examples
- **Section dividers:** `% ════════...` style

## Code Style

- Prefer `arguments` blocks over `inputParser` or `varargin` parsing
- Use `parser.createDataStruct` to assemble output (validates field consistency)
- Keep parsers as pure functions — no global state, no GUI dependencies
- Error messages should include the filename and a hint about what went wrong

## Testing

```matlab
runAllTests(Group="parser")    % all parser tests
runAllTests(Group="gui")       % GUI API tests
runAllTests                    % full suite
```

All suites report PASS/FAIL/SKIP counts. All tests must pass before committing.
