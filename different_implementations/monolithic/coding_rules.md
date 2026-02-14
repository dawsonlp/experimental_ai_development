# Monolithic Control Flow — Coding Rules

## Style

- One module for logic (`pricing.py`), one for data structures (`models.py`).
- No classes for behavior. Use dataclasses or frozen dataclasses for data.
- Functions only. No methods with business logic.

## Naming

- Entry point: `calculate_price`.
- Private helpers: `_evaluate_promotions`, `_calculate_tax`, `_calculate_shipping`, etc.
- Prefix all helpers with `_` to signal they are internal.

## Control Flow

- Use explicit `if`/`elif`/`else` for all branching. No dispatch tables, no polymorphism.
- Promotion type selection is a conditional on the promotion's type field, not a method call.
- Each concern (promotions, tax, shipping) occupies a clearly commented section within the main function or a dedicated helper.

## Data

- All inputs are immutable. Use frozen dataclasses for order, line items, promotions, tax rules, shipping rules.
- The result object is constructed once and returned. No mutation after construction.
- Monetary values use `Decimal` from the standard library.

## Audit Trail

- Build the audit list incrementally during calculation.
- Each audit entry records: rule evaluated, applied (bool), reason if not applied, monetary effect, running total.
- The audit list is part of the return value.

## Error Handling

- Validate inputs at the top of `calculate_price` before any calculation.
- Raise a domain-specific exception (e.g., `PricingError`) with a structured message for invalid inputs.
- No bare `except`. Catch only expected exceptions.

## Testing Interface

- `calculate_price` is the only public function. All tests call it directly.
- No test-only code paths. No feature flags.

## What Is Forbidden

- No abstract base classes, protocols, or interfaces.
- No dynamic dispatch or registration patterns.
- No imports of external libraries beyond the standard library (except pytest in tests).
- No module-level mutable state.
- No decorators that alter control flow.