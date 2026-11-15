**English** | [日本語](README_ja.md)

# XBRL GL Next — Tavi proof of concept

Experimental discussion draft based on Tavi PWD 2026-09-01. Formal Tavi conformance has not been established.

## Technical handout

[**Understanding Tavi Taxonomies — Journal Entry PoC (PDF)**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies.pdf) — an eight-page technical handout explaining the current integer-key and UUIDv7 Journal Entry taxonomy review examples, Structured Tidy Data and the recorded validation limits. This review document does not establish formal Tavi PWD conformance.

## Journal Entry PoC — COR/PLT example files (15 November 2026 candidates)

The earlier 2 November review used standalone integer and UUIDv7 taxonomies. The following **15 November replacement candidates** retain the existing file URLs but use COR/PLT separation. They have not completed the official registration or full regression process. The historical 2 November review results remain historical and must not be attributed to these replacements.

| Variant | COR taxonomy | PLT taxonomy | Instance module | Structured Tidy Data CSV |
| --- | --- | --- | --- | --- |
| Integer occurrence keys | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json) | [`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json) | [`tavi-ins.csv`](instance/plt/tavi-ins.csv) |
| UUIDv7 occurrence keys | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json) | [`tavi-uuid-ins.json`](instance/tavi-uuid-ins.json) | [`tavi-uuid-ins.csv`](instance/tavi-uuid-ins.csv) |

**Active Integer PLT example:** [`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json) is the selected Instance Module. The instance and CSV file names need not match; the binding is given by `sourceMappings`. The old Instance JSON is outside the current registration set.

In the replacement candidates, COR supplies business Concepts and the proposed repeated-Account Cube; the integer and UUIDv7 PLT Modules define three journal-view Cubes and three occurrence Dimensions. The 18-column Table Template is held in the corresponding **Instance Module**. The original seven-row CSV files remain unchanged.

The retired standalone `tavi-tax.json` is replaced in the current Journal Entry PoC documentation by the shared [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) and the purpose-specific PLT modules. The integer PLT taxonomy is [`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json). The UUIDv7 PLT taxonomy is [`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json), referenced by both the Tavi Viewer and the UUIDv7 Instance import. The reusable COR module is [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json). **UUIDv7 COR/PLT import was explored in the XII Model Viewer, including displayed occurrence Dimensions and a selected Fact in its Cube; an independent full 30-Fact/zero-error validation record is not available in this package.**

The replacement Instance modules specify their import and CSV binding through `documentInfo.importMapping`, `xbrlModel.importedTaxonomies`, `factMaps`, `factSources` and `documentInfo.sourceMappings`. **A previous integer PLT normal test yielded 30 Facts and zero reported errors**, but this does not validate the new replacement or UUIDv7 candidate. Formal Tavi conformance remains unverified.

The independent [`tavi-schema.json`](taxonomy/tavi-schema.json) is a review-time structural validation resource. It is assigned externally to Tavi JSON documents; it is not embedded in them through validation-only `$schema` or `$ref` properties. Its status as an official XBRL International schema has not been established.

## Viewers and source inspection

**[Tavi Viewer — Instance, COR/PLT taxonomy and CSV source](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/viewer/tavi-viewer.html)** — static read-only viewer. Choose an Integer, UUIDv7 or listed negative-test Instance Module; inspect **Instance Module**, **PLT Taxonomy**, **COR Taxonomy** and **JSON Schema** in the left-hand Properties tabs, and the transposed Structured Tidy Data CSV in the right-hand pane. The record columns scroll horizontally while the first item-name column remains visible.

**[XII Model Viewer — model exploration and diagnostics](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html)** — inspect Concepts, Domains, Cubes, Dimensions, Networks, generated Facts and diagnostic messages for the selected model and Instance. A displayed result is not formal Tavi PWD conformance evidence.

The Tavi Viewer uses explicit supported Instance–Taxonomy–CSV pairings; it reads the Instance Module and displays mapping information but does not infer or generate an additional binding from file names. The Viewer is operated and maintained on EC2, not registered as jointly developed HTML or JavaScript in this GitHub repository. EC2 runtime behaviour must be checked separately. E07 remains HOLD; E09A is not classified as normal merely because the error was not reported.

## Tavi Taxonomy Demo and Validation

**[Open the XBRL GL Next Tavi Demo](https://www.sambuichi.jp/tavi-demo/)**

The Tavi Demo provides an interactive environment for exploring and checking the XBRL GL Next Journal Entry taxonomy using the demonstration tool published by XBRL International.

- **[Model Viewer](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html)** — inspect the taxonomy model, Concept Domains, Cubes, Dimensions, Networks and validation results.
- **[Annotated Source Viewer](https://www.sambuichi.jp/tavi-demo/viewer/example-viewer.html)** — examine the Tavi JSON definitions with contextual explanations.
- **[XBRL GL Next PoC Example](https://www.sambuichi.jp/tavi-demo/examples/)** — access the Journal Entry taxonomy demonstration.

The Journal Entry taxonomy uses three Cubes — AccountingEntries, EntryHeader and EntryDetail — with cumulative occurrence Dimensions to represent hierarchical records. The demonstration is based on Project Tavi PWD 2026-09-01.

The taxonomy was reported to have zero errors in the XBRL International Tavi Page Checker. This result does not establish formal Tavi conformance or verify native fact reconstruction.

**Source:** XBRL International, [Project Tavi Official Demo (PWD 2026-09-01)](https://www.xbrl.org/Specification/tavi/PWD-2026-09-01/demo/tavi-demo-2026-09-01/).

The demonstration tool is reproduced for independent XBRL GL Next research and evaluation. This does not imply endorsement or certification by XBRL International.

## COR/PLT design and validation evidence — 14 November 2026

[**Understanding Tavi Taxonomies — COR/PLT Journal Entry PoC (13-page report, 14 November 2026)**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies_COR_PLT_Revised_20261114.pdf) — updated explanation of reusable COR semantics, the purpose-specific PLT palette, Cube/Dimension/Domain Network arrangements, presentation networks and the recorded tests. This report is an experimental technical review, not a new normative specification.

The added COR and PLT taxonomy modules are separate: PLT imports reusable COR Concepts. The COR candidate adds an Account-specific occurrence Dimension and Cube for potentially repeated Account instances; this part has **not** been validated with a multiple-Account instance. The tested PLT journal view uses only three occurrence Dimensions and an 18-column, seven-record Structured Tidy Data CSV.

The established PLT normal-case test produced **30 Facts with zero reported errors** in the XII Model Viewer on 14 November 2026. The additional negative tests are listed below; a detected expected error is a successful negative test, **not** a valid Instance.

| Case | Observed test result | Instance JSON | CSV |
| --- | --- | --- | --- |
| E01 | Invalid root integer: 6 expected errors | [JSON](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger-ins.json) | [CSV](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger.csv) |
| E02 | Invalid header integer: 2 expected errors | [JSON](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger-ins.json) | [CSV](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger.csv) |
| E03 | Invalid detail integer: 5 expected errors | [JSON](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger-ins.json) | [CSV](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger.csv) |
| E04 | Invalid date: 1 expected error | [JSON](instance/test_case/E04_header_date_invalid/E04_header_date_invalid-ins.json) | [CSV](instance/test_case/E04_header_date_invalid/E04_header_date_invalid.csv) |
| E05 | Invalid amount: 1 expected error | [JSON](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid-ins.json) | [CSV](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid.csv) |
| E07 | Invalid QName: **no error detected; HOLD** | [JSON](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname-ins.json) | [CSV](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname.csv) |
| E08 | Missing ancestor Dimension: 5 expected errors | [JSON](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key-ins.json) | [CSV](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key.csv) |
| E09A | Unmapped extra CSV column: **30 Facts, zero errors reported; this is not a normal/validity PASS** | [JSON](instance/test_case/E09A_extra_column_only/E09A_extra_column_only-ins.json) | [CSV](instance/test_case/E09A_extra_column_only/E09A_extra_column_only.csv) |
| E09B | Undefined Dimension: expected QName/fact-space errors | [JSON](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension-ins.json) | [CSV](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension.csv) |

The test cases can be inspected in the XII Model Viewer linked above. The 2 November Integer/UUIDv7 publication evidence is historical and does not establish full validation or official publication of the 14 November candidate set.

## Historical scope and validation limits

The Simple, Full v3 and four-model taxonomies, Arelle patches and older report-metadata paths were withdrawn from the current published PoC. Originals and historical evidence remain in WORK. Historical materials or residual files must not be presented as currently supported instance formats.

The November 2, 2026 review publication completed Canonical registration, Official Git publication and push for the nine-file review set (seven additions and two existing files retained). JSON syntax, external Draft-07 structural validation, CSV/Table Template alignment, local references and Windows Chrome viewer display were checked for this review set. These checks do not establish Tavi PWD conformance, native import semantics, parent-occurrence constraints or fact reconstruction.
