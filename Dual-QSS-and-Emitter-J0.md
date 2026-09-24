# Dual QSS and Emitter J0

`DualQssMeasurement` and `JZeroMeasurement` both use lifetime-related inputs, but they are separate measurement families with different schemas, result paths and validation envelopes.

## Dual QSS injection sweep

The Dual QSS analyzer presents a single-point injection-intensity sweep. For each injection point it preserves:

- QSS intensity and laser-power context;
- the stored `TransientInfo@LifeTime` value, falling back to XML `Values` only when needed;
- the separate XML `Values` diagnostic lifetime;
- the stored transient Time/Voltage samples;
- LP/HP/repeat classification and local overlay;
- one-point target/EdgeExclusion measurement-position context;
- CSV export.

The distinction between the raw transient lifetime, XML `Values`, and vendor result-table lifetime is intentional. They must not be silently treated as interchangeable.

### Raw sweep evidence

The raw sweep path is validated by 273 exact XML/CSV pairs covering 5,833 injection points. QSS intensity, laser-power vectors, stored raw lifetime and paired transient samples are compared without using the CSV at runtime.

### One-sun lifetime evidence

A separate two-pair numeric comparison validates only the vendor scalar `teff.d (1 Sun)`:

- when an acquired point is exactly 1000 mSun, the scalar uses the corresponding XML `Values` lifetime;
- for the observed sweep ending below 1000 mSun, the scalar uses the final acquired XML `Values` lifetime.

The analyzer does not generalize an interior interpolation rule from these two pairs. A sweep spanning 1000 mSun without an exact 1000 mSun point remains unsupported for this scalar.

The downstream identities for Smax and carrier density have been checked when vendor teff.SS values are supplied, but teff.SS and teff.SS Max themselves are not reconstructed from XML. Therefore runtime does not synthesize teff.SS, teff.SS Max, a general carrier-density result, Implied Voc, Basore J0 or Kane-Swanson J0.

## Emitter J0 map

The JZero analyzer pairs two QSS lifetime iterations by site index and exposes seven result quantities:

- first and second effective lifetime;
- first and second Smax;
- first and second compatibility Implied Voc;
- Basore-Hansen J0.

Any one of these quantities can define the shared Valid-data filter. The filter produces one paired-site mask; the displayed quantity additionally applies its own availability mask. Summary, map, Distribution and exports use the same selection state without changing either lifetime iteration or the J0 calculation.

## Emitter J0 evidence boundary

The current evidence is a two-iteration `MapPattern + PseudoSquareCell` reference with 5,017 paired sites. It validates:

- point pairing and pseudo-square coordinates;
- both lifetime maps;
- both Smax maps;
- Basore J0 point-by-point;
- all seven quantity summaries;
- the separate JZero compatibility Implied-Voc path to below 0.07 mV maximum error.

Calculation status and geometry status remain separate. A resolver-supported alternative such as `OnePointPattern + SquareCell` can be displayed with inferred geometry, but that does not extend the paired pseudo-square evidence. A different iteration count/order, raw schema or result set needs a matching XML/export pair.

## Why the families stay separate

QSS-uPCD maps, Dual QSS sweeps and Emitter J0 maps can all contain lifetime values. Shared physical vocabulary does not make their XML schemas, site pairing, result provenance or vendor calculations equivalent. The registry therefore dispatches each real `xsi:type` to its own module instead of aliasing JZero or Dual QSS to QSS-uPCD.

Exact algorithms and tolerances are maintained in [ALGORITHMS_DUAL_QSS.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/ALGORITHMS_DUAL_QSS.md), [ALGORITHMS_JZERO.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/ALGORITHMS_JZERO.md), [REFERENCE_PROFILES.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/REFERENCE_PROFILES.md) and [VALIDATION.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/VALIDATION.md).
