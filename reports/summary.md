# Flaky test report

**Runs analysed:** 334 (332 on main, 2 from pull requests) · **Tests tracked:** 63 · **Flaky:** 25 (🔴 18 critical, 🟠 2 high, 🟡 1 medium, ⚪ 4 low) · **Consistently failing:** 2 · **Fixed flakes:** 0

## This run

main (merge of #1) · commit `117bb77` · Bump the flaky test detector to v0.2.0 (#1)

| Test | Verdict | Severity | Message |
| --- | --- | --- | --- |
| `tests.test_events.test_replies_in_request_order [PST]` | 🔁 flaky: failed, then passed on retry | 🔴 critical | AssertionError: assert ['us', 'eu', 'ap', 'sa'] == ['eu', 'us', 'ap', 'sa']      At index 0 diff: 'us' != 'eu'      Full |
| `tests.test_reports.test_report_date_early_morning [PST]` | ❌ failure: no evidence of flakiness, likely a real failure |  | AssertionError: assert '2026-02-28' == '2026-03-01'      - 2026-03-01   + 2026-02-28 |
| `tests.test_settings.test_default_currency [PST]` | 🔁 flaky: failed, then passed on retry | 🔴 critical | AssertionError: assert 'EUR' == 'USD'      - USD   + EUR |
| `tests.test_stats.test_mean_of_high_readings [PST]` | ⚠️ known flaky: failed on code where it has also passed | 🔴 critical | ZeroDivisionError: division by zero |

## Flaky tests

A test is flaky when it passed and failed on identical code (same test, conftest, dependency manifests and executed source files). *Flaky code since* is the first run on the code state that turned out flaky. The commit before it is the most likely place the flake started.

| Severity | Test | Fail rate | Flips | Broke main | First flaky failure | Flaky code since | Last failure |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 🔴 critical | `tests.test_stats.test_mean_of_high_readings [UTC]` | 83% (252/304) | 92 | 138 | `fa08883` main 2026-10-22 | `fa08883` main 2026-10-22 (oldest run in history) | `117bb77` main (merge of #1) 2026-12-20 |
| 🔴 critical | `tests.test_stats.test_mean_of_high_readings [PST]` | 81% (240/298) | 88 | 132 | `fa08883` main 2026-10-22 | `fa08883` main 2026-10-22 (oldest run in history) | `117bb77` main (merge of #1) 2026-12-20 |
| 🔴 critical | `tests.test_service.test_call_right_after_start [PST]` | 34% (76/221) | 106 | 56 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-19 |
| 🔴 critical | `tests.test_quotes.test_fetch_quote [UTC]` | 33% (72/215) | 90 | 49 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2f7ecd8` PR #1 2026-12-20 |
| 🔴 critical | `tests.test_bank.test_concurrent_deposits_are_not_lost [UTC]` | 31% (67/215) | 84 | 50 | `2fc446b` main 2026-10-22 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-19 |
| 🔴 critical | `tests.test_quotes.test_fetch_quote [PST]` | 31% (68/219) | 93 | 53 | `fa08883` main 2026-10-22 | `fa08883` main 2026-10-22 (oldest run in history) | `2f7ecd8` PR #1 2026-12-20 |
| 🔴 critical | `tests.test_settings.test_default_currency [PST]` | 31% (74/239) | 147 | 73 | `fa08883` main 2026-10-22 | `fa08883` main 2026-10-22 (oldest run in history) | `117bb77` main (merge of #1) 2026-12-20 |
| 🔴 critical | `tests.test_settings.test_default_currency [UTC]` | 30% (70/235) | 140 | 69 | `2fc446b` main (schedule) 2026-10-24 | `fa08883` main 2026-10-22 (oldest run in history) | `117bb77` main (merge of #1) 2026-12-20 |
| 🔴 critical | `tests.test_service.test_call_right_after_start [UTC]` | 28% (58/206) | 73 | 41 | `fa08883` main 2026-10-22 | `fa08883` main 2026-10-22 (oldest run in history) | `117bb77` main (merge of #1) 2026-12-20 |
| 🔴 critical | `tests.test_bank.test_concurrent_deposits_are_not_lost [PST]` | 27% (55/204) | 68 | 38 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2f7ecd8` PR #1 2026-12-20 |
| 🔴 critical | `tests.test_events.test_replies_in_request_order [UTC]` | 21% (42/197) | 62 | 32 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-19 |
| 🔴 critical | `tests.test_storage.test_write_and_read_back [PST]` | 18% (34/193) | 54 | 28 | `2fc446b` main (schedule) 2026-10-29 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-18 |
| 🔴 critical | `tests.test_events.test_replies_in_request_order [PST]` | 17% (33/192) | 52 | 27 | `2fc446b` main (schedule) 2026-10-24 | `fa08883` main 2026-10-22 (oldest run in history) | `117bb77` main (merge of #1) 2026-12-20 |
| 🔴 critical | `tests.test_cluster.test_map_across_nodes [PST]` | 12% (23/184) | 38 | 19 | `2fc446b` main (schedule) 2026-10-25 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-18 |
| 🔴 critical | `tests.test_storage.test_write_and_read_back [UTC]` | 12% (22/187) | 44 | 21 | `2fc446b` main (schedule) 2026-10-24 | `fa08883` main 2026-10-22 (oldest run in history) | `2f7ecd8` PR #1 2026-12-20 |
| 🔴 critical | `tests.test_cluster.test_map_across_nodes [UTC]` | 10% (19/183) | 36 | 18 | `2fc446b` main (schedule) 2026-10-24 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-20 |
| 🔴 critical | `tests.test_ids.test_ids_are_unique [PST]` | 4% (7/171) | 12 | 6 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-17 |
| 🔴 critical | `tests.test_ids.test_ids_are_unique [UTC]` | 4% (7/172) | 14 | 7 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-20 |
| 🟠 high (dormant) | `tests.test_timing.test_batch_within_latency_budget [PST]` | 8% (15/180) | 30 | 15 | `2fc446b` main (schedule) 2026-10-23 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-13 |
| 🟠 high (dormant) | `tests.test_timing.test_batch_within_latency_budget [UTC]` | 7% (13/176) | 22 | 11 | `2fc446b` main (schedule) 2026-10-25 | `fa08883` main 2026-10-22 (oldest run in history) | `2fc446b` main (schedule) 2026-12-11 |
| 🟡 medium (dormant) | `tests.test_settings.test_default_currency` | 33% (2/6) | 3 | 2 | `937d939` main 2026-10-22 | `937d939` main 2026-10-22 (oldest run in history) | `f1831d1` main (schedule) 2026-10-22 |
| ⚪ low (dormant) | `tests.test_bank.test_concurrent_deposits_are_not_lost` | 20% (1/5) | 2 | 1 | `2a9f247` main 2026-10-22 | `937d939` main 2026-10-22 (oldest run in history) | `2a9f247` main 2026-10-22 |
| ⚪ low (dormant) | `tests.test_cluster.test_map_across_nodes` | 20% (1/5) | 2 | 1 | `f1831d1` main (schedule) 2026-10-22 | `937d939` main 2026-10-22 (oldest run in history) | `f1831d1` main (schedule) 2026-10-22 |
| ⚪ low (dormant) | `tests.test_service.test_call_right_after_start` | 20% (1/5) | 1 | 1 | `937d939` main 2026-10-22 | `937d939` main 2026-10-22 (oldest run in history) | `937d939` main 2026-10-22 |
| ⚪ low (dormant) | `tests.test_storage.test_write_and_read_back` | 20% (1/5) | 1 | 1 | `937d939` main 2026-10-22 | `937d939` main 2026-10-22 (oldest run in history) | `937d939` main 2026-10-22 |

## Consistently failing tests

These fail on their current code and have never passed on it: likely real breakages, not flakes.

| Test | Failing since | Failures |
| --- | --- | --- |
| `tests.test_reports.test_report_date_early_morning [PST]` | `fa08883` main 2026-10-22 | 330 |
| `tests.test_stats.test_mean_of_high_readings` | `937d939` main 2026-10-22 | 8 |

## Trends

```mermaid
xychart-beta
    title "First-attempt pass rate (%), last 30 runs"
    x-axis "Run" [305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 317, 318, 319, 320, 321, 322, 323, 324, 325, 326, 327, 328, 329, 330, 331, 332, 333, 334]
    y-axis "Pass rate" 0 --> 100
    line [95.45, 95.45, 90.91, 77.27, 81.82, 81.82, 81.82, 90.91, 77.27, 100.0, 90.91, 72.73, 86.36, 81.82, 86.36, 90.91, 95.45, 81.82, 81.82, 86.36, 95.45, 90.91, 90.91, 90.91, 90.91, 77.27, 81.82, 77.27, 86.36, 81.82]
```

```mermaid
xychart-beta
    title "Flaky failures per run, last 30 runs"
    x-axis "Run" [305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 317, 318, 319, 320, 321, 322, 323, 324, 325, 326, 327, 328, 329, 330, 331, 332, 333, 334]
    y-axis "Flaky failures" 0 --> 5
    bar [1, 0, 2, 4, 3, 4, 3, 2, 4, 0, 2, 5, 2, 4, 2, 2, 1, 3, 3, 3, 0, 2, 2, 1, 1, 5, 4, 4, 3, 3]
```

```mermaid
xychart-beta
    title "Line coverage (%), last 30 runs"
    x-axis "Run" [305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 317, 318, 319, 320, 321, 322, 323, 324, 325, 326, 327, 328, 329, 330, 331, 332, 333, 334]
    y-axis "Coverage" 0 --> 100
    line [89.68, 89.68, 88.97, 88.97, 90.04, 90.75, 88.61, 88.97, 86.12, 89.68, 89.68, 88.61, 88.97, 89.68, 88.97, 90.04, 90.04, 89.32, 86.83, 89.32, 90.04, 90.04, 89.68, 89.68, 89.68, 91.1, 88.61, 89.32, 86.83, 89.68]
```

<details><summary>Run key</summary>

| Run | Commit | Where | Date |
| --- | --- | --- | --- |
| 305 | `2fc446b` | main (schedule) | 2026-12-17 |
| 306 | `2fc446b` | main (schedule) | 2026-12-17 |
| 307 | `2fc446b` | main (schedule) | 2026-12-17 |
| 308 | `2fc446b` | main (schedule) | 2026-12-17 |
| 309 | `2fc446b` | main (schedule) | 2026-12-18 |
| 310 | `2fc446b` | main (schedule) | 2026-12-18 |
| 311 | `2fc446b` | main (schedule) | 2026-12-18 |
| 312 | `2fc446b` | main (schedule) | 2026-12-18 |
| 313 | `2fc446b` | main (schedule) | 2026-12-18 |
| 314 | `2fc446b` | main (schedule) | 2026-12-18 |
| 315 | `2fc446b` | main (schedule) | 2026-12-18 |
| 316 | `2fc446b` | main (schedule) | 2026-12-18 |
| 317 | `2fc446b` | main (schedule) | 2026-12-19 |
| 318 | `2fc446b` | main (schedule) | 2026-12-19 |
| 319 | `2fc446b` | main (schedule) | 2026-12-19 |
| 320 | `2fc446b` | main (schedule) | 2026-12-19 |
| 321 | `2fc446b` | main (schedule) | 2026-12-19 |
| 322 | `2fc446b` | main (schedule) | 2026-12-19 |
| 323 | `2fc446b` | main (schedule) | 2026-12-19 |
| 324 | `2fc446b` | main (schedule) | 2026-12-19 |
| 325 | `2fc446b` | main (schedule) | 2026-12-19 |
| 326 | `2fc446b` | main (schedule) | 2026-12-19 |
| 327 | `2fc446b` | main (schedule) | 2026-12-20 |
| 328 | `2fc446b` | main (schedule) | 2026-12-20 |
| 329 | `2fc446b` | main (schedule) | 2026-12-20 |
| 330 | `2fc446b` | main (schedule) | 2026-12-20 |
| 331 | `2f7ecd8` | PR #1 | 2026-12-20 |
| 332 | `2f7ecd8` | PR #1 | 2026-12-20 |
| 333 | `117bb77` | main (merge of #1) | 2026-12-20 |
| 334 | `117bb77` | main (merge of #1) | 2026-12-20 |

</details>

## Coverage

**Total:** 89.68% of 281 statements (+2.85 vs main at `117bb77`)

### Files no test executes

- `lab/node.py`

### Files below 80% coverage

| File | Coverage | Missing lines |
| --- | --- | --- |
| `lab/node.py` | 0.0% | 3, 5-7, 9, 12-18, 21-22 |

## Graph data

- `runs.csv`: one row per run: pass rate, failures, flaky failures, coverage, diff coverage
- `runs.json`: same as runs.csv, as JSON
- `test_outcomes.csv`: every test attempt in every run (long format, for heatmaps)
- `flaky_tests.json`: flaky and failing tests with stats, onset and per-run timeline
- `coverage_files.csv`: per-file coverage for the latest run with coverage
- `coverage_gaps.json`: files below threshold, never-executed files, uncovered changed lines
