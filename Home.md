# PV-2000 Analyzer Scientific Wiki

PV-2000 Analyzer is a local, browser-based environment for reading and analyzing PV-2000 XML measurement files. The application reads `Measurement/@xsi:type`, dispatches the file to a dedicated analyzer when one exists, and falls back to a Generic XML Inspector for unknown types. CSV/XPS files are validation evidence, not runtime inputs.

The Wiki is maintained as a living scientific reference. Each page presents the current best understanding directly.

## Start here

- [Scientific Foundations](Scientific-Foundations)
- [Measurement Families](Measurement-Families)
- [Architecture and UI](Architecture-and-UI)
- [Validation and Evidence](Validation-and-Reference-Profiles)
- [DIT](DIT)
- [QSS-uPCD](QSS-uPCD)
- [Dual QSS and Emitter J0](Dual-QSS-and-Emitter-J0)
- [ISC and VCPD](ISC-and-VCPD)
- [LBIC](LBIC)
- [CV and CET](CV-and-CET)
- [Contributing and Licensing](Contributing-and-Licensing)

## Current analyzer scope

Dedicated analyzers currently exist for:

- `DITMeasurement`;
- `QssUpcdMeasurement`;
- `DualQssMeasurement`;
- `JZeroMeasurement`;
- `ISCMeasurement` and `VcpdMeasurement` on shared Kelvin-probe infrastructure;
- `CETMeasurement`;
- `LBICMeasurement`.

This list means the XML type has a dedicated module. It does **not** mean every pattern, channel, calculation or vendor result within that type is validated. See [Measurement Families](Measurement-Families) and [Validation and Evidence](Validation-and-Reference-Profiles) for the user-facing evidence boundary.

There is no dedicated `CVMeasurement` analyzer at present. CV acquisition semantics are documented because CET reuses that acquisition framework. Other recognized or future families remain Generic Inspector content until an isolated module and evidence-backed result path are implemented.

Version-level vendor validation is anchored to matching files and exports from **Semilab PV-2000 v1.3.0.5**. Files from other versions may be schema-compatible and may load, but are version-unvalidated unless a recorded reference profile says otherwise.

## What belongs here

Scientific pages explain:

- what a measurement represents physically;
- which quantities are measured, stored, corrected or derived;
- governing equations and symbol definitions;
- units and dimensional relationships;
- assumptions and approximations;
- validity, blanking and undefined conditions;
- relationships between measurement families;
- compatibility-model status and validation scope.

Implementation details, XML-field mappings, tests and exact validation evidence remain in the repository documentation.

## Validation vocabulary

**Validated** — numerically checked against matching PV-2000 output for a stated reference profile.

**Reproduced at shown precision** — agreement is established to the precision visible in the available reference output.

**Inferred** — the scientific or compatibility model is documented, while matching output has not yet established numerical parity.

**Unsupported** — the project does not currently provide the corresponding scientific result.

## Scientific model and compatibility model

A scientific model describes the underlying semiconductor, optical or electrical relationship.

A compatibility model describes a calculation used to reproduce a defined reference-output family.

A quantity can have both descriptions. Evidence applies to the stated input-to-output algorithm path and is recorded separately from physical plausibility. For example, the current CET evidence covers one nine-point SquareCell path; it does not automatically establish every CET geometry.

## Project links

- [Live analyzer](https://xiaolong-6.github.io/PV-2000-Analyzer/)
- [Source repository](https://github.com/Xiaolong-6/PV-2000-Analyzer)
- [Contribution guide](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/CONTRIBUTING.md)
- [Share PV-2000 data](https://github.com/Xiaolong-6/PV-2000-Analyzer/issues/new?template=share-pv2000-data.yml)
- [Report an issue](https://github.com/Xiaolong-6/PV-2000-Analyzer/issues/new)
