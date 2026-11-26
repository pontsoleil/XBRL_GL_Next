# COR View1: Excel → defined View CSV → instances

## Adopted source contract

The actual generation input is semantic-model/views/accounting-entries/LHM_view1_cor.csv. It is the complete existing LHM_view1_cor View exported from the source workbook, not the 18-column structural HMD CSV and not the old diagnostic38-cell list.

The CSV has40 records including the header and15 columns: the existing11 structure fields, the existing occurrence-definition rows and four value columns corresponding to L–O. It retains35 selected model rows and38 values. It is UTF-8 without BOM; ordinary record separators are LF. Excel Date cells are exported through the existing lexical conversion as ISO dates. Other values, quoting and embedded field content are preserved by standard CSV writing. No sample value is invented.

The View selects items from the adopted HMD and is defined in accordance with that structure. HMD sequence/module/level/type/datatype/local_name/semantic_path and permitted multiplicity are checked against the defined CSV. CSV physical row numbers are source locations, never a substitute for semantic_path or model hierarchy. The View itself defines that upper-bound-one classes do not add an occurrence level or dimension. The generator does not infer, flatten, repair or recalculate the View definition.

The issued HMD is the authority for this View execution.

## Commands

Use a new output directory and the required HMD/taxonomy inputs.

python -B instance_core.py export-csv --workbook <approvedExcel> --sheet LHM_view1_cor --output <newCSV>
python -B instance_core.py generate --csv <approvedViewCSV> --sheet LHM_view1_cor --config <approvedConfig> --output <newWORKids> --output-profiles tuple oim --validate-profiles tuple oim --arelle <Arelle>

For the accepted aggregate View use its aggregate config and --output-profiles oim --validate-profiles oim. These commands are templates. The old --workbook input remains for historical compatibility, but the adopted normal route here is Excel export then --csv generation.

CSV content SHA uses comparison-only CRLF→LF for record separators, preserving quoted values. raw SHA, content SHA and workbook provenance SHA are distinct. Input comparison does not rewrite files. The config pins csv_comparison_sha256; workbook_sha256 is retained as original export provenance in CSV mode, not used to open the workbook. generate --csv never calls the Excel reader.

The CSV configs resolve hmd/taxonomy_root/tuple_entry/oim_entry/view_definition relative to the config file; no historical task runtime is auto-imported. structured_oim.py must be beside instance_core.py. All other imports are standard library. Existing tuple_binding.py has a different Structured CSV contract and is not replaced.
