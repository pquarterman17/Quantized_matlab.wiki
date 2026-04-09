# Design Decisions

Key architectural choices and their rationale.

## No External Toolboxes

The toolkit depends only on MATLAB built-ins. This means:
- No Signal Processing Toolbox (smoothing uses `conv` with mirror padding)
- No Statistics Toolbox (normalization/z-score implemented manually)
- No Curve Fitting Toolbox (peak fitting uses manual Lorentzian least-squares)
- No XML Toolbox (`xmlread` is a built-in via Java)

**Why:** Reduces licensing requirements. Many lab computers have only base MATLAB.

## Unified Data Struct

All parsers emit the same struct format (`.time`, `.values`, `.labels`, `.units`, `.metadata`). See [[Unified Data Struct]].

**Why:** The GUI, plotting helpers, export functions, and utilities are all parser-agnostic. Adding a new instrument requires only writing a parser -- no changes to any other code.

## Functional Approach (No OOP)

Pure functions returning structs rather than classes with methods.

**Why:** Simpler to debug, easier to compose in scripts, lower barrier for lab users who may not be familiar with MATLAB OOP patterns.

## Auto-Detection Heuristics

Delimiter, header row, data start, and units are all inferred automatically in `importCSV`.

**Why:** Lab data files vary wildly in formatting. Users shouldn't need to know the internal structure of their instrument's output files.

## Named Arguments via `arguments` Blocks

All public functions use MATLAB R2021b+ `arguments` blocks for parameter validation.

**Why:** Self-documenting, tab-completable in the IDE, automatic type checking, clear defaults. Eliminates the fragile `inputParser` or `varargin` patterns.

## PascalCase Function Names

Functions use PascalCase (`importCSV`, `createDataStruct`, `formatAxes`).

**Why:** Matches MATLAB convention for user-defined functions. Distinguishes from built-ins which are lowercase (`plot`, `fprintf`).

## Pipeline Pattern

Data flows through independent stages: **parse -> correct -> plot -> export**. Each stage operates on the unified struct and has no side effects.

**Why:** Any stage can be used independently in scripts. The GUI orchestrates the pipeline but doesn't own it.

## Per-Dataset State in GUI

Each loaded dataset stores its own corrections, peaks, axis limits, legend name, color, and visibility flag independently.

**Why:** Users frequently compare datasets with different processing. Switching between datasets should restore the exact state.

## Peak Fitting: Lorentzian Model

XRD Bragg peaks are fitted with a Lorentzian (Cauchy) profile.

**Why:** Lorentzian profiles arise naturally from crystallite size broadening (Scherrer-like effects). For most lab XRD data this is more appropriate than Gaussian. Voigt profiles would be more accurate but add complexity without significant benefit for routine analysis.

## Mouse Event Routing

The GUI uses `fig.WindowButtonDownFcn` and `fig.WindowButtonMotionFcn` as permanent idle handlers rather than `ax.ButtonDownFcn`.

**Why:** In MATLAB `uifigure`, `ax.ButtonDownFcn` doesn't reliably deliver the second click of a double-click. The figure-level handler catches all events and dispatches to the appropriate mode (zoom, annotate, resize, etc.).

## COM Bridge Returns Boolean

`utilities.toOrigin` returns `true`/`false` rather than throwing on failure.

**Why:** Origin availability is a runtime environment condition, not a programming error. Callers can pattern-match: `if ~ok, fallback; end`. This keeps batch scripts running even when Origin isn't installed.

## Pseudo-Voigt Peak Shape

`utilities.pseudoVoigt` provides an eta-weighted sum of Gaussian and Lorentzian profiles. The mixing parameter eta allows fitting peak shapes that are intermediate between the two limits.

## No-Eval Rule

The codebase never uses `eval()`, `evalc()`, or `feval()` with dynamically constructed strings. Dispatch tables (`containers.Map`, `switch/case`) and function handles are used instead. This eliminates code injection vectors.

## Dual Registration

Every parser must be registered in both `+parser/resolveParser.m` (extension dispatch table) and the `guiImport` section of `BosonPlotter.m` (GUI import handler). Missing either registration is the most common integration bug.

## Image Pipeline (FermiViewer)

EM images flow through three stages: `rawPixels` → `filteredPixels` (after processing) → `displayImg` ([0,1] after contrast mapping). This separation allows non-destructive processing with full undo support.

## Materials Calculator Architecture

Calculation functions are organized into domain-specific subpackages (`+calc/+crystal/`, `+calc/+electrical/`, etc.) with shared infrastructure (`constants.m`, `elementData.m`, `unitConvert.m`). The GUI is a thin presentation layer over these pure functions.
