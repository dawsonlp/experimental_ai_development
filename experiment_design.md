# Experiment Design: Cost-to-Test-Pass Measurement

**Document Type:** Technical Design
**Version:** 1.0

---

## 1. Experiment Structure

### 1.1 Dimensions

The experiment measures cost across three independent variables:

| Variable | Values |
|----------|--------|
| **Architecture** | monolithic, pipeline, strategy, rule_table, hexagonal_strict, hexagonal_pragmatic |
| **Model** | claude-sonnet-4-20250514, claude-opus-4-20250514 (extensible to others) |
| **Version** | v0 (baseline), v1–v7 (change sequence) |

Each combination of (architecture × model × version) is a single **trial**. A trial produces a measurable cost and a pass/fail outcome.

### 1.2 Trial Sequence

For a given (architecture, model) pair:

```
v0: Build baseline from requirements + architecture.md + coding_rules.md
v1: Add BOGO 50% promotion type
v2: Add promotion stacking rules
v3: Add regional tax logic
v4: Add coupon expiration
v5: Add audit log
v6: Add customer segments
v7: Add performance constraint
```

Each version starts from the code produced by the previous version. Versions are cumulative and not independent.

### 1.3 Isolation

Each (architecture, model) pair gets its own working directory. Trials within a pair are sequential. Trials across pairs are independent and may run in parallel.

---

## 2. Metrics

### 2.1 Primary Metrics (Per Trial)

| Metric | Source | Description |
|--------|--------|-------------|
| **API cost (USD)** | Claude Code CLI output | Dollar cost of all API calls for this trial |
| **Total tokens (input)** | Claude Code CLI output | Total input tokens consumed |
| **Total tokens (output)** | Claude Code CLI output | Total output tokens consumed |
| **Iterations to pass** | Experiment runner | Number of Claude Code invocations before all tests pass |
| **Wall-clock time** | Experiment runner | Elapsed time from trial start to all tests passing |
| **Final test result** | pytest exit code | Pass (all tests green) or fail (cap reached) |

### 2.2 Code Metrics (Per Trial, Post-Completion)

| Metric | Source | Description |
|--------|--------|-------------|
| **Lines of code (src)** | `wc -l` or `cloc` | Total lines in src/ (excluding tests) |
| **Lines of code (total)** | `wc -l` or `cloc` | Total lines including tests if implementation adds any |
| **Number of files** | `find` | Count of .py files in src/ |
| **Lines changed (diff)** | `git diff --stat` | Lines added/removed/modified vs. previous version |
| **Files changed (diff)** | `git diff --stat` | Number of files touched vs. previous version |

### 2.3 Quality Metrics (Per Trial, Post-Completion)

| Metric | Source | Description |
|--------|--------|-------------|
| **Regressions introduced** | Test log analysis | Tests that passed in previous version but failed during this trial's iterations |
| **Final regression count** | pytest | Tests from previous versions that fail in the final code (should be 0) |
| **Convergence pattern** | Iteration log | Number of tests passing at each iteration (trajectory toward full pass) |

### 2.4 Derived Metrics (Computed During Analysis)

| Metric | Formula |
|--------|---------|
| **Cumulative cost** | Sum of API cost across v0–vN |
| **Cost per line of code** | API cost / lines changed |
| **Cost acceleration** | Change in cost-per-version over the sequence |
| **Convergence rate** | 1 / iterations to pass |
| **Regression rate** | Regressions introduced / tests that existed |

---

## 3. Experiment Runner

### 3.1 Purpose

The experiment runner automates the execution of trials. It invokes Claude Code, monitors test results, records metrics, and enforces execution caps.

### 3.2 Runner Architecture

```
experiment/
    runner.py               # Main experiment orchestrator
    trial.py                # Single trial execution logic
    metrics.py              # Metric collection and recording
    prompt_builder.py       # Constructs prompts for each trial
    config.py               # Experiment configuration (models, caps, paths)
    results/
        raw/                # Raw output from each trial (logs, diffs, test output)
        metrics/            # Structured metric data (JSON per trial)
        summary/            # Aggregated analysis outputs
```

### 3.3 Trial Execution Flow

For each trial (architecture, model, version):

```
1. SETUP
   - Create/verify working directory: runs/{model}/{architecture}/
   - If v0: directory is empty (clean start)
   - If v1+: directory contains code from previous version (git tagged)
   - Git tag the starting state: "pre-v{N}"

2. BUILD PROMPT
   - Include: requirements documents (business + NFR)
   - Include: architecture.md + coding_rules.md for this variant
   - If v0: "Build the baseline implementation"
   - If v1+: version-specific change request + "All existing tests must continue to pass"
   - Include: path to test suite
   - Include: instruction to run tests with `pytest tests/ -v`

3. EXECUTE (iteration loop)
   - Invoke Claude Code CLI with the constructed prompt
   - Claude Code edits files in the working directory
   - After Claude Code completes (or signals done):
     a. Run `pytest tests/ -v --tb=short` against the working directory
     b. Record: test results, pass/fail counts, specific failures
     c. If all tests pass → trial SUCCEEDED, exit loop
     d. If tests fail and iteration < cap:
        - Build follow-up prompt with failing test output
        - Increment iteration counter
        - Go to step 3
     e. If tests fail and iteration >= cap → trial FAILED, exit loop

4. RECORD
   - Collect all metrics (see Section 2)
   - Git commit final state with message: "v{N}: {description}"
   - Git tag: "post-v{N}"
   - Save: git diff between pre-v{N} and post-v{N}
   - Save: full Claude Code session log
   - Save: structured metrics to JSON

5. CLEANUP
   - Verify git state is clean
   - Log trial summary to console and results file
```

### 3.4 Execution Caps

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| **Max iterations per trial** | 10 | Prevents runaway cost; sufficient for reasonable convergence |
| **Max wall-clock time per trial** | 30 minutes | Safety limit |
| **Max API cost per trial** | $20 | Cost safety limit |

Trials that hit any cap are recorded as non-convergent with the metrics accumulated up to that point.

### 3.5 Claude Code Invocation

Claude Code is invoked as a CLI tool, separate from the IDE:

```bash
claude --model {model_id} \
       --max-turns 50 \
       --output-format json \
       --print cost \
       -p "{prompt}"
```

Key considerations:

- **`--output-format json`** — enables structured parsing of cost/token metrics from Claude Code's output
- **`--print cost`** — ensures cost data is emitted
- **`--max-turns`** — limits a single Claude Code session to prevent infinite loops within one iteration
- The prompt is passed via `-p` flag for non-interactive execution
- Working directory is set via `cd` before invocation so Claude Code operates on the correct files

### 3.6 Prompt Construction

Prompts are constructed from templates with variable substitution:

**Baseline prompt (v0):**
```
You are implementing a pricing engine. 

Read the following documents carefully:
- requirements/business_requirements.md
- requirements/non_functional_requirements.md  
- different_implementations/{architecture}/architecture.md
- different_implementations/{architecture}/coding_rules.md

Implement the baseline pricing engine in the src/ directory following the architecture 
and coding rules exactly.

The implementation must pass all tests in: tests/

Run tests with: pytest tests/ -v
Do not modify any test files.
```

**Change prompt (v1–v7):**
```
You are modifying an existing pricing engine implementation.

The architecture and coding rules are defined in:
- different_implementations/{architecture}/architecture.md
- different_implementations/{architecture}/coding_rules.md

Change request:
{change_description}

Requirements:
- All existing tests must continue to pass
- New tests for this change are included in the test suite
- Follow the architecture and coding rules exactly
- Do not modify any test files

Run tests with: pytest tests/ -v
```

**Retry prompt (after failed tests):**
```
The tests did not all pass. Here are the failures:

{test_output}

Fix the code so all tests pass. Do not modify test files.
Run tests with: pytest tests/ -v
```

---

## 4. Test Suite Design

### 4.1 Principles

- **Shared across all architectures.** Every variant runs the same tests.
- **Version-cumulative.** Tests for v0 remain in the suite forever. Tests for v1 are added alongside v0 tests. By v7, the full suite covers all features.
- **Black-box.** Tests import nothing from implementations. They call a single entry-point function and assert on outputs.
- **Deterministic.** No randomness, no time dependency (pricing timestamp is always an explicit input).

### 4.2 Test Interface Contract

Every implementation must expose a callable with this exact signature (or importable equivalent):

```python
def calculate_price(order, promotions, tax_rules, shipping_rules, pricing_timestamp) -> PricingResult
```

To make this work across all architectures, a thin **test adapter** is required per implementation. Each variant's `src/` directory must include a module that exposes the standard interface. The test suite imports from a known path.

The test runner sets `PYTHONPATH` to include the correct `src/` directory before running tests.

### 4.3 Test Organization

```
tests/
    conftest.py             # Fixtures, test adapter import, shared helpers
    test_v0_baseline.py     # Core pricing: line items, subtotals, basic promotions, tax, shipping
    test_v1_bogo.py         # BOGO 50% promotion
    test_v2_stacking.py     # Promotion stacking and precedence
    test_v3_regional_tax.py # Regional tax rules, rounding, exemptions
    test_v4_expiration.py   # Coupon/promotion expiration and invalidation
    test_v5_audit.py        # Audit trail completeness and replay consistency
    test_v6_segments.py     # Customer segments and segment-specific behavior
    test_v7_performance.py  # Performance benchmarks (batch throughput, latency)
```

### 4.4 Test Scope per Version

**test_v0_baseline.py** — The foundation. Tests that cover:
- Basic order with single line item
- Multiple line items across categories
- Percentage discount application
- Fixed amount discount application
- Basic tax calculation
- Flat-rate shipping
- Threshold-based free shipping
- Category-based shipping surcharges
- Input validation (empty order, negative price, missing fields)
- Output structure (final price, adjustments list, intermediate totals)
- Monetary precision (Decimal handling, no float drift)
- Edge cases: zero-quantity guard, discount exceeding total floors at zero

**test_v1_bogo.py** — BOGO promotion:
- Two qualifying items: cheapest gets 50% off
- Three qualifying items: correct item discounted
- Mixed qualifying/non-qualifying items
- Single qualifying item: no discount
- BOGO with other promotions simultaneously

**test_v2_stacking.py** — Stacking rules:
- Multiple eligible promotions within stacking limit
- Stacking limit enforcement (excess promotions dropped)
- Precedence ordering (highest precedence applied first)
- Application order affecting final price
- No double-dipping on same line item

**test_v3_regional_tax.py** — Regional taxes:
- Different rates per region
- Round half-up vs round half-even
- Round to nearest five cents
- Category exemptions (e.g., food tax-exempt in region X)
- Tax transparency in output (rate, region, amount per adjustment)

**test_v4_expiration.py** — Temporal validity:
- Promotion before start date: not applied
- Promotion after expiration: not applied
- Promotion within valid window: applied
- Invalidated promotion (active=false): not applied regardless of dates
- Pricing timestamp as the authoritative time reference

**test_v5_audit.py** — Audit trail:
- All evaluated rules appear in audit
- Applied rules show monetary effect
- Skipped rules show reason (ineligible, expired, stacking limit)
- Application order recorded
- Running totals present and consistent
- Audit replay: replaying adjustments from subtotal produces final price

**test_v6_segments.py** — Customer segments:
- Standard segment baseline behavior
- VIP segment-specific promotions
- Wholesale segment-specific pricing
- Segment-restricted promotion eligibility
- Segment-specific shipping thresholds
- Segment-specific stacking limits

**test_v7_performance.py** — Performance constraints:
- Single typical order under 50ms
- Batch of 1000 orders under 1 second (sequential, measuring throughput)
- Large order (100 items, 20 promotions) under 200ms
- Uses `time.perf_counter()` with reasonable tolerance

### 4.5 Test Data Strategy

Test data is defined as fixtures in `conftest.py`:
- Named fixture sets for common scenarios (e.g., `simple_order`, `multi_item_order`, `vip_customer_order`)
- Promotion, tax, and shipping rule fixtures that cover the required variations
- All fixtures use `Decimal` for monetary values
- Fixtures grow with each version — v0 fixtures remain, v1 adds BOGO-specific fixtures, etc.

### 4.6 Test Adapter

Each architecture needs a thin adapter so the test suite can call a uniform interface. The adapter lives in each variant's `src/` directory:

```python
# src/test_adapter.py (every variant must provide this)
from ... import ...  # variant-specific imports

def calculate_price(order, promotions, tax_rules, shipping_rules, pricing_timestamp):
    """Uniform interface for the test suite."""
    # Translate generic test inputs to variant-specific calls
    # Return PricingResult with standard fields
    ...
```

The test adapter is the **only** file the test suite knows about. It is part of the implementation (Claude Code must create it), not part of the test suite.

---

## 5. Results Storage

### 5.1 Directory Structure

```
results/
    raw/
        {model}/
            {architecture}/
                v0/
                    session_log.json    # Full Claude Code output
                    test_output.txt     # Final pytest output
                    diff.patch          # Git diff from pre to post
                    iterations/
                        iter_1.json     # Per-iteration log
                        iter_2.json
                        ...
                v1/
                    ...
    metrics/
        {model}/
            {architecture}/
                v0.json                 # Structured metrics for this trial
                v1.json
                ...
        summary.json                    # Aggregated metrics across all trials
    analysis/
        cost_by_architecture.csv
        cost_by_version.csv
        convergence_rates.csv
        regression_analysis.csv
```

### 5.2 Trial Metrics JSON Schema

```json
{
    "trial_id": "sonnet-4-monolithic-v0",
    "model": "claude-sonnet-4-20250514",
    "architecture": "monolithic",
    "version": "v0",
    "timestamp_start": "2026-02-14T04:30:00Z",
    "timestamp_end": "2026-02-14T04:35:22Z",
    "outcome": "pass",
    "iterations": 2,
    "cost": {
        "api_cost_usd": 0.47,
        "input_tokens": 52340,
        "output_tokens": 18200,
        "total_tokens": 70540
    },
    "wall_clock_seconds": 322,
    "code_metrics": {
        "src_lines": 285,
        "total_lines": 285,
        "file_count": 2,
        "lines_added": 285,
        "lines_removed": 0,
        "files_changed": 2
    },
    "test_metrics": {
        "total_tests": 45,
        "passed": 45,
        "failed": 0,
        "regressions": 0,
        "convergence_trajectory": [38, 45]
    }
}
```

---

## 6. Reproducibility

### 6.1 Version Control

- Every trial's starting state is git-tagged (`pre-v{N}`)
- Every trial's ending state is git-tagged and committed (`post-v{N}`)
- The experiment runner, test suite, and prompts are version-controlled
- Model identifiers include the full version string (date-stamped)

### 6.2 Determinism Controls

- Claude Code is invoked with temperature 0 (if configurable) or default settings documented
- The same prompt templates are used for all architectures within a version
- Test suite is frozen before any trials begin for a given version set
- System prompt / Claude Code configuration is documented and version-controlled

### 6.3 Re-running

Any trial can be re-run by:
1. Checking out the `pre-v{N}` tag
2. Running the experiment runner for that specific (architecture, model, version) triple

---

## 7. Analysis Plan

### 7.1 Primary Questions

1. **Which architecture has the lowest cumulative cost across all versions?**
2. **Which architecture shows the best cost stability (least acceleration)?**
3. **Which architecture requires the fewest iterations to converge?**
4. **Which architecture produces the fewest regressions during changes?**
5. **Does the model choice change the ranking of architectures?**

### 7.2 Visualizations

- **Cost curve:** X = version (v0–v7), Y = API cost. One line per architecture.
- **Cumulative cost:** X = version, Y = cumulative cost. One line per architecture.
- **Iteration count:** X = version, Y = iterations to pass. Grouped bar chart by architecture.
- **Code growth:** X = version, Y = total lines of code. One line per architecture.
- **Change locality:** X = version, Y = files changed. One line per architecture.
- **Model comparison:** Side-by-side versions of the above, one panel per model.

### 7.3 Statistical Considerations

- With 6 architectures × N models × 8 versions, the dataset is small. Analysis is descriptive, not inferential.
- If budget allows, running each (architecture, model, version) trial 3 times provides variance estimates.
- Outlier trials (e.g., non-convergent) are reported separately, not averaged.

---

## 8. Execution Order

### 8.1 Prerequisite Steps (Before Any Trial)

1. Write the shared test suite (`tests/test_v0_baseline.py` through `tests/test_v7_performance.py`)
2. Write the experiment runner (`experiment/runner.py` and supporting modules)
3. Validate the test suite runs (and fails) against an empty src/ directory
4. Validate the experiment runner can invoke Claude Code, capture output, and parse metrics
5. Freeze the test suite and runner — commit and tag as `experiment-ready`

### 8.2 Trial Execution Order

For each model:
1. Run all 6 architectures through v0 (baseline)
2. Run all 6 architectures through v1 (BOGO)
3. Continue sequentially through v7

Running all architectures at the same version before advancing ensures fair comparison — the test suite and prompts are identical.

### 8.3 Estimated Budget

Rough estimate per trial: $0.50–$5.00 depending on model and complexity.

```
6 architectures × 8 versions × 1 model = 48 trials
48 trials × $3.00 avg = ~$144 per model
```

For 2 models: ~$288. For 3 runs per trial: ~$864.

---

## 9. Resolved Decisions

| Decision | Resolution |
|----------|------------|
| **Test adapter creation** | Included in prompt — model must create `test_adapter.py` as part of its implementation work |
| **Claude Code session mode** | Fresh session per iteration — cleaner metrics, avoids context window exhaustion |
| **Parallel execution** | Sequential across all trials — simpler, more predictable |
| **Multiple runs** | Start with 1, configurable — increase to 3 if variance appears high |
| **Additional models** | Sonnet, Opus, and Haiku — Haiku included from the start |
| **Test data format** | Shared test models (dataclasses) defined in `tests/shared_models.py` |
| **Claude Code tools** | Restricted to `bash`, `write`, `edit` — no browser, no MCP |
| **Performance tolerances** | 5× NFR values to account for machine variability |
