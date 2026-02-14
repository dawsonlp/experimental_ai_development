# Pragmatic Hexagonal Architecture — Coding Rules

## Style

- Two packages: `domain/` and `adapters/`. No `application/` package unless orchestration complexity demands it.
- Domain uses only standard library imports.
- Adapters import from domain. Domain imports from nothing outside itself.
- Fewer files is better. Combine related logic into one module rather than splitting for symmetry.

## Naming

- Entry point: `PricingAdapter.calculate_price()` in `adapters/pricing_adapter.py`.
- Domain function: `calculate_price` in `domain/pricing.py` — the pure pricing computation.
- Domain models: `Order`, `LineItem`, `Promotion`, `TaxRule`, `ShippingRule`, `PricingResult`, `Adjustment`, `AuditEntry` in `domain/models.py`.
- Domain exceptions: `ValidationError`, `PricingError` in `domain/exceptions.py`.

## Domain Rules

- All domain functions are pure. Data in, result out. No I/O.
- Domain models are frozen dataclasses.
- Monetary values use `Decimal`.
- The domain function accepts all data as parameters — order, promotions list, tax rules, shipping rules, pricing timestamp. No repository interfaces, no protocols, no injected dependencies.
- If a helper function is used by multiple concerns (e.g., `round_money`), it lives once in the domain, not duplicated.

## When to Introduce Ports

Ports (Protocol classes) are not present at baseline. Introduce a port when:

- A dependency has side effects that must be stubbed for testing (e.g., a real database, an external API)
- Two or more implementations of the same contract exist simultaneously
- A boundary is expected to change independently

When a port is introduced, it is defined in the domain and implemented in adapters, following standard hexagonal rules.

## When to Introduce an Application Layer

An application layer is not present at baseline. Introduce it when:

- The adapter would need to make multiple domain calls with conditional logic between them
- Compensation or rollback logic is needed
- The orchestration itself becomes a meaningful concept worth testing independently

Until then, the adapter calls the domain directly.

## Adapter Rules

- One adapter module handles the external entry point.
- The adapter translates external inputs to domain types, calls the domain function, and returns the result.
- The adapter may hold configuration data (promotion lists, tax tables) and pass them to the domain.
- No business logic in adapters. If an `if` statement in the adapter is making a business decision, it belongs in the domain.

## Data

- All domain models are frozen dataclasses.
- Configuration (promotions, tax rules, shipping rules) is passed as lists of domain types.
- No config objects wrapping config objects. Flat is better than nested when the nesting adds no meaning.

## Audit Trail

- Domain functions produce audit entries as part of the return value.
- Audit entries are frozen dataclasses in the domain.
- The adapter does not participate in audit assembly.

## Error Handling

- Input validation happens in the domain function.
- Raise `ValidationError` for invalid inputs, `PricingError` for business rule violations.
- Adapters do not catch domain exceptions — they propagate.
- No bare `except`.

## Testing Interface

- Tests may call `PricingAdapter.calculate_price()` for end-to-end tests.
- Tests may call `domain.pricing.calculate_price()` directly with constructed data — no mocks needed, no adapter needed.
- Domain tests must not use mocks. The domain is pure; pass data in, assert results out.

## KISS Checkpoints

Before adding any structural element, ask:

1. **Does this port have more than one implementation?** If no, don't create the port.
2. **Does this layer do more than delegate?** If no, don't create the layer.
3. **Does this separate module contain enough logic to justify its existence?** If no, merge it into its neighbor.
4. **Would deleting this abstraction break anything?** If no, delete it.

## What Is Forbidden

- No ports/protocols at baseline (add only when justified per rules above).
- No application layer at baseline (add only when justified per rules above).
- No empty `__init__.py` files that exist only for package symmetry.
- No adapter logic that makes business decisions.
- No imports of external libraries beyond the standard library (except pytest in tests).
- No module-level mutable state.
- No structural elements that exist for architectural completeness rather than functional necessity.