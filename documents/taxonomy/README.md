# XBRL GL Next split taxonomy

XBRL GL Next publishes Accounting Entries and Business Transactions as separate DTSs. Their canonical generated roots are:

- `taxonomy/accounting-entries/` — 58 generated files
- `taxonomy/business-transactions/` — 67 generated files

The experimental namespace family is:

```text
https://www.xbrl.or.jp/taxonomy/xbrl-gl-next/experimental/{module}/2026-12-31
```

The namespace is an experimental project namespace. It does not by itself establish external publication authority.

Canonical semantic-model artefacts are maintained under `semantic-model/FSM/`, `semantic-model/BSM/`, `semantic-model/LHM/`, and `semantic-model/HMD/`. LHM and HMD artefacts use DTS-specific `accounting-entries/` and `business-transactions/` subdirectories for their respective models.

Taxonomy-generation datatype inputs are maintained under `definitions/taxonomy/`, and the static `gl-gen` seed is maintained under `tools/taxonomy/gen/`. Per-DTS publication provenance is maintained under `taxonomy/provenance/` outside the generated DTS roots.

Files under `ids/**` are not part of Phase 1. Instance regeneration is handled later through the existing UADC-PoC transformation routes.

Files under `docs/**` are working evidence and are not part of the taxonomy packages.
