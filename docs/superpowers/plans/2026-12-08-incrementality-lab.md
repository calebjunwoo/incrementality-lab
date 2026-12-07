# incrementality-lab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Python library and CLI that designs and analyzes geo experiments with a synthetic control, and proves it is right on simulated data with a known effect.

**Architecture:** Four small modules (`simulate`, `synth`, `analyze`, `design`) over a long-format pandas panel, a thin `cli`, and a `validate` script that reruns many simulations and writes the numbers the README quotes.

**Tech Stack:** Python 3.11+, numpy, scipy, pandas, pytest, ruff.

**Spec:** `docs/superpowers/specs/2026-12-08-incrementality-lab-design.md`

## Global Constraints

- Runtime dependencies only numpy, scipy, pandas. No network calls.
- Panel format: columns `date` (ISO), `region` (str), `outcome` (float). Treated regions are passed as a list, the start date as `"YYYY-MM-DD"`.
- Commits authored by Caleb Junwoo Park `<calebjunwoo.park@gmail.com>`, no co-author trailers.
- README numbers come from `scripts/validate.py` output only. Public examples are synthetic and say so.
- Repository is not published or pushed without separate approval.

## Review Focus

- Unbalanced panel (a region missing some dates): raise `ValueError` naming the region, never silently fill.
- Fewer than 3 control regions, or no treated regions, or all regions treated: raise `ValueError` with the counts.
- Test start with fewer than 28 pre-period days: raise `ValueError`.
- A constant or all-zero control series: weights still sum to 1 and nothing is NaN.
- Duplicate `(date, region)` rows or NaN outcomes: raise `ValueError`.

---

### Task 1: Project scaffold and `simulate_panel`

**Files:**
- Create: `pyproject.toml`, `src/incrementality_lab/__init__.py`, `src/incrementality_lab/simulate.py`, `tests/test_simulate.py`, `LICENSE`, `.gitignore`

**Interfaces:**
- Produces: `simulate_panel(n_regions: int, n_days: int, start: str, treated: list[str] | None, lift: float, test_start: str | None, seed: int) -> pd.DataFrame` with columns `date, region, outcome`. Regions are named `r00, r01, ...`. Outcome is a baseline times `(1 + lift)` for treated regions on days at or after `test_start`.

- [ ] **Step 1:** Write `tests/test_simulate.py`: `test_shape_and_columns` (rows == n_regions*n_days), `test_deterministic_for_seed`, `test_lift_applied_only_to_treated_after_start` (with `noise` zero via a private `_noise` argument or very low noise, mean ratio treated/untreated after start is about 1+lift), `test_zero_lift_means_no_shift`.
- [ ] **Step 2:** Run `pytest tests/test_simulate.py -v`, expect FAIL (module missing).
- [ ] **Step 3:** Implement `simulate_panel`: per-region level (lognormal), shared trend and weekday and yearly seasonality, a shared daily shock, region noise, all multiplicative on a positive baseline; apply lift multiplicatively. Add `pyproject.toml` (package `incrementality_lab`, requires-python >=3.11, deps, `[project.scripts] incrementality = incrementality_lab.cli:main`), MIT `LICENSE`, `.gitignore`.
- [ ] **Step 4:** Run tests, expect PASS.
- [ ] **Step 5:** Commit `feat: simulate geo panels with a known lift`.

### Task 2: Synthetic control weights

**Files:**
- Create: `src/incrementality_lab/synth.py`, `tests/test_synth.py`

**Interfaces:**
- Produces: `fit_weights(treated_pre: np.ndarray, controls_pre: np.ndarray) -> np.ndarray` where `treated_pre` has shape `(T,)` and `controls_pre` shape `(T, K)`; returns shape `(K,)`, nonnegative, sum 1.
- Produces: `validate_panel(panel: pd.DataFrame, treated: list[str], test_start: str) -> None` raising `ValueError` for every Review Focus case above.

- [ ] **Step 1:** Tests: `test_weights_nonnegative_and_sum_to_one`, `test_recovers_exact_mixture` (treated = 0.7*c0 + 0.3*c1 gives weights near [0.7, 0.3, 0...]), `test_constant_controls_no_nan`, and one test per `validate_panel` error (unbalanced, <3 controls, no treated, all treated, <28 pre days, duplicates, NaN).
- [ ] **Step 2:** Run, expect FAIL.
- [ ] **Step 3:** Implement `fit_weights` with `scipy.optimize.minimize` (SLSQP, bounds [0,1], equality constraint sum=1, start uniform); standardize columns by the treated scale; fall back to uniform weights when the solver fails. Implement `validate_panel`.
- [ ] **Step 4:** Run, expect PASS.
- [ ] **Step 5:** Commit `feat: constrained synthetic control weights and input checks`.

### Task 3: `analyze_test`

**Files:**
- Create: `src/incrementality_lab/analyze.py`, `tests/test_analyze.py`

**Interfaces:**
- Consumes: `fit_weights`, `validate_panel`.
- Produces: `Result` dataclass with `lift` (relative, treated total vs synthetic over the test window), `ci_low`, `ci_high`, `p_value`, `did_lift`, `weights` (dict region to weight), `pre_fit_error` (relative RMSE). `analyze_test(panel: pd.DataFrame, treated: list[str], test_start: str, alpha: float = 0.05, n_boot: int = 500, seed: int = 0) -> Result`.

- [ ] **Step 1:** Tests on simulated panels: `test_recovers_known_lift` (lift 0.10 recovered within 0.03, 20 regions, 120 pre-days, 28 test days), `test_zero_lift_not_significant_usually` (p > 0.05 on a fixed seed), `test_ci_contains_truth_on_fixed_seed`, `test_did_reported`, `test_pre_fit_error_small`.
- [ ] **Step 2:** Run, expect FAIL.
- [ ] **Step 3:** Implement: aggregate treated regions to one series, fit weights on the pre-period, compute the daily gap in the test window and the relative lift. P-value by placebo in space: for each control region, refit on the other controls and compute its relative lift, then the share of placebo `|lift|` at least as large as the real one (with +1 smoothing). Interval by moving-block bootstrap of pre-period residuals (block length 7) added to the test-window counterfactual. DiD: mean pre/post change of treated minus mean change of the control average.
- [ ] **Step 4:** Run, expect PASS.
- [ ] **Step 5:** Commit `feat: analyze geo tests with placebo p-value and bootstrap interval`.

### Task 4: `design_test`

**Files:**
- Create: `src/incrementality_lab/design.py`, `tests/test_design.py`

**Interfaces:**
- Consumes: `analyze_test`.
- Produces: `suggest_treated(history: pd.DataFrame, n_treated: int) -> list[str]` (greedy: regions whose pooled series is best tracked by the rest) and `power_curve(history: pd.DataFrame, treated: list[str], test_days: int, lifts: list[float], n_sims: int = 100, alpha: float = 0.05, seed: int = 0) -> pd.DataFrame` with columns `lift, power`. Each sim shifts the last `test_days` of the history for treated regions by `1+lift` and runs `analyze_test`.

- [ ] **Step 1:** Tests: `test_power_rises_with_lift` (power at 0.15 > power at 0.02), `test_zero_lift_power_near_alpha` (below 0.15 with 100 sims), `test_suggest_treated_returns_requested_count_and_valid_regions`, `test_short_history_raises`.
- [ ] **Step 2:** Run, expect FAIL.
- [ ] **Step 3:** Implement both functions; keep `n_sims` small in tests for speed.
- [ ] **Step 4:** Run, expect PASS.
- [ ] **Step 5:** Commit `feat: choose treatment regions and estimate power by simulation`.

### Task 5: CLI

**Files:**
- Create: `src/incrementality_lab/cli.py`, `tests/test_cli.py`

**Interfaces:**
- Consumes: all of the above. Produces `main(argv: list[str] | None = None) -> int` with subcommands `simulate --out FILE ...`, `design --csv FILE --n-treated N --test-days D`, `analyze --csv FILE --treated r01,r02 --start YYYY-MM-DD`; prints plain-text tables, exits 2 with a one-line message on `ValueError`.

- [ ] **Step 1:** Tests with `capsys`: simulate writes a CSV that `analyze` reads, `analyze` output contains `lift` and `p-value`, a bad input exits 2 without a traceback.
- [ ] **Step 2:** Run, expect FAIL.
- [ ] **Step 3:** Implement with `argparse`.
- [ ] **Step 4:** Run, expect PASS.
- [ ] **Step 5:** Commit `feat: command line interface`.

### Task 6: Validation script, README, CI

**Files:**
- Create: `scripts/validate.py`, `tests/test_validate_smoke.py`, `README.md`, `CHANGELOG.md`, `.github/workflows/ci.yml`

**Interfaces:**
- Produces: `scripts/validate.py --runs N --seed S` printing a markdown table (scenario, bias, interval coverage, false-positive rate) for scenarios: lift 0, 0.05, 0.10 and 0.20, plus one with noisy history. A smoke test runs it with `--runs 5`.

- [ ] **Step 1:** Write the smoke test, expect FAIL.
- [ ] **Step 2:** Implement `scripts/validate.py`; run `python scripts/validate.py --runs 200 --seed 1`.
- [ ] **Step 3:** Write `README.md` quoting the real output, with a "What this does not show" section (synthetic data only, 10+ regions needed, spillover biases toward zero). Add CHANGELOG and CI (pytest and ruff on Python 3.11 to 3.13, gitleaks).
- [ ] **Step 4:** Run `pytest`, `ruff check .`; expect all green. If coverage or the false-positive rate misses the targets in the spec, fix the method before writing the README.
- [ ] **Step 5:** Commit `docs: validation results, README and CI`.
