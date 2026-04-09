# Imaging Utilities

The `+imaging` package contains all image-processing primitives used by `FermiViewer`, plus a full set of analysis functions (EELS, EDS quantification, diffraction) that are callable from scripts. Every function is written with **MATLAB built-ins only** — no Image Processing Toolbox, no Statistics Toolbox, no third-party dependencies.

```matlab
out = imaging.applyGaussian(img, Sigma=2);
[bg, sig] = imaging.eelsBackground(eLoss, spectrum, FitRange=[380 395]);
rgb = imaging.computeFFT(img, LogScale=true);
```

Everything listed here is also available interactively inside [[EM Image Viewer]]. The package is intentionally flat — no subpackages, one function per file — so discovery via tab-completion works well.

---

## Core Image Processing

| Function | Purpose |
|---|---|
| `adjustContrast` | Window/level linear stretch, clamped to `[Low High]` |
| `applyGaussian` | 2-D Gaussian filter via `conv2` with a manual kernel |
| `applyMedian` | 2-D median filter (vectorised sort, windows 3–7) |
| `clahe` | Contrast-limited adaptive histogram equalisation (no toolbox) |
| `butterworthFilter` | Butterworth frequency-domain filter (low/high/band) |
| `unsharpMask` | Edge-preserving sharpening via unsharp mask |
| `planeLevel` | Plane-fit background removal for tilted fields |
| `binImage` | Integer pixel binning for noise reduction |
| `noiseEstimate` | MAD and local-variance noise metrics |
| `surfaceRoughness` | `Ra / Rq / Rz` roughness metrics |
| `morphOp` | Erode / dilate / open / close (structuring element: disk, square, cross) |
| `multiOtsu` | Multi-level Otsu thresholding |
| `watershed` | Marker-based watershed segmentation |
| `connectedComponents` | 4/8-connected labelling |
| `distanceTransform` | Euclidean distance transform |
| `templateMatch` | Normalised cross-correlation template matching |
| `particleAnalysis` | Segment + measure particles (area, centroid, eccentricity, etc.) |
| `stitchImages` | Phase-correlation stitching of overlapping tiles |

## Geometry and Measurement

| Function | Purpose |
|---|---|
| `lineProfile` | Intensity along an arbitrary line via `interp2`; honours pixel calibration |
| `measureDistance` | Calibrated two-point Euclidean distance |
| `radialProfile` | Radial average around a centre point |
| `azimuthalIntegrate` | Azimuthal integration of 2-D diffraction patterns → 1-D I(q) |
| `addScaleBar` | Scale-bar rectangle + label overlay (draggable in the GUI) |
| `addColorbar` | Colorbar with units label |
| `generateThumbnail` | Fast downsample via block-averaging or `interp2` |
| `buildFigurePanel` | Multi-panel figure layout helper (used by the Figure Builder) |

## FFT and Crystallography

| Function | Purpose |
|---|---|
| `computeFFT` | `fft2 → fftshift → log` magnitude display + phase output |
| `findDiffractionSpots` | Peak-finding in FFTs or diffraction patterns |
| `indexDiffraction` | Match spot lists to a built-in crystal phase database |
| `simulateDiffraction` | Kinematic diffraction pattern for a given phase + zone axis |
| `virtualDarkField` | Virtual dark-field image from selected reciprocal-space spots |
| `latticeMeasure` | HRTEM / FFT lattice-spacing measurement |
| `geometricPhaseAnalysis` | GPA strain mapping |
| `estimateCTF` | Thon-ring-based CTF estimate |
| `countDefectLines` | Defect line density from HRTEM lattice images |
| `fitInterfaceWidth` | Fit interface sigmoid width from a line profile |
| `backProject` | Simple back-projection for tomographic reconstruction |
| `calcElectronWavelength` | Relativistic electron wavelength from accelerating voltage (kV → Å) |

## EELS

| Function | Purpose |
|---|---|
| `eelsEdgeTable` | Built-in core-loss edge database (~50 edges) |
| `eelsBackground` | Power-law / exponential pre-edge background subtraction |
| `eelsAlignZLP` | Zero-loss-peak alignment via cross-correlation |
| `eelsExtractMap` | Elemental map extraction from a 3-D spectrum image |
| `eelsThicknessMap` | Log-ratio `t/λ` thickness map |
| `eelsFourierLog` | Fourier-log deconvolution for plural-scattering removal |
| `eelsELNES` | Fine-structure (ELNES) analysis |
| `eelsKramersKronig` | Kramers–Kronig analysis for the dielectric function |

## EDS Quantification

| Function | Purpose |
|---|---|
| `edsKFactorTable` | Built-in Cliff-Lorimer k-factor table |
| `cliffLorimer` | Two-element Cliff-Lorimer quantification |
| `massAbsorptionCoeff` | Mass absorption coefficient lookup |
| `zafCorrection` | ZAF matrix correction for EDS quantification |
| `edsCompositionProfile` | Composition-vs-position line profile from an EDS spectrum image |

## Calling conventions

All functions use named arguments via `arguments` blocks (R2021b+):

```matlab
out = imaging.applyGaussian(img, Sigma=1.5, KernelSize=9);
[edge, bg] = imaging.eelsBackground(eLoss, counts, ...
    FitRange=[380 395], Model="power");
```

Inputs are plain 2-D or 3-D numeric arrays (or the unified data struct's `metadata.rawPixels`). None of the functions mutate input in place.

## Testing

Most functions are covered by the `em`, `eels`, `eels_adv`, `eds`, `edsquant`, `diffindex`, and `diff_sim` test groups:

```matlab
runAllTests(Group="em")
runAllTests(Group="eels_adv")
runAllTests(Group="edsquant")
```

## Related pages

- [[EM Image Viewer Overview]] — the GUI that wraps these utilities.
- [[EM Image Viewer]] — full feature reference for `FermiViewer`.
- [[EDS Composite Mode]] — multi-channel false-colour overlay.
- [[Unified Data Struct]] — how `rawPixels` and metadata flow through the toolbox.
- [[Running Tests]] — test group reference.
