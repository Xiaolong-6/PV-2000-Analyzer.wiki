# LBIC

`LBICMeasurement` is a spatial raster analyzer with dynamic beam/wavelength channels. It honors XML measurement flags instead of assuming that every `BeamData` attribute is an active measured quantity.

## Channels and provenance

The analyzer preserves beam keys and maps them to laser/FluxCache context. Active raw XML channels remain distinguishable from calculated candidates and from vendor results.

For current-enabled validated families, the primary results are Current, Reflectivity and IQE. Reflectivity uses:

```math
R_{\rm raw}=R_{\rm direct}+R_{\rm scattered},
```

with displayed Reflectivity clamped to 0–100%. The unclamped raw optical sum is retained for the IQE denominator. If the raw sum is at least 100%, IQE is unavailable rather than forced to a number.

Raw Direct/Scattered channels and inferred EQE can be exposed as Advanced information without being relabelled as vendor-validated primary output.

When `MeasureCurrent=false` and Current is only an inactive zero placeholder, the analyzer suppresses Current, makes Reflectivity primary and does not synthesize EQE or IQE.

## Evidence-backed result paths

### Current-enabled single beam

Current-enabled, one-iteration, single-beam `SquareRegionPattern` with µA Current plus Direct/Scattered reflection. Complete raster coordinates and Current/Reflectivity/IQE are pointwise validated.

### Current-enabled multiple beams

Current-enabled, one-iteration, independent multi-beam `MapPattern + PseudoSquareCell`. The current reference validates exact pseudo-square coordinates and independent Current/Reflectivity/IQE switching across four beam keys.

### Reflectance only

One-iteration, single-beam, reflectance-only `SquareRegionPattern` with `MeasureCurrent=false`. Reflectivity summaries are reproduced to the available XPS display precision. Zero Current placeholders stay inactive and EQE/IQE are not invented.

Ordinary numeric changes in wavelength, power, finite FluxCache, complete raster size, pitch or independent beam count do not automatically create a new profile when the same semantic path applies.

## UI and filtering

The selected iteration/beam and filter quantity define one shared site mask. Results summary, raster map, Distribution and X/Y line profiles use that mask plus the displayed quantity's availability. Raw values and the filter/display flags remain available in exports.

The wide layout places Map and Distribution above the two X/Y profiles. Selected pixel and collapsed Channel provenance live in the sidebar. Maps and profiles share wheel zoom, axis-specific zoom, double-click Auto and compact Axes controls; Distribution also exposes Swap axes and Bins.

## Unsupported and inferred paths

Calculated diffusion length is unsupported. A plausible literature formula is not enough: the project requires a real multi-wavelength XML plus matching vendor diffusion-length output and pointwise regression.

Other new-profile cases include multi-iteration semantics, another coordinate encoding, a different active measurement-flag or raw-channel combination, an unknown Current unit, coupled cross-beam calculations, raw Total R/EQE/IQE taking over the path, different blanking behavior, or incomplete-acquisition ordering not confirmed by vendor coordinates.

One partial SquareRegion acquisition is displayed using a leading schedule prefix, but remains `partial acquisition · inferred`.

See [ALGORITHMS_LBIC.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/ALGORITHMS_LBIC.md), [REFERENCE_PROFILES.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/REFERENCE_PROFILES.md) and [VALIDATION.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/VALIDATION.md).
