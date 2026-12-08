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
