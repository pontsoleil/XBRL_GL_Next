# Reproduction and regression tests

Identify the relevant test's imports, source version, input fixtures, expected outputs and external Arelle checkout before execution.

| Current checked-in test | Main purpose |
|---|---|
| `check_generated_package.py` | Package-level checks; determine the applicable input contract and dependencies before use |

Earlier `test_*.py` suites are not included in this toolset.

**Running tests:** Use the CLI and fixtures documented by each checked-in test/module and applicable package inventory. Resolve missing dependencies before execution. Do not compare four independent model identities as if they must match. Save output to separate paths and preserve existing artefacts.
