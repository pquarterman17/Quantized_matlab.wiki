# Plotting Helpers

The `+plotting` package provides functions for publication-quality figure formatting and export. The `+styles` package defines visual themes.

---

## styles.default

Returns a theme struct with publication-ready defaults.

```matlab
th = styles.default();
```

**Fields:**

| Field | Default | Description |
|---|---|---|
| `colors` | 6x3 matrix | Colorblind-friendly palette (6 colors) |
| `lineWidth` | 1.5 | Default line width |
| `lineWidthThin` | 0.75 | Thin line width (gridlines, etc.) |
| `markerSize` | 6 | Default marker size |
| `fontSize` | 12 | Axis label and tick font size |
| `titleFontSize` | 14 | Title font size |
| `legendFontSize` | 10 | Legend font size |
| `figWidth` | 14 | Figure width (cm) |
| `figHeight` | 10 | Figure height (cm) |
| `tickDir` | `'in'` | Tick direction |
| `boxOn` | `true` | Draw axis box |
| `gridAlpha` | 0.25 | Grid line transparency |

---

## plotting.lineColors

Get N colors from the active theme palette.

```matlab
colors = plotting.lineColors(n)              % uses styles.default
colors = plotting.lineColors(n, theme)       % uses custom theme
```

Returns an [Nx3] RGB matrix. Cycles through the palette when N exceeds the number of defined colors.

```matlab
cols = plotting.lineColors(3);
plot(x, y1, 'Color', cols(1,:));
plot(x, y2, 'Color', cols(2,:));
plot(x, y3, 'Color', cols(3,:));
```

---

## plotting.formatAxes

Apply a visual theme to axes.

```matlab
plotting.formatAxes(ax, theme)
plotting.formatAxes(ax, theme, 'XLabel', 'Field (Oe)', 'YLabel', 'Moment (emu)')
```

**Options:**

| Name | Type | Description |
|---|---|---|
| `XLabel` | string | X-axis label text |
| `YLabel` | string | Y-axis label text |
| `Title` | string | Axes title |
| `XScale` | string | `'linear'` or `'log'` |
| `YScale` | string | `'linear'` or `'log'` |

Sets font sizes, tick direction, grid, box, and line widths from the theme. Falls back to `styles.default()` if no theme is provided.

---

## plotting.saveFigure

Export a figure to an image or vector file.

```matlab
plotting.saveFigure(fig, 'output.pdf')
plotting.saveFigure(fig, 'output.png', 'Resolution', 600)
```

**Options:**

| Name | Type | Default | Description |
|---|---|---|---|
| `Resolution` | int | 300 | DPI for raster formats (PNG, TIFF) |

**Supported formats** (detected from extension):
- `.png` -- raster, 300 dpi default
- `.pdf` -- vector
- `.svg` -- vector
- `.eps` -- vector (Encapsulated PostScript)
- `.tiff` -- raster, 300 dpi default

Uses `exportgraphics` (R2020a+) for high-quality output.

---

## Example: Publication Figure

```matlab
data = parser.importRigaku_raw('scan.raw');
th   = styles.default();
cols = plotting.lineColors(1, th);

fig = figure('Units', 'centimeters', 'Position', [5 5 th.figWidth th.figHeight]);
plot(data.time, data.values(:,1), 'Color', cols(1,:), 'LineWidth', th.lineWidth);

plotting.formatAxes(gca, th, ...
    'XLabel', '2\theta (\circ)', ...
    'YLabel', 'Intensity (cps)');

plotting.saveFigure(fig, 'xrd_scan.pdf');
```
