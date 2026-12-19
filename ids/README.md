**English** | [日本語](README_ja.md)
# XBRL GL Next sample Instance Documents (`ids`)

> Business Transactions (BT) is under development and temporarily excluded from this release.

**`ids` means XBRL Instance Documents.** These are instance examples that use generated taxonomies, not a directory of identifier definitions.

- `tuple/`: XBRL 2.1 XML instance documents for Accounting Entries and other scoped examples. Open the XML as the instance entry point.
- `oim/`: xBRL-CSV sample reports, each composed of **one JSON metadata file and the corresponding CSV data file**. Open the JSON metadata as the report entry point. Keep the pair together, including relative references.

These samples relate to the relevant independent taxonomy roots under [`taxonomy/`](../taxonomy/). The number of sample instances differs from the number of taxonomy entry points.

The separate [`tavi-poc/instance/`](../tavi-poc/instance/) contains experimental Tavi resources. These are purpose-specific examples, not a generic View-to-instance generation interface.
