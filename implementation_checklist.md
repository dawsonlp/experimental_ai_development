# Implementation Checklist

**Status:** Awaiting approval before implementation begins
**Prereqs:** `technical_design.md`, `experiment_design.md`

---

## Phase 1: Test Suite

### 1.1 Shared Models
- [ ] Create `tests/__init__.py`
- [ ] Create `tests/shared_models.py` with all data models: `LineItem`, `Order`, `Promotion`, `TaxRule`, `ShippingRule`, `Adjustment`, `AuditEntry`, `PricingResult`, `StackingConfig`
- [ ] Verify all models are frozen dataclasses using `Decimal` for monetary values

### 1.2 Test Configuration
- [ ] Create `tests/conftest.py` with:
  - `price_calculator` fixture (imports from `test_adapter`)
  - `simple_order` fixture (single Electronics item, $100)
  - `multi_item_order` fixture (3 items: Electronics, Clothing, Food)
  - `large_order` fixture (100 line items for performance tests)
  - `percentage_promotion` fixture (10% off, precedence=10)
  - `fixed_promotion` fixture ($15 off, min $50, precedence=5)
  - `bogo_promotion` fixture (BOGO 50% on Electronics, precedence=8)
  - `standard_tax_rule` fixture (8%, round half-up)
  - `regional_tax_rules` fixture (multiple regions with different rates/rounding/exemptions)
  - `flat_shipping` fixture ($5.99 flat rate)
  - `free_shipping_threshold` fixture (free over $100)
  - `default_stacking_config` fixture (max 3)
  - `default_timestamp` fixture (2026-06-15 12:00:00)

### 1.3 Test Files
- [ ] Create `tests/test_v0_baseline.py` (~21 tests: core pricing, validation, output structure, precision, determinism)
- [ ] Create `tests/test_v1_bogo.py` (~6 tests: BOGO scenarios)
- [ ] Create `tests/test_v2_stacking.py` (~7 tests: stacking limits, precedence, double-dipping)
- [ ] Create `tests/test_v3_regional_tax.py` (~8 tests: regional rates, rounding modes, exemptions)
- [ ] Create `tests/test_v4_expiration.py` (~6 tests: temporal validity, invalidation)
- [ ] Create `tests/test_v5_audit.py` (~8 tests: audit completeness, replay consistency)
- [ ] Create `tests/test_v6_segments.py` (~8 tests: segment-specific behavior)
- [ ] Create `tests/test_v7_performance.py` (~3 tests: latency and throughput at 5× NFR)

### 1.4 Test Validation
- [ ] Verify all tests are importable (`python -m pytest tests/ --collect-only`)
- [ ] Verify tests fail gracefully when no `test_adapter` exists (ImportError, not crash)
- [ ] Verify no test imports anything from implementation code directly
- [ ] Verify all monetary assertions use `Decimal`, not `float`
- [ ] Count total tests and document in results

---

## Phase 2: Experiment Runner

### 2.1 Configuration
- [ ] Create `experiment/__init__.py`
- [ ] Create `experiment/config.py` with all constants: architectures, versions, models, caps, paths

### 2.2 Prompt Builder
- [ ] Create `experiment/prompt_builder.py` with:
  - `build_baseline_prompt(architecture)` — inlines requirements + architecture docs + test adapter contract
  - `build_change_prompt(architecture, version)` — inlines architecture docs + change description
  - `build_retry_prompt(test_output)` — failure output + fix instructions
- [ ] Verify prompts include the test adapter contract (function signature + shared_models import instruction)
- [ ] Verify change descriptions match technical_design.md §5 exactly

### 2.3 Metrics Collection
- [ ] Create `experiment/metrics.py` with:
  - `collect_code_metrics(working_dir)` — line counts, file counts via subprocess
  - `collect_diff_metrics(working_dir, from_tag, to_tag)` — git diff parsing
  - `parse_claude_output(raw_json)` — extract cost/tokens from Claude Code JSON
  - `parse_pytest_output(raw_output)` — extract pass/fail counts and test names
  - `detect_regressions(current_failures, previous_passes)` — set comparison
  - `save_trial_metrics(trial_result, results_dir)` — write JSON per schema
  - `save_iteration_log(iteration, claude_output, test_output, results_dir)` — raw data

### 2.4 Trial Execution
- [ ] Create `experiment/trial.py` with:
  - Working directory setup (create dirs, symlink tests/, git init)
  - `invoke_claude_code()` — subprocess call with model, prompt, max-turns, allowed-tools
  - `run_pytest(working_dir)` — subprocess call, capture output, parse results
  - Iteration loop with caps (iterations, wall-clock, cost)
  - Post-trial verification (test file integrity, adapter exists, git commit/tag)
  - `run_trial()` — full trial orchestration returning `TrialResult`

### 2.5 Main Runner
- [ ] Create `experiment/runner.py` with:
  - CLI argument parsing (--model, --arch, --version, --runs, --resume, --dry-run)
  - Sequential execution loop (model → version → architecture → run)
  - Resume logic (scan results dir for completed trials)
  - Dry-run mode (print prompts without invoking Claude Code)
  - Console logging of trial summaries

### 2.6 Runner Validation
- [ ] Verify `python -m experiment.runner --dry-run --model sonnet --arch monolithic --version v0` prints correct prompt
- [ ] Verify working directory setup creates correct structure with symlinks
- [ ] Verify git init/tag/commit flow works on a test directory
- [ ] Verify Claude Code invocation works with a trivial prompt (e.g., "echo hello")
- [ ] Verify pytest output parsing extracts correct pass/fail counts
- [ ] Verify cost parsing from Claude Code JSON output works
- [ ] Verify resume logic correctly identifies last completed trial

---

## Phase 3: Integration Validation

- [ ] Run a complete trial manually: `python -m experiment.runner --model claude-sonnet-4-20250514 --arch monolithic --version v0`
- [ ] Verify trial produces: session log, test output, diff, metrics JSON
- [ ] Verify metrics JSON matches schema from experiment_design.md §5.2
- [ ] Verify git tags exist: `pre-v0-run1`, `post-v0-run1`
- [ ] Verify test file integrity check catches modifications (test by modifying a test file and confirming it's flagged)

---

## Phase 4: Freeze and Tag

- [ ] Add `runs/` to `.gitignore`
- [ ] Commit all test and runner code
- [ ] Git tag: `experiment-ready`
- [ ] Document Claude Code version (`claude --version`)
- [ ] Document Python version (`python --version`)
- [ ] Document pytest version (`pytest --version`)

---

## Phase 5: Execute Experiments

### First Model (Sonnet)
- [ ] Run v0 baseline for all 6 architectures
- [ ] Verify all 6 produce passing v0 results
- [ ] Run v1 (BOGO) for all 6
- [ ] Run v2 (stacking) for all 6
- [ ] Run v3 (regional tax) for all 6
- [ ] Run v4 (expiration) for all 6
- [ ] Run v5 (audit) for all 6
- [ ] Run v6 (segments) for all 6
- [ ] Run v7 (performance) for all 6
- [ ] Review results, check for anomalies

### Second Model (Opus)
- [ ] Repeat v0–v7 for all 6 architectures

### Third Model (Haiku)
- [ ] Repeat v0–v7 for all 6 architectures

---

## Phase 6: Analysis

- [ ] Generate cost-by-architecture summary
- [ ] Generate cost-by-version summary
- [ ] Generate convergence rate analysis
- [ ] Generate regression analysis
- [ ] Generate model comparison
- [ ] Produce visualizations (cost curves, cumulative cost, iteration counts, code growth)
- [ ] Write experiment conclusions