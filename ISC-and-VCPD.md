# ISC and VCPD

`ISCMeasurement` and `VcpdMeasurement` share Kelvin-probe infrastructure and UI, but they remain separate XML/result profiles.

## ISC result path

For site-level raw dark and illuminated reading means $D$ and $L$, XML offset $O$, and correction factor $F$:

```math
V_{\rm CPD,dark}=D-O,
```

```math
V_{\rm sb}=F(D-L),
```

and

```math
V_{\rm CPD,light}=V_{\rm CPD,dark}-V_{\rm sb}.
```

A missing offset remains missing; it is not silently replaced with zero on the validated result path.

One complete repeated-reading `MapPattern + SquareCell` XML/export pair establishes the current coordinates, Vcpd Dark, Vcpd Light, Vsb and summary statistics point-by-point. Numeric changes to pitch, target size, read count, offset or factor can remain within that evidence boundary when the semantic path is unchanged.

A terminated RoundWafer acquisition can be displayed using the leading X-fast/ascending-Y schedule prefix. That incomplete ordering is explicitly partial/inferred and is not part of the paired complete-map evidence.

## VCPD result path

VCPD uses its own `Readings` schema. The current analyzer exposes direct Vcpd Dark values using the mean of the stored readings at each site.

A complete `MapPattern + RoundWafer` pair establishes the current one-reading-per-site coordinates, Vcpd Dark and summary statistics. It does not establish multiple readings per site, non-zero offset behavior or a different raw/result schema.

## Shared UI behavior

The shared analyzer provides:

- metric selection appropriate to the XML type;
- site-level Valid-data filtering;
- geometry-aware map with nominal border and dashed EdgeExclusion boundary;
- Distribution with Axes, Swap axes and Bins;
- selected-site raw reading inspection;
- result and histogram CSV exports.

One filter quantity defines the active site population across summaries, maps, distributions and exports. Raw readings remain preserved even when a site is filtered out.

## New-profile boundary

A different pattern/coordinate encoding, target schedule, raw iteration schema, correction semantics, unit convention, validity behavior or vendor result set is a new profile. Sharing a Kelvin-probe concept or similar plotted output is not enough to extend validation.

See [ALGORITHMS_ISC.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/ALGORITHMS_ISC.md), [ALGORITHMS_VCPD.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/ALGORITHMS_VCPD.md) and the central [reference-profile registry](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/REFERENCE_PROFILES.md).
