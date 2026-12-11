# CrUX provider response regression, 2026-12-11

The current CrUX API response for `https://cc.bruniaux.com/`, PHONE, was acquired on 2026-12-11 at 15:19:39 UTC. Its collection period is 2026-11-12 through 2026-12-09. The complete response payload is retained in `tests/fixtures/crux/query_record_phone_2026_12_11.json`, without API request credentials. CLS p75 is the JSON string `"0.07"`, while LCP and INP p75 are JSON numbers, 1383 and 70.

Before this fix, `_rate` compared the CLS string directly with numeric thresholds and raised `TypeError`. The rating now converts a local copy to float, treating missing, invalid and nonfinite values as unknown. The output keeps the provider p75 unchanged, including string values. No metric, threshold or source date is changed.

The source base `f50600c0196701a126847391691528b6e49625dc` already reads historical values from `percentilesTimeseries.p75s`. No second history parser change is needed. The complete History API payload acquired immediately after the current response is retained in `tests/fixtures/crux/query_history_phone_2026_12_11.json`. It contains 25 collection periods, 23 missing CLS values followed by `"0.02"` and `"0.15"`. The final period is 2026-11-08 through 2026-12-05, distinct from the current API period. The regression asserts the nulls, strings and date objects survive parsing. It would fail if the parser read the old nonexistent percentile path.

Tests run without network or real API credentials. Only the HTTP transport is mocked. These fixtures verify parsing and rating, not current field performance, deployment, or a successful reinstall of the local MCP client.

Candidate validation:

```sh
python -m pytest tests/test_crux.py -q
python -m pytest tests/ -q
```

The existing editable installation and running MCP process are separate from this worktree. Activating a merged fix requires installing the selected revision in an isolated candidate environment first, then updating the intended local installation and restarting the MCP process. This change performs neither action. A server restart is necessary for an already running process to load changed Python code.

Validation on this candidate: the regression run before the rating change produced 12 failures and 17 passes, including the real string CLS TypeError. After the change, all 29 CrUX tests pass. The complete mocked suite reports 2266 passed and 1 skipped. These are local test results, not remote CI evidence.
