# Development notes

## Decisions

- **Placebo windows are as long as the test.** The 0.1.0 method predicted short blocks (about 12 days) and measured test-length lifts across block boundaries, so the errors it saw were for a shorter horizon than the real test. 0.1.2 predicts each test-length window from all earlier days. Power at a 5% lift went from 72% to 84% with no-effect flags still at 1%.
- **t distribution with few degrees of freedom.** Gaps persist for weeks, so a history holds only a handful of independent windows. The degrees of freedom count non-overlapping windows.
- **`analyze --json`** (0.1.1) prints the result for other tools, such as budget-optimizer's `--lift-tests`.

## Found in the 0.1.2 review, not fixed

- Calibration depends on the history length. Across 90 to 300 days of history the share of no-effect tests flagged ranged from 0% to 14%; at 180 days it was 11% with 89% interval coverage. In the simulator the regions have different yearly loadings and the test window lands where the yearly slope is steepest, so the real gap is larger than earlier windows show. Estimators that took the larger of the overall and recent spread, or the maximum placebo gap, were tried: the first helped only partly (worst row still 10%), the second was far too conservative. Neither was adopted.
- Only simulated data has been used.

## Process note

The check that exposed the 180-day problem was a grid over history lengths with 60 to 100 null runs each. The published validation table only covered one setup, which is why it looked fine.

## 2026-12-09: handoff verification and repeatable history checks

- The transferred 0.1.2 checkout passed its original 42 tests on macOS arm64 with
  Python 3.13.18, numpy 2.5.5, scipy 1.18.1 and pandas 3.1.2. The accompanying
  budget-optimizer checkout passed 43 tests.
- `scripts/validate.py` now accepts `--history-days` and an optional `--test-days`.
  It checks both no effect and a 5% lift at each requested history length, using
  the existing estimator and simulator. Default scenarios are unchanged. This
  makes the broader check repeatable before an estimator change is accepted.
- The new CLI integration tests compare grid output against experiments made with
  explicit calendar dates. Invalid experiment sizes are rejected before a table
  is printed. `--runs 0` previously reached a division by zero.
- A diagnostic ablation at 180 days, with a 28-day test and 100 no-effect runs
  (seeds 100000 through 100099), reduced flags from 13 to 3 when all regions had
  the same yearly loading. For each original panel, remove only the differential
  yearly term by multiplying each outcome by
  `exp(-0.10 * sin(2*pi*day/365.25) * (year_load[region] - 1))`. Recover
  `year_load` by replaying the simulator's level, trend, weekday and yearly RNG
  draws. All other factors, noise, region assignments and analysis stay the same.
  This supports differing seasonal loadings as a contributor in these simulated
  worlds. It is a diagnostic, not a fix or evidence of real-data calibration.
- No estimator or simulator change was made. The 180-day calibration problem
  remains open. The README's existing 200-run validation table was not replaced
  with the smaller diagnostic sample.

The no-effect sweep used `run_scenario(0.0, 0.04, history, 28, 100, 1)` for each
history below: 20 regions, the first 3 treated, start 2026-01-01, seeds 100000
through 100099. These are repeated checks on the existing seed family, not an
independent holdout. The 5% lift rows were not rerun in this diagnostic sweep.

| History days | Null runs flagged | Interval coverage |
| --- | --- | --- |
| 90 | 0/100 | 100% |
| 120 | 2/100 | 98% |
| 150 | 5/100 | 95% |
| 180 | 13/100 | 87% |
| 210 | 5/100 | 95% |
| 240 | 4/100 | 96% |
| 270 | 4/100 | 96% |
| 300 | 0/100 | 100% |

Sampling variation matters with 100 runs. The rates above describe these simulated
panels; they do not establish the exact false-positive rate at any history length.

## 2026-12-09: cross review fixes

The review reproduced invalid results from infinite outcomes, invalid confidence
levels and a zero test-period counterfactual. The analyzer now rejects those inputs,
normalizes calendar dates, verifies a balanced consecutive daily panel and rejects
duplicate treated regions. Inputs are copied rather than mutated. Date parsing is
performed once per unique input date for repeated simulation runs.

Placebo horizons can no longer be shortened silently when history is insufficient.
Design windows start late enough to support the requested test horizon. Simulator
settings are validated, including a nonzero injected effect whose cutoff falls
outside the generated dates. JSON includes the actual alpha and t degrees of freedom
for consumers such as budget-optimizer.

The new regressions were observed failing before implementation. The final suite
has 76 passing tests, and the companion project's independent reviewer checked date
handling, horizon boundaries and JSON metadata. The inference formula and simulator
for valid inputs were retained. The 180-day calibration limitation remains open.

An exploratory spatial-placebo comparison was not adopted. Its small run count and
additional exchangeability assumptions do not justify replacing the temporal method
or claiming the calibration problem is solved.

CI now scans complete Git history with the pinned, checksum-verified gitleaks 8.30.1
binary, including initial pushes with no meaningful prior commit in the event.

The complete 11-scenario validation was rerun with 200 experiments per row and
seed 1 on the final implementation. Every displayed table row matches the README,
including 11% false positives and 89% interval coverage for 180 days of history.
The seed-7 CLI example was refreshed from its actual output on this environment.
