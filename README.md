# FlagDebt Sweep — Feature Flag Lifecycle Cleanup Review

> Reviews a codebase's feature flags, finds stale and orphaned flags, and produces a prioritised cleanup plan.

## The problem

Feature flags accumulate. A flag added for a launch is never removed, a flag for an experiment outlives the experiment, and a flag nobody remembers guards code nobody dares to touch. Over time the codebase fills with dead branches, tests cover combinations that can never happen, and every change carries the risk of toggling something nobody owns.

## Who it is for

- Engineering teams with a growing feature-flag inventory
- Tech leads and staff engineers planning a cleanup or a release-hardening pass
- Teams preparing to migrate flag systems or simplify a service before a refactor

## What you get

This repository is the public companion to the Agensi skill **FlagDebt Sweep — Feature Flag Lifecycle Cleanup Review** ($29). The skill itself runs as a guided workflow on Agensi; this repo contains the documentation and a worked example so you can see exactly what the output looks like before you use it.

| Deliverable | Format |
|---|---|
| Flag inventory review | Categorised flag list: active, stale, orphaned, unknown owner |
| Cleanup plan | Prioritised removal order with risk notes per flag |
| Worked example output | Markdown example in `examples/` |

The skill reviews flags and produces a plan; it does not delete flags or change code itself. Removal decisions stay with the team that owns each flag.

## Worked sample output

> **Example only** — the extract below is an illustrative example, not a real codebase, a real customer, or a result achieved for any organisation.

```text
Flags reviewed: 42
- Active (in use, owned): 18
- Stale (not toggled in 90+ days): 14
- Orphaned (no code reference found): 7
- Unknown owner: 3

Top cleanup candidates
1. checkout_v2_rollout — 100% rollout for 6 months, code path is
   the only path. Remove flag and dead branch. Risk: Low.
2. new_search_experiment — experiment ended, flag still evaluated
   on every search. Remove flag, keep winning variant. Risk: Low.
3. legacy_billing_flow — referenced only in archived tests.
   Confirm with billing owner before removal. Risk: Medium.
```

The full worked example is in [`examples/sample-output.md`](examples/sample-output.md).

## How to use it

1. Open the skill on Agensi: <https://agensi.io/skills/flagdebt-sweep-feature-flag-lifecycle-cleanup-review> — **$29**
2. Provide your flag inventory (export from your flag system) and, where possible, code references for each flag.
3. Work through the categorised review and the prioritised cleanup plan.
4. Remove flags in the suggested order, starting with the low-risk candidates.

## Project structure

```text
flagdebt-sweep-feature-flag-lifecycle-cleanup-review/
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md
```

## Links

- GitHub: <https://github.com/VIKRAM-1318>
- LinkedIn: <https://www.linkedin.com/in/vikram1318>
- Agensi creator page: <https://www.agensi.io/creators/agensi-io-creators-vikram-r>

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Vikram R.
