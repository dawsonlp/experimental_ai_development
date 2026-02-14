# Pipeline / Dataflow — Coding Rules

## Style

- Three modules: `pipeline.py` (assembly/execution), `stages.py` (stage functions), `models.py` (data structures).
- No classes for behavior. Use dataclasses for data. Functions for all logic.
- Each stage function lives in `stages.py`. The pipeline assembly lives in `pipeline.py`.

## Naming

- Entry point: `calculate_price` in `pipeline.py`.
- Pipeline context: `PricingContext` dataclass.
- Stage functions: `validate_order`, `compute_subtotals`, `apply_promotions`, `apply_taxes`, `apply_shipping`, `assemble_result`.
- No `_` prefix on stage functions — they are the module's public interface.

## Stage Contract

- Every stage function has the signature: `def stage_name(ctx: PricingContext) -> PricingContext`.
- A stage never mutates the input context. It returns a new context (or the same context if no changes are needed).
- A stage never raises exceptions for normal business logic (e.g., no eligible promotions). It only raises for true errors (e.g., invalid state that should have been caught by validation).

## Pipeline Assembly

- The pipeline is a list of stage functions, defined in `pipeline.py`.
- The executor iterates the list and calls each stage, passing the returned context to the next.
- The pipeline list is defined once. No conditional assembly, no dynamic stage insertion.

## Data

- `PricingContext` is a frozen dataclass. Stages produce new instances via `dataclasses.replace()`.
- All inputs are immutable. Use frozen dataclasses for order, line items, promotions, tax rules, shipping rules.
- Monetary values use `Decimal` from the standard library.

## Audit Trail

- Each stage appends its audit entries to the context's audit list.
- Audit entries include: stage name, rule evaluated, applied (bool), reason if not applied, monetary effect, running total after this stage.

## Error Handling

- The validation stage checks all inputs and raises `PricingError` with structured messages for invalid inputs.
- Subsequent stages may assume inputs are valid.
- No bare `except`. Catch only expected exceptions.

## Testing Interface

- `calculate_price` is the primary public function for end-to-end tests.
- Individual stage functions may be tested directly by constructing a `PricingContext` and calling the stage.

## What Is Forbidden

- No classes with methods for business logic.
- No stage calling another stage directly.
- No conditional pipeline construction or dynamic stage ordering.
- No imports of external libraries beyond the standard library (except pytest in tests).
- No module-level mutable state.
- No side effects in any stage function.