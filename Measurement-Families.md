# Measurement Families

This index separates dedicated runtime analyzers from scientifically documented or planned families. XML type is detected from `Measurement/@xsi:type`; filenames are never used for dispatch.

| XML type / family | Dedicated analyzer | Main results | Evidence boundary |
|---|---|---|---|
| `DITMeasurement` / DIT | yes | Vcpd/Vsb curves, Dit, Minimum Dit, optional Midgap Dit, flatband, Qtot, Cox/EOT and Qsc | Standard COCOS behavior has paired regression evidence; COCOS-II and some geometry/material paths remain inferred |
| `QssUpcdMeasurement` / QSS-uPCD | yes | stored lifetime, Smax, compatibility Implied Voc, optional physical Si/Ge estimates and Analyzer SRV | paired output establishes the current RoundWafer and rectangular-raster paths; HighDensity coordinates and Analyzer-only material/SRV paths are not vendor-result validation |
| `DualQssMeasurement` / Dual QSS | yes | injection sweep, stored lifetime/transients and paired `teff.d (1 Sun)` scalar | the raw sweep path is extensively paired; the scalar is established only for observed exact-1000/below-target endpoint cases; teff.SS, teff.SS Max, Implied Voc and J0 remain unsupported |
| `JZeroMeasurement` / Emitter J0 | yes | two lifetime/Smax/Voc channels and Basore J0 | paired output establishes the two-iteration `MapPattern + PseudoSquareCell` path; other supported geometry displays can remain inferred |
| `ISCMeasurement` / ISC | yes | Vcpd Dark, Vcpd Light and Vsb reconstructed from repeated readings | paired output establishes the current complete `MapPattern + SquareCell` path; partial RoundWafer schedule is viewable but inferred |
| `VcpdMeasurement` / VCPD | yes, shared with ISC | direct Vcpd Dark map from the `Readings` schema | paired output establishes the current one-reading/site RoundWafer path only |
| `LBICMeasurement` / LBIC | yes | Current, Reflectivity and IQE with beam/wavelength switching; active raw channels remain inspectable | paired evidence covers current-enabled single/multi-beam and reflectance-only paths; calculated diffusion length is unsupported |
| `CETMeasurement` / CET | yes | EOT, Cd and R² from the corona/light-CPD sweep | paired output establishes the NinePointPattern + SquareCell path; other observed geometries are runtime-supported/inferred where parsable |
| CV acquisition family | no dedicated `CVMeasurement` analyzer | corona/Kelvin-probe acquisition and feedback state | semantics documented because CET reuses the framework; no standalone scientific analyzer is claimed |
| any other `xsi:type` | Generic XML Inspector | XML structure and stored values only | no family-specific scientific calculation or support claim |

## Documented or planned families

The following rows describe measurement science or future work, not current dedicated analyzers.

| Family | Scientific purpose | Expected provenance/model | Current project status |
|---|---|---|---|
| SPV / Diffusion Length | minority-carrier diffusion length and derived lifetime | wavelength-dependent SPV plus optical corrections | scientific calculation documented; paired validation pending |
| Fe / LID | activation-induced defect concentration indicators | derived from before/after states | scientific calculation documented; paired validation pending |
| Surface Passivation | passivation-related response | corrected stored channels and ratios | scientific semantics documented; paired validation pending |
| Junction Lifetime | junction-associated lifetime and shunt-resistance proxy | derived from measured channels | scientific calculation documented; paired validation pending |
| Voc | pseudo-I–V, Voc, Vmp and fill factor | derived from transient voltage/current proxy | scientific calculation documented; paired validation pending |
| Voc Mapping | spatial Voc indicator | corrected dark/light Vcpd difference | scientific calculation documented; paired validation pending |
| Frequency Scan | first-order response lifetime and fitted amplitudes | fitted from frequency response | scientific calculation documented; paired validation pending |
| Leakage | VSASS±, leakage indicator and derivative I–V | transient interpolation and dielectric derivative transform | scientific calculation documented; paired validation pending |
| Sheet Resistance | sheet resistance and associated instrument values | controller/device result passthrough | provenance boundary documented |
| Eddy | resistivity and eddy-related instrument values | controller/device result passthrough | provenance boundary documented |
| Height | displacement / height change | calibrated voltage-to-distance transform | scientific semantics documented; no dedicated analyzer |

The Generic Inspector may display these files, but that fallback is not equivalent to implementing or validating the measurement family.

## Shared scientific groups

### Kelvin probe and corona charge

- VCPD
- ISC
- DIT
- CV
- CET
- Leakage

These families share electrostatic potential and charge concepts, while their acquisition sequence and derived results differ.

### Lifetime and recombination

- QSS-uPCD
- Dual QSS
- Emitter J0
- Fe / LID
- Junction Lifetime
- SPV / Diffusion Length

These families share effective lifetime, injection and recombination physics. Lifetime provenance and compatibility constants remain explicit on each family page.

### Optical and electrical mapping

- LBIC
- Voc Mapping
- Sheet Resistance
- Eddy
- Height

These families emphasize spatial data and instrument channels, with different levels of viewer-side scientific derivation.

## Result ownership

### Analyzer-derived

The XML provides raw or intermediate quantities and the analyzer evaluates a documented model.

Examples include DIT, QSS Smax, implied Voc and CET EOT.

### Controller/device-derived

The instrument or controller has already evaluated the quantity before the viewer receives it.

General uPCD lifetime evaluation modes and several sheet-resistance/eddy quantities fall into this category.

### Corrected stored result

The analyzer applies offsets, correction factors or sign conventions to stored data.

ISC is a representative case.

### Acquisition container

The XML primarily stores the history of a measurement process. A derived family can reuse that acquisition structure.

CV and CET illustrate this relationship.
