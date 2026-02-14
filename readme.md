# LLM Maintainability Experiment

*Measuring Cost-to-Test-Pass Across Structural Code Variants*

---

## Purpose

This repository contains an experiment designed to evaluate software maintainability under machine-driven evolution.

Rather than measuring readability, style, or human comprehension, this project measures how different structural implementations of the same system behave when subjected to a sequence of realistic change requests executed by a coding model.

The core metric is **Cost-to-Test-Pass**: the amount of model effort required to restore a system to a fully passing test state after each change.

The underlying hypothesis is that code structure materially affects the long-run cost and reliability of machine-mediated software evolution, even when initial functionality is identical.

---

## Experimental Domain

The chosen domain is an **Order Pricing and Promotions Rules Engine**.

This domain was selected because it naturally supports:

- Incremental feature growth
- Cross-cutting policy changes
- Regulatory-style constraints
- Audit and explainability requirements
- Performance pressure over time

These characteristics mirror real production systems while remaining small enough to test repeatably.

---

## Functional Scope (Baseline)

All implementations support the same baseline behavior:

**Compute final order price given:**

- Line items (price, quantity, category)
- Customer attributes (segment, region)
- Applied promotions

**Apply discounts, taxes, and shipping rules**

**Return:**

- Final price
- Applied adjustments
- Intermediate totals (for testing)

All variants pass the same test suite at baseline.

---

## Structural Variants

Each variant implements identical behavior but uses a different structural approach:

1. **Monolithic Control Flow**
   A single pricing function with explicit conditional logic.

2. **Pipeline / Dataflow**
   A sequence of composable transformation steps (base price to discounts to taxes to finalization).

3. **Strategy / Object-Oriented**
   Discrete promotion and pricing strategies selected at runtime.

4. **Rule Table / Data-Driven Interpreter**
   Promotions and policies declared as data and evaluated by a generic engine.

5. **Strict Hexagonal Architecture**
   Full ports-and-adapters implementation with explicit boundaries between domain, application, and infrastructure layers.

6. **Pragmatic Hexagonal Architecture**
   Hexagonal architecture with strong application of KISS and DRY principles, potentially removing unnecessary boilerplate layers where they add no value.

No variant is considered "correct" a priori; the experiment measures how they behave over time.

---

## Method

### Directory Structure

The experiment is organized into the following structure:

```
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
```

### Requirements Directory

The `requirements/` directory contains the shared specification that all implementations must satisfy:

- **business_requirements.md** - Functional requirements for the pricing engine, including promotion types, tax rules, and audit expectations
- **non_functional_requirements.md** - Performance targets, data constraints, and operational requirements

### Implementation Directories

Each subdirectory under `different_implementations/` represents one structural variant. Each contains:

- **architecture.md** - Architectural description of how to build the initial implementation using this approach
- **coding_rules.md** - Rules and patterns to follow when writing and modifying code
- **src/** - The actual implementation code

### Unified Coding Rules

For simplicity, the coding rules for initial implementation are the same as the rules for subsequent changes. This means each variant maintains a single consistent style throughout its evolution.

**Note:** This is a deliberate simplification. In practice, initial implementations may follow different conventions than maintenance changes. Investigating the effect of style drift or mixed conventions is a potential area for further research.

### Analysis Prompts

A set of standardized prompts will be used to analyze code quality across implementations. These prompts enable consistent evaluation of:

- Structural clarity
- Change localization
- Test coverage adequacy
- Complexity distribution

### Cost Documentation

For each implementation variant, we document:

- **Initial Build Cost** - Model effort required to produce the baseline implementation
- **Change Costs** - Model effort required for each change in the sequence
- **Cumulative Cost** - Running total across all changes

This data forms the basis for comparing structural approaches.

---

## Change Sequence (Evolution Path)

Each variant is evolved forward through the same ordered sequence of change requests. Changes are cumulative; implementations are not reset between steps.

The change set is intentionally designed to introduce increasing structural pressure.

### Change 1: Add a New Promotion Type

Add support for a new promotion (e.g., "Buy One Get One 50% Off") with explicit eligibility rules.

**Purpose:**

- Tests extensibility of promotion logic
- Minimal cross-cutting impact

### Change 2: Promotion Stacking Rules

Modify the system to allow multiple promotions to apply, subject to stacking limits and precedence rules.

**Purpose:**

- Introduces interaction between previously independent logic
- Tests combinatorial complexity handling

### Change 3: Regional Tax Logic

Apply region-specific tax rules, including rounding differences and exemptions.

**Purpose:**

- Introduces jurisdictional branching
- Tests separation of concerns between pricing and policy

### Change 4: Coupon Expiration

Add expiration dates and invalidation rules for promotions and coupons.

**Purpose:**

- Introduces time-based constraints
- Tests how temporal logic propagates through the system

### Change 5: Audit Log

Record a detailed audit trail of pricing decisions:

- Which rules applied
- In what order
- With what monetary effect

**Purpose:**

- Forces introspection into execution
- Tests whether implementations expose internal reasoning cleanly

### Change 6: Customer Segments

Introduce customer segments (e.g., Standard, VIP, Wholesale) with segment-specific pricing and promotion behavior.

**Purpose:**

- Adds a new axis of variability
- Tests whether logic remains localized or becomes entangled

### Change 7: Performance Constraint

Introduce a performance requirement (e.g., pricing must complete within a fixed budget for large order batches).

**Purpose:**

- Tests structural efficiency
- Forces reconsideration of algorithmic choices

---

## Execution Model

For each structural variant and each change:

1. A coding model is given:
   - The current repository state
   - The change request
   - Failing test output (if any)

2. The model iteratively edits the code until:
   - All tests pass, or
   - A predefined execution cap is reached

3. Tests are run after each attempt

4. Execution stops on first full test pass

No human intervention occurs during execution.

---

## Metrics

The primary metric is:

**Cost-to-Test-Pass**

The total model effort required to reach a fully passing test state after a change.

Secondary metrics include:

- Attempts required to converge
- Size and locality of code changes
- Regressions introduced during repair
- Convergence rate across the full change sequence

Architectures that fail to converge within caps are treated as non-convergent, not as infinite cost.

---

## What This Experiment Is (and Is Not)

**This experiment is:**

- An empirical study of code evolution under machine authorship
- A comparison of structural robustness, not stylistic preference
- A proxy for long-run operational cost in AI-maintained systems

**This experiment is not:**

- A benchmark of model intelligence
- A claim about human coding skill
- An argument for a specific programming paradigm

---

## Intended Outcome

The goal is not to crown a "best" architecture universally, but to show that:

**Structural choices made at design time strongly influence the long-run cost and reliability of machine-driven software evolution.**

This repository provides a concrete, reproducible way to observe that effect.