# glue-solar workplan

Last updated: 2026-09-22. This page is a digest of the maintainers' working plan for IRIS support in glue-solar and of the glue / glue-qt changes it depends on. "Implemented" means merged on `main`, not released.

## What works today (on `main`)

- **IRIS Level 2 browser** (`Plugins → IRIS: browse observations…`): scans a folder, recursively and including pooch caches, groups files by OBSID and start time, shows description, pointing and file counts, and loads ticked SJI bands, raster spectral windows or co-aligned AIA cutouts. Packed `*.tar.gz` downloads can be extracted in place. The first image opens in an Image Viewer.
- **IRIS file reader** for `File → Open`: claims only files with `TELESCOP = 'IRIS'`; an SJI file becomes one cube, a raster file one dataset per spectral window and scan.
- **Coordinates**: helioprojective axes in arcseconds through a thin WCS wrapper; rasters keep irispy's tabular spatial WCS and exact per-exposure times. Wavelength is still shown in metres and SJI/raster axis names differ (see WP1).
- **Multi-scan stacks**: two or more raster scans of a window can be stacked without resampling into one 4D cube with a leading scan axis; scan 0 supplies the nominal spatial WCS and every exposure's acquisition time is kept.
- **Time**: every SJI, raster and stack dataset carries a datetime64 `Time` component (one value per SJI frame or raster exposure).
- **Image Viewer tools**: a frame-time readout in the status bar that follows the sliders, and a cursor readout showing the world position and the value under the mouse (`w` over the image switches WCSAxes to pixel positions). The cursor readout hands over to glue-qt's own readout once glue-qt PR 74 is released.
- **Rendering**: NaN pixels of IRIS images are transparent instead of opaque black; sunpy colormaps are registered and the loaded map's preferred colormap is used.
- **sunpy Map loader** for AIA/HMI and other FITS maps.

Known limits: glue sessions containing IRIS datasets are not supported yet (saving can fail); spatial selections between SJI and rasters need manual links; the 4D stack uses scan 0's pointing for all scans.

## Open upstream pull requests

| Repository | PR | What it does | State (2026-09-22) |
| --- | --- | --- | --- |
| glue | [2595](https://github.com/glue-viz/glue/pull/2595) | APE-14 low-level WCS support in `WCSLink` and `wcs_autolink` | Draft |
| glue | [2596](https://github.com/glue-viz/glue/pull/2596) | `slice` collapse function for the profile viewer (per-pixel spectra) | Draft |
| glue | [2601](https://github.com/glue-viz/glue/pull/2601) | Opt-in WCSAxes support for the profile viewer; builds on 2596 | Draft |
| glue | [2597](https://github.com/glue-viz/glue/pull/2597) | Serialize `preferred_cmap` by name; skip unserializable metadata in sessions | Draft |
| glue | [2598](https://github.com/glue-viz/glue/pull/2598) | Keep correlated world inputs in `world2pixel_single_axis` | Draft |
| glue | [2599](https://github.com/glue-viz/glue/pull/2599) | Use matplotlib's date epoch in datetime64 conversions | Draft |
| glue-qt | [69](https://github.com/glue-viz/glue-qt/pull/69) | CI fixes (pytest-flake8 removal, `all` extra, leaked viewers) | Ready for review |
| glue-qt | [68](https://github.com/glue-viz/glue-qt/pull/68) | macOS integration: real application name, system fonts, icons | Ready for review |
| glue-qt | [70](https://github.com/glue-viz/glue-qt/pull/70) | Profile viewer slice sliders and WCSAxes wiring, gated on glue-core capabilities | Draft |
| glue-qt | [74](https://github.com/glue-viz/glue-qt/pull/74) | Position under the mouse in every matplotlib viewer's status bar | Draft |
| glue-qt | [75](https://github.com/glue-viz/glue-qt/pull/75) | Absolute-time labels on slice sliders of WCS time axes | Draft |

Ordering: glue 2596 before 2601; glue-qt 69 first, then the other glue-qt branches pick up its CI fixes. Recently merged in glue-solar: [44](https://github.com/glue-viz/glue-solar/pull/44) (browser), [50](https://github.com/glue-viz/glue-solar/pull/50) (fixtures), [52](https://github.com/glue-viz/glue-solar/pull/52) (time component and tools), [53](https://github.com/glue-viz/glue-solar/pull/53) (transparent NaN).

## Decisions

- **Time-aware world links stay.** APE-14 pixel links describe frame-0 geometry; a helper that links helioprojective world coordinates by physical type is kept alongside them for long observations.
- **Features live in glue-solar through glue's registries** (viewers, unit converters, layer actions, tools, serializers) and delegate numerical work to irispy and Astropy. Unreleased glue features are version-gated, not required.
- **Display units**: arcseconds for helioprojective axes, Ångström for wavelength, km/s for velocities.
- **Line moments and Gaussian fits are dataset actions** that add products and links; they do not open viewers.

## Planned IRIS work packages

In preferred order; none has shipped yet. Each has a prototype in the maintainers' local notes.

1. **WP1 Coordinates and links.** Canonical helioprojective/wavelength axis names, Ångström wavelengths, coherent high-level coordinate objects, and an idempotent `link_hpc` helper invoked by the browser and available from the menu for datasets opened by hand. Depends on glue 2595 for autolinking and 2598 for correlated-axis inverses (gated when older glue is installed).
2. **WP2 Line-moment maps.** Wrap a raster window as an irispy `SpectrogramCube` and call `calculate_moments`; one dataset with intensity, centroid, width, velocity and velocity width, linked spatially to the source. SJI and 4D stacks are rejected with a clear message.
3. **WP3 Sessions.** Serialize the wrapped IRIS WCS (gWCS via ASDF, FITS `-TAB` with its table, compound/sliced WCS), keep Quantity metadata, and route browser loads through `load_data` so sessions reference files. Round-trip real SJI, raster, stack and map data before removing the "unsupported" warning.
4. **WP4 Quicklook and slice synchronization.** Slit position overlay on SJI frames, nearest-exposure links between SJI and rasters, a whisker preset (wavelength against step/time), and synchronized frame/exposure sliders across viewers.
5. **WP5 Velocity units, line list and blink.** Doppler velocity as a display unit for the profile viewer with rest-wavelength override, an 11-line IRIS line list layer, and a blink tool cycling visible image layers.
6. **WP6 Gaussian fit maps.** Single/double Gaussian plus background per pixel through irispy's dask fitting, run in a worker with progress; parameter maps in one dataset and the residual cube on the source.
7. **WP7 GOES and SDO context.** Fetch the GOES light curve for the observation interval and a nearest-start AIA 171 cutout around the first-exposure footprint, after the user confirms; open a log-flux scatter viewer and link the cutout spatially.
8. **WP8 Browser filter and cooperative stop.** A text filter over start time/OBSID/description, header scanning in a worker with a stop button and live partial results.
9. **WP9 Documentation.** Correct the IRIS user guide and loader-customization page (AIA cutouts need no `_SDO` folder, float32/NaN stack storage, current axis labels, session-saving limits), document the new tools and `Time` component, and add the changelog entries the last merges skipped.

## Deferred and non-goals

- Permanent non-goals: Level-3 FITS product generation, EIS support, a full IDL/SolarSoft widget clone, OBS XML resolver, detector mosaic reader, generic annotation framework.
- Deferred: per-scan absolute WCS inside 4D stacks, movie/sequence export, decoded OBSID enrichment, red-blue asymmetry and 4D moments, density diagnostics, browser date widgets and pre-scan time-range search, native macOS extras beyond glue-qt 68.

## 2020 roadmap status

The [Short Term Roadmap](Short-Term-Roadmap) (2020-03-27) and the previous version of this page (2020-09-11) listed the following; status as of 2026-09-22:

| 2020 item | Status |
| --- | --- |
| Docs: AIA/HMI maps (#17), IRIS raster + SJI (#18), loader customization (#33) | Merged in 2020; the IRIS and developer pages are being corrected (WP9) |
| Automatic solar colormap selection | Done (sunpy colormaps registered; `preferred_cmap` from the map; IRIS SJI/AIA colormaps) |
| N-D WCS autolinking (glue #2161) | Celestial autolinking works; IRIS low-level WCS needs glue 2595; time axes are still not autolinked (WP1, WP4) |
| 1D profile sliders instead of collapsing (glue #2167) | Reworked as glue 2596/2601 and glue-qt 70 |
| Spectrum / value under the mouse | Cursor readout shows position and value; a one-pixel subset with the slice profile gives the spectrum |
| Three viewers of one 4D dataset; wave/time plot under the cursor | Stacked-raster profile guide exists; coordinated quicklook is WP4 |
| Derived datasets from pixel selections (icon, WCS, links) | The 2020 pixel-extraction tool was removed in the 2024 repository retemplate and is recoverable from history; glue has point selection and `IndexedData` without an extraction UI. Unscheduled |
| Derived dataset under a drawn path (slit extraction) | glue 1.26 ships `PathSlicedData` (glue #2579); no Qt tool registered yet. Unscheduled candidate |
| Raster + SJI time linking for derived data | `Time` component exists on every IRIS dataset; nearest-exposure links are WP4 |
| Dask support | glue has dask components and sampled statistics; the IRIS loader has not needed them |
| Image / movie export with and without axes | Only single-frame export exists. Unscheduled |
| Loaders: NDData/NDCube (glue #2164), SST, IRIS, EIS, DKIST | IRIS and sunpy Map done; empty SST module removed; EIS is a non-goal; generic NDCube and DKIST loaders unplanned |
| Stokes profiles | Not applicable to IRIS; would need an SST/DKIST loader first |
| Pre-computed statistics (glue issue #2133) | Open upstream; nothing here depends on it |
| glue-solar splash screen (glue #2139) | Dropped |
