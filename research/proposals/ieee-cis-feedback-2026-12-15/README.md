# Delayed-Label Fraud Detection Under a Review Budget

**Status: research design; no experiments run.** This project asks whether a fraud model can use analyst feedback to improve the next day's review queue when most transaction outcomes arrive weeks late and investigators can review only 100 transactions per day.

The proposed study uses the public IEEE-CIS/Vesta transaction data and a chronological, day-by-day replay. It compares a delayed-label-only learner with the same learner receiving simulated next-day review feedback. A held-out period tests precision at the fixed budget, fraud recall, and the dollar amount of fraud in the queue—not an unconstrained classification score alone.

The dataset contains historical binary labels, not observed label-arrival times. Delays, review outcomes, and avoided-loss assumptions are therefore simulations, not measurements of a production fraud system. The study can establish performance on this historical dataset under stated assumptions; it cannot establish live fraud prevention, actual money saved, or a causal effect in production.

## Start here

- [Methodology and sources](research/methodology.md): research questions, data access, replay, comparisons, evaluation, three-week gates, and linked references.
- **First action:** Obtain the labeled IEEE-CIS training transactions from [Kaggle](https://www.kaggle.com/competitions/ieee-fraud-detection/data), subject to its current account and competition terms. Audit the schema and relative timestamps before modeling. Do not commit the raw data or credentials.

**Measured in this repository:** none yet. All budgets, timing, thresholds, and gates are proposed choices to freeze before the final test.
