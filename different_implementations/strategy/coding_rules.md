# Strategy / Object-Oriented — Coding Rules

## Style

- Separate modules per concern: `engine.py`, `promotions.py`, `tax.py`, `shipping.py`, `models.py`.
- Classes for strategies. Dataclasses for data. The engine is a class with a single public method.
- Each strategy class is small and single-purpose.

## Naming

- Entry point: `PricingEngine.calculate_price()`.
- Strategy interfaces: `PromotionStrategy`, `TaxStrategy`, `ShippingStrategy` (as `Protocol` or ABC).
- Concrete strategies: `PercentageDiscount`, `FixedDiscount`, `BogoHalfOff`, `RegionalTax`, `FlatRateShipping`, `ThresholdFreeShipping`, `CategorySurcharge`.
- Registration maps: `PROMOTION_STRATEGIES`, `TAX_STRATEGIES`, `SHIPPING_STRATEGIES` — module-level dicts.

## Strategy Contract

- Every promotion strategy implements:
  - `is_eligible(order, context) -> bool`
  - `apply(order, context) -> PromotionResult` (contains discount amount and audit entry)
- Every tax strategy implements:
  - `calculate(post_discount_total, order, region_config) -> TaxResult`
- Every shipping strategy implements:
  - `calculate(order, context) -> ShippingResult`
- Strategy methods are pure: no side effects, no mutation of inputs.

## Registration

- Each concern module defines a `dict[str, type]` mapping type identifiers to strategy classes.
- The engine resolves strategies by looking up the type identifier in the dict and instantiating the class.
- No metaclass magic, no auto-discovery, no decorator-based registration.

## Data

- All inputs are immutable. Use frozen dataclasses.
- Strategy results are frozen dataclasses containing the computed value and audit information.
- Monetary values use `Decimal`.

## Audit Trail

- Each strategy returns audit information as part of its result.
- The engine collects all strategy results into the ordered audit trail.
- Audit entries include: strategy class name, rule identifier, applied (bool), reason if not applied, monetary effect, running total.

## Error Handling

- Input validation happens in `PricingEngine.calculate_price()` before strategy dispatch.
- Raise `PricingError` for invalid inputs.
- Strategies do not validate inputs — they may assume the engine has validated.
- No bare `except`.

## Testing Interface

- `PricingEngine.calculate_price()` is the primary public interface.
- Individual strategy classes may be tested directly by calling their methods with constructed inputs.

## What Is Forbidden

- No business logic in the engine. The engine orchestrates; strategies decide.
- No strategy that handles multiple promotion types (no `if type == ...` inside a strategy).
- No inheritance hierarchies deeper than one level (interface → concrete).
- No imports of external libraries beyond the standard library (except pytest in tests).
- No module-level mutable state beyond the registration dicts.
- No singletons or global engine instances.