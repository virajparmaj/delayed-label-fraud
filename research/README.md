# Research

**Phase 1.** Reproduce the published Sparkov LSTM delay result, then test whether a simple drift trigger can replace weekly logistic-regression retraining at 20 transaction reviews per day. [Phase 1 methodology](methodology.md#phase-1--baseline-replay-and-retraining-cadence)

**Phase 2.** Use the validated replay to test whether simulated investigator feedback improves mature fraud-dollar capture, including when reviews are delayed or imperfect. Compare ranking and retraining choices in separate experiments. [Phase 2 methodology](methodology.md#phase-2--policy-specific-investigator-feedback) · [Phase 2 build sequence](build-plan.md#phase-2--investigator-feedback-and-policy-comparisons)

- [Data](data.md) for the Sparkov download, field provenance, checks and upstream terms.
- [Literature](literature.md) for related work, reported results and the exact reproduction target.
- [Methodology](methodology.md) for the research question, replay, metrics and policy decision rule.
- [Build plan](build-plan.md) for the Phase 1 five-week milestone and the Phase 2 handoff.
- [Showcase](showcase.md) for the employer artifact, demo, decision memo and interview preparation.

**Evidence labels**

- **Reported result** means a paper, handbook or upstream benchmark produced the result.
- **Unverified claim** means a claim whose primary evidence or local applicability still needs checking.
- **Proposed experiment** and **assumption** mark design choices to test or document.
- **Measured in this repo** is reserved for a completed local run with recorded provenance. There are no local experiment results yet.
