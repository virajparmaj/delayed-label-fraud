# Literature and reproduction target


## First published baseline

**Reported result.** Reproduce Table 4 of Mašková and Šmídl’s *A Standardized Training and Evaluation Protocol for Sequential Fraud Detection* (ICAIF 2026). It uses one 64-unit LSTM and up to nine strictly earlier transactions of the same card per score. The chronological split has 1,481,915 train, 185,239 validation and 185,240 test transactions. Delayed positives whose reports arrive after the train cutoff carry provisional-negative labels in this experiment. Validation and test use the eventual labels. [Paper](https://doi.org/10.1145/3858063.3858860) · [Experiment protocol](https://github.com/masenka31/fraud-benchmark/blob/main/docs/experiments.md#sparkov-synthetic-label-delay)

| Training-label regime | Hidden training frauds out of 8,302 | Test AP across 10 CPU seeds, mean ± population SD |
| --- | ---: | ---: |
| No delay | 0 (0%) | 0.9772 ± 0.0065 |
| Default delay (nominal median 7 days) | 132 (1.6%) | 0.9621 ± 0.0164 |
| Slow delay (nominal median 15 days, fat tail) | 509 (6.1%) | 0.9376 ± 0.0260 |

Mean paired test AP changes were −0.0151 and −0.0396 AP units versus no delay. Each of the ten seeds lost AP under both delay treatments. The realised transaction-to-report medians reported in the table are 7.3 and 13.9 days. [Authors’ Table 4](https://github.com/masenka31/fraud-benchmark/blob/main/results/paper/sparkov_label_delay.md)

**Proposed reproduction.** After [data preparation](data.md#planned-acquisition), render the authors’ records first and save the table as the published reference. Then run the CPU experiment independently in a disposable benchmark checkout. Running all ten seeds is the full reproduction target. If only a subset fits the time budget, report its seed IDs and AP separately and keep the rendered ten-seed output labelled as the authors’ result. Upstream reruns can replace the committed records in that checkout. [Upstream regeneration and rerun commands](https://github.com/masenka31/fraud-benchmark/blob/main/docs/experiments.md#regenerating-and-rerunning-tables-3-and-4)

```bash
python -m pip install -e '.[lstm]'
python scripts/lstm_protocol.py --dataset sparkov --render-only
python scripts/lstm_protocol.py --dataset sparkov --device cpu
for seed in 5 6 7 8 9; do
  python scripts/lstm_protocol.py --dataset sparkov --device cpu --seeds "$seed" \
    --results-dir "results/paper/sparkov_lstm_delay/seed$seed"
done
python scripts/lstm_protocol.py --dataset sparkov --render-only
```

The LSTM checks the acquisition and synthetic label-delay path. The operational comparison has its own weekly logistic-regression baseline and a DollarCapture@K outcome. [Project methodology](methodology.md)

## Related results and how they inform the replay

| Work | Evidence and relevance |
| --- | --- |
| Dal Pozzolo et al., IJCNN 2015 | **Reported result.** On proprietary 2013 and 2014 credit-card streams, mean daily top-k transaction precision for a sliding-window model with separate feedback and delayed supervision was 0.697 versus 0.563 for pooled supervision in 2013 and 0.657 versus 0.559 in 2014. The protocol used a fixed verification delay and model-selected alerts. This motivates isolating review-generated labels if feedback is added. [Paper, Table II](https://dalpozz.github.io/static/pdf/IJCNN2015_final.pdf) |
| Dal Pozzolo et al., IEEE TNNLS 2017/2018 | **Reported result.** Over 75 million proprietary e-commerce transactions across three years, the study reported gains in alert precision from handling feedback and delayed supervision separately. The principal experiments used random forests, roughly a week of verification latency and up to 100 reviewed cards/day. The distinction between transaction and card review units informs the queue design. [Journal paper](https://dalpozz.github.io/static/pdf/TNNLS_2017.pdf) |
| Carcillo et al., *Streaming Active Learning Strategies for Real-Life Credit Card Fraud Detection* | **Reported study.** Compares review-query strategies for streaming card fraud, where investigators can contact only a small number of cardholders daily. It describes the trade-off between reviewing high-risk cases and exploring elsewhere. This motivates a policy-specific feedback ledger in Phase 2. [Authors’ preprint](https://arxiv.org/abs/1804.07481) |
| *Fraud Detection Handbook* | **Reported example.** A seven-day simulated example after removing transactions on known compromised cards gives mean transaction Precision@100 of 0.291, roughly 29 fraudulent transactions selected per day. Its card example reports mean Card Precision@100 of about 0.33 under the cited setup. Use the chapter for daily queue metrics. [Handbook chapter](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_4_PerformanceMetrics/TopKBased.html) |
| Mašková and Šmídl, ICAIF 2026, IBM CCF experiment | **Reported result.** On the authors’ IBM CCF experiment, the 1:1-downsampled and full-training XGBoost models had test ROC-AUC of 0.9973 and 0.9979, with AP of 0.672 and 0.808 respectively. This illustrates why AP is worth tracking under severe class imbalance. [Authors’ experiment notes](https://github.com/masenka31/fraud-benchmark/blob/main/docs/experiments.md) |
| Latheesh and Sharma, ICAIF 2026, *The Alert-Feedback Trap* | **Unverified numerical claims.** The conference programme confirms the paper. For the Elliptic Bitcoin graph, a secondary summary attributes an illicit-class F1 change from 0.91 to 0.03 in one regime change and 113/169 versus 93/169 illicit cases caught with a frozen versus alert-only-adaptive detector in another comparison. Check the paper before quoting the numbers. Its relevance is selection bias when learning from a policy’s own queue. [ICAIF programme](https://icaif2026.org/accepted-papers/) · [Paper DOI](https://doi.org/10.1145/3858063.3858681) |
| Shen, Hong and Xu, KDD 2026 | **Unverified numerical claims.** The publication record confirms work on graph fraud under both label delay and concept drift. A secondary summary attributes roughly +3.4 AUC points, +3.5 F1 points and 1,449 newly identified fraud accounts to public-graph and bank-deployment experiments. Check the paper for the comparators and units before quoting these figures. The study establishes direct prior work on combining delay and drift. [DBLP record](https://dblp.uni-trier.de/rec/conf/kdd/ShenHX26.html) |
| Sethi et al., *PRODEM*, ECML PKDD 2025 | **Reported study.** Evaluates a meta-model for early detection of degradation on two proprietary payment-network fraud datasets with delayed ground truth. It motivates monitoring during the label lag. Springer records first online publication on September 29, 2025. [Author preprint](https://ecmlpkdd-storage.s3.eu-central-1.amazonaws.com/preprints/2025/ads/preprint_ecml_pkdd_2025_ads_315.pdf) · [Publisher record](https://link.springer.com/chapter/10.1007/978-3-032-06118-8_16) |

**Measured in this repo.** No reproduction or replay result has been recorded.
