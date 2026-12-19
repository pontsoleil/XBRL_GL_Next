**English** | [日本語](README_ja.md)

# Published taxonomy packages

> Business Transactions (BT) is under development and temporarily excluded from this release.

The `taxonomy/` directory contains the independent Tuple and OIM packages derived from formal model-specific HMDs. The Journal Entry Tavi discussion draft is separately scoped under `tavi-poc/`. The common View-to-three-instance workflow is outside this package.

This directory contains published Tuple and OIM taxonomy packages.

## Tuple and OIM

- [`accounting-entries/`](accounting-entries/) — Accounting Entries (COR).
- [`journal-entries/`](journal-entries/) — independently scoped journal-entry models.

Select the entry point for the intended model and binding. Do not combine independently generated DTS trees merely because they use similarly named concepts. Module namespaces use `https://www.xbrl.or.jp/taxonomy/xbrl-gl-next/{module}`; dates in filenames do not form part of these namespace URIs.

## Tavi JSON

Experimental discussion draft based on Tavi PWD 2026-09-01; formal conformance has not been established. The [Journal Entry PoC](../tavi-poc/README.md) uses shared COR and purpose-specific PLT taxonomies. Its Table Templates are defined in the Instance Modules. The [Tavi Viewer](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/viewer/tavi-viewer.html) displays sources and CSV; it is not a conformance validator.

For provenance and publication conditions, consult the [project notices](../THIRD_PARTY_NOTICES.md).
