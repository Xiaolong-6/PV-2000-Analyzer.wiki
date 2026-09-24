# Validation and Reference Profiles

PV-2000 Analyzer records scientific models and compatibility evidence separately.

## 1. Reference instance

A reference instance is one concrete measurement file together with its matching PV-2000 output.

A pair can establish:

- point count;
- coordinate order;
- units;
- raw-to-result relationships;
- derived quantities;
- blanking and undefined behavior;
- summary statistics.

## 2. Reference profile family

A profile family is a semantic input-to-output path established by one or more reference instances.

Numeric changes can remain inside one family when the calculation path is unchanged. Examples include raster size, pitch, origin, wavelength, laser power and ordinary scalar settings.

A categorical change can require a new profile, such as:

- a different XML schema/path;
- a different algorithm mode;
- a different geometry encoding;
- a new channel combination;
- a new result family;
- a new unit convention;
- a different blanking rule;
- a different source for a stored or derived quantity.

## 3. Status labels

### Validated

The implemented calculation has been numerically compared with matching PV-2000 output for the stated profile.

### Reproduced at shown precision

Only rounded reference values were available, so the comparison is limited to that displayed precision.

### Inferred

The scientific or compatibility model is documented, while a matching output pair has not established numerical parity.

### Unsupported

The project does not currently provide the corresponding result.

## 4. Validation belongs to a path

A single measurement family can contain multiple paths with different validation status.

For example, coordinate reconstruction may be validated while an optional derived quantity remains inferred.

Family pages therefore state validation at the quantity/path level.

## 5. Physical knowledge and compatibility evidence

A physically correct equation can differ numerically from a historical software profile because of:

- constants;
- temperature convention;
- calibration factors;
- unit scaling;
- clipping;
- discrete point selection;
- interpolation;
- invalid-value handling.

The project records both the scientific relation and the compatibility status.

## 6. Example: CET fixed-point profile

`CET-9PT-SQUARE-001` is a useful example of path-scoped validation. One paired `NinePointPattern + SquareCell` reference validates target-relative fixed-point geometry together with EOT, Cd, R² and the legacy undefined-fit behavior. Other CET geometries can still be importable while remaining inferred until paired output extends the evidence envelope.

## 7. Current profile registry

| Profile | Validated scope | Important exclusions |
|---|---|---|
| `DIT-STD-001` | documented Standard COCOS / Dit reference behavior | COCOS-II remains inferred; material/geometry claims stay profile-specific |
| `QSS-MAP-001` | MapPattern + RoundWafer lifetime, coordinates, Smax and compatibility Implied Voc envelope | Analyzer SRV and physical Si/Ge estimates are separate Analyzer-side models |
| `QSS-MAP-002` | SquareRegionPattern rectangular coordinates | does not create a new derived-quantity validation family |
| `QSS-INJ-001` | raw Dual QSS intensity, stored lifetime and transient path | vendor result-table lifetime/Voc/J0 processing is not established by the raw profile |
| `QSS-INJ-RESULT-001` | `teff.d (1 Sun)` from XML `Values` for observed exact-1000 and below-target endpoint cases | no generalized interior interpolation; teff.SS, Voc and J0 remain unsupported |
| `JZERO-MAP-001` | two-intensity pseudo-square coordinates, both lifetime/Smax channels, Basore J0 and compatibility-regressed Voc | another iteration/result/geometry path is a new profile |
| `ISC-MAP-001` | repeated dark/light readings, corrections and SquareCell map results | partial acquisition and alternate schemas are outside the profile |
| `VCPD-MAP-001` | direct one-reading/site Vcpd Dark RoundWafer map | multiple-reading and offset variants are not promoted by this pair |
| `LBIC-SINGLE-001` | current-enabled single-beam SquareRegion Current/Reflectivity/IQE | different channel/flag/unit semantics require evidence |
| `LBIC-MULTI-002` | independent current-enabled multi-beam pseudo-square results | coupled cross-beam/DL calculations are not established |
| `LBIC-REFLECTANCE-003` | reflectance-only SquareRegion with inactive zero Current placeholders | partial acquisition ordering remains inferred |
| `CET-9PT-SQUARE-001` | NinePointPattern + SquareCell EOT/Cd/R² and undefined-fit behavior | other observed CET geometries remain inferred |

This table is a reading aid. The repository's current `docs/REFERENCE_PROFILES.md` and `docs/VALIDATION.md` remain authoritative for exact instance counts, tolerances and profile changes.

## 8. Evidence gate for new results

A new scientific analyzer, derived result, or calculation path requires at least one real PV-2000 XML plus its matching numeric PV-2000 CSV export. XML-only material can justify parsing, raw inspection or a documented future profile boundary, but it does not justify claiming a vendor-result calculation.

Reverse-engineered calculations remain **inferred** until pointwise comparison with matching output supports a stronger label. Geometry, availability/blanking and each derived quantity can carry separate status.

## 9. Public and private reference data

The browser application remains XML-only at runtime.

Reference CSVs, reports and screenshots are development evidence. Public contribution cases can be tracked when publication rights are clear. Confidential or uncleared material remains outside public tracked content.

Public reference cases should prefer a paired XML and numeric CSV plus a case README recording provenance, pairing, measurement/result intent, relevant settings and any anonymization. Full vendor reports, manuals, binaries/debug symbols, decompiled material and full-interface screenshots stay private unless redistribution rights are specifically clear.

Files contributed under `reference_data/` use the separate Reference Data Contribution License in addition to the CLA requirements for the pull request.

## 10. Authoritative project records

Exact profile IDs and validation claims live in:

- [docs/REFERENCE_PROFILES.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/REFERENCE_PROFILES.md)
- [docs/VALIDATION.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/VALIDATION.md)

The Wiki explains the methodology and scientific context in a form intended for continuous reading.
