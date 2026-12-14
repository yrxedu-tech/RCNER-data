# Data dictionary

## Tables

| File | Data rows | Observational unit and use |
|---|---:|---|
| [cohorts.csv](cohorts.csv) | 180 | TSB-AD-M record IDs and evaluation groups. Blank source and fingerprint fields mark fallback records. |
| [offline_benchmark.csv](offline_benchmark.csv) | 70 | Four development sequences and their macro average. Means and sample SDs over five seeds, rounded as in Tables VII and S2–S5. CV is available for macro AP and VUS-PR. |
| [offline_paired_tests.csv](offline_paired_tests.csv) | 75 | Paired differences across seeds for selected competitors. Positive differences favor RCNER. |
| [offline_transfer.csv](offline_transfer.csv) | 280 | Per-seed rankings before and after reranking for the dual-branch detector and six transfer recipients. See Fig. 3 and Table IX. |
| [retention.csv](retention.csv) | 112 | Changes outside support. Counts pool five seeds. The risk and lost columns count originally selected anomalous rows and subsequent losses at each depth. |
| [ablation.csv](ablation.csv) | 85 | Five-seed comparisons of reranking, component ablations, temporal filters and PVBoost. Legacy and KeepShape rows are alternative controls. |
| [sensitivity.csv](sensitivity.csv) | 26 | Development grid. Values are JSON numbers or arrays. route_match counts unchanged routes among n sequence–seed pairs. |
| [heldout_sensitivity.csv](heldout_sensitivity.csv) | 8 | AP differences across 33 fingerprints for four parameter changes. Comparisons use the base and the default RCNER configuration. |
| [rcner_runs.csv](rcner_runs.csv) | 260 | Default retrospective RCNER route and metrics by seed for 52 eligible sequences. AP is the only seed-level metric retained for held-out sequences. |
| [heldout_records.csv](heldout_records.csv) | 144 | Five-seed means for the 48 eligible held-out IDs, including repeated content. |
| [heldout_fingerprints.csv](heldout_fingerprints.csv) | 99 | One row per distinct held-out fingerprint and method. The member_ids field joins repeated IDs with a vertical bar. See Fig. 6 and Table XI. |
| [heldout_tests.csv](heldout_tests.csv) | 30 | RCNER minus comparator within each cohort. Paired differences use the units indicated by n. The CATSv2 subset contains four traces from one simulator. |
| [online_point_ranking.csv](online_point_ranking.csv) | 80 | Frozen online point rankings for four methods on each development sequence and seed. |
| [online_thresholds.csv](online_thresholds.csv) | 20 | Final calibration block, threshold and route for RCNER at epsilon 0.010. |
| [online_alarms.csv](online_alarms.csv) | 400 | Four unfiltered methods and twelve filtering configurations, by scope and probe budget. See Fig. 7 and Tables XII–XIII. |
| [psm_event_duration.csv](psm_event_duration.csv) | 320 | PSM 115 by duration bucket and budget. Counts pool event–seed pairs. Event identifiers are unavailable, so individual event pairing cannot be reconstructed. |
| [audit_suffix.csv](audit_suffix.csv) | 120 | Replacement and truncation checks. Errors compare earlier scores and decisions_equal counts matching decisions at budget 0.010. |
| [audit_replay.csv](audit_replay.csv) | 60 | Streaming parity checks at aligned block boundaries. The cross-batch FP32 drift is a separate diagnostic. |
| [cpu_latency.csv](cpu_latency.csv) | 4 | CPU reranking given a base score. Each sequence has 192 timed rows at seed 20261104. Forward time is a separate GPU measurement. |
| [gpu_fitting.csv](gpu_fitting.csv) | 6 | GPU fitting and calibration times and memory for six methods, at reported precision. See Table VIII. |
| [cpu_fitting.csv](cpu_fitting.csv) | 4 | CPU carrier construction and transfer times. The 50-thread and legacy implementations also differ in pruning and vectorization. |
| [case_scores.csv](case_scores.csv) | 3,016 | Fig. 5 score traces at original row indices. Panels b and c overlap. Sensor values and original labels are excluded. |

## Identifiers and aggregation

- `sequence` is the three-digit TSB-AD-M identifier. `scope` can also be `Macro` for an equal-weight summary across the four development series. `seed` identifies a run. `fingerprint` is a content hash used to group duplicate sequences. `multiplicity` is the number of IDs represented by that group.
- For held-out comparisons, first average runs within each ID. Group identical content before giving each fingerprint one vote. Record-weighted and fingerprint-weighted means answer different questions. The two populations overlap and must be analyzed separately.
- Empty cells indicate an unrecorded or inapplicable measurement. A zero is an observed value. The experiment-level statistics are retained at source precision. The benchmark comparison and certain runtime summaries retain the precision printed in the study.
- `RCNER` is the final reranking configuration. `Dual-branch` is the base detector. `stage` separates unmodified and reranked scores. The route identifies the retrospective correction selected for the sequence. Path A damps supported scores. Path B can update eligible scores outside support using the same equipment configuration.

## Ranking and inference

- AP is average precision. AUROC is the area under the receiver operating characteristic curve. VUS_PR is the volume under the precision–recall surface, evaluated with a window parameter of 100 and 250 thresholds. Each metric is on a 0–1 scale.
- Top500 and Top1000 count labeled anomalous observations retrieved at the corresponding inspection depth. Counts can be fractional after averaging. Higher values are better for all five ranking metrics.
- `mean` and `sd` are the arithmetic mean and sample standard deviation, respectively. `cv_percent` is 100 times the SD divided by the mean. In paired tables the sample consists of differences. `positive`, `negative` and `tied` count their signs. `win_rate` is a fraction. `wilcoxon_p` is a two-sided signed-rank p-value. CI95 endpoints bound the bootstrap interval for the mean paired difference.
- Sensitivity parameters vary the candidate frequency threshold (tau_cov), match frequency threshold (tau_match), high coverage threshold (tau_dense), damping range (alpha), neighbor count and change lags. An empty array excludes lagged changes.

## Online alarms and audits

- `epsilon` is the target exceedance fraction on the normal calibration probe. It does not set a fixed alarm rate on the test record. An alarm episode is a contiguous run of positive flags. A hit requires an episode start within a labeled event.
- `FA1k` counts episodes starting on normal rows per 1,000 normal rows. `EventRecall` is the fraction of events hit. `EventF1` is twice the number of hit events divided by the sum of event and episode counts. `Utility` is EventRecall minus 0.01 times FA1k.
- `DurationRecall` weights events by length. `sustained` is recall for events longer than 200 rows. `bucket` gives event duration in rows. `events` and `hits` count event–seed pairs in the PSM table. Delay percentiles p50 and p90 are in rows from onset among detected events. Aggregate delay summaries should be interpreted with their hit counts.
- `Causal MA` denotes a trailing moving average with window W. Persistence requires k consecutive exceedances. `probe_usable` is the usable probe row count. `threshold` is the calibrated cutoff, with strict exceedance.
- In suffix checks, `cut_row` is the test boundary. `max_error` and `backbone_error` measure prefix score differences for RCNER and the base. Aligned replay tests compare fixed block boundaries. FP32 drift reports differences when batching changes.
- In case studies, `row_id` is the original zero-based time index. `base`, `after_routing`, `rcner` and `unguarded` are anomaly scores. Larger scores indicate stronger anomaly evidence. `supported` records whether the recent history meets the support criterion. `c1_floor` is the first percentile of calibration scores. Rank one is the highest score.
- Runtime columns use seconds, milliseconds (ms), rows per second and mebibytes (MiB) as indicated. In latency records `n` denotes timed observations. The reported host had 52 physical cores and two NVIDIA GeForce RTX 3090 GPUs.
