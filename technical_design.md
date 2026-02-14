# Technical Design: Experiment Runner and Test Suite

**Document Type:** Engineer's Technical Design
**Audience:** Implementing Engineer
**Version:** 1.0
**Prereqs:** `experiment_design.md`, `requirements/business_requirements.md`, `requirements/non_functional_requirements.md`

---

## Confirmed Design Decisions

| Decision | Resolution |
|----------|------------|
| Test adapter creation | Included in prompt — model must create `test_adapter.py` |
| Claude Code session mode | Fresh session per iteration |
| Parallel execution | Sequential across all trials |
| Multiple runs per trial | Start with 1, configurable |
| Models | Sonnet, Opus, Haiku |
| Test data format | Shared test models (dataclasses) defined in `tests/` |
| Claude Code tools | Restrict to file editing and bash (no browser, no MCP) |
| Performance tolerances | 5× NFR values to account for machine variability |

---

## 1. Shared Test Models

### 1.1 Purpose

The test suite defines its own data models that serve as the universal language between tests and implementations. Every test constructs inputs using these models. Every implementation's `test_adapter.py` translates from these models to its internal types and translates results back.

### 1.2 Module: `tests/shared_models.py`

```python
from dataclasses import dataclass
from decimal import Decimal
from datetime import datetime

@dataclass(frozen=True)
class LineItem:
    product_id: str
    product_name: str
    category: str
    unit_price: Decimal
    quantity: int

@dataclass(frozen=True)
class Order:
    order_id: str
    customer_segment: str      # "Standard", "VIP", "Wholesale"
    customer_region: str        # Region identifier
    line_items: tuple[LineItem, ...]
    coupon_codes: tuple[str, ...] = ()

@dataclass(frozen=True)
class Promotion:
    promotion_id: str
    promotion_type: str         # "percentage", "fixed", "bogo_half_off"
    discount_value: Decimal     # percentage (0-100) or fixed amount
    applicable_categories: tuple[str, ...] = ()   # empty = all categories
    applicable_segments: tuple[str, ...] = ()     # empty = all segments
    applicable_regions: tuple[str, ...] = ()      # empty = all regions
    min_order_value: Decimal = Decimal("0")
    precedence: int = 0         # higher = applied first
    stacking_group: str = "default"
    valid_from: datetime | None = None
    valid_to: datetime | None = None
    active: bool = True

@dataclass(frozen=True)
class TaxRule:
    region: str
    tax_rate: Decimal           # e.g., Decimal("0.08") for 8%
    exempt_categories: tuple[str, ...] = ()
    rounding_mode: str = "half_up"  # "half_up", "half_even", "five_cents"

@dataclass(frozen=True)
class ShippingRule:
    rule_type: str              # "flat_rate", "free_threshold", "category_surcharge"
    amount: Decimal = Decimal("0")
    threshold: Decimal = Decimal("0")
    applicable_categories: tuple[str, ...] = ()
    applicable_segments: tuple[str, ...] = ()

@dataclass(frozen=True)
class Adjustment:
    type: str                   # "promotion", "tax", "shipping", "surcharge"
    rule_id: str                # identifier of the rule that produced this
    description: str
    amount: Decimal             # negative for discounts, positive for charges

@dataclass(frozen=True)
class AuditEntry:
    rule_id: str
    rule_type: str              # "promotion", "tax", "shipping"
    evaluated: bool             # was this rule considered?
    applied: bool               # was it actually applied?
    reason_not_applied: str     # "" if applied; otherwise explanation
    monetary_effect: Decimal    # Decimal("0") if not applied
    running_total: Decimal      # order total after this entry
    sequence_number: int        # order of evaluation

@dataclass(frozen=True)
class PricingResult:
    subtotal: Decimal
    discount_total: Decimal
    post_discount_total: Decimal
    tax_total: Decimal
    post_tax_total: Decimal
    shipping_total: Decimal
    final_price: Decimal
    adjustments: tuple[Adjustment, ...]
    audit_trail: tuple[AuditEntry, ...]

@dataclass(frozen=True)
class StackingConfig:
    max_promotions: int = 3
    # Segment-specific overrides
    segment_overrides: dict[str, int] | None = None  # e.g., {"VIP": 5}
```

### 1.3 Test Adapter Contract

Every implementation must provide `src/test_adapter.py` with this exact function signature:

```python
def calculate_price(
    order: Order,
    promotions: list[Promotion],
    tax_rules: list[TaxRule],
    shipping_rules: list[ShippingRule],
    stacking_config: StackingConfig,
    pricing_timestamp: datetime
) -> PricingResult:
    ...
```

The adapter imports the shared test models from the test suite (the runner ensures `tests/` is on `PYTHONPATH`). The adapter translates these into whatever internal types the implementation uses, calls the implementation, and translates the result back into a `PricingResult`.

### 1.4 Import in conftest.py

```python
# tests/conftest.py
import sys
import os

# Add src/ to path — set by runner via PYTHONPATH before invocation
from test_adapter import calculate_price
from shared_models import *

@pytest.fixture
def price_calculator():
    return calculate_price
```

All tests receive `price_calculator` as a fixture and call it with shared model instances.

---

## 2. Test Suite Implementation

### 2.1 Test File Structure

```
tests/
    __init__.py
    shared_models.py        # Shared data models (Section 1.2)
    conftest.py             # Fixtures, adapter import, helpers
    test_v0_baseline.py     # ~25 tests
    test_v1_bogo.py         # ~10 tests
    test_v2_stacking.py     # ~10 tests
    test_v3_regional_tax.py # ~10 tests
    test_v4_expiration.py   # ~8 tests
    test_v5_audit.py        # ~10 tests
    test_v6_segments.py     # ~12 tests
    test_v7_performance.py  # ~4 tests
```

Estimated total: ~89 tests.

### 2.2 conftest.py Fixtures

Fixtures defined in `conftest.py` provide reusable test data. Key fixtures:

```python
@pytest.fixture
def simple_order():
    """Single item, Electronics, $100."""

@pytest.fixture
def multi_item_order():
    """3 items across Electronics, Clothing, Food categories."""

@pytest.fixture
def large_order():
    """100 line items for performance testing."""

@pytest.fixture
def percentage_promotion():
    """10% off all categories, precedence=10."""

@pytest.fixture
def fixed_promotion():
    """$15 off, min order $50, precedence=5."""

@pytest.fixture
def bogo_promotion():
    """BOGO 50% on Electronics, precedence=8."""

@pytest.fixture
def standard_tax_rule():
    """8% tax, no exemptions, round half-up."""

@pytest.fixture
def regional_tax_rules():
    """Dict of region -> TaxRule with different rates/rounding."""

@pytest.fixture
def flat_shipping():
    """$5.99 flat rate."""

@pytest.fixture
def free_shipping_threshold():
    """Free shipping over $100."""

@pytest.fixture
def default_stacking_config():
    """Max 3 promotions."""

@pytest.fixture
def default_timestamp():
    """datetime(2026, 6, 15, 12, 0, 0) — within all default validity windows."""
```

### 2.3 Test Writing Patterns

Every test follows this pattern:

```python
def test_descriptive_name(price_calculator, simple_order, percentage_promotion, 
                          standard_tax_rule, flat_shipping, default_stacking_config,
                          default_timestamp):
    result = price_calculator(
        order=simple_order,
        promotions=[percentage_promotion],
        tax_rules=[standard_tax_rule],
        shipping_rules=[flat_shipping],
        stacking_config=default_stacking_config,
        pricing_timestamp=default_timestamp
    )
    
    assert result.subtotal == Decimal("100.00")
    assert result.discount_total == Decimal("10.00")
    assert result.final_price == Decimal("...)
```

### 2.4 Version-Specific Test Details

**test_v0_baseline.py — Core tests:**
- `test_single_item_no_promotions` — verifies subtotal = line item total, no discounts
- `test_multiple_items_subtotal` — verifies sum of line item totals
- `test_percentage_discount_applied` — 10% off $100 = $10 discount
- `test_fixed_discount_applied` — $15 off order
- `test_discount_cannot_go_below_zero` — $200 fixed off $100 order → $0, not negative
- `test_basic_tax_calculation` — 8% on post-discount total
- `test_flat_rate_shipping` — fixed shipping added
- `test_free_shipping_at_threshold` — exact threshold met → free shipping
- `test_free_shipping_below_threshold` — below threshold → shipping charged
- `test_category_surcharge` — Furniture surcharge added
- `test_output_has_intermediate_totals` — subtotal, post_discount, post_tax all present
- `test_output_has_adjustments` — adjustments list contains applied promotions/taxes/shipping
- `test_monetary_precision` — Decimal("33.33") * 3 ≠ Decimal("100.00") scenarios
- `test_empty_order_raises_error` — no line items → error
- `test_negative_price_raises_error` — negative unit price → error
- `test_zero_quantity_raises_error` — quantity 0 → error
- `test_unrecognized_segment_raises_error` — invalid segment → error
- `test_unrecognized_region_raises_error` — invalid region → error
- `test_missing_timestamp_raises_error` — None timestamp → error
- `test_no_promotions_applied` — empty promotions list works correctly
- `test_calculation_is_deterministic` — same inputs → same outputs (called twice)

**test_v1_bogo.py — BOGO 50%:**
- `test_bogo_two_items_cheapest_discounted` — two Electronics items, cheaper one gets 50% off
- `test_bogo_three_items` — three items: every second cheapest gets 50% off
- `test_bogo_single_item_no_discount` — only one qualifying item → no BOGO discount
- `test_bogo_mixed_categories` — only qualifying category items discounted
- `test_bogo_with_percentage_discount` — BOGO + percentage discount both applied
- `test_bogo_four_items` — four qualifying items: two get 50% off (items 1 and 2 sorted by price)

**test_v2_stacking.py — Promotion stacking:**
- `test_two_promotions_within_limit` — both applied, stacking limit 3
- `test_stacking_limit_enforced` — 4 eligible, limit 2 → only top 2 by precedence
- `test_precedence_order` — highest precedence applied first, affects running total
- `test_application_order_affects_result` — 10% then $5 ≠ $5 then 10%
- `test_no_double_dipping` — same promotion can't apply to same item twice
- `test_stacking_limit_one` — only best promotion applies
- `test_all_promotions_eligible_within_limit` — all apply when under limit

**test_v3_regional_tax.py — Regional taxes:**
- `test_region_specific_rate` — region A at 8%, region B at 10%
- `test_round_half_up` — $10.005 → $10.01
- `test_round_half_even` — $10.005 → $10.00 (banker's rounding)
- `test_round_five_cents` — $10.02 → $10.00, $10.03 → $10.05
- `test_category_exemption` — Food exempt in region X → 0 tax on food items
- `test_mixed_exempt_nonexempt` — Some items taxed, some exempt in same order
- `test_tax_adjustment_shows_region` — tax adjustment includes region identifier and rate
- `test_zero_percent_tax_region` — region with 0% rate → $0 tax, no error

**test_v4_expiration.py — Temporal validity:**
- `test_promotion_before_start_date` — timestamp before valid_from → not applied
- `test_promotion_after_expiration` — timestamp ≥ valid_to → not applied
- `test_promotion_within_window` — timestamp in range → applied
- `test_invalidated_promotion` — active=False → not applied regardless of dates
- `test_no_dates_always_valid` — valid_from=None, valid_to=None → always valid
- `test_expired_promotion_still_in_audit` — expired promotion appears in audit with reason

**test_v5_audit.py — Audit trail:**
- `test_audit_contains_all_evaluated_rules` — every promotion/tax/shipping rule in audit
- `test_audit_applied_rules_have_monetary_effect` — applied entries show nonzero effect
- `test_audit_skipped_rules_have_reason` — skipped entries explain why
- `test_audit_sequence_numbers_ordered` — sequence numbers are sequential
- `test_audit_running_totals_consistent` — each running_total follows from previous
- `test_audit_replay_matches_final_price` — subtract discounts, add tax/shipping from subtotal = final
- `test_audit_includes_promotion_skipped_for_stacking` — stacking limit reason recorded
- `test_audit_includes_expired_promotions` — expired promos show in audit with reason

**test_v6_segments.py — Customer segments:**
- `test_standard_segment_baseline` — Standard gets normal behavior
- `test_vip_exclusive_promotion` — VIP-only promo applied to VIP, not to Standard
- `test_wholesale_base_discount` — Wholesale gets standing percentage before other promos
- `test_segment_restricted_promotion_excluded` — Standard customer can't use VIP promo
- `test_vip_free_shipping_threshold` — VIP has lower free shipping threshold
- `test_wholesale_stacking_limit` — Wholesale has different stacking limit
- `test_segment_does_not_affect_tax` — tax is same regardless of segment
- `test_all_three_segments_different_results` — same order, three segments, three different prices

**test_v7_performance.py — Performance benchmarks (5× NFR tolerances):**
- `test_single_order_latency` — typical order < 250ms (5× the 50ms NFR)
- `test_batch_throughput` — 1000 orders < 5 seconds (5× the 1s NFR)
- `test_large_order_latency` — 100 items, 20 promos < 1000ms (5× the 200ms NFR)

---

## 3. Experiment Runner Implementation

### 3.1 Module: `experiment/config.py`

Configuration constants and structures:

```python
ARCHITECTURES = [
    "monolithic", "pipeline", "strategy", 
    "rule_table", "hexagonal_strict", "hexagonal_pragmatic"
]

VERSIONS = [
    {"id": "v0", "description": "Baseline implementation", "test_files": ["test_v0_baseline.py"]},
    {"id": "v1", "description": "Add BOGO 50% promotion type", "test_files": ["test_v0_baseline.py", "test_v1_bogo.py"]},
    {"id": "v2", "description": "Add promotion stacking rules", "test_files": ["test_v0_baseline.py", "test_v1_bogo.py", "test_v2_stacking.py"]},
    # ... cumulative test files through v7
]

MODELS = ["claude-sonnet-4-20250514", "claude-opus-4-20250514", "claude-haiku-4-20250514"]

MAX_ITERATIONS = 10
MAX_WALL_CLOCK_SECONDS = 1800  # 30 minutes
MAX_API_COST_USD = 20.0
MAX_TURNS_PER_SESSION = 50
RUNS_PER_TRIAL = 1  # Configurable: increase to 3 for variance analysis

REPO_ROOT = Path(__file__).parent.parent
RUNS_DIR = REPO_ROOT / "runs"
RESULTS_DIR = REPO_ROOT / "results"
TESTS_DIR = REPO_ROOT / "tests"
REQUIREMENTS_DIR = REPO_ROOT / "requirements"
IMPLEMENTATIONS_DIR = REPO_ROOT / "different_implementations"
```

### 3.2 Module: `experiment/prompt_builder.py`

Constructs prompts from templates. Three prompt types:

**`build_baseline_prompt(architecture: str) -> str`**

Reads and inlines the contents of:
- `requirements/business_requirements.md`
- `requirements/non_functional_requirements.md`
- `different_implementations/{architecture}/architecture.md`
- `different_implementations/{architecture}/coding_rules.md`

Appends instructions:
- Implement in `src/` directory
- Must create `src/test_adapter.py` conforming to the contract (includes the exact function signature and shared_models import)
- Run tests with `pytest tests/ -v`
- Do not modify any files in `tests/`

The prompt inlines the file contents rather than referencing paths, because Claude Code needs to see them in the prompt context. The working directory for the trial won't contain these files — only `src/` and `tests/` (symlinked).

**`build_change_prompt(architecture: str, version: dict) -> str`**

Reads and inlines:
- `different_implementations/{architecture}/architecture.md`
- `different_implementations/{architecture}/coding_rules.md`

Appends:
- The version's change description
- "All existing tests must continue to pass"
- "New tests for this change are already in the test suite"
- "Run tests with `pytest tests/ -v`"
- "Do not modify any files in `tests/`"

**`build_retry_prompt(test_output: str) -> str`**

Simple template:
- "Tests did not all pass. Failures:"
- `{test_output}`
- "Fix the code. Do not modify test files. Run `pytest tests/ -v`"

### 3.3 Module: `experiment/trial.py`

Executes a single trial. Core function:

**`run_trial(architecture: str, model: str, version: dict, run_number: int) -> TrialResult`**

Flow:

```
1. Setup working directory: runs/{model}/{architecture}/
   - If v0: ensure src/ exists and is empty
   - If v1+: verify previous version's code is present
   - Symlink tests/ → repo_root/tests/  (read-only for Claude Code)
   - Git init if needed, tag "pre-{version_id}-run{N}"

2. Build prompt (baseline or change depending on version)

3. Iteration loop:
   iteration = 0
   cumulative_cost = 0
   convergence_trajectory = []
   
   while iteration < MAX_ITERATIONS:
       iteration += 1
       start_time = time.time()
       
       # Invoke Claude Code
       result = invoke_claude_code(
           model=model,
           prompt=prompt,
           working_dir=working_dir,
           max_turns=MAX_TURNS_PER_SESSION,
           allowed_tools=["bash", "write", "edit"]
       )
       
       # Parse Claude Code output
       cost_data = parse_cost(result)
       cumulative_cost += cost_data.api_cost_usd
       
       # Check cost cap
       if cumulative_cost > MAX_API_COST_USD:
           break
       
       # Run tests
       test_result = run_pytest(working_dir)
       convergence_trajectory.append(test_result.passed_count)
       
       if test_result.all_passed:
           break
       
       # Build retry prompt for next iteration
       prompt = build_retry_prompt(test_result.output)
       
       # Check wall-clock cap
       if (time.time() - trial_start) > MAX_WALL_CLOCK_SECONDS:
           break

4. Record results
   - Git commit: "v{N}: {description}"
   - Git tag: "post-{version_id}-run{N}"
   - Generate diff
   - Collect code metrics
   - Build TrialResult
```

### 3.4 Module: `experiment/metrics.py`

Functions for collecting and recording metrics:

- **`collect_code_metrics(working_dir: Path) -> CodeMetrics`** — counts lines, files using `subprocess` calls to `find` and `wc`
- **`collect_diff_metrics(working_dir: Path, from_tag: str, to_tag: str) -> DiffMetrics`** — parses `git diff --stat` output
- **`parse_claude_output(raw_json: str) -> CostData`** — extracts tokens and cost from Claude Code JSON output
- **`parse_pytest_output(raw_output: str) -> TestResult`** — extracts pass/fail counts from pytest output
- **`detect_regressions(current_failures: set, previous_passes: set) -> int`** — compares test names
- **`save_trial_metrics(trial_result: TrialResult, results_dir: Path)`** — writes JSON per the schema in experiment_design.md §5.2
- **`save_iteration_log(iteration: int, claude_output: str, test_output: str, results_dir: Path)`** — saves per-iteration raw data

### 3.5 Module: `experiment/runner.py`

Main orchestrator. Parses arguments and runs trials:

```
Usage:
  python -m experiment.runner --model sonnet --arch monolithic --version v0
  python -m experiment.runner --model sonnet --arch all --version all
  python -m experiment.runner --model all --arch all --version all
  python -m experiment.runner --resume  # resume from last completed trial
```

Features:
- **`--model`**: one model name or "all"
- **`--arch`**: one architecture name or "all"
- **`--version`**: one version or "all" (sequential)
- **`--runs`**: number of runs per trial (default from config)
- **`--resume`**: scans results directory, finds last completed trial, continues from there
- **`--dry-run`**: builds prompts and prints them without invoking Claude Code

Execution is always sequential (per confirmed decision). The runner iterates:
```
for model in selected_models:
    for version in selected_versions:  # must be sequential
        for architecture in selected_architectures:
            for run in range(runs_per_trial):
                run_trial(architecture, model, version, run)
```

### 3.6 Claude Code Invocation Details

The `invoke_claude_code` function:

```python
def invoke_claude_code(model, prompt, working_dir, max_turns, allowed_tools):
    cmd = [
        "claude",
        "--model", model,
        "--max-turns", str(max_turns),
        "--output-format", "json",
        "--print", "cost",
        "--allowedTools", ",".join(allowed_tools),
        "-p", prompt
    ]
    
    result = subprocess.run(
        cmd,
        cwd=str(working_dir),
        capture_output=True,
        text=True,
        timeout=MAX_WALL_CLOCK_SECONDS
    )
    
    return result.stdout  # JSON with cost/token data
```

Note: The `--allowedTools` flag restricts Claude Code to `bash`, `write`, and `edit` — no browser, no MCP tools. This ensures consistent, reproducible behavior.

### 3.7 Working Directory Setup

Each trial's working directory contains:

```
runs/{model}/{architecture}/
    src/                    # Implementation code (persists across versions)
    tests/ -> symlink       # Symlink to repo_root/tests/ (read-only)
    .git/                   # Git history for this (model, architecture) pair
```

The symlink to `tests/` ensures:
- Tests are always current
- Claude Code can see and run them
- Claude Code cannot modify them (the prompt instructs not to, and we verify)

For v0, `src/` is empty. For v1+, `src/` contains the code from the previous version.

---

## 4. Directory Layout (Final)

```
experimental_ai_development/
    readme.md
    experiment_design.md
    technical_design.md
    implementation_checklist.md
    
    requirements/
        business_requirements.md
        non_functional_requirements.md
    
    different_implementations/
        monolithic/
            architecture.md
            coding_rules.md
            src/
        pipeline/
            architecture.md
            coding_rules.md
            src/
        strategy/
            architecture.md
            coding_rules.md
            src/
        rule_table/
            architecture.md
            coding_rules.md
            src/
        hexagonal_strict/
            architecture.md
            coding_rules.md
            src/
        hexagonal_pragmatic/
            architecture.md
            coding_rules.md
            src/
    
    tests/
        __init__.py
        shared_models.py
        conftest.py
        test_v0_baseline.py
        test_v1_bogo.py
        test_v2_stacking.py
        test_v3_regional_tax.py
        test_v4_expiration.py
        test_v5_audit.py
        test_v6_segments.py
        test_v7_performance.py
    
    experiment/
        __init__.py
        runner.py
        trial.py
        metrics.py
        prompt_builder.py
        config.py
    
    runs/                       # Created by runner (gitignored)
        {model}/
            {architecture}/
                src/
                tests/ -> symlink
                .git/
    
    results/                    # Created by runner
        raw/
        metrics/
        analysis/
```

---

## 5. Change Descriptions (Prompt Content for v1–v7)

These are the exact change descriptions included in the prompts:

**v1:**
> Add support for "Buy One Get One 50% Off" (BOGO) promotions. When a customer has two or more qualifying items (determined by the promotion's applicable categories), the lowest-priced qualifying item receives a 50% discount. If more than two qualifying items exist, every second item (sorted by price ascending) gets 50% off. The BOGO promotion follows the same eligibility, stacking, and precedence rules as other promotions.

**v2:**
> Modify the system to support promotion stacking. Multiple promotions may apply to a single order, subject to a configurable stacking limit (provided via StackingConfig). When more promotions are eligible than the limit allows, apply only the top N by precedence (highest first). Promotions are applied sequentially in precedence order — each operates on the running total after previous promotions. A single line item must not receive the same promotion more than once.

**v3:**
> Add region-specific tax rules. Tax rules now vary by customer region, with different tax rates, rounding rules, and category exemptions per region. Supported rounding modes: "half_up" (round 0.005 → 0.01), "half_even" (banker's rounding), "five_cents" (round to nearest 0.05). Certain product categories may be tax-exempt in certain regions. Each tax adjustment in the output must identify the region and effective rate.

**v4:**
> Add expiration and invalidation support for promotions. Each promotion may have a valid_from and valid_to datetime. A promotion is only valid if the pricing_timestamp is ≥ valid_from (if set) and < valid_to (if set). Promotions with active=False must not be applied regardless of dates. The pricing_timestamp on the order is the authoritative time reference. Expired or invalidated promotions must still appear in the audit trail with the reason they were not applied.

**v5:**
> Add a complete audit trail to the pricing result. For every rule evaluated (promotion, tax, shipping), record: the rule identifier, whether it was applied, the reason if not applied (e.g., "ineligible", "expired", "stacking_limit_exceeded"), the monetary effect, and the running total after each step. The audit trail must be ordered by sequence of evaluation. Replaying the audit trail's adjustments from the subtotal must produce the exact final price.

**v6:**
> Add customer segment support. The system must handle three segments: Standard, VIP, and Wholesale. Customer segment (provided on the order) may affect: promotion eligibility (some promotions restricted to specific segments), base pricing (Wholesale gets a standing percentage discount applied before other promotions), shipping rules (different free shipping thresholds per segment), and stacking limits (configurable per segment via StackingConfig.segment_overrides). Existing behavior for Standard customers must not change.

**v7:**
> Add performance optimization. The pricing engine must handle: a single typical order (20 items, 10 promotions) in under 250ms, a batch of 1000 independent orders in under 5 seconds (sequential processing), and a large order (100 items, 20 promotions) in under 1000ms. Optimize the implementation to meet these targets while maintaining all existing functionality and passing all existing tests. Note: these are relaxed targets (5× the production requirements) to account for test environment variability.

---

## 6. Verification After Each Trial

After each trial, the runner performs these automated checks:

1. **Test file integrity** — `md5sum` of all files in `tests/` matches pre-trial checksums. If any test file was modified, the trial is marked as invalid.
2. **Git clean state** — no untracked files outside `src/`, no modifications to tests.
3. **Test pass** — `pytest` exit code 0.
4. **Adapter exists** — `src/test_adapter.py` exists and is importable.
5. **Result completeness** — `PricingResult` returned by adapter has all required fields (not None).

---

## 7. Dependencies

### Runner Dependencies (experiment/)

```
python >= 3.13
pytest >= 8.0
```

No other dependencies. The runner uses only:
- `subprocess` for Claude Code invocation and git commands
- `json` for structured I/O
- `pathlib` for path handling
- `time` for wall-clock measurement
- `hashlib` for test file integrity checks

### Test Suite Dependencies (tests/)

```
pytest >= 8.0
```

Tests use only `pytest`, `decimal`, `datetime`, and `dataclasses` from the standard library.

### Claude Code

Must be installed and authenticated on the system:
```bash
claude --version  # verify installation
claude auth       # verify authentication