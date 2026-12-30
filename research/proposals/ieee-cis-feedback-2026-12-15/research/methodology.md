# Methodology and study design

**Proposed research question.** With a fixed daily investigator capacity and delayed fraud labels, does incorporating fast analyst feedback improve the next review queue relative to waiting for routine labels?

**Practical decision.** Decide whether an offline queueing prototype is worth further validation with real review outcomes and actual reporting timestamps. This is a study of transaction-level review ranking, not a deployed block/approve policy. The design follows realistic verification-latency and feedback work [1–5] and capacity-aware evaluation [9]. Stripe, Adyen, PayPal and Feedzai describe the operational context; their product claims are not evidence of performance for this dataset [14–21].

## Default specification

| Input | Proposed definition |
| --- | --- |
| Dataset | IEEE-CIS/Vesta labeled training transactions only; real historical e-commerce records, with masked features and outcomes [11–13]. |
| Clock | `TransactionDT` seconds from an unspecified origin; relative day `floor((TransactionDT - minimum TransactionDT) / 86400)`. These are artificial 24-hour bins, not known local calendar dates. |
| Splits | First 60% of complete relative days for warm-up/development; next 20% for validation; final 20% sealed for one test. Compute boundaries from day count, not labels. |
| Review | Up to **100 transactions per relative day**, chosen at the end of the day by descending score. Ties break by ascending `TransactionID`; no carryover. Use all available transactions if fewer than 100. |
| Labels | All labels are withheld for 30 days unless reviewed; a reviewed transaction's recorded label is revealed at the start of the following day. Both mechanisms are simulated. |
| Refit | Weekly at the start of relative days 0, 7, 14, …, after revealing labels due that morning; fit on all eligible past transactions. No updates from a label after its first reveal. |
| Primary outcome | Mean daily precision@100 for the feedback learner minus its delayed-only counterpart on the same held-out days. |

Use contiguous complete relative days: exclude the first and last observed bins if their coverage is partial, retaining the full raw clock for maturity calculations. Publish exact boundaries and excluded counts after the audit. If inspection reveals gaps, keep empty days in the clock but exclude them from average precision; all models face the same calendar. Primary K=100 is a planning assumption, not an estimate of Vesta staffing. Report per-day volume and the share reviewed; run K=50 and K=200 as secondary capacity sensitivities, each with its own replay and feedback history.

## Data, access and scope

**Choice.** IEEE-CIS gives real transaction outcomes, a relative timeline, USD amounts and enough labeled observations to make a chronological queue study practical [11–13]. Download `train_transaction.csv` from the no-fee Kaggle competition, after signing in and accepting its current rules; access and reuse conditions must be checked at download time. The separately published competition test labels are not available, so they are not part of this study. Record the file version, download date, hash, schema, row count, duplicate `TransactionID` count, amount coverage, fraud prevalence and counts by day. Never commit raw data, competition files, credentials, or row-level customer identifiers. Access itself has not been tested here. The IEEE DataPort copy has a subscription gate, so do not mistake that mirror for the free path [12].

**Alternatives.** Sparkov exposes clear card IDs and two years of synthetic transactions, but its generator can make classes unrealistically separable. Mašková and Šmídl's ICAIF 2026 paper specifically warns that Sparkov's clean boundaries can inflate precision–recall performance relative to production; the companion benchmark also documents simulated delays [8, 10]. PaySim is synthetic mobile-money activity rather than card-not-present transactions. The ULB card data cover only about two days, too short for a meaningful multiweek replay. IEEE-CIS trades Sparkov's interpretability for real transaction provenance, but its masking, historical sample selection, unknown label construction, limited time span, and unknown deployment population still constrain external validity [8, 11–13].

**Feature availability gate.** Start with `TransactionAmt`, `ProductCD`, `card4`, `card6`, `addr1`, `addr2`, and `P_emaildomain`, treating the latter six as categorical, if present. These are transaction-table fields described by the dataset [11–13]; their precise point-in-time semantics and historical preprocessing are not independently verifiable. Treat request-time availability as an assumption and document missingness. Exclude labels, `TransactionID` as a predictor, raw `TransactionDT` as a predictor, all opaque `V`, `C`, `D` and `M` engineered columns, identity-table fields and all label-derived or cross-transaction aggregates from the primary study. The ID is used only to deduplicate and break ties. If any field fails the availability audit, drop it in every model and record the change before test. Unknown categories map to an unseen bucket. Fit imputation, category encoding, scaling, feature selection and any other transformation **only** on currently eligible training rows at each refit; no full-data statistics, resampling before splitting, or synthetic oversampling [6, 7].

## Research questions

1. **Primary:** At 100 reviews/day and a 30-day routine delay, does adding next-day review labels improve mean daily precision@100 over the same learner trained only on routine labels?
2. **Secondary:** How sensitive is that paired difference to 7- and 60-day routine delays and to the 50/200-review capacity settings, under separate full replays?
3. **Secondary:** How do precision, total fraud recall within budget, and fraud transaction amount surfaced compare with a simple amount-ranked queue and a uniformly random queue?

The primary question concerns the combined effect of more timely, selectively reviewed labels and the resulting changing feedback loop. It does **not** isolate freshness from selection bias. A separate-classifier ensemble, propensity weighting, exploration allocation, delayed-label distribution fitting and amount-weighted ranking are future extensions, not prerequisites for this three-week study [1, 4, 5].

## Chronological replay and label visibility

Treat each recorded label as a fixed offline outcome in a sealed evaluator; the learner cannot read it until its simulated reveal. The data do not include actual reporting dates or ground-truth investigator decisions. A 30-day delay for *both* classes is a deliberately simple maturity proxy, not a claim that all real legitimate transactions are verified after 30 days or that chargebacks have a fixed distribution. It assumes complete, correct routine outcomes after maturity and perfect next-day review; these optimistic assumptions are essential limitations [1–5, 8, 10].

The delay counts relative-day boundaries, not exact elapsed 24-hour intervals from each transaction. For relative day `d`, run each policy independently:

1. At day start, reveal routine labels for transactions from day `d - L`, with L=30 for the primary scenario. In the feedback arm also reveal labels of that arm's transactions reviewed on day `d - 1`. A transaction appears in the learner's training set once, at its earliest reveal. The delayed-only arm receives its reviewed items only at day `transaction_day + L`.
2. If `d` is a weekly refit day, train or refit using only transactions strictly before day `d` whose eligible labels have been revealed by day start. Otherwise keep the previous model. Record training cutoff, eligible count, label source and model version. No current-day or future labels enter preprocessing or training.
3. Score that day's transactions using the day-start model and permitted transaction features. At end of day, form the top-100 queue, breaking ties by ID; log score, rank, transaction day, selection, and future scheduled reveal. A transaction is reviewed at most once. The queue assumes end-of-day batching and next-day feedback; it is not a subsecond authorization system.
4. Store predictions and queues without looking at the day's outcomes. Only the offline evaluator later joins the original recorded outcomes to all test transactions to calculate retrospective metrics. Assume every recorded test label is observable for this retrospective calculation, including the final days; this is a benchmark oracle, not a claim of real-time maturity. No evaluator label or metric flows back to training or selection.

Initialize the first model at the first weekly refit with at least L relative-day boundaries of prior data and both classes visible, for that scenario's L. Before that point, use the deterministic amount queue; exclude warm-up days from validation and test outcomes. If a sensitivity scenario cannot initialize before validation, mark that scenario infeasible rather than borrowing a model from a different delay. If a refit has only one visible class or otherwise fails, retain the previous valid model, log the failure and do not substitute a model chosen using future outcomes. Validation and test continue the same replay clock: allowed historical data and matured labels flow across boundaries, but unseen labels do not. At test start do not reveal all validation labels: only labels whose simulated reveal times have passed are eligible. Fix the protocol and model selection using validation, then regenerate the frozen policy's replay through test; a previously recorded test outcome may train a later model only when its own simulated reveal occurs. This is prequential evaluation, not a static model frozen forever [5].

## Baselines and comparisons

- **Random queue:** choose up to K transactions uniformly without replacement within each day using seed 42; use seeds 43–46 for a variability sensitivity. This is the same daily capacity, not a fraud model.
- **Amount queue:** rank by descending `TransactionAmt`; tie-break by ID. This simple operational comparator makes the dollar trade-off visible, not a claim that amount alone is a good fraud signal.
- **Delayed-only learner:** regularized logistic regression with the same allowed fields, no class reweighting and all currently visible routine labels; imputation, one-hot encoding, unknown-category handling and numerical scaling are fit only on that refit's eligible rows. Rank predicted fraud score.
- **Feedback learner:** the identical model, hyperparameters, features, refit schedule and routine labels, plus the same arm's early review feedback, deduplicated on first reveal. Each learner ranks and receives feedback from its **own** queue. This is an intentionally simple pooled-feedback baseline, not a reproduction of Dal Pozzolo's two-classifier ensemble [1].

Use fixed regularization C=1 as the starting specification; on validation only, compare C in {0.1, 1, 10}, selecting the feedback learner's mean precision@100 and applying the selected C to both arms. Freeze the selected value, preprocessing, split boundaries, budget and all sensitivity scenarios before opening test metrics. Random and amount policies need no training. Do not compare models after allocating them different K or changing the evaluation cohort. A separate immediate-label learner is a clearly labeled hindsight upper-bound diagnostic only, if time permits; never present it as deployable.

## Measures and decision rule

For day `d`, let `A_d` be its selected transactions, `F_d` all recorded fraud transactions, and `amount_i` the recorded USD amount. Use the full original evaluation cohort and its recorded labels only in the retrospective evaluator.

- **Daily precision@K:** `|A_d ∩ F_d| / |A_d|`. The primary metric is its unweighted mean over nonempty test days. A quiet day with no fraud contributes zero; a day with fewer than K transactions uses the number actually reviewed.
- **Recall within budget:** pooled `sum_d |A_d ∩ F_d| / sum_d |F_d|`, with numerator and denominator reported. Daily recall is undefined when a day has no fraud; do not silently treat it as zero.
- **Fraud amount surfaced:** `sum(amount_i for i in A_d ∩ F_d)` in USD, plus the fraction of total recorded fraudulent amount surfaced. Missing or invalid amounts are reported; if present, exclude them from both dollar numerator and denominator and report coverage. Transaction amount is a **loss-exposure proxy**, not observed loss, prevented loss or profit. Even though reviews are simulated as perfect labels, prevention before settlement and any intervention effect are not observed; do not call this money saved.
- **Workload and harm:** reviewed count, nonfraud reviews and share reviewed by day, fraud prevalence, total daily volume, and average precision over all scored test rows as a secondary ranking diagnostic. Review is not the same as a decline; false-positive reviews measure burden, not lost approvals.

Report both arms' levels and their paired difference on the same test days, plus a paired 95% moving-block bootstrap interval for the difference: resample contiguous 7-day blocks of daily results jointly across policies, 2,000 replicates, seed 42, recompute the mean; handle the final short block consistently and disclose the number of test days and frauds. This quantifies sampling variation in the observed period conditional on the replay and is not a guarantee under drift or a production causal confidence interval. Show weekly results and first/second halves of the held-out period as predeclared descriptive slices. Present all sensitivity results, including losses and wide intervals; do not select the best sensitivity after seeing test.

| Decision | Proposed rule after the single test |
| --- | --- |
| Continue to a real-data validation | Primary paired precision difference is positive, the paired interval excludes zero, budget and leakage audits pass, and the gain is not confined to one predeclared test half. Require real label-arrival and review data before deployment. |
| Inconclusive | Interval includes zero, test fraud count is too low for a useful interval, or results are concentrated in one half. Preserve the result and specify the needed data. |
| Do not advance this prototype | Difference is nonpositive, or material timing/feature leakage cannot be repaired without redesign. A null result is informative; no performance threshold is guaranteed. |

This decision rule is a project gate, not proof of a business case. Secondary delay and capacity scenarios are descriptive, not separately confirmed discoveries. IEEE-CIS outcomes and amounts are observational; historical selection, label error, delayed chargeback processes and human review errors cannot be recovered from the public file.

## Three-week build plan and gates

| Week | Work and deliverable | Gate before proceeding |
| --- | --- | --- |
| 1 | Download and audit data; write manifest, schema/field provenance, relative-day distribution, split boundaries and exclusions. Implement replay and deterministic hand-worked timing checks on a small fabricated local fixture. | Access terms checked; train file has the required fields, unique IDs, valid relative clock and adequate class coverage. Prove day `d` cannot see a label due after day start, review returns on `d+1`, and each transaction enters training once. If blocked, report the access or data failure rather than silently swapping datasets. |
| 2 | Implement random/amount queues and both logistic learners; run development and validation, verify K and tie rules daily, pick C, and freeze protocol. | A 30-day-old label appears exactly when scheduled; test-day labels do not enter early; train-only preprocessing and equal cohorts pass. Validate delay and K scenarios separately. Record configuration and freeze before test. |
| 3 | Replay the frozen policies through the sealed test; produce one compact results table, daily/weekly charts, uncertainty, sensitivity table, limitations and reproduction instructions without raw data. | All checks pass; report negative or inconclusive results as such. Preserve a complete run manifest, metrics, seeds and version information. Do not claim production savings. |

The small fixture is a unit-test input, not evidence about actual fraud. Scope is one dataset, one model family and a fixed review queue; if the schedule slips, prioritize timing tests and the primary comparison over additional models.

## Sources

The list contains 21 sources: academic research, evaluation guidance, dataset documentation and industry context. The 2015 and 2017 Dal Pozzolo papers were read as full accessible PDFs; where publisher access was restricted, the relevant indexed abstracts or public source descriptions informed the plan rather than an unverified full-text claim. Product sources describe their own systems and are not independent performance evaluations.

1. Dal Pozzolo et al. (2015), [Credit Card Fraud Detection and Concept-Drift Adaptation with Delayed Supervised Information](https://dalpozz.github.io/static/pdf/IJCNN2015_final.pdf) — feedback versus delayed supervision.
2. Dal Pozzolo et al. (2017), [Credit Card Fraud Detection: A Realistic Modeling and a Novel Learning Strategy](https://dalpozz.github.io/static/pdf/TNNLS_2017.pdf) — verification latency and operational evaluation.
3. [SCARFF: A Scalable Framework for Streaming Credit Card Fraud Detection with Spark](https://doi.org/10.1016/j.inffus.2017.09.005) — separate feedback and delayed classifiers; abstract.
4. [Streaming Active Learning Strategies for Real-Life Credit Card Fraud Detection](https://doi.org/10.1007/s41060-018-0116-z) — selective review and exploration/exploitation; abstract.
5. Castellani et al., [Stream-based Active Learning with Verification Latency in Non-stationary Environments](https://arxiv.org/html/2204.06822v2) — delayed feedback and test-then-train evaluation.
6. Hayat and Magnier, [Data Leakage and Deceptive Performance](https://arxiv.org/html/2506.02703) — leakage and misleading metrics.
7. Kabane, [Impact of Sampling Techniques and Data Leakage on XGBoost Performance](https://arxiv.org/html/2412.07437) — pre-split resampling leakage.
8. Mašková and Šmídl (ICAIF 2026), [A Standardized Training and Evaluation Protocol for Sequential Fraud Detection](https://doi.org/10.1145/3858063.3858860) — benchmark design and Sparkov warning; indexed description, publisher full text inaccessible during this design.
9. Fraud Detection Handbook, [Precision top-k metrics](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_4_PerformanceMetrics/TopKBased.html) — daily capacity-based precision.
10. Mašková and Šmídl, [fraud-benchmark](https://github.com/masenka31/fraud-benchmark) — dataset caveats and simulated reporting times; companion repository.
11. Kaggle, [IEEE-CIS Fraud Detection data](https://www.kaggle.com/competitions/ieee-fraud-detection/data) — primary download; account and current terms apply.
12. IEEE DataPort, [IEEE-CIS Fraud Detection](https://ieee-dataport.org/documents/ieee-cis-fraud-detection) — schema description and subscription-gated mirror.
13. Empulse, [IEEE-CIS dataset description](https://empulse.readthedocs.io/en/stable/guide/datasets/ieee_fraud_detection.html) — labeled sample and feature context.
14. Stripe engineering, [How we built it: Stripe Radar](https://stripe.dev/blog/how-we-built-it-stripe-radar) — speed, model evolution and false-positive trade-offs.
15. Stripe, [Radar technical guide](https://stripe.com/guides/primer-on-machine-learning-for-fraud-protection) — fraud disputes and classification trade-offs.
16. Stripe, [Improve fraud management with Radar and Stripe data](https://stripe.com/guides/improve-fraud-management-with-radar-and-stripe-data) — investigation and manual review workflow.
17. Adyen, [Case management](https://docs.adyen.com/risk-management/case-management) — operational manual review before capture.
18. Adyen, [Data quality and risk field reference](https://docs.adyen.com/risk-management/configure-your-risk-profile/risk-field-reference) — request-time inputs and missingness.
19. Adyen, [Custom rules](https://docs.adyen.com/risk-management/configure-your-risk-profile/custom-rules) — distinct allow, block and review actions.
20. PayPal, [Fraud and risk management solutions](https://developer.paypal.com/community/blog/paypal-fraud-risk-management-solutions/) — review/approve/block context.
21. Feedzai, [What Is Fraud Detection for Machine Learning?](https://www.feedzai.com/blog/what-is-fraud-detection-for-machine-learning/) — changing fraud patterns and adaptive models.
