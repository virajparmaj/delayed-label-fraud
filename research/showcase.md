# Employer artifact and interview preparation

## Portfolio deliverable

**Planned artifact.** A reproducible chronological replay with a two-page decision memo and a three-minute walkthrough. Include the pinned data manifest, run command and configuration, point-in-time checks, published-versus-local reproduction table, and the paired replay scorecard. Chart the capture difference with its 95% interval for each delay alongside counts of refits and reviews. Include one day’s illustrative timeline so a reader can trace a score, queue entry, report arrival and next model version. Use aggregate results and illustrative transactions for the public artifact.

### Decision memo outline

1. State the capacity, the decision between weekly and triggered retraining, and the use of synthetic transaction and label clocks.
2. Show the two policies under both delay regimes. Include captured amount, DollarCapture@20, paired capture difference with interval, total reviews and refits. Put AP and the published LSTM replication in a separate diagnostics section.
3. State the conditions under which you would switch, keep weekly retraining or collect more evidence. Describe one period that explains the outcome and the remaining uncertainty. [Decision criteria](methodology.md#evaluation-and-decision-rule)

### Three-minute walkthrough

1. Play a single simulated day. Show which features existed when the model scored a transaction and how the top 20 fill the review queue.
2. Advance the replay. Mark the queue event, a delayed fraud report, and a model update as separate events. The main experiment uses background adjudication for training. An illustrative review feedback example can show how a future policy would gain a label earlier.
3. End on the same-days policy comparison and state the decision supported by the interval and refit counts. A labelled confusion case or missed trigger gives the audience a concrete explanation.

### Phase 2 walkthrough and scorecard

Follow one transaction from its stored event-time score to review and simulated adjudication. Show when that label becomes available to the reviewing policy, and when the shared background label arrives or confirms an unreviewed case. Include an example that stays pending past the negative confirmation horizon. Show three views in the scorecard: label coverage, feature or score drift, and performance on a common mature cohort. Pair the weekly matured-only versus feedback comparison with its interval and the noisy, delayed-adjudication sensitivity result. Label the source-clock, reviewer and maturity assumptions next to the figures. [Phase 2 methodology](methodology.md#phase-2--policy-specific-investigator-feedback)

## Interview concepts

- **Point-in-time correctness and delayed supervision.** Explain authorisation time, report time, simulated review time, fit cutoff and separate final evaluation truth. Walk through a case that stays pending after 60 days and why joining the eventual label early would change the experiment.
- **Fixed-capacity ranking and imbalanced metrics.** Explain what a top-20 transaction queue can act on, how Precision@K, count recall, AP and DollarCapture@K answer different questions, and how card-level deduplication would change the review unit. Discuss why calibrated probabilities matter for `p(fraud) × amount` if expected-dollar ranking is added. [Handbook top-k example](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_4_PerformanceMetrics/TopKBased.html)
- **Selective feedback.** Review labels are conditioned on the model’s alerts. Two policies can receive different labels from the same stream. An extension with feedback needs independent review and training states plus the same mature truth for evaluation. [Dal Pozzolo et al.](https://dalpozz.github.io/static/pdf/IJCNN2015_final.pdf)
- **Drift and retraining.** Explain the amount-distribution trigger and cooldown. Input distributions can move without a capture loss, and fraud behaviour can change while monitored inputs appear stable. Discuss how matured performance checks complement a label-free trigger. [PRODEM author preprint](https://ecmlpkdd-storage.s3.eu-central-1.amazonaws.com/preprints/2025/ads/preprint_ecml_pkdd_2025_ads_315.pdf)
- **Uncertainty and practical value.** Explain paired day blocks, the one-percentage-point capture margin, and what a wide interval allows. Distinguish captured fraud amount, scenario recoveries, and review effort or cost. [Replay metrics and thresholds](methodology.md#evaluation-and-decision-rule)
- **Reproduction and scope.** Explain why the published LSTM checks label delay with AP and why the local logistic regression is enough to compare training schedules. Identify the synthetic parts of Sparkov and the limits on applying the result to production. [Published baseline](literature.md#first-published-baseline) · [Provenance](data.md#field-provenance)

**Measured in this repo.** Fill the portfolio scorecard once the experiments run. Any demonstration values used before then should be labelled illustrative.
