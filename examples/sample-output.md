# Sample output — FlagDebt Sweep (example)

> **Example only.** This is an illustrative worked example, not a real codebase, a real customer, or a result achieved for any organisation. All flag names and counts are fictional.

## Input (fictional)

- Codebase: Example Shop (fictional), 42 feature flags exported from the flag system
- Review window: flags not toggled in 90+ days treated as stale candidates

## Inventory summary

| Category | Count |
|---|---|
| Active (in use, owned) | 18 |
| Stale (not toggled in 90+ days) | 14 |
| Orphaned (no code reference found) | 7 |
| Unknown owner | 3 |
| **Total** | **42** |

## Prioritised cleanup plan

| # | Flag | Finding | Risk |
|---|---|---|---|
| 1 | `checkout_v2_rollout` | 100% rollout for 6 months; code path is the only path | Low — remove flag and dead branch |
| 2 | `new_search_experiment` | Experiment ended; flag still evaluated on every search | Low — remove flag, keep winning variant |
| 3 | `legacy_billing_flow` | Referenced only in archived tests | Medium — confirm with billing owner first |
| 4 | `dark_mode_beta` | No owner recorded; still referenced in 2 screens | Medium — assign owner before deciding |

## Recommended next steps

1. Remove flags 1–2 in the next sprint (low risk).
2. Assign owners to the 3 unknown-owner flags.
3. Re-run the review after removal to confirm no references remain.
