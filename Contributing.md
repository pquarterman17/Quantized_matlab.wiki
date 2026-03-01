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

3. **Register in `importAuto`:** Add a `case` to the `switch ext` block in `+parser/importAuto.m`.

4. **Register in the GUI:** Add a `case` to the `switch ext` block in the `guiImport()` nested function inside `dataImportGUI.m`.

5. **Add a parser badge** (optional): Update `getParserBadge()` in `dataImportGUI.m` to return an appropriate badge (e.g., `[XRD]`, `[MAG]`, `[NR]`).

6. **Write a test:** Add a section to `test_parsers.m` with at least a basic import + struct validation.

7. **Add a test file** (if distributable) to `+test_datasets/YourFormat/`.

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
- Keep parsers as pure functions -- no global state, no GUI dependencies
- Error messages should include the filename and a hint about what went wrong

## Testing

```matlab
test_parsers       % all parser tests
test_importAuto    % auto-detection tests
```

Both scripts report PASS/FAIL/SKIP counts. All tests should pass before committing.
