# analysis — scripts and aggregates behind the paper

Everything needed to rebuild the paper's tables from booth-level aggregates, and the scripts that
produced those aggregates from the extracted rows. No elector-level data is in this folder.

| File | What it is |
|---|---|
| `data/gbn_stats.json` | Booth-level aggregates for the three constituencies of Gautam Buddh Nagar (cards, electors, additions, deletions, age and sex profile, household sizes, duplicate identity numbers within and across constituencies). Every table and figure in the paper reads this file. |
| `data/gbn_stats.october_builds.json` | The same aggregates from an earlier build of the pipeline, kept for the before/after comparison. |
| `runs/*.summary.json` | Run summaries: pages, timings and flag counts per constituency and per part. |
| `gbn_stats_build.cjs` | Computes `data/gbn_stats.json` from the extracted rows (needs a MongoDB holding them: set `MONGO_URI`, `MONGO_DB`). |
| `stamp_scan.py`, `stamp_join.cjs` | Independent pixel scan for the DELETED stamp on every card page, and the join of its output to the rows. |
| `bench_truth.py`, `score_surya.py` | Builds truth files for the 300-card test set and scores the Surya baseline against them. |
| `translit_split.py` | Splits the transliteration evaluation set into names seen and unseen in the seed corpus. |
| `epic_series_repair.cjs`, `epic_series_repair.json` | Measures identity numbers whose series prefix was misread. |
| `under18.cjs`, `deleted_stats.cjs` and their `.json` outputs | Spot checks on implausible ages and on cards printed as deleted. |
| `human_check.html`, `human_check_build.mjs`, `human_check_apply.mjs` | Entry form and helpers for a person to check the test cards blind. |
| `bench/` | Throughput measurements. |
| `surya_baseline.json` | Surya's scores on the test set. |

The scripts that read rows need the extracted data, which contains personal data and is not
distributed. The aggregates and result files can be used without it.
