# Foreign key review candidate

Tavi PWD 2026-09-01 section 14.1.8: https://www.xbrl.org/Specification/tavi/PWD-2026-09-01/tavi-PWD-2026-09-01.html

Only PLT taxonomy changed: added plt:journalAccountReference network and attached it to plt:h_entryDetail. COR, instance module, schema and English CoA unchanged. Normal JE from English review ZIP; negative JE from reference-error ZIP.

Local JSON Schema validation: PASS. Independent CSV membership check: normal zero missing keys; negative one missing key. This is not native Tavi validation. Expected native error: oimte:missingForeignKey. Replace instance/journalEntries.csv with negative/journalEntries_error.csv for negative test. Use the modified PLT at the existing importMapping URL or a separate review deployment with corresponding URLs. No canonical or official changes. Formal Part 5 derivation and Model Viewer verification pending: HOLD.
