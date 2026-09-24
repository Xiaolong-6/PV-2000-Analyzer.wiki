# Contributing and Licensing

PV-2000 Analyzer accepts code, documentation and data-only contributions. New scientific support is evidence-gated so that an XML schema or plausible equation is not mistaken for vendor-result parity.

## Contributing a new measurement or result path

A new scientific analyzer, derived result or calculation path requires at least one real PV-2000 XML and its matching numeric PV-2000 CSV export for development regression.

XML-only material is still useful for:

- parser and raw-inspection support;
- inventorying stored/unknown numeric channels;
- documenting a future profile boundary;
- Generic Inspector coverage.

It is not sufficient to label a new vendor-compatible calculated result as validated.

A public reference case should normally contain:

```text
reference_data/<measurement>/<case-id>/
    raw.xml
    pv2000_export.csv
    README.md
    screenshot.png        # optional and minimal
```

The XML and CSV must come from the same measurement/result context. The README records `Measurement/@xsi:type`, requested result/behavior, file pairing, relevant settings, provenance, publication authority and any anonymization. A data-only pull request is welcome; no code is required.

For implementation work, add or update the isolated registry module, preserve XML-only runtime behavior, add parser/geometry/result regressions, update the algorithm and validation records, and run the project checks and applicable paired validators.

## New profile or numeric variation?

Changing an ordinary numeric input such as raster size, origin, pitch, wavelength, power or FluxCache does not automatically create a new profile when the semantic input→output path is unchanged.

A categorical change does: another XML schema, algorithm mode, pattern/coordinate encoding, beam or iteration structure, active channel/result combination, unit convention, blanking rule or derived-result path needs matching evidence before validation expands.

## Public/private boundary

Public reference material belongs under `reference_data/` only when the contributor intentionally makes it public and has authority to grant the required rights. Prefer machine-generated XML plus numeric CSV.

Do not publish customer-confidential samples, vendor manuals, proprietary binaries, PDB/debug symbols, decompiled source, internal/group code, credentials or data that should remain private. Full XPS/vendor reports and full-interface screenshots remain private by default. Minimal screenshots are optional only when they add evidence and redistribution rights are clear.

Anonymization may remove identifying names, but must not silently change scientific values and must be documented.

## Community and commercial licensing

The repository community license is [GNU AGPL v3.0 only](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/LICENSE). Commercial use is allowed under the AGPL when its obligations are followed.

A separate [commercial-license path](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/COMMERCIAL_LICENSE.md) may be offered for organizations that need different negotiated terms, such as proprietary integration or closed-source redistribution. The informational notice does not itself grant a commercial license.

## Contributor License Agreement

External pull requests containing copyrightable code, documentation, tests, UI assets or other material require acceptance of the project [CLA](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/CLA.md). Contributors retain copyright; the CLA grants the Project Owner the sublicensing/relicensing rights needed to preserve AGPL community distribution and separate commercial licensing.

The PR author must post the exact acceptance comment specified in `CLA.md`. The **Legal / contributor grants** status verifies the recorded acceptance. Employer or organizational approval is required when another party controls rights in the contribution.

## Reference Data Contribution License

Pull requests that add or change `reference_data/` also require acceptance of the separate [Reference Data Contribution License](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/REFERENCE_DATA_LICENSE.md). It covers the rights needed to analyze, publish, redistribute and build regression material from intentionally public reference data. The exact acceptance comment is defined in that file; the guided issue form records acceptance through its required checkbox.

## Links

- [Contribution guide](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/CONTRIBUTING.md)
- [Public reference-data guide](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/reference_data/README.md)
- [Share PV-2000 data](https://github.com/Xiaolong-6/PV-2000-Analyzer/issues/new?template=share-pv2000-data.yml)
- [Open an issue](https://github.com/Xiaolong-6/PV-2000-Analyzer/issues/new)
- [Reference profiles](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/REFERENCE_PROFILES.md)
