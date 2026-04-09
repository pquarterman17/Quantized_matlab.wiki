# EDS Composite Mode

EDS composite mode is a feature of [[EM Image Viewer|FermiViewer]] for building a **multi-channel false-colour overlay** from several grayscale elemental maps. It is the main way to visualise an EDS dataset (one map per element) as a single interpretable image, without ever leaving MATLAB or loading an image-processing toolbox.

```matlab
FermiViewer                 % launch the GUI, then click "Enter EDS Mode"
```

---

## When to use it

- You have several grayscale images representing different elements (Fe-K, O-K, Cr-K, …) and want to see them all at once.
- You need a publication-quality RGB composite with per-channel colour, intensity, and visibility control.
- You want an exportable RGB PNG/TIFF of the composite — not just a screenshot.

If you only have one image, EDS mode adds nothing. Use the normal contrast / colormap tools instead.

## Entering EDS mode

1. Load two or more images of the same scene (File ▸ Open, or drag-and-drop).
2. Click **Enter EDS Mode** (toolbar toggle or the button in the Tools ▸ EDS Channels panel).
3. The view switches to a false-colour composite with one channel per loaded image, automatically coloured from a default palette (red, green, blue, cyan, magenta, yellow, …).

While EDS mode is active, single-image tools (contrast sliders, filters, measurements, FFT) are disabled to avoid ambiguous state. Exit EDS mode to return to normal image tools.

EDS mode and Compare mode are mutually exclusive. Entering one automatically exits the other.

## The channel panel

Each channel exposes four controls:

| Control | Effect |
|---|---|
| **Label** | Free-text label (defaults to the source filename). Used in the legend and in exports. |
| **Colour** | `red / green / blue / cyan / magenta / yellow / gray`. Cyan/magenta/yellow populate two RGB planes; gray populates all three. |
| **Visible** | Toggles the channel on/off without deleting it. |
| **Intensity** | 0.0 – 2.0 multiplier applied to the normalised channel before blending. |

Use **Add Channel** and **Remove Channel** to reassign the list from the currently loaded images.

## How the blend works

Composite generation lives in `compositeEDS()` inside `FermiViewer.m`. For every visible channel, FermiViewer:

1. Fetches the grayscale image and crops it to the minimum `H × W` of all visible channels (mismatched dims are simply cropped, not resampled).
2. Normalises the pixels to `[0, 1]` using the channel's own min/max — each channel is independently stretched.
3. Multiplies by the channel's **intensity** slider.
4. Maps the scalar image to an RGB triple via `applyColorChannel`:
   - `red` → R plane only
   - `green` → G plane only
   - `blue` → B plane only
   - `cyan` → G + B planes
   - `magenta` → R + B planes
   - `yellow` → R + G planes
   - `gray` → all three planes
5. **Adds** the per-channel RGB into the running composite.
6. Clamps the final composite to `[0, 1]` (so bright overlapping channels saturate toward white).

Because the blend is additive and clamped, a region that is simultaneously bright in *Fe* and *Cr* will not "colour-mix" as subtractive CMYK would — it will head toward the sum of their assigned colours, saturating at white when two complementary colours overlap. This is the correct behaviour for false-colour compositing but can be surprising if you expect paint-style mixing.

## Export

**Export RGB…** saves the current composite as a 3-channel image. The button is enabled only while EDS mode is active. The saved image is the exact `[H × W × 3]` array used by the axes, so the exported PNG/TIFF matches what you see on screen pixel-for-pixel (before any figure-level scaling).

For a composite with a scale bar, turn on the scale bar overlay *before* exporting — it is baked into the export.

## Programmatic API

The headless API exposes the same functionality for scripted workflows and tests:

```matlab
api = FermiViewer();
api.loadImages({'Fe.tif', 'O.tif', 'Cr.tif'});
api.enterEDSMode();
api.setEDSChannel(1, Color="red",   Intensity=1.0, Label="Fe");
api.setEDSChannel(2, Color="green", Intensity=0.8, Label="O");
api.setEDSChannel(3, Color="blue",  Intensity=1.2, Label="Cr");
rgb = api.getEDSComposite();    % returns H×W×3 double in [0,1]
api.exportEDSComposite('out.png');
api.exitEDSMode();
```

This is the path the `eds` test group uses, so anything the GUI can do is reproducible from a script.

## Caveats

- **Same scene only.** The blend crops to the smallest common dimensions and assumes the images are already aligned. Use the stitching / registration tools (`imaging.stitchImages`, or an external alignment step) first if your maps are not pixel-aligned.
- **Per-channel normalisation** means a dim channel will be stretched to full intensity — a weak trace element can look just as bright as a dominant one. Use the **Intensity** slider to rebalance.
- **Not a spectrum fit.** This mode only blends images. For actual EDS quantification (k-factor / Cliff-Lorimer / ZAF), use the functions in [[Imaging Utilities]] (`imaging.cliffLorimer`, `imaging.zafCorrection`, `imaging.edsCompositionProfile`).
- **Only image-space data.** Spectrum images should be reduced to per-element maps first (typically via `imaging.eelsExtractMap` for EELS or your EDS software's elemental map export for EDS).

## Testing

```matlab
runAllTests(Group="eds")          % EDS composite mode GUI + API tests
runAllTests(Group="edsquant")     % Cliff-Lorimer / ZAF quantification
```

## Related pages

- [[EM Image Viewer Overview]] — high-level intro to FermiViewer.
- [[EM Image Viewer]] — full feature reference (section: *EDS Multi-Channel Composite*).
- [[Imaging Utilities]] — `+imaging` package, including `cliffLorimer`, `zafCorrection`, `edsCompositionProfile`.
- [[Running Tests]] — test group reference.
