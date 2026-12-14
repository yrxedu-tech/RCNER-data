# Experimental Data for Regime-Conditioned Normal-Evidence Reranking for Multivariate Time-Series Anomaly Detection

**Ruixin Yang, Zhangchun Tang, Xunbo Li, and Mingming Yan**  
University of Electronic Science and Technology of China · Version 1.0.0 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Derived experimental results for Regime-Conditioned Normal-Evidence Reranking (RCNER) on TSB-AD-M. The dataset includes five-seed offline rankings, ablations, sensitivity analyses, cross-detector transfer, held-out comparisons for 48 eligible records and 33 distinct fingerprints, frozen online alarm metrics, event-duration summaries, timing measurements and causal replay checks. The source time series and point labels are available from the benchmark providers and are excluded from this release.

## Where to start

| Research question | Data | Check |
|---|---|---|
| How does RCNER rank observations? | [Offline benchmark](offline_benchmark.csv) and [runs](rcner_runs.csv) | The mean of the four sequence APs, averaged across five seeds, is 0.5943. |
| How often does reranking help on unseen records? | [Distinct fingerprints](heldout_fingerprints.csv) and [paired statistics](heldout_tests.csv) | Subtract dual-branch AP from RCNER AP within each fingerprint. The difference is positive in 25 of 33 groups. |
| How does the alarm budget affect sustained events? | [Alarm outcomes](online_alarms.csv) and [PSM event durations](psm_event_duration.csv) | At epsilon 0.002, the four-sequence means for RCNER are 3.50 false alarms per 1,000 normal rows and 82.4% sustained recall. |
| Do future observations change earlier decisions? | [Suffix tests](audit_suffix.csv) | All 30,720 paired decisions in the 120 checks agreed at epsilon 0.010. |

## Evaluation design

The 180 official TSB-AD-M sequence IDs split into four development sequences (GHL 050, PSM 115, SWaT 172 and Exathlon 174), 48 eligible held-out sequences and 128 fallback sequences. These groups are disjoint. Fallback records retain the base scores. The 48 eligible held-out records contain 33 unique content fingerprints. The four CATSv2 sequences 138, 141, 142 and 143 come from one simulator. The seed identifiers are 20261104 through 20261108.

Offline ranks use the original row labels without point adjustment. Each retrieved row takes one inspection slot. The online study replays records in chronological order using precomputed reference banks, routing decisions and thresholds. Its results describe replay on the development sequences. Timing results are specific to the test host.

## File guide

Read the [data dictionary](DATA_DICTIONARY.md) for units, aggregations, missing values and row counts. The 22 CSV files are UTF-8 with comma separators and a header row. Import sequence IDs as strings to preserve leading zeros. The [SHA-256 manifest](SHA256SUMS.txt) covers the release files other than itself.

## Provenance and reuse

The tables come from the final RCNER evaluation and its verified reporting snapshot. Files contain only derived data and documentation. The release supports reanalysis of reported outcomes. It omits trained models, training code, raw signals, point labels and complete per-time-step predictions.

- Q. Liu and J. Paparrizos, [The Elephant in the Room: Towards a Reliable Time-Series Anomaly Detection Benchmark](https://doi.org/10.52202/079017-3437), NeurIPS 2024. See the [official TSB-AD data and license information](https://github.com/thedatumorg/TSB-AD/blob/main/Datasets/README.md).
- P. Fleith, [Controlled Anomalies Time Series (CATS) Dataset, version 2](https://doi.org/10.5281/zenodo.8338435), Zenodo, 2023.

Cite the dataset using [CITATION.cff](CITATION.cff). Please also cite the original benchmark and the applicable data providers when using their datasets.
