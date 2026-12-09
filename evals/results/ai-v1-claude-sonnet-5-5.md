# Eval report: ai-v1

Run 2026-12-09 · prompt version: v1 · 40 recaps · 640 fields

| Metric | Result | Target | |
| --- | --- | --- | --- |
| Field accuracy | 100.0% | ≥ 95% | pass |
| Critical-field accuracy | 100.0% | ≥ 98% | pass |
| Wrong and not flagged | 0.0% (0) | ≤ 1% | pass |
| Flag recall (expected flags raised) | 100% | 100% | pass |
| Share of fields flagged for review | 12.5% | (lower saves review time) | |

## Accuracy by slice

| Slice | Recaps | Field accuracy | Critical accuracy |
| --- | --- | --- | --- |
| clean_cpp | 10 | 100.0% | 100.0% |
| dirty_crude_dpp | 10 | 100.0% | 100.0% |
| messy_email | 5 | 100.0% | 100.0% |
| missing_or_conflicting | 7 | 100.0% | 100.0% |
| shorthand | 8 | 100.0% | 100.0% |

## Accuracy by field

| Field | Critical | Accuracy | Silent errors |
| --- | --- | --- | --- |
| vessel_name | yes | 100% | 0 |
| imo |  | 100% | 0 |
| charterer | yes | 100% | 0 |
| owner |  | 100% | 0 |
| cargo | yes | 100% | 0 |
| load_ports | yes | 100% | 0 |
| discharge_ports | yes | 100% | 0 |
| laycan | yes | 100% | 0 |
| freight | yes | 100% | 0 |
| demurrage | yes | 100% | 0 |
| laytime |  | 100% | 0 |
| commissions |  | 100% | 0 |
| cp_form |  | 100% | 0 |
| subjects | yes | 100% | 0 |
| fixture_date |  | 100% | 0 |
| special_clauses |  | 100% | 0 |
