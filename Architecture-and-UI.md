# Architecture and UI

This page describes the current runtime and shared interaction model. It is an implementation-status guide, not a promise that every measurement family has completed the same internal migration.

## Runtime pipeline

The runtime accepts one PV-2000 XML result file:

```text
Open XML
  -> parse XML
  -> read Measurement/@xsi:type
  -> resolve the measurement registry
  -> family parse / analyze / render
  -> unknown type: Generic XML Inspector
```

Vendor CSV/XPS exports and screenshots are never runtime dependencies. They are development and validation evidence.

## Current measurement architecture

The shared domain layer separates:

- normalized measurement identity, environment, geometry, acquisition and settings;
- scientific quantities, units, provenance, availability, model/profile id and validation status;
- semantic reference-profile matching;
- canonical physical coordinates;
- user-selected site filtering;
- rendering and export.

ISC/VCPD was the first family migrated to this model. CET was implemented directly on it. QSS-uPCD, JZero, LBIC and DIT reuse shared selection and geometry services where migrated while retaining family-specific parser/analyzer interfaces. Dual QSS retains a dedicated injection-sweep model.

This is an incremental architecture. A family using a shared filter or geometry service does not imply that every family-specific calculation has been rewritten or revalidated.

## Provenance and availability

A displayed number can be raw, stored-controller, corrected, derived-physical, derived-compatibility or Analyzer-optional. Provenance is independent from presentation tier and validation status.

Availability is also distinct from filtering. A value can be unavailable because input is missing, a controller sentinel is present, the channel is inactive, the calculation is not computable, the point lies outside the measured domain or the profile rejects that path. A finite value that the user filters out is still not intrinsically unavailable.

## Shared Valid-data filter

QSS-uPCD is the behavioral reference for the site-selection model. DIT, QSS-uPCD, JZero, ISC/VCPD, LBIC and CET use the shared site-level contract where applicable.

The selected filter quantity defines one lower/upper numeric range and one active site mask. Results summary, map coloring, distributions and exports use that same selection state. When another quantity is displayed, that quantity's own availability is also applied so the filter cannot make an unsupported result appear valid.

Important boundaries:

- the filter narrows the population; it does not rewrite raw values or recalculate the underlying scientific result;
- unavailable and filtered are separate states;
- all coordinates, quantities and masks retain one immutable site-index space;
- reset and percentile helpers change only the user range;
- current-site inspection can still expose the raw/calculated value of a filtered site.

Dual QSS is an injection sweep rather than a site map and does not claim this site-level filter UI.

## Geometry, borders and exclusion

The geometry resolver keeps three things separate:

1. the nominal sample boundary;
2. the scheduled measurement boundary after `EdgeExclusion`;
3. the actual acquired point coordinates.

Raw Pattern/Coefficient values remain separate from physical `pointsMm`. Known target-relative coefficient patterns are scaled using the scheduled wafer radius or cell half-extent. Unknown coordinate encodings remain unresolved rather than being silently interpreted as millimetres.

Spatial maps therefore use a solid nominal wafer/cell outline, a dashed EdgeExclusion-adjusted scheduled outline when available, and the acquired sites themselves. Smooth QSS interpolation is clipped to the scheduled region and does not bridge unavailable areas across the nominal sample.

Incomplete acquisitions can be displayed only where a documented prefix interpretation exists, and that geometry remains labelled partial/inferred until paired coordinate evidence confirms it.

## Plot controls

Applicable scientific charts share these interactions:

- mouse wheel in the plot zooms both axes;
- mouse wheel over one axis zooms only that axis;
- double-click restores Auto scale;
- **Axes** is a compact header popover immediately before Export;
- manual X/Y limits do not occupy permanent chart height;
- Distribution charts expose **Swap axes** inside Axes and a **Bins** control from 5 to 200;
- changing bins resets only Distribution zoom;
- exports follow the same active quantity, availability and filter state described by the chart.

Distribution plots default to Count on X in the current shared presentation. Excluded sites do not inflate the plotted valid count.

## Workspace layout

Dedicated analyzers use a common left-sidebar hierarchy:

1. Measurement;
2. Analysis controls or View;
3. Valid-data filter;
4. Results summary;
5. Selected site/pixel/injection point;
6. Current dataset/audit where useful;
7. detailed acquisition, profile and provenance metadata, normally collapsed.

The right workspace contains maps, distributions, line profiles, scientific curves, stored transients and one-point measurement-position schematics. On wide screens it can use two analysis columns. At widths up to 1200 CSS px the sidebar remains and the analysis columns stack; narrow/coarse-pointer layouts collapse further. On desktop the functional sidebar remains independently scrollable beneath the toolbar.

LBIC uses Map + Distribution above the X/Y profiles, while Selected pixel and collapsed Channel provenance stay in the sidebar. QSS keeps Current dataset in the sidebar. OnePoint data is shown as a measurement position, not a fictitious heatmap.

## Using the analyzer

The welcome page lists only the dedicated analyzers currently registered: Dit/COCOS, QSS-µPCD, QSS Injection, Emitter J0, ISC/VCPD, CET/EOT and LBIC. It also identifies the Generic XML Inspector fallback and the PV-2000 v1.3.0.5 validation boundary.

To begin, drop an XML onto the page or choose **Open XML**. Processing is local to the browser. The welcome page links to this Wiki, the source, contribution/data-sharing workflows, issue reporting and a self-contained **Download Offline HTML** build.

After a file is open, `←` and `→` load adjacent XML files only from a folder the user has already authorized. The arrows never open a file/folder picker. **Folder** is the separate authorization action. The toolbar also exposes the current type, filename, status and theme control.

## Authoritative implementation records

- [Architecture](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/ARCHITECTURE.md)
- [Measurement architecture refactor plan/status](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/MEASUREMENT_ARCHITECTURE_REFACTOR_PLAN.md)
- [Measurement types and roadmap](https://github.com/Xiaolong-6/PV-2000-Analyzer/blob/main/docs/MEASUREMENT_TYPES.md)
