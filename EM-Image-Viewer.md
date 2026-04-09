# EM Image Viewer

`FermiViewer` is a standalone electron microscopy image viewer supporting TIFF (8/16/32-bit, multi-page stacks, FEI/Thermo Fisher metadata), headerless binary RAW, and Gatan DigitalMicrograph DM3/DM4 files. It runs as a self-contained `uifigure` with no external toolbox dependencies.

```matlab
FermiViewer                % launch interactively
api = FermiViewer();       % headless API for scripts and tests
```

<!-- screenshot: FermiViewer main window with a STEM-HAADF image loaded, scale bar visible, histogram panel open -->

---

## Supported Formats

| Extension | Parser | Notes |
|---|---|---|
| `.tif`, `.tiff` | `parser.importTIFF` | 8/16/32-bit grayscale or RGB; multi-page stacks; FEI/Thermo Fisher tag 34682 metadata auto-parsed |
| `.raw` | `parser.importRawImage` | Headerless binary; dimensions must be specified explicitly — not auto-dispatchable |
| `.dm3`, `.dm4` | `parser.importDM3` | Gatan DigitalMicrograph v3/v4 recursive tagged binary; pixel calibration and ImageTags metadata extracted |

RAW files cannot be opened via the GUI's file browser because dimensions are unknown at open time. Use the command-line API (`api.loadImages`) with pre-specified parameters, or call `parser.importRawImage` directly.

---

## Image Pipeline

Data flows through three internal stages:

```
rawPixels  →  filteredPixels  →  displayImg
           (filters applied)   ([0,1] after contrast stretch)
```

- **`rawPixels`** — pixel data as read from disk (original bit depth, unmodified)
- **`filteredPixels`** — result after any processing steps (Gaussian, median, CLAHE, crop, FFT mask, etc.)
- **`displayImg`** — final normalized `[0,1]` double used for rendering; updated by `displayImage()` after every contrast or filter change

Undo snapshots capture `filteredPixels` before each destructive operation (cap 5 entries).

---

## Launching and the Programmatic API

### Interactive launch

```matlab
FermiViewer
```

Opens the full GUI window. Use **File > Open** or drag-and-drop files onto the window (R2023a+).

### Programmatic API

```matlab
api = FermiViewer();

% Load files
api.loadImages({'sem_image.tif'});
api.loadImages({'frame1.tif', 'frame2.tif', 'frame3.tif'});

% Contrast
api.autoContrast();                     % 2nd/98th percentile stretch
api.setContrast(200, 4000);             % manual low/high

% Pixel calibration
api.setPixelSize(2.4, 'nm');            % override stored calibration

% Measurements
api.getLineProfile(x1, y1, x2, y2);    % returns [distances, intensities]

% Transforms
api.rotateFlip('rot90cw');              % 'rot90cw' | 'rot90ccw' | 'fliph' | 'flipv'

% Export
api.exportImage('output.png');

% Close
api.close();
```

The API is designed for use in test harnesses — see `tests/test_em_gui_harness.m` (12 tests) and `tests/test_eds_composite.m` (10 tests).

---

## Features

### Contrast and Display

<!-- screenshot: contrast panel showing Low/High sliders, colormap dropdown, histogram -->

| Feature | Description |
|---|---|
| Auto-contrast | Stretches display range to the 2nd and 98th percentile of pixel values |
| Manual sliders | Low/High sliders to set the display window explicitly |
| CLAHE | Contrast-limited adaptive histogram equalization (no-toolbox implementation; uniform-tile edge case handled with `linspace` fallback) |
| Colormap | Dropdown selector; includes EM presets: SEM, TEM, STEM-HAADF, EDS, phase, topography, plus standard MATLAB colormaps |
| Colorbar toggle | Show/hide calibrated colorbar on the axes |
| Histogram panel | Live histogram of `filteredPixels`; updates after each filter or contrast change |

Auto-contrast is also used during **batch export** — each image in the batch is auto-contrasted independently using its own 2nd/98th percentile, not the active image's slider values.

---

### Measurements

All measurement tools are accessed from the **Measure** toolbar section. Selecting a tool sets `appData.captureMode`; clicking on the axes captures coordinates.

<!-- screenshot: line profile plot with exported intensity vs. distance curve -->

| Mode | `captureMode` value | How to use |
|---|---|---|
| Line profile | `'profile'` | Click start point, click end point. Intensity sampled via `interp2` along the line. Exports to a figure or BosonPlotter. |
| Distance | `'distance'` | Click two points. Returns Euclidean distance in calibrated units. |
| Angle | `'angle'` | Three clicks: vertex, arm 1 end, arm 2 end. |
| Polyline | `'polyline'` | Click to add vertices; double-click to finish. `SelectionType == 'open'` check prevents duplicate point on double-click. |
| ROI statistics | `'roistats'` | Draw a rectangle. Reports mean, std, min, max, area, and a mini-histogram of pixel values within the ROI. |
| Zoom box | `'zoom'` | Draw a rectangle to zoom. |
| Crop | `'crop'` | Draw a rectangle to define the crop region. |
| Save crop | `'savecrop'` | Draw a rectangle; immediately prompts to save the cropped region to file. |
| Annotation | `'annotation'` | Click to place a text label. |

Measurements respect the active pixel calibration. If no calibration is set, distances are reported in pixels.

---

### Processing

<!-- screenshot: processing panel with Gaussian sigma spinner and Apply button -->

All processing operations update `filteredPixels` and refresh the display. An undo snapshot is pushed inside the `try` block before each operation.

**Filters:**

| Operation | Notes |
|---|---|
| Gaussian filter | `imaging.applyGaussian(pixels, Sigma=sigma)` — 2D convolution with a manually constructed kernel; no toolbox |
| Median filter | `imaging.applyMedian(pixels, Window=w)` — vectorized sort; window sizes 3, 5, or 7 |
| CLAHE | Adaptive histogram equalization; uniform-tile fallback prevents divide-by-zero |

**Geometric transforms:**

| Operation | API call |
|---|---|
| Rotate 90° CW | `api.rotateFlip('rot90cw')` |
| Rotate 90° CCW | `api.rotateFlip('rot90ccw')` |
| Flip horizontal | `api.rotateFlip('fliph')` |
| Flip vertical | `api.rotateFlip('flipv')` |

Undo after a rotation on a non-square image triggers a full axes rebuild (not just a CData update) to handle the dimension change correctly.

**Frequency domain:**

| Operation | Notes |
|---|---|
| FFT display | `imaging.computeFFT(pixels)` — `fft2` + `fftshift` + log scaling; shows magnitude and phase |
| FFT masking | Interactive mask placement via `ButtonDownFcn` on the FFT axes (not `ginput` — unreliable from `uifigure` callbacks); applies inverse FFT to update `filteredPixels` |
| Live FFT panel | Persistent panel that updates in real time as filters are applied |

---

### Advanced Features

| Feature | Description |
|---|---|
| Particle/feature counting | Threshold-based segmentation + connected-component labeling using a two-pass union-find algorithm; no toolbox required |
| Drift correction | Cross-correlation-based image alignment between frames or between two loaded images |
| Color overlay / channel merge | Assign a colormap to each of two images and blend them into a false-color composite |
| Template matching | Normalized cross-correlation (NCC) feature finding |
| Image stitching | Panoramic mosaic assembly from overlapping frames |
| Noise characterization | MAD (median absolute deviation) and local-variance maps |
| 3D surface view | Height-map rendering of pixel intensities as a 3D surface |
| Batch measurement | Apply the same line profile coordinates to every loaded image |
| Measurement statistics | Aggregate histogram and summary statistics across all measurements |
| Export profile to BosonPlotter | Send a line profile dataset directly to the BosonPlotter GUI |

---

### EDS Multi-Channel Composite

EDS mode blends multiple single-element maps into a false-color RGB composite. Each channel can be assigned a pseudo-color, scaled in brightness, and toggled on or off independently.

<!-- screenshot: EDS composite overlay with Fe (red), O (green), Si (blue) channels -->

```matlab
api = FermiViewer();

% Load element maps (one file per element)
api.loadImages({'Fe_Ka.tif', 'O_Ka.tif', 'Si_Ka.tif'});

% Enter EDS mode — auto-populates channel list from loaded images
api.enterEDS();

% Assign pseudo-colors
api.setEDSChannel(1, 'color', 'red');
api.setEDSChannel(2, 'color', 'green');
api.setEDSChannel(3, 'color', 'blue');

% Adjust per-channel brightness (0–1 scale)
api.setEDSChannel(2, 'intensity', 0.8);

% Hide a channel without removing it
api.setEDSChannel(3, 'visible', false);

% Query channel configuration
chs = api.getEDSChannels();   % cell array of channel structs

% Get the blended composite as [H x W x 3] RGB double
comp = api.getEDSComposite();

% Export the composite to file
api.exportImage('eds_composite.png');

% Return to normal single-image view
api.exitEDS();
api.close();
```

**Available pseudo-colors:** red, green, blue, cyan, magenta, yellow, white, and any MATLAB colormap name.

---

### Stack Navigator

When a multi-page TIFF is loaded, the Stack Navigator panel appears automatically below the image axes.

<!-- screenshot: Stack Navigator panel with frame slider and MIP button -->

| Control | Description |
|---|---|
| Frame slider | Scrub through frames; updates display in real time |
| Prev / Next buttons | Step one frame at a time |
| MIP button | Compute and display Maximum Intensity Projection (pixel-wise maximum across all frames) |
| Frame counter | Shows current frame index and total frame count |

Frame-level metadata (if present in FEI tag 34682) is shown in the info panel when a frame is selected.

---

### Undo System

The undo stack holds up to **5 snapshots** of `filteredPixels`. Each destructive operation — filter, rotate, crop, FFT mask — pushes a snapshot inside its `try` block (not before it, to avoid phantom entries on failure).

| Action | Notes |
|---|---|
| Push snapshot | `undoPush()` called inside `try` before modifying `filteredPixels` |
| Undo | Ctrl+Z, or the **Undo** toolbar button |
| Dimension change | Undoing a rotation on a non-square image triggers full axes rebuild; CData-only update is not sufficient |
| Redo | Not supported; the stack is linear |

---

### Publication and Export Tools

<!-- screenshot: export dialog with overlay burn-in option selected -->

**Export options:**

| Option | Description |
|---|---|
| Save image | Save `filteredPixels` to PNG, TIFF, or JPEG |
| Save crop | Save the selected crop region |
| Export with overlays | Renders scale bar, annotations, measurements, and ROI overlays into the image using `copyobj` + `getframe` before saving |
| Batch export | Saves every loaded image with per-image auto-contrast; output format selectable |
| Copy to clipboard | Copies the current display (with overlays) to the system clipboard |

**Journal presets** (in the annotation formatting menu):

| Preset | Description |
|---|---|
| APS | Physical Review style: 8.6 cm column width, Helvetica, 7 pt labels |
| Nature | Nature Publishing Group: 88 mm / 180 mm columns, Arial |
| ACS | American Chemical Society: 8.9 cm column, Arial Narrow |
| Elsevier | Standard Elsevier article: 90 mm / 190 mm |

**EM colormap presets:**

| Preset | Intended use |
|---|---|
| SEM | Grayscale (standard) |
| TEM | Grayscale inverted |
| STEM-HAADF | Hot (bright high-Z contrast) |
| EDS | Jet or turbo (false color element maps) |
| Phase | HSV cyclic (EBSD/phase maps) |
| Topography | Copper or bone (surface height) |

---

### Keyboard Shortcuts

| Key | Action |
|---|---|
| Ctrl+O | Open file dialog |
| Ctrl+S | Save current image |
| Ctrl+Z | Undo last operation |
| A | Auto-contrast (2nd/98th percentile) |
| F | Fit image to window |
| + | Zoom in |
| - | Zoom out |

---

## Imaging Utilities (+imaging package)

The `+imaging` package provides the underlying signal-processing functions used by the GUI. All functions operate on plain numeric matrices and have no toolbox dependencies.

```matlab
% Contrast
adjusted = imaging.adjustContrast(pixels, 100, 3000);
% Linear stretch: values below 100 → 0, above 3000 → 1

% Filters
smoothed = imaging.applyGaussian(pixels, Sigma=2);
filtered = imaging.applyMedian(pixels, Window=5);   % Window: 3, 5, or 7

% Frequency domain
[mag, phase] = imaging.computeFFT(pixels);
% Returns log-scaled magnitude and phase arrays, same size as input

% Measurements
[distances, intensity] = imaging.lineProfile(pixels, x1, y1, x2, y2, ...
    PixelSize=2.4, PixelUnit='nm');
% distances: calibrated arc length vector; intensity: interp2-sampled values

d = imaging.measureDistance(x1, y1, x2, y2, PixelSize=2.4, PixelUnit='nm');
% Returns scalar Euclidean distance in specified units

% Annotations
imaging.addScaleBar(ax, PixelSize=2.4, PixelUnit='nm');
% Adds a calibrated scale bar rectangle and label to the axes

% Thumbnails
thumb = imaging.generateThumbnail(pixels, MaxSize=256);
% Downsamples via block-averaging (integer factors) or bilinear interp2
```

All functions accept a plain 2D (grayscale) or 3D (RGB) numeric array and return the same. No struct wrapping.

---

### EELS Analysis

FermiViewer includes built-in EELS (Electron Energy Loss Spectroscopy) analysis capabilities for DM3/DM4 spectrum data.

**Supported data types:**
- 1D spectra (single energy-loss spectrum)
- 3D spectrum images (spatial x spatial x energy datacube)

**Features:**
- Power-law and exponential background subtraction with user-defined pre-edge window
- Core-loss edge identification from built-in database (~50 edges: C-K, N-K, O-K, Fe-L₂₃, Ti-L₂₃, etc.)
- Elemental map extraction (integrate signal window with optional background subtraction)
- Thickness mapping via log-ratio method (t/λ = ln(I_total/I_ZLP))
- Zero-loss peak alignment (cross-correlation)

<!-- screenshot: EELS spectrum with background fit and edge markers -->

**GUI workflow:**
1. Load a DM3/DM4 spectrum file
2. Click **Enter EELS** in the EELS Spectrum panel
3. Set pre-edge window and click **Fit Background**
4. Toggle **Show Edges** to overlay known edge positions
5. For spectrum images: set signal window and click **Extract Map**

**Programmatic API:**
```matlab
api = FermiViewer();
api.loadImages({'eels_data.dm3'});
api.enterEELS();
api.eelsBackground([600 700]);         % fit background in 600-700 eV window
api.eelsExtractMap([708 750], [600 700]); % extract Fe-L map with BG subtraction
```

**Utility functions (`+imaging/`):**
| Function | Description |
|----------|-------------|
| `eelsEdgeTable` | Built-in table of ~50 EELS core-loss edges |
| `eelsBackground` | Power-law/exponential background subtraction |
| `eelsThicknessMap` | Log-ratio t/λ thickness mapping |
| `eelsAlignZLP` | Zero-loss peak alignment |
| `eelsExtractMap` | Elemental map from spectrum image |

### Advanced EELS Analysis

| Function | Description |
|----------|-------------|
| `eelsFourierLog` | Fourier-log deconvolution to remove plural scattering |
| `eelsELNES` | Extract near-edge fine structure (ELNES) from core-loss edges |
| `eelsKramersKronig` | Compute complex dielectric function via Kramers-Kronig transform |

**Fourier-Log Deconvolution:**
Removes plural (multiple) scattering from EELS spectra of thick specimens. Returns the single-scattering distribution and relative thickness t/lambda.
```matlab
[ssd, tOverLambda] = imaging.eelsFourierLog(E, spectrum, ZLPWindow=[-5 5]);
```

**ELNES Extraction:**
Isolates the near-edge fine structure by subtracting background and normalizing to the edge jump.
```matlab
result = imaging.eelsELNES(E, spectrum, EdgeOnset=532, FitWindow=[480 525]);
plot(result.relativeEnergy, result.intensity);
```

**Kramers-Kronig Analysis:**
Computes the complex dielectric function (eps1, eps2) and optical conductivity from low-loss EELS.
```matlab
result = imaging.eelsKramersKronig(E, spectrum, AccVoltage=200);
plot(result.energy, result.eps1, result.energy, result.eps2);
```

**Spectrum Image Navigator:**
In EELS mode with a 3D spectrum image loaded, click "Navigate Pixel" to interactively click on the spatial image and view the spectrum at each pixel position.

---

### Diffraction Pattern Indexing

Identify crystal phases from FFT or TEM diffraction patterns.

**Features:**
- Auto-detect bright spots in diffraction patterns
- Manual spot selection (click mode)
- Match measured d-spacings against built-in crystal database (~50 phases)
- Zone axis identification
- Ring overlay for matched phases
- Supports FFT geometry and calibrated TEM diffraction (camera length)

<!-- screenshot: Diffraction pattern with indexed spots and ring overlay -->

**GUI workflow:**
1. Display an FFT or diffraction image
2. Open the **Diffraction** panel
3. Click **Auto-detect Spots** or manually click spots
4. Enter camera length (mm) and accelerating voltage (kV)
5. Click **Match Phases** — results ranked by match score
6. Click **Overlay Rings** to show calculated ring positions

**Programmatic API:**
```matlab
api = FermiViewer();
api.loadImages({'diffraction.tif'});
api.findDiffSpots();
api.matchDiffraction();
result = api.getDiffResults();
fprintf('Top match: %s\n', result.candidates(1).phaseName);
```

**Utility functions:**
| Function | Description |
|----------|-------------|
| `calcElectronWavelength` | Relativistic electron wavelength (kV → Å) |
| `findDiffractionSpots` | Auto-detect spots with NMS filtering |
| `indexDiffraction` | Phase matching + zone axis identification |

### Kinematic Diffraction Simulation
Simulate the expected diffraction pattern for a known crystal structure and zone axis.
```matlab
result = imaging.simulateDiffraction('Silicon', ZoneAxis=[0 0 1], AccVoltage=200);
imagesc(log10(result.image + 1)); colormap gray; axis image;
```

### Virtual Dark-Field Imaging
Select a diffraction spot in the FFT and compute a virtual dark-field image showing regions with that periodicity.
```matlab
vdf = imaging.virtualDarkField(img, MaskCenter=[128 160], MaskRadius=10);
```

---

### EDS Quantification

Quantitative composition analysis from EDS element maps using the Cliff-Lorimer method.

**Features:**
- Auto-detect element names from channel labels (e.g., "Fe_Ka.tif" → Fe)
- Built-in k-factor table (47 elements, 200 kV, relative to Si)
- Atomic% and weight% maps
- Composition line profile along a user-drawn line
- ROI composition (mean atomic% in a rectangular region)

<!-- screenshot: EDS composition maps with quantification results -->

**GUI workflow:**
1. Enter EDS composite mode and load element maps
2. Click **Assign Elements** to map channels to element symbols
3. Click **Quantify (Cliff-Lorimer)** — computes atomic% and weight%
4. Click **Composition Profile** and draw a line for concentration profiles
5. Click **ROI Composition** and select a region for mean composition

**Programmatic API:**
```matlab
api = FermiViewer();
api.loadImages({'Fe_Ka.tif', 'O_Ka.tif', 'Ti_Ka.tif'});
api.enterEDS();
api.edsAssignElements({'Fe', 'O', 'Ti'});
api.edsQuantify();
q = api.getEDSQuantification();
% q.atomicPct, q.weightPct, q.elements
```

**Utility functions:**
| Function | Description |
|----------|-------------|
| `cliffLorimer` | Cliff-Lorimer thin-film quantification |
| `edsKFactorTable` | Built-in k-factors (47 elements, 200 kV) |
| `edsCompositionProfile` | Composition line profile from atomic% maps |

### ZAF Correction
For thicker specimens, the Cliff-Lorimer method is extended with atomic number (Z), absorption (A), and fluorescence (F) corrections.
```matlab
result = imaging.zafCorrection(maps, elements, Thickness=100, TakeOffAngle=20);
```

| Function | Description |
|----------|-------------|
| `zafCorrection` | Iterative ZAF-corrected EDS quantification |
| `massAbsorptionCoeff` | Mass absorption coefficient lookup for X-ray lines |

---

## Command-Line Import

Import EM images directly without opening the GUI.

### TIFF

```matlab
data = parser.importTIFF('sem_image.tif');
img  = data.metadata.parserSpecific.imageData;

imagesc(img.pixels);
colormap gray;
axis equal tight;

% Pixel calibration (if stored in FEI tag or standard TIFF resolution tags)
if img.calibrated
    title(sprintf('Pixel size: %.4g %s', img.pixelSize, img.pixelUnit));
end

% Multi-page stack: img.pixels is [H x W x N] for N frames
nFrames = size(img.pixels, 3);
```

### Gatan DM3 / DM4

```matlab
data = parser.importDM3('hrstem_image.dm3');   % also handles .dm4
img  = data.metadata.parserSpecific.imageData;

imagesc(img.pixels);
colormap gray;
axis image;

if img.calibrated
    title(sprintf('Pixel size: %.4g %s', img.pixelSize, img.pixelUnit));
end

% Full ImageTags metadata tree
tags = data.metadata.parserSpecific.imageTags;
```

### Headerless RAW

RAW files have no embedded metadata, so dimensions must be specified by the caller. `parser.importAuto` cannot dispatch these files automatically.

```matlab
data = parser.importRawImage('raw_image.raw', ...
    'Width',    1024, ...
    'Height',   768,  ...
    'BitDepth', 16);
img = data.metadata.parserSpecific.imageData;
imagesc(img.pixels); colormap gray; axis equal tight;
```

### Unified struct layout

All three parsers return the [[Unified Data Struct]] with an extended `metadata.parserSpecific.imageData` sub-struct:

| Field | Type | Description |
|---|---|---|
| `imageData.pixels` | numeric array | Pixel data `[H x W]` or `[H x W x C]` |
| `imageData.calibrated` | logical | `true` if pixel size was read from file |
| `imageData.pixelSize` | double | Pixel size in `pixelUnit` |
| `imageData.pixelUnit` | char | Unit string, e.g. `'nm'`, `'um'`, `'Å'` |
| `imageData.bitDepth` | int | Bit depth as stored on disk |
| `imageData.colorMode` | char | `'grayscale'` or `'RGB'` |

---

## Testing

```matlab
runAllTests(Group="em")       % EM parser + imaging utilities (no GUI, fast)
runAllTests(Group="emgui")    % headless FermiViewer API tests (requires display)
runAllTests(Group="eds")      % EDS multi-channel composite (10 tests)
```

Individual suites:

```matlab
run tests/test_em_parsers       % importTIFF, importRawImage, importDM3 (synthetic data)
run tests/test_imaging_utils    % contrast, filters, FFT, line profile, scale bar, thumbnail
run tests/test_em_gui_harness   % headless API: load, contrast, measure, rotate, export (12 tests)
run tests/test_eds_composite    % enterEDS, setEDSChannel, getEDSComposite, exitEDS (10 tests)
```

---

## Related Pages

- [[Parser Reference]] — `importTIFF`, `importDM3`, `importRawImage` detailed options
- [[Unified Data Struct]] — field layout shared by all parsers
- [[Supported File Formats]] — full format table
- [[GUI Overview]] — BosonPlotter GUI (for spectroscopy and diffraction data)
