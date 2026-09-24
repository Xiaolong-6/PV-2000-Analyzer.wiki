# Validation and Evidence

This page explains how to read evidence statements in the Wiki. Its purpose is to make the limits of each user-visible algorithm clear, not to reproduce the project's internal validation registry.

## 1. What a paired comparison can establish

The strongest evidence used by the project is a real measurement XML together with its matching numeric PV-2000 output from the same measurement/result context.

Such a comparison can establish:

- point count;
- coordinate order;
- units;
- raw-to-result relationships;
- derived quantities;
- blanking and undefined behavior;
- summary statistics.

It establishes observed behavior for that input-to-output path. It does not reveal or prove every possible internal implementation detail of PV-2000.

## 2. Evidence follows the algorithm path

Evidence belongs to a semantic input-to-output path, not merely to a measurement-family name.

Numeric changes can remain inside one family when the calculation path is unchanged. Examples include raster size, pitch, origin, wavelength, laser power and ordinary scalar settings.

A categorical change requires new evidence, such as:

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

The implemented calculation has been numerically compared with matching PV-2000 output for the stated input-to-output path.

### Reproduced at shown precision

Only rounded reference values were available, so the comparison is limited to that displayed precision.

### Inferred

The scientific or compatibility model is documented, while a matching output pair has not established numerical parity.

### Unsupported

The project does not currently provide the corresponding result.

## 4. One family can contain different evidence levels

A single measurement family can contain multiple paths with different validation status.

For example, coordinate reconstruction may be validated while an optional derived quantity remains inferred.

Family pages therefore state the evidence boundary beside the relevant quantity or algorithm. A page may truthfully describe one result as validated, an optional result as Analyzer-only, and another vendor result as unsupported.

## 5. Physical knowledge and compatibility evidence

A physically correct equation can differ numerically from historical compatibility behavior because of:

- constants;
- temperature convention;
- calibration factors;
- unit scaling;
- clipping;
- discrete point selection;
- interpolation;
- invalid-value handling.

The project records both the scientific relation and the compatibility status.

## 6. How this appears on measurement pages

The Wiki keeps the information a user needs to judge a result:

- the physical or compatibility equation;
- input quantities, constants and units;
- interpolation, clipping and blanking rules;
- geometry and coordinate assumptions;
- whether the result is stored, corrected, derived or Analyzer-only;
- the conditions under which matching output has been demonstrated;
- known unsupported or unresolved branches.

For example, the CET page explains that paired evidence covers the nine-point SquareCell coordinate and EOT/Cd/R² path, while other observed geometries remain inferred. The Dual QSS page explains exactly when the displayed one-sun lifetime scalar is supported and why steady-state lifetime, Voc and J0 are not synthesized. The LBIC page explains why reflectance-only files do not acquire invented current-derived results.

## 7. Evidence gate for new results

A new scientific analyzer, derived result, or calculation path requires at least one real PV-2000 XML plus its matching numeric PV-2000 CSV export. XML-only material can justify parsing, raw inspection or a documented future algorithm boundary, but it does not justify claiming a vendor-result calculation.

Reverse-engineered calculations remain **inferred** until pointwise comparison with matching output supports a stronger label. Geometry, availability/blanking and each derived quantity can carry separate status.

## 8. Detailed project records

Exact internal profile IDs, reference-instance counts, numerical tolerances and validator details live in:

- [docs/REFERENCE_PROFILES.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/REFERENCE_PROFILES.md)
- [docs/VALIDATION.md](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/VALIDATION.md)

Those files are the maintainer-facing traceability record. The Wiki remains the user-facing explanation of the physics, algorithms, assumptions and evidence boundaries.
