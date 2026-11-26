**English** | [日本語](README_ja.md)

# XBRL GL Next — Tavi proof of concept

Experimental discussion draft based on Tavi PWD 2026-09-01. Formal Tavi conformance has not been established.

## Technical handout

[**Understanding Tavi Taxonomies — Journal Entry PoC (PDF)**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies.pdf) — an eight-page technical handout explaining the current integer-key and UUIDv7 Journal Entry taxonomy review examples, Structured Tidy Data and the recorded validation limits. This review document does not establish formal Tavi PWD conformance.

## Journal Entry PoC — COR/PLT example files

The Journal Entry examples separate reusable COR accounting concepts from purpose-specific PLT journal views.

| Variant | COR taxonomy | PLT taxonomy | Instance module | Structured Tidy Data CSV |
| --- | --- | --- | --- | --- |
| Integer occurrence keys | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json) | [`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json) | [`tavi-ins.csv`](instance/plt/tavi-ins.csv) |
| UUIDv7 occurrence keys | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json) | [`tavi-uuid-ins.json`](instance/tavi-uuid-ins.json) | [`tavi-uuid-ins.csv`](instance/tavi-uuid-ins.csv) |

**Active Integer PLT example:** [`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json) is the selected Instance Module. The instance and CSV file names need not match; the binding is given by `sourceMappings`.

COR supplies business Concepts and the proposed repeated-Account Cube; the integer and UUIDv7 PLT Modules define three journal-view Cubes and three occurrence Dimensions. The 18-column Table Template is held in the corresponding **Instance Module**. Each CSV contains seven data rows.

The shared module is [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json). The integer PLT taxonomy is [`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json); the UUIDv7 PLT taxonomy is [`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json). Each Instance Module imports its corresponding PLT.

Instance Modules specify their import and CSV binding through `documentInfo.importMapping`, `xbrlModel.importedTaxonomies`, `factMaps`, `factSources` and `documentInfo.sourceMappings`.

The independent [`tavi-schema.json`](taxonomy/tavi-schema.json) is a review-time structural validation resource. It is assigned externally to Tavi JSON documents; it is not embedded in them through validation-only `$schema` or `$ref` properties. Its status as an official XBRL International schema has not been established.

## Viewers and source inspection

**[Tavi Viewer — Instance, COR/PLT taxonomy and CSV source](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/viewer/tavi-viewer.html)** — static read-only viewer. Choose an Integer, UUIDv7 or listed negative-test Instance Module; inspect **Instance Module**, **PLT Taxonomy**, **COR Taxonomy** and **JSON Schema** in the left-hand Properties tabs, and the transposed Structured Tidy Data CSV in the right-hand pane. The record columns scroll horizontally while the first item-name column remains visible.

**[XII Model Viewer — model exploration and diagnostics](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html)** — inspect Concepts, Domains, Cubes, Dimensions, Networks, generated Facts and diagnostic messages for the selected model and Instance. A displayed result is not formal Tavi PWD conformance evidence.

The Tavi Viewer uses explicit supported Instance–Taxonomy–CSV pairings; it reads the Instance Module and displays mapping information but does not infer or generate an additional binding from file names. The Viewer is operated and maintained on EC2.

## Tavi Taxonomy Demo and Validation

**[Open the XBRL GL Next Tavi Demo](https://www.sambuichi.jp/tavi-demo/)**

The Tavi Demo provides an interactive environment for exploring and checking the XBRL GL Next Journal Entry taxonomy using the demonstration tool published by XBRL International.

- **[Model Viewer](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html)** — inspect the taxonomy model, Concept Domains, Cubes, Dimensions, Networks and validation results.
- **[Annotated Source Viewer](https://www.sambuichi.jp/tavi-demo/viewer/example-viewer.html)** — examine the Tavi JSON definitions with contextual explanations.
- **[XBRL GL Next PoC Example](https://www.sambuichi.jp/tavi-demo/examples/)** — access the Journal Entry taxonomy demonstration.

The Journal Entry taxonomy uses three Cubes — AccountingEntries, EntryHeader and EntryDetail — with cumulative occurrence Dimensions to represent hierarchical records. The demonstration is based on Project Tavi PWD 2026-09-01.

**Source:** XBRL International, [Project Tavi Official Demo (PWD 2026-09-01)](https://www.xbrl.org/Specification/tavi/PWD-2026-09-01/demo/tavi-demo-2026-09-01/).

The demonstration tool is reproduced for independent XBRL GL Next research and evaluation. This does not imply endorsement or certification by XBRL International.

## COR/PLT design

[**Understanding Tavi Taxonomies — COR/PLT Journal Entry PoC (13-page report, 14 November 2026)**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies_COR_PLT_Revised_20261114.pdf) — updated explanation of reusable COR semantics, the purpose-specific PLT palette, Cube/Dimension/Domain Network arrangements, presentation networks and the recorded tests. This report is an experimental technical review, not a new normative specification.

COR and PLT are separate Taxonomy Modules: PLT imports reusable COR Concepts. COR includes a proposed Account-specific occurrence Dimension and Cube for repeated Account instances. The PLT journal view uses three occurrence Dimensions and an 18-column, seven-record Structured Tidy Data CSV.

The integer PLT normal case recorded **30 Facts with zero reported errors** in the XII Model Viewer on 14 November 2026. On 15 November 2026, the UUIDv7 model was loaded in the XII Model Viewer and the Cube membership of a selected Fact was checked. These observations do not establish formal Tavi PWD conformance.

## Negative-test examples

These examples illustrate invalid input conditions; they are not normal Instances.

| Case | Input condition | Instance JSON | CSV |
| --- | --- | --- | --- |
| E01 | Non-integer root key | [JSON](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger-ins.json) | [CSV](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger.csv) |
| E02 | Non-integer header key | [JSON](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger-ins.json) | [CSV](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger.csv) |
| E03 | Non-integer detail key | [JSON](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger-ins.json) | [CSV](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger.csv) |
| E04 | Invalid date | [JSON](instance/test_case/E04_header_date_invalid/E04_header_date_invalid-ins.json) | [CSV](instance/test_case/E04_header_date_invalid/E04_header_date_invalid.csv) |
| E05 | Invalid monetary amount | [JSON](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid-ins.json) | [CSV](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid.csv) |
| E07 | Invalid currency QName | [JSON](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname-ins.json) | [CSV](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname.csv) |
| E08 | Missing ancestor Dimension | [JSON](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key-ins.json) | [CSV](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key.csv) |
| E09A | Unmapped extra CSV column | [JSON](instance/test_case/E09A_extra_column_only/E09A_extra_column_only-ins.json) | [CSV](instance/test_case/E09A_extra_column_only/E09A_extra_column_only.csv) |
| E09B | Undefined Dimension | [JSON](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension-ins.json) | [CSV](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension.csv) |

The test cases can be inspected in the XII Model Viewer linked above.
