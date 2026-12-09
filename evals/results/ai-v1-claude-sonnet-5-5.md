# Eval report: ai-v1

Run 2026-12-09 · prompt version: n/a · 40 recaps · 640 fields

| Metric | Result | Target | |
| --- | --- | --- | --- |
| Field accuracy | 0.0% | ≥ 95% | FAIL |
| Critical-field accuracy | 0.0% | ≥ 98% | FAIL |
| Wrong and not flagged | 0.0% (0) | ≤ 1% | pass |
| Flag recall (expected flags raised) | 100% | 100% | pass |
| Share of fields flagged for review | 100.0% | (lower saves review time) | |

## Accuracy by slice

| Slice | Recaps | Field accuracy | Critical accuracy |
| --- | --- | --- | --- |
| clean_cpp | 10 | 0.0% | 0.0% |
| dirty_crude_dpp | 10 | 0.0% | 0.0% |
| messy_email | 5 | 0.0% | 0.0% |
| missing_or_conflicting | 7 | 0.0% | 0.0% |
| shorthand | 8 | 0.0% | 0.0% |

## Accuracy by field

| Field | Critical | Accuracy | Silent errors |
| --- | --- | --- | --- |
| vessel_name | yes | 0% | 0 |
| imo |  | 0% | 0 |
| charterer | yes | 0% | 0 |
| owner |  | 0% | 0 |
| cargo | yes | 0% | 0 |
| load_ports | yes | 0% | 0 |
| discharge_ports | yes | 0% | 0 |
| laycan | yes | 0% | 0 |
| freight | yes | 0% | 0 |
| demurrage | yes | 0% | 0 |
| laytime |  | 0% | 0 |
| commissions |  | 0% | 0 |
| cp_form |  | 0% | 0 |
| subjects | yes | 0% | 0 |
| fixture_date |  | 0% | 0 |
| special_clauses |  | 0% | 0 |
