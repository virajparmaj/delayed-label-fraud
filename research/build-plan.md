# Build plan

## Phase 1 — Baseline replay and retraining cadence

**Proposed work.** The five-week milestone is a reproducible Sparkov replay and a policy memo showing whether the drift trigger preserves capture with fewer refits. The existing repository contains research notes. The downstream code, recordings and figures are planned deliverables.

### First three tasks, in order

1. **Acquire Sparkov and reproduce the reference table.** Confirm the Kaggle licence and credentials, pin the benchmark commit, prepare `sparkov` and `sparkov_slow`, and verify the two adapters contain the same source transactions. Generate the feature file, render the authors’ Table 4 and start a fresh CPU reproduction. Record which seeds ran and compare the outputs with the published AP. [Acquisition commands](data.md#planned-acquisition) · [Reproduction commands](literature.md#first-published-baseline)
2. **Build the point-in-time transaction and label ledger.** Use DuckDB tables or views for transactions, available label events, reviews, scores, model fits and daily metrics. Generate explicit negative confirmations and separate the benchmark’s default and slow report clocks. Verify split boundaries, future-row invariance and that a delayed positive is still pending after the negative maturity horizon when its report has yet to arrive. [Replay and availability rules](methodology.md#replay-and-label-availability)
3. **Run the weekly operational baseline end to end.** Score with one logistic model, apply a reproducible top-20 transaction queue per day and refit weekly from available labels. Reconcile one day by hand and then produce a validation scorecard for both delay regimes. Keep the reference code path and the shared initial fit reproducible before introducing the trigger. [Metrics and checks](methodology.md#evaluation-and-decision-rule)

### Five-week milestone

| Week | Exit criterion |
| --- | --- |
| 1 | Save the dataset manifest, both dataset cards, the authors’ reference table and independently generated reproduction records as they finish. A render of committed records counts as a reference check. A seed rerun counts as independently measured evidence for that seed. |
| 2 | Complete the transaction and label ledger and the weekly baseline. Save a run configuration, a tested daily scorecard and the totals used to compute DollarCapture@20. |
| 3 | Add the single drift trigger. Freeze its threshold on validation and register the Phase 2 comparisons and selection rules before opening the operational holdout. Run both Phase 1 policies on both held-out delay regimes and save comparable score and refit histories. |
| 4 | Compute paired intervals, inspect capture losses or alert timing and check K = 5 and 50 if the core result is ready. Write the decision against the predeclared margin and update target. |
| 5 | Package a reproducible run, results report and short replay demo for an employer. Someone with their own Sparkov copy should be able to regenerate the aggregate scorecard from the documented input and configuration. |

Week six is contingency for CPU reproduction, data access or validation. Defer secondary models, feedback, external datasets, recovery modelling, dashboards and cloud infrastructure until the first replay and memo are ready. [Employer deliverable](showcase.md)

### Open decisions and checks

- **Access.** Confirm the upstream Sparkov licence and signed-in download. Decide whether to keep IEEE-CIS out of the project or review and accept its terms for a later private robustness check. Sparkov alone covers the five-week milestone. [Data terms](data.md#secondary-datasets)
- **Reproduction budget.** The upstream LSTM CPU runtime on the local machine is unverified. Aim for ten seeds, document any subset, and progress with the event ledger while the LSTM runs. Keep the authors’ table and any local rerun outputs labelled by origin. [Reproduction protocol](literature.md#first-published-baseline)
- **Pilot assumptions.** Freeze the 60-day synthetic negative confirmation, K = 20, the 180-day lookback and the decision margins before held-out evaluation. Record label coverage and realised refits so differences can be explained. [Decision rule](methodology.md#evaluation-and-decision-rule)

## Phase 2 — Investigator feedback and policy comparisons

**Entry milestone.** The Phase 1 weekly replay is reproducible under both Sparkov delay clocks. Its point-in-time checks and daily queue ledger pass. Phase 2 acceptance does not depend on the Phase 1 trigger beating weekly retraining. [Phase 2 methodology](methodology.md#phase-2--policy-specific-investigator-feedback)

1. **Add the policy-specific label ledger.** Emit simulated adjudication times separately from review selection, positive reports and negative confirmations. Check that an arm cannot consume another arm’s feedback, a late positive stays pending past `H`, and an eventual background result replaces a conflicting reviewer label in future fits.
2. **Run the primary supervision comparison.** Reuse weekly logistic regression and compare matured-only, provisional-negative and feedback-plus-matured at K = 20. Run both benchmark clocks, then test slower and imperfect adjudication on `sparkov_slow` and the alternative negative horizon. Save the common-cohort capture differences, paired intervals, eligibility counts by label channel and the share of fraud reports later than `H`.
3. **Extend the experiment one decision at a time.** Use validation-selected supervision to compare queue ranking by probability versus expected fraud value, then compare weekly versus triggered retraining with supervision and ranking fixed. Save each comparison separately. The primary Phase 2 milestone is a reproducible supervision scorecard and a memo on when investigator feedback helps. Ranking and retraining results can follow once their inputs are ready.
