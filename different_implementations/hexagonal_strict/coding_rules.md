# Strict Hexagonal Architecture — Coding Rules

## Style

- Separate packages (directories with `__init__.py`) for `domain/`, `application/`, `adapters/`.
- Domain layer uses only standard library imports. No imports from application or adapters.
- Application layer imports from domain only.
- Adapters import from domain (for ports and models). Never from application internals.

## Naming

- Entry point: `PricingUseCase.execute()` in `application/use_cases.py`.
- Domain service functions: `calculate_promotions`, `calculate_tax`, `calculate_shipping`, `assemble_result` in `domain/pricing_service.py`.
- Ports: `PromotionRepository`, `TaxRepository`, `ShippingRepository` as `Protocol` in `domain/ports.py`.
- Adapters: `InMemoryPromotionRepository`, `InMemoryTaxRepository`, `InMemoryShippingRepository`.
- Inbound adapter: `PricingAdapter.calculate_price()` — the external-facing entry point.

## Domain Rules

- All domain functions are pure. They accept data as parameters and return results. No I/O.
- Domain models are frozen dataclasses: `Order`, `LineItem`, `Money`, `Promotion`, `TaxRule`, `ShippingRule`, `Adjustment`, `AuditEntry`, `PricingResult`.
- `Money` is a value object wrapping `Decimal` with arithmetic operations.
- Domain exceptions inherit from a base `DomainError`. Specific exceptions: `ValidationError`, `PricingError`.
- The domain never catches exceptions from other layers (it has no knowledge of them).

## Port Rules

- Ports are `Protocol` classes with abstract method signatures only.
- Each port has the minimum number of methods needed by the domain.
- Port method signatures use only domain types — no adapter types leak into port definitions.
- Ports do not define implementation details (no connection strings, no file paths).

## Application Rules

- The use case class receives all ports via constructor injection.
- The `execute()` method: validates input → loads data through ports → calls domain services → returns result.
- The use case contains no business logic. It orchestrates.
- One use case class for pricing. Do not split into multiple use cases unless genuinely different user intents emerge.

## Adapter Rules

- Each outbound adapter implements exactly one port.
- Adapters are classes that hold their data source (in this experiment: in-memory lists/dicts).
- Adapters translate between their data format and domain types at the boundary.
- Inbound adapter constructs the use case with wired adapters and delegates to `execute()`.

## Data

- All domain models are frozen dataclasses.
- Monetary values use the `Money` value object throughout the domain.
- Adapters may use dicts or simpler structures internally but must convert to domain types at the port boundary.

## Audit Trail

- Audit entries are domain value objects produced by domain service functions.
- The domain service returns audit entries alongside pricing results.
- No adapter participates in audit assembly.

## Error Handling

- Input validation happens in the domain service (called by the use case).
- Domain raises `ValidationError` for invalid inputs, `PricingError` for business rule violations.
- Adapters do not catch domain exceptions — they propagate to the caller.
- No bare `except`.

## Testing Interface

- Tests may call `PricingAdapter.calculate_price()` for end-to-end tests.
- Tests may call `PricingUseCase.execute()` directly with mock/stub adapters.
- Tests may call domain service functions directly with constructed data (no mocks needed).
- Domain tests must not use any mocks — they test pure functions.

## Import Enforcement

| Module | May Import From |
|--------|----------------|
| `domain/*` | Standard library only |
| `application/*` | `domain/*`, standard library |
| `adapters/*` | `domain/*`, standard library |

Violations of this table are architectural errors, not style preferences.

## What Is Forbidden

- No domain imports from application or adapters.
- No application imports from adapters.
- No framework dependencies in domain or application.
- No I/O in domain layer (no file reads, no network, no clock access).
- No concrete adapter types referenced in application layer.
- No imports of external libraries beyond the standard library (except pytest in tests).
- No module-level mutable state.
- No service locators, no global registries, no auto-wiring.