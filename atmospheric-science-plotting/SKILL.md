---
name: atmospheric-science-plotting
description: Publication-grade plotting for atmospheric and climate science.
---

# Atmospheric Science Plotting

Plot local atmospheric and climate data to journal standard, inside a reproducible project.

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

- Diverging maps: symmetric `levels` with no level at 0, so the middle bin straddles 0 and is white (e.g. ±0.5, ±1, …); keep the colorbar's default equal-width bins and set ticks on the level boundaries, symmetric about 0, so 0 itself is not labeled. The default ticks are asymmetric; label every boundary, or every other one where labels would touch: `pos = np.asarray(levels)[len(levels) // 2::2]; cb.set_ticks(np.r_[-pos[::-1], pos])`.
- `extend="both"` whenever values can exceed `levels`; `"max"` / `"min"` only when the other end of `levels` is the field's physical bound (0 for precipitation or speed): `contourf` leaves values beyond an unextended end unfilled, and they show as missing-data grey.
- Fill smooth fields with `contourf`; use `pcolormesh` for fields with missing cells (land- or ocean-only), km-scale detail, or categories: `contourf` leaves a gap beside every missing cell.
- Every `contourf` and `pcolormesh` takes `cmap = plt.get_cmap("RdBu_r")` and `norm=BoundaryNorm(levels, cmap.N, extend=extend)`; without the norm, uneven levels (the wide zero bin, precipitation steps) crowd into a few shades. `contourf` also takes `levels=levels, extend=extend`, or it leaves values beyond `levels` unfilled; `pcolormesh` rejects `extend`.
- Comparable panels share `levels`, `cmap`, `norm`, `extend`. Never autoscale per panel. Set levels from domain knowledge; if the signal is washed out or saturated, inspect ranges and reset.
- On a mostly dark fill (the low end of `viridis`), draw coastlines, vectors, and dots in white, or reverse the map (`viridis_r`).
- Colorbars: horizontal below maps, vertical for a standalone map or a right-side shared bar; narrow (`aspect` 20–40 by bar length), close to the panels (`pad` about 0.02 of the panel group's width or height; the default is loose), never longer than the panel group, few ticks, short label with units. One shared colorbar per variable and scale.

### Layout and Panels

- Always create figures with `dpi=600` and `layout="compressed"` for map grids or `layout="constrained"` otherwise; use `GridSpec` / `subplot_mosaic` inside it for 3+ panels or shared colorbars.
- Maps have a fixed aspect: a figure too tall leaves white bands between rows, one too short leaves them between columns. Create the figure at the 228 mm limit under `"compressed"`; once every panel's extent, fill, colorbar, and text is set, set the gaps and trim the height to the content:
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
| Global or Pacific-centered | `PlateCarree(central_longitude=180)` or `Robinson`; `EqualEarth` when areas are compared |
| Tropics and mid-latitude regional | `PlateCarree` (default); `LambertConformal` for mid-latitudes when justified |
| Polar | `NorthPolarStereo` / `SouthPolarStereo` |

Choose by what the figure must show without distortion:

- `PlateCarree` maps latitude and longitude to straight, evenly spaced lines, so coordinates read off the frame and grid cells keep their shape. Distortion grows with latitude (east–west stretch of 1/cos φ: 1.15× at 30°, 2× at 60°), so it suits the tropics, regional domains, and global maps whose signal lies equatorward of about 60°. `central_longitude=180` keeps the Pacific, ENSO, and the Maritime Continent in one piece.
- `Robinson` is a compromise projection, neither equal-area nor conformal: it bends meridians to shrink high-latitude stretching and gives a familiar whole-globe shape. Use it for global maps where high latitudes matter to the picture, not for judging areas.
- `EqualEarth` (or `Mollweide`) is equal-area: equal areas on the globe stay equal on the page. Use it when the reader compares the extent of regions across latitudes, such as significant areas, drought or precipitation-change extent, or land-cover fractions.
- `LambertConformal` is conformal and has low distortion between its two standard parallels, so it suits mid-latitude domains spanning more than about 40° of longitude (North America, Eurasia, synoptic charts). Set the standard parallels near 1/6 and 5/6 of the domain's latitude range, and `central_longitude` at its center. Its frame and gridlines curve, so use it only when `PlateCarree` would visibly stretch the domain.
- Polar stereographic projections are conformal and centered on the pole, with distortion lowest near it. Use them for domains poleward of about 40–60°: sea ice, polar vortex, annular modes, polar lows.
- Data on a projected model grid (WRF, regional climate models) plot best in the grid's own projection, from its `grid_mapping`: cells stay rectangular and nothing is interpolated.

- Data calls (`contourf`, `contour`, `pcolormesh`, `quiver`, `scatter`) take `transform=`, the CRS of the data's own coordinates: `ccrs.PlateCarree()` for lat/lon, the file's `grid_mapping` CRS for rotated or projected grids; without it coordinates are read in the projection's own units and the field is silently misplaced. `add_geometries` takes its geometries' CRS as `crs=`; panel text takes `transform=ax.transAxes`.
- Global fields need a cyclic point:
  ```python
  from cartopy.util import add_cyclic
  cyc, cyc_lon = add_cyclic(da.values, x=da["lon"].values, axis=da.get_axis_num("lon"))
  ```
- On `Robinson`, `EqualEarth`, and `Mollweide`, `contourf` takes 2-D coordinates and `transform_first=True`; without it cartopy can fill the wrong side of a contour: `lon2d, lat2d = np.meshgrid(cyc_lon, lat)`, then `ax.contourf(lon2d, lat2d, cyc, ..., transform=ccrs.PlateCarree(), transform_first=True)`.
- Regions crossing 0° or 180°: before subsetting, convert longitudes with `assign_coords` to −180–180 (`(da.lon + 180) % 360 - 180`) for a region crossing 0°, or to 0–360 (`da.lon % 360`) for one crossing 180°, then `sortby("lon")`.
- `ax.coastlines(res, linewidth=0.5, color="0.2")`: `"110m"` for global and hemispheric maps, `"50m"` for regional ones, `"10m"` for panels spanning under about 20° of longitude. No national borders unless scientifically needed.
- Missing data shows grey, never white, which already means near zero: `ax.set_facecolor("0.85")`.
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

### Vectors and Contours

Draw wind and flux vectors with `quiver`, scaled in inches so a speed has one length on the page in every panel. One arrow every 3–4 mm, about 25 across an 85 mm panel; `ref`, a round speed near the panel's largest, about 1.5 arrow spacings long.

```python
# after the trim loop (Layout and Panels)
w, h = ax.get_position().size * fig.get_size_inches()  # panel size in inches
ref, ref_len = 10, 0.2  # reference speed; its length in inches (5 mm)
nx = max(1, round(lon.size * 3.5 / (w * 25.4)))  # 3.5 mm apart; lon and lat span the panel
ny = max(1, round(lat.size * 3.5 / (h * 25.4)))
sx, sy = slice(nx // 2, None, nx), slice(ny // 2, None, ny)
q = ax.quiver(lon[sx], lat[sy], u[sy, sx], v[sy, sx], transform=ccrs.PlateCarree(),
              scale=ref / ref_len, scale_units="inches", units="inches", width=0.008,
              headwidth=4, headlength=5, headaxislength=4, pivot="mid",
              color="0.2", zorder=3)
ax.quiverkey(q, 1 - ref_len / w, 1.02 + 0.06 / h, ref, rf"{ref} m s$^{{-1}}$",
             labelpos="W", labelsep=0.04, coordinates="axes",
             fontproperties={"size": 8})  # arrow tip on the panel's right edge
```

- On non-rectangular projections, replace the strides with `regrid_shape`, the arrow count along the shorter side: `ax.quiver(lon, lat, u, v, regrid_shape=round(min(w, h) * 25.4 / 3.5), transform=ccrs.PlateCarree(), ...)`; regridding is slow, so first thin fields finer than 1°.
- Comparable panels share `ref`, `ref_len`, and one key on the top-right panel; a panel with its own `ref` takes its own key.
- Mask weak vectors, which render as stubs: below about 20% of `ref`. `weak = np.hypot(u, v) < 0.2 * ref; u, v = np.where(weak, np.nan, u), np.where(weak, np.nan, v)`.
- In composites and regressions, vectors where neither component passes the test are grey: with `sig` true where either passes, pass it to `quiver` after `v`, thinned like the components, with `cmap=ListedColormap(["0.6", "0.2"]), clim=(0, 1)`.
- The strides and `quiverkey` read the panel size: draw vectors after the trim loop on maps, elsewhere after one `fig.canvas.draw()`. The layout does not see the key: on a panel with neither letter nor description, reserve its row before the trim loop with `ax.text(1, 1.02, " ", transform=ax.transAxes, va="bottom", fontsize=10)`.
- Contours: zero contour dark, 0.8–1.0 pt; others 0.4–0.6 pt with moderate alpha; label selected contours only.

### Significance

Visible but subordinate to the field. Stipple significant areas with whole dots on a lattice fixed on the page, so they stay evenly spaced on every projection and between close pressure levels:

```python
from scipy.interpolate import RegularGridInterpolator, griddata

def stipple(ax, x, y, sig, spacing=1.5, transform=None, **kwargs):
    """Dots `spacing` mm apart on the page wherever the boolean sig(y, x) is True; x, y 1-D, or 2-D on maps."""
    w, h = ax.get_position().size * ax.figure.get_size_inches() * 25.4  # panel, mm
    gx, gy = np.meshgrid(np.arange(spacing / 2, w, spacing) / w,
                         np.arange(spacing / 2, h, spacing * 0.866) / h)
    gx[1::2] += spacing / 2 / w  # stagger alternate rows
    px, py = ax.transData.inverted().transform(
        ax.transAxes.transform(np.c_[gx.ravel(), gy.ravel()])).T
    if np.ndim(x) == 2:  # curvilinear grid (WRF, ocean models): look up on the map itself
        g = ax.projection.transform_points(transform, x, y)[..., :2].reshape(-1, 2)
        ok = np.isfinite(g).all(axis=1)
        on = griddata(g[ok], sig.ravel()[ok].astype(float), (px, py)) > 0.5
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
- Cross-section / profile: pressure axis inverted (1000 hPa at the bottom); topography filled grey. For (v, ω) vectors, plot `-omega * factor` with a stated factor: `quiver` draws positive values upward on the page whichever way the axis runs, so ascent (ω < 0) then points up. Take arrows from levels evenly spaced on the axis, e.g. every 100 hPa: `k = np.unique(np.abs(lev[:, None] - np.arange(1000, 99, -100)).argmin(axis=0)); ax.quiver(lat[sx], lev[k], v[k][:, sx], -omega[k][:, sx] * factor, ...)`.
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
- Numbers in Plot Standards are starting values unless stated as limits: adjust line widths, densities, dot size and spacing, gaps, colorbar `pad` and `aspect`, and levels to what this figure needs.
- Revise anything that would look out of place in a top-tier atmospheric-science journal, even when no rule fails.
- Where subagents are available, let a fresh one that sees only the PNG, Plot Standards, and this section judge `PASS`; the author is a lenient reviewer.

| Check | Pass when |
|---|---|
| Text | Arial or the project font; mathtext units; nothing clipped or below 8 pt; no suptitle, caption, or explanatory text |
| Panels | Bold letters, short centered descriptions, and the vector key on one baseline |
| Colormap | The variable's row in the table, with explicit `levels`; white bin straddles 0 on diverging maps; `extend` set; signal neither washed out nor saturated; comparable panels share one scale |
| Maps | Coastlines; lat/lon labels only on the left column and bottom row where panels share an extent (polar: every meridian); missing data grey; no dateline seam |
| Vectors | Arrows evenly spaced and rarely overlapping; no weak-wind stubs; one key at top-right with its tip on the right edge |
| Significance | Small, evenly spaced dots on the significant areas only; visible but subordinate to the field |
| Layout | Panels fill the canvas with even gaps of a few mm; colorbar easy to read and close to the panels; no overlap |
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
