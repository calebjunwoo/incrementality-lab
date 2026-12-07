# incrementality-lab: design

Date: 2026-12-08. Status: waiting for approval.

## Why this exists

Clients ask whether an ad campaign really caused sales or only ran next to them. A geo experiment answers that: turn ads on in some regions, leave similar regions alone, compare. The statistics are easy to get wrong, and most people either trust the platform's own report or skip the test.

This project is a small Python library and command line tool that designs and reads geo experiments. The point is that it can show it is right: every result is checked against synthetic data where the true effect is known.

It also serves the GitHub goal. A reader should see someone who writes and tests real statistical code, not a report generator.

## Goals

1. `simulate`: generate a daily panel of regions with trend, weekday and yearly seasonality, shocks shared across regions, noise, and an optional injected lift in chosen regions. The injected lift is the ground truth.
2. `design`: given a history, pick treatment and control regions and say how likely a test is to detect a given lift (power by simulation), so a test is not started that cannot answer the question.
3. `analyze`: estimate the lift from an experiment with a synthetic control, report a confidence interval and a p-value, and show a plain difference-in-differences number next to it for comparison.
4. `validate`: a script that runs many simulated experiments and reports bias, interval coverage and the false-positive rate. The README quotes numbers produced by this script, not typed by hand.

## Non-goals

- No connection to Google Ads or Meta. Input is a CSV.
- No marketing mix modelling. That is the next project.
- No web interface, no dashboards.
- No claim about real client results. Public examples use synthetic data and say so.

## Anti-goals (a failure even if the code runs)

- A confidence interval that covers the truth much less often than it says.
- A "significant" result on data with no effect more often than the chosen level allows.
- README numbers that were not produced by the shipped script.

## Approaches considered

| Approach | Trade-off |
| --- | --- |
| A. Wrap an existing package (CausalImpact, GeoLift) | Fast, but little of the work is mine, and the R-based ones add a second language. |
| B. Write a small synthetic-control and power engine from scratch on numpy and scipy | More work, but every step is readable and testable, and it fits Python-only use. |
| C. Only a power calculator | Too small to show anything beyond what growth-metrics-kit already does. |

Choice: B. This is my call, made because the goal is code that can be read and checked. It can be changed before building.

## How it works

**Input.** A CSV with columns `date`, `region`, `outcome` (for example sales), plus for `analyze` a `treated` flag per region and a `start_date` for the test.

**Synthetic control.** For the treated regions, find nonnegative weights over control regions that sum to 1 and make the weighted controls track the treated total as closely as possible in the pre-period. The effect in each test day is treated minus weighted controls. Weights are found with `scipy.optimize` (constrained least squares).

**Uncertainty.** Two methods, both reported:
- Placebo in space: pretend each control region was the treated one, compute its fake effect, and compare the real effect with that spread. This gives a p-value without a normality assumption.
- Block bootstrap of pre-period errors for the interval, because daily errors are correlated and a plain bootstrap would be too narrow.

**Design.** Match regions by pre-period fit, then simulate: add a candidate lift to the treatment regions' history, run `analyze`, repeat, and report the share of runs that detect it. Output is a small table of lift versus power for the chosen test length.

**Honest limits written into the README.** Needs enough regions (about 10 or more) and a stable history. Spillover between regions biases the result toward zero. Results from the platform lift tools are a different thing and are not compared here.

## Interfaces

Library: `simulate_panel(...)`, `design_test(...)`, `analyze_test(...)` returning small dataclasses. CLI: `incrementality simulate | design | analyze | validate`. Exact signatures are decided in the plan.

## Verification

- Unit tests for each piece, written first.
- Property checks: weights are nonnegative and sum to 1; a test with zero injected lift does not flag more than the chosen level over many runs; an injected lift is recovered within a stated tolerance.
- `validate` output committed with the seed, so anyone can rerun it and get the same numbers.
- CI on Python 3.11 to 3.13, lint, secret scan.

## Constraints

- Python 3.11 or newer. Runtime dependencies: numpy, scipy, pandas. Plotting is optional.
- Commits authored by Caleb Junwoo Park, no co-author trailers.
- Public repository `calebjunwoo/incrementality-lab`, MIT licence. Creating and publishing it waits for explicit approval.

## What is left to the builder

File layout, exact function signatures, tolerance values for the tests, and which matching metric to use in `design`.

## Order of work after this project

1. incrementality-lab (this document).
2. budget-optimizer: response curves and budget split, same validation idea.
3. ad-change-gate: approval and audit layer for account changes.

Each gets its own design document and approval before building.
