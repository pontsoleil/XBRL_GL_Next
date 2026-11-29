# Tavi VAT Journal Entry with header totals — REVIEW CANDIDATE

## Source inputs
`tavi-con23-cor-tax.json`, `tavi-con23-plt-tax.json`, `tavi-con23_col20-plt-ins.json` and `tavi-col20-ins.csv`.

## Proposed changes (not approved semantic-model changes)
1. COR: proposed `cor:totalDebits` and `cor:totalCredits` monetary Concepts, dedicated monetary DataTypes, English/Japanese labels, and relationships under `cor:p_entryHeader` / `cor:domain_entryHeader`.
2. PLT: refer to these COR-owned Concepts from `plt:domain_entryHeader` and `plt:journalEntriesPresentation`. Other PLT Cubes/Dimensions unchanged.
3. Instance Module: map `totalDebit` to `cor:totalDebits` and `totalCredit` to `cor:totalCredits`, each JPY, decimals=0; Table Template renamed to `plt:accountingEntriesJournalInstance20Columns` and Fact Map updated.
4. CSV: preserve the provided 20-column, 9-data-row VAT example (two headers and six detail lines). Header debit/credit amounts match sums of the six detail lines.

`cor:totalDebits` and `cor:totalCredits` appear in the Part 2 illustrative Tuple example, but these names and their multiplicity / datatype / HMD View inclusion have **not** been independently reconciled with the current approved semantic authority. They are PROPOSED for this Tavi candidate, not Canonical accepted definitions.

## Important: deployment mapping
Existing absolute HTTPS `importMapping` and `sourceMappings` were retained without modification. They refer to `https://www.sambuichi.jp/tavi-demo/examples/` paths, not automatically to the ZIP's local files. Before Tavi runtime testing, the updated files must be made available at those declared paths, or a separately approved mapping adjustment is required. This candidate does not authorise deployment.

JSON parsing, selected QName references, 20-column template mapping and arithmetic consistency were checked locally; native import, Tavi validation, actual Fact reconstruction and the business rule equating line sums to header totals were **not** validated by a processor. In particular, merely declaring header totals does not enforce equality automatically.

No original input files, Canonical or Official GIT artefacts were modified.
