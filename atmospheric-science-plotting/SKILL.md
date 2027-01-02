---
name: atmospheric-science-plotting
description: Publication-grade plotting for atmospheric, climate, and ocean science.
---

# Atmospheric Science Plotting

Plot local atmospheric, climate, and ocean data to journal standard.

**Every figure must serve the scientific question.** Choose panels, scales, and layers to make the key patterns and comparisons clear.

## Workflow

New analyses run steps 1–7. Figure-only fixes use Patch Mode.

1. **Probe** — Inspect metadata only: `ncdump -h`, `cdo sinfon`, `h5dump -H`, or a metadata-only Python one-liner for Zarr.
2. **Plan** — Ask only scientific questions that change the result, each with a recommended answer. Record every adopted assumption in the plan and the README.
3. **Build** — `figN/compute_*.py`, `figN/plot_*.py`, `data_output/figN/...`. Do not reorganize existing projects unless asked.
4. **Compute** — Scripts run without required CLI args, are idempotent, and write reusable outputs before plots read them. Print each output's min, max, NaN fraction, and units, so a wrong variable, unit, or sign is caught before plotting.
5. **Plot** — Follow Plot Standards.
6. **Review** — Run RR until each figure is `PASS` or `BLOCKED`.
7. **Export and document** — Export final files (Plot Standards › Export), then write or update one Chinese `README.md` from the README Template. `BLOCKED` figures and unresolved risks go in its risk section.

## Compute Rules

- **Speed and efficiency** — Prefer packages and algorithms that improve computational efficiency, such as dask.
- **Regridding** — `cdo remapcon` / xesmf `"conservative"` for precipitation and fluxes; `remapbil` / `"bilinear"` for smooth state variables (T, Z, u, v, q). Default to `cdo`; switch tool or method when the data calls for it.

## Plot Standards

The rendered PNG, not code parameters, is ground truth; the goal is a high-quality scientific figure ready for publication in a top-tier atmospheric-science journal.

### Size and Fonts

Figure widths are final print widths: 50–85 mm single column, 105–170 mm double column, height under 228 mm; `figsize` takes inches, so pass `(width_mm / 25.4, height_mm / 25.4)`. Font sizes are therefore print sizes: panel letters 12 pt bold, panel descriptions 10 pt, everything else (ticks, labels, legends, colorbar, vector key) 8–9 pt, never below 8 pt.

Arial, with Helvetica, then Liberation Sans (Arial's metrics, on most Linux hosts) as fallbacks; when patching, keep the project's existing font. Mathtext uses the same family so units stay upright, and the PDF embeds TrueType fonts so its text stays editable:

```python
plt.rcParams.update({
    "font.family": "sans-serif",
    "font.sans-serif": ["Arial", "Helvetica", "Liberation Sans"],
    "font.size": 8,
    "mathtext.default": "regular",
    "mathtext.fontset": "custom",
    "mathtext.rm": "sans",
    "mathtext.it": "sans:italic",
    "mathtext.bf": "sans:bold",
    "mathtext.cal": "sans:italic",
    "mathtext.fallback": "stixsans",
    "axes.linewidth": 0.6,
    "xtick.major.width": 0.6,
    "ytick.major.width": 0.6,
    "legend.frameon": False,
    "pdf.fonttype": 42,
})
```

Units in mathtext superscripts: `r"W m$^{-2}$"`, `r"m s$^{-1}$"`. Never slash notation. Statistical symbols stay italic: `r"$\mathit{r}$ = 0.62"`.

### Colormaps and Levels

Use explicit discrete `levels` for every filled field: roughly 8–14 bins with round boundaries. Signed fields where 0 is meaningful take a diverging map, one-signed fields a sequential map. Colormaps come only from this table (`_r` reverses):

| Field | Colormap |
|---|---|
| Temperature, SST, height, SLP, heat flux, radiation: anomaly, difference, trend, regression, correlation | `RdBu_r` (warm / high is red); or `bwr` |
| Precipitation, humidity, soil moisture, cloud: the same signed quantities | `BrBG` (wet is green); `BrBG_r` when positive means drying, e.g. moisture-flux divergence |
| Raw u, v, ω, vorticity, divergence, streamfunction, net radiation | `RdBu_r`; `PuOr_r` or `PRGn` when the figure already uses `RdBu_r` for another variable |
| Raw temperature, heatwave metrics | `YlOrRd` |
| Raw precipitation, humidity, precipitable water, cloud | `YlGnBu` |
| Wind speed, variance | `viridis` or `plasma` |
| Raw height, SLP | line contours, not a fill |
| Any other field | the colormap conventional for it in the literature |

- For diverging maps, use symmetric `levels` with a white bin centered on zero (e.g., ±0.2, ±0.6, ±1.0, …); 0 itself is not a level.
- `extend="both"` whenever values can exceed `levels`; `"max"` / `"min"` only when the other end of `levels` is the field's physical bound (0 for precipitation or speed): `contourf` leaves values beyond an unextended end unfilled, and they show as missing-data grey.
- Fill smooth fields with `contourf`; use `pcolormesh` for fields with km-scale detail.
- Every `contourf` and `pcolormesh` takes `norm=BoundaryNorm(levels, cmap.N, extend=extend)`; without the norm, uneven levels (the wide zero bin, precipitation steps) crowd into a few shades. `contourf` also takes `levels=levels, extend=extend`, or it leaves values beyond `levels` unfilled; `pcolormesh` rejects `extend`.
- Comparable panels share `levels`, `cmap`, `norm`, `extend`. Never autoscale per panel. Choose `levels` based on the scientific question and data distribution. Preserve meaningful weak signals and avoid excessive saturation.
- On a mostly dark fill (the low end of `viridis`), draw coastlines, vectors, and dots in white, or reverse the map (`viridis_r`).

### Colorbars

One shared colorbar per variable and scale: horizontal below maps, vertical for a standalone map or a right-side shared bar, with a short label and units. Draw it with `add_colorbar`, which sets the size in mm and labels the level boundaries at even intervals: matplotlib's own `aspect` and `pad` are relative, so the bar comes out too thick, too thin, or against the tick labels, and its default ticks are uneven on diverging maps.

```python
from matplotlib.transforms import Bbox

def add_colorbar(fig, filled, axs, label, orientation="horizontal", length=110):
    """Bar 3 mm thick and 2 mm from the panels `axs`, as long as their side up to `length` mm."""
    axs, levels, vertical = np.ravel(axs).tolist(), filled.norm.boundaries, orientation == "vertical"
    n, cb = len(levels), None
    for _ in range(2):  # the bar resizes the panels, so size it again once it is there
        fig.draw_without_rendering()
        w, h = Bbox.union([a.get_position() for a in axs]).size * fig.get_size_inches() * 25.4
        side, across = (h, w) if vertical else (w, h)
        long = min(side, length)
        thick = min(3, long / 15)  # thinner on short bars
        if cb:
            cb.remove()
        cb = fig.colorbar(filled, ax=axs, orientation=orientation, label=label,
                          shrink=long / side, aspect=long / thick, pad=2 / across,
                          extendfrac=thick / (long - 2 * thick))
    cb.minorticks_off()
    cb.ax.tick_params(length=2)

    signed = n % 2 == 0 and np.isclose(levels[0], -levels[-1])
    names = None if signed else [f"{v:g}".replace("-", "\N{MINUS SIGN}") for v in levels]
    cb.set_ticks(levels, labels=names)
    fig.draw_without_rendering()
    texts = cb.ax.get_yticklabels() if vertical else cb.ax.get_xticklabels()
    size = max(t.get_window_extent().size[int(vertical)] for t in texts) / fig.dpi * 25.4
    step = int(np.ceil((size + 1.5) * (n - 1) / (long - 2 * thick)))  # 1.5 mm between labels
    start = 0
    if signed:  # only an odd step stays even across the zero bin
        step += step % 2 == 0
        start = (n // 2 - (step + 1) // 2) % step
    cb.set_ticks(levels[start::step], labels=names and names[start::step])
    return cb

# after every panel's extent, fill, and text; before the trim loop (Layout and Panels)
cb = add_colorbar(fig, filled, axs, "Temperature anomaly (K)")
```

- Bars under about 80 mm have room for about 10 levels; with more, only every third is labeled and the end values may go unlabeled.
- Scale the data so the tick labels stay between about 0.01 and 1000, with the power of ten in the label: `r"Vorticity (10$^{-5}$ s$^{-1}$)"`.

### Layout and Panels

- Always create figures with `dpi=600` and `layout="compressed"` for map grids or `layout="constrained"` otherwise; use `GridSpec` / `subplot_mosaic` inside it for 3+ panels or shared colorbars.
- Maps have a fixed aspect: a figure too tall leaves white bands between rows, one too short leaves them between columns. Create the figure at the 228 mm limit under `"compressed"`; once every panel's extent, fill, and text is set, add the colorbars, then set the gaps and trim the height to the content:
  ```python
  pad = 0.08  # inches around each panel: about 4 mm between panels
  fig.get_layout_engine().set(w_pad=pad, h_pad=pad, wspace=0, hspace=0)
  for _ in range(3):  # a horizontal colorbar needs more than one pass
      fig.canvas.draw()
      fig.set_size_inches(fig.get_figwidth(), fig.get_tightbbox().height + 2 * pad)
  fig.canvas.draw()  # settle the layout at the final size
  ```
- Panel letters: lower-case bold `a`, `b`, `c` at each panel's upper-left above the frame: `ax.text(0, 1.02, "a", transform=ax.transAxes, ha="left", va="bottom", fontsize=12, fontweight="bold")`.
- Panel descriptions: noun phrases of 6 words or fewer (`850 hPa wind`, `El Niño composite`), centered: `ax.text(0.5, 1.02, "850 hPa wind", transform=ax.transAxes, ha="center", va="bottom", fontsize=10)`. Letters, descriptions, and the vector key share one y per row; where a centered description would touch the key (panels under about 70 mm wide), left-align it just right of the letter. In a grid of variables × cases, write each case once above its column and each variable once left of its row instead of repeating them: `ax.set_ylabel` on rectangular projections, rotated `ax.text` on others, where the y-axis is hidden.
- No `suptitle`, figure caption, default axis title, data stamp, or explanatory text inside the figure; interpretation goes to the caption or README.

### Maps

| Region | Projection |
|---|---|
| Global | `Robinson(central_longitude=0)` or `PlateCarree(central_longitude=180)` |
| Tropics and mid-latitude regional | `PlateCarree` (default); `LambertConformal` for mid-latitudes when justified |
| Polar | `NorthPolarStereo` / `SouthPolarStereo` |

- Data calls (`contourf`, `contour`, `pcolormesh`, `quiver`, `scatter`) take `transform=`, the CRS of the data's own coordinates: `ccrs.PlateCarree()` for lat/lon, the file's `grid_mapping` CRS for rotated or projected grids; without it coordinates are read in the projection's own units and the field is silently misplaced. `add_geometries` takes its geometries' CRS as `crs=`; panel text takes `transform=ax.transAxes`.
- Global fields need a cyclic point:
  ```python
  from cartopy.util import add_cyclic
  cyc, cyc_lon = add_cyclic(da.values, x=da["lon"].values, axis=da.get_axis_num("lon"))
  ```
- Regions crossing 0° or 180°: before subsetting, convert longitudes with `assign_coords` to −180–180 (`(da.lon + 180) % 360 - 180`) for a region crossing 0°, or to 0–360 (`da.lon % 360`) for one crossing 180°, then `sortby("lon")`.
- `ax.coastlines(res, linewidth=0.5, color="0.2")`: `"110m"` for global and hemispheric maps, `"50m"` for regional ones, `"10m"` for panels spanning under about 20° of longitude. No national borders unless scientifically needed; a border of China comes from a user-supplied standard-map shapefile via `add_geometries`, never `cfeature.BORDERS` (Natural Earth).
- Missing data shows grey, never white, which already means near zero: `ax.set_facecolor("0.85")`.
- Fields defined only on land (soil moisture, snow, runoff) or only on ocean (SST) are set to missing elsewhere with the dataset's land–sea mask.
- Rectangular projections take frame ticks at round values within the map's extent, and no interior gridlines. Panels sharing one extent label only the left column and bottom row; panels with their own extent label each. On `central_longitude=180`, write `lon_ticks` in 0–360: −180…180 leaves the right edge unlabeled.
  ```python
  from cartopy.mpl.ticker import LatitudeFormatter, LongitudeFormatter
  ax.set_xticks(lon_ticks, crs=ccrs.PlateCarree())
  ax.set_yticks(lat_ticks, crs=ccrs.PlateCarree())
  ax.xaxis.set_major_formatter(LongitudeFormatter())
  ax.yaxis.set_major_formatter(LatitudeFormatter())
  ax.tick_params(labelleft=col == 0, labelbottom=row == nrows - 1)
  ```
- Other projections keep thin gridlines, labeled the same way: `gl = ax.gridlines(draw_labels=True, x_inline=False, y_inline=False, rotate_labels=False, linestyle="--", linewidth=0.4, color="0.5", alpha=0.6)`; `gl.top_labels = gl.right_labels = False; gl.left_labels = col == 0; gl.bottom_labels = row == nrows - 1`.
- Polar maps spanning all longitudes take a circular frame (`import matplotlib.path as mpath`): `t = np.linspace(0, 2 * np.pi, 200); ax.set_boundary(mpath.Path(np.c_[np.sin(t), np.cos(t)] * 0.5 + 0.5), transform=ax.transAxes)`. Their gridlines also take `xlocs=np.arange(-180, 180, 60), ylocs=[40, 60, 80]` (negated on `SouthPolarStereo`) and `y_inline=True`, and of the label sides only `gl.top_labels = False`: every meridian is labeled upright except the top one, which would hit the letter row.
- Study-region boxes: dashed red/blue, linewidth 1.2–2.0, high zorder.

### Vectors and Contours

Draw wind and flux vectors with `quiver`, scaled in inches so a speed has one length on the page in every panel. One arrow every 3–4 mm, about 25 across an 85 mm panel; `ref`, a round speed near the 90th percentile within the map's extent, about one arrow spacing long.

```python
# after the trim loop (Layout and Panels); lon, lat, u, v as NumPy arrays
w, h = ax.get_position().size * fig.get_size_inches()  # panel size in inches
ref, ref_len, step = 10, 0.15, 3.5 / 25.4  # reference speed; its length and the arrow spacing, inches
nx = max(1, round(step / w * np.ptp(ax.get_xlim()) / np.median(np.abs(np.diff(lon, axis=-1)))))
ny = max(1, round(step / h * np.ptp(ax.get_ylim()) / np.median(np.abs(np.diff(lat, axis=0)))))
sx, sy = slice(nx // 2, None, nx), slice(ny // 2, None, ny)
X, Y = (lon[sx], lat[sy]) if lon.ndim == 1 else (lon[sy, sx], lat[sy, sx])
U, V, crs = u[sy, sx], v[sy, sx], ccrs.PlateCarree()

weak = np.hypot(U, V) < 0.1 * ref  # would render as stubs
U, V = np.where(weak, np.nan, U), np.where(weak, np.nan, V)
q = ax.quiver(X, Y, U, V, transform=crs,
              scale=ref / ref_len, scale_units="inches", units="inches", width=0.008,
              headwidth=4, headlength=5, headaxislength=4, pivot="mid",
              color="0.2", zorder=3)
ax.quiverkey(q, 1 - ref_len / w, 1.02 + 0.06 / h, ref, rf"{ref} m s$^{{-1}}$",
             labelpos="W", labelsep=0.04, coordinates="axes",
             fontproperties={"size": 8})  # arrow tip on the panel's right edge
```

- On non-rectangular projections, replace the lines from `nx` to `crs` with the block below: it corrects the direction, which cartopy tilts toward the meridians at high latitudes, then interpolates; mask only after that. Interpolation is slow, so first thin fields finer than 1°.
  ```python
  from cartopy.vector_transform import vector_scalar_to_grid
  speed = np.hypot(u, v)
  angle = np.arctan2(v * np.cos(np.radians(lat[:, None] if lat.ndim == 1 else lat)), u)
  crs = ax.projection
  X, Y, U, V = vector_scalar_to_grid(
      ccrs.PlateCarree(), crs, (round(w / step), round(h / step)), lon, lat,
      speed * np.cos(angle), speed * np.sin(angle), target_extent=ax.get_extent(crs))
  ```
- Comparable panels share `ref`, `ref_len`, and one key on the top-right panel; a panel with its own `ref` takes its own key.
- In composites and regressions, vectors where neither component passes the test are grey: with `sig` true where either passes, pass it to `quiver` after `V`, thinned like the components (on non-rectangular projections, `sig.astype(float)` goes through `vector_scalar_to_grid` with them), with `cmap=ListedColormap(["0.6", "0.2"]), clim=(0, 1)`.
- The strides and `quiverkey` read the panel size: draw vectors after the trim loop on maps, elsewhere after one `fig.canvas.draw()`. The layout does not see the key: on a panel with neither letter nor description, reserve its row before the trim loop with `ax.text(1, 1.02, " ", transform=ax.transAxes, va="bottom", fontsize=10)`.
- Contours: zero contour dark, 0.8–1.0 pt; others 0.4–0.6 pt with moderate alpha; label selected contours only.

### Significance

Visible but subordinate to the field. Stipple significant areas with whole dots on a lattice fixed on the page, so they stay evenly spaced on every projection and between close pressure levels:

```python
from scipy.interpolate import RegularGridInterpolator, griddata
from scipy.spatial import Delaunay

def stipple(ax, x, y, sig, spacing=1.5, transform=None, **kwargs):
    """Dots `spacing` mm apart on the page wherever the boolean sig(y, x) is True; x, y 1-D, or 2-D on maps."""
    x, y, sig = map(np.asarray, (x, y, sig))
    w, h = ax.get_position().size * ax.figure.get_size_inches() * 25.4  # panel, mm
    gx, gy = np.meshgrid(np.arange(spacing / 2, w, spacing) / w,
                         np.arange(spacing / 2, h, spacing * 0.866) / h)
    gx[1::2] += spacing / 2 / w  # stagger alternate rows
    px, py = ax.transData.inverted().transform(
        ax.transAxes.transform(np.c_[gx.ravel(), gy.ravel()])).T
    if x.ndim == 2:  # curvilinear grid (WRF, ocean models)
        g = ax.projection.transform_points(transform, x, y)[..., :2]
        ok = np.isfinite(g).all(axis=-1)
        points, dots = g[ok], np.c_[px, py]
        inside = Delaunay(points).find_simplex(dots) >= 0  # nearest extrapolates beyond the grid
        on = inside & (griddata(points, sig[ok], dots, method="nearest") > 0.5)
    else:
        qx, qy = px, py
        if transform is not None:  # map: from the projection to the data's own coordinates
            qx, qy = transform.transform_points(ax.projection, px, py)[:, :2].T
            if np.ptp(transform.x_limits) == 360:  # degrees: wrap into the data's longitudes
                qx = (qx - np.min(x)) % 360 + np.min(x)
        look = RegularGridInterpolator((y, x), sig.astype(float), method="nearest",
                                       bounds_error=False, fill_value=0)
        on = look(np.c_[qy, qx]) > 0.5
    return ax.scatter(px[on], py[on], **{"s": 1.5, "c": "0.2", "linewidths": 0, **kwargs})

# after the trim loop (Layout and Panels)
stipple(ax, lon, lat, p < 0.05, transform=ccrs.PlateCarree())  # p on the (lat, lon) grid
```

- `spacing` is the dot spacing in mm, `s` the dot area in pt². Dots should never merge into dark patches or hide the field.
- `stipple` reads the panel size and axis limits: call it after the trim loop on maps, elsewhere after the limits, axis inversion, and one `fig.canvas.draw()`. Off maps, omit `transform`: `stipple(ax, lat, lev, p < 0.05)`.
- Global maps take the cyclic point on the mask too, with its longitudes: `sig, cyc_lon = add_cyclic(p < 0.05, x=lon, axis=1); stipple(ax, cyc_lon, lat, sig, transform=ccrs.PlateCarree())`.

### Other Figure Types

- Time series: thin lines, zero or reference line for anomalies, uncertainty as shaded bands.
- Cross-section / profile: pressure axis inverted (1000 hPa at the bottom); topography filled grey. For (v, ω) vectors, plot `-omega * factor` with a stated factor: `quiver` draws positive values upward on the page whichever way the axis runs, so ascent (ω < 0) then points up. Compute `sx` from `lat`, and take arrows from levels evenly spaced on the axis, e.g. every 100 hPa: `k = np.unique(np.abs(lev[:, None] - np.arange(1000, 99, -100)).argmin(axis=0)); ax.quiver(lat[sx], lev[k], v[k][:, sx], -omega[k][:, sx] * factor, ...)`.
- Correlation matrices: diverging, centered at 0, limits `[-1, 1]`; significance as dots or outlines, not numbers in every cell.
- EOF: diverging maps centered at 0; PCs normalized with a zero line; explained variance in the panel description; state the sign convention.
- Scatter / regression: annotate r, slope, or p only when central to the result.

### Export

Everything renders at 600 dpi. Each plot script takes an optional `--final` flag: without it a PNG for RR, with it a PNG and a PDF.

```python
exts = ("png", "pdf") if final else ("png",)
for ext in exts:
    fig.savefig(f"{stem}.{ext}", dpi=600)
plt.close(fig)
```

Never pass `bbox_inches="tight"`: it crops the canvas, so the width and font sizes no longer match print. Rasterize filled fields (`filled.set_rasterized(True)`) and keep text, coastlines, and vectors as vector: PDF viewers otherwise show white hairlines between `contourf` polygons.

## RR Rules

Review-revision (RR) catches visual defects and obvious data errors in each rendered figure.

- Open the rendered PNG every iteration; reviewing code alone never counts.
- Check it against Plot Standards and the checklist below, then classify: `PASS` (nothing left), `REVISE` (fix every visible issue that needs no new information, re-render once, repeat), or `BLOCKED` (needs a user decision or missing input, or the output is unreadable).
- Inspect the PNG at least once before `PASS`; at most 5 `REVISE` rounds. If not `PASS` by then, mark `BLOCKED` and list what remains in the README.
- Numbers in Plot Standards are starting values unless stated as limits. Adjust line widths, densities, dot size and spacing, gaps, colorbar `length`, thickness, and gap, levels, and the vector `ref`, `ref_len`, `step`, and weak-wind threshold to the actual data, a scientific estimate of its typical magnitude and range, and the look of the rendered figure. Too few arrows: lower `ref` or the threshold; overlapping arrows: shorten `ref_len`.
- Revise anything that would look out of place in a top-tier atmospheric-science journal, even when no rule fails.
- Where subagents are available, let a fresh one that sees only the PNG, Plot Standards, and this section judge `PASS`; the author is a lenient reviewer.

| Check | Pass when |
|---|---|
| Text | Arial or the project font; mathtext units; nothing clipped or below 8 pt; no suptitle, caption, or explanatory text |
| Panels | Bold letters, short centered descriptions, and the vector key on one baseline |
| Colormap | The variable's row in the table, with explicit `levels`; white bin straddles 0 on diverging maps; `extend` set; signal neither washed out nor saturated; comparable panels share one scale |
| Maps | Coastlines; lat/lon labels only on the left column and bottom row where panels share an extent (polar: every meridian); missing data grey; no dateline seam |
| Vectors | Arrows evenly spaced, rarely overlapping, absent only where near calm; one key at top-right with its tip on the right edge |
| Significance | Small, evenly spaced dots on the significant areas only; visible but subordinate to the field |
| Colorbar | Close to the panels and no longer than them; labels evenly spaced, none touching, symmetric about 0 on diverging maps; units in the label; no stray `1e−5` |
| Layout | Panels fill the canvas with even gaps of a few mm; no overlap |
| Physics | Plausible values, units, and signs, consistent with the ranges printed at compute time; pressure axis inverted |
| Overall | A high-quality scientific figure fit for a top-tier atmospheric-science journal |

## README Template

Write one Chinese `README.md` once every figure is `PASS` or `BLOCKED`. Match the actual project layout; do not restructure the project to fit the template.

```markdown
# 项目说明

简要说明科学目标和主要工作内容。

## 1. 数据简述

- 输入数据路径：
- 数据来源与类型：
- 时间范围：
- 空间范围与分辨率：

## 2. 路径结构和实现功能

- `data_output/fig1/xxx.nc`：实现功能
- `fig1/compute_xxx.py`：实现功能
- `fig1/plot_xxx.py`：实现功能
- `fig1/fig1_xxx.png`、`fig1/fig1_xxx.pdf`：实现功能

## 3. 实现算法与细节

- 采用的假设与默认选择：逐条列出用户确认的选择和可逆的默认设置，算法简单时也要写。
- 算法如无需展开，可写：`本任务算法直接，省略。`
- 若有复杂处理，写清关键公式、统计方法、重网格方案和加速策略。

## 4. 可能存在的问题与风险

- 列出 `BLOCKED` 的图、原因和剩余问题，以及其他未解决的风险。
- 无则写：`目前无明显问题。`

## 5. 图片简述

- 以大气科学论文写作口径，专业、简洁地说明每张图的内容与意义。

## 6. 版本更新

- （更新时填写日期、变更内容、影响文件）
```

On later modification, including Patch Mode, append to「版本更新」and update only the affected path and figure sections.

## Patch Mode

Read the existing code, make the smallest safe change, re-render only the affected figures, run RR, export, and append a「版本更新」entry to the README.

If RR reveals a compute bug (wrong variable, unit error, bad climatology baseline), stop patching and restart from step 2.
