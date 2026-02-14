# Pragmatic Hexagonal Architecture

## Structural Approach

Hexagonal architecture with strong application of KISS and DRY principles. The domain boundary is preserved — business logic remains pure and dependency-free — but unnecessary layers, indirection, and ceremony are removed wherever they add no value. If a port has exactly one implementation with no foreseeable alternative, the port is eliminated. If the application layer merely delegates without adding orchestration, it is collapsed into the domain.

## Module Layout

```
src/
    domain/
        models.py           # Entities, value objects
        pricing.py           # Pure domain logic: all pricing calculations
        exceptions.py        # Domain-specific exceptions
    adapters/
        pricing_adapter.py   # Entry point: wires data and calls domain
```

## Design Constraints

### Domain Layer — Same Standard, Less Ceremony

The domain layer follows the same purity rules as strict hexagonal:

- All functions are pure. No I/O, no framework imports.
- All models are immutable value objects.
- Business logic lives here and only here.

The difference: the domain does not define port interfaces. It accepts data as parameters. If the domain needs promotions, the caller passes promotions directly — there is no `PromotionRepository` protocol for the domain to declare when the only implementation is an in-memory list.

### No Application Layer (Unless Earned)

The application layer exists in strict hexagonal to orchestrate between ports and domain services. In this variant:

- If orchestration is trivial (load data → call domain → return result), there is no application layer. The adapter calls the domain directly.
- If orchestration becomes non-trivial (multiple domain calls, conditional flows, compensation logic), an application layer is introduced at that point — not before.

The application layer is earned by complexity, not assumed by convention.

### Adapter Layer — Thin and Direct

The adapter layer serves as the entry point:

- Accepts external inputs (in this experiment: function calls from tests)
- Translates inputs into domain types if needed
- Calls domain functions directly with all required data as parameters
- Returns the domain result

There is one adapter module, not a hierarchy of inbound/outbound directories. Splitting into inbound/outbound is warranted only when genuinely different external boundaries exist.

### Port Elimination Rule

A port (interface/protocol) is introduced only when:

- There are two or more real implementations, or
- A boundary is genuinely unstable (the implementation is expected to change), or
- Testing requires substitution of a side-effecting dependency

Since the pricing engine operates on in-memory data with no I/O, none of these conditions are met at baseline. Ports are added if and when the conditions change.

### DRY Over Symmetry

In strict hexagonal, each concern (promotions, tax, shipping) might have its own repository port, adapter, and domain service for symmetry. Here:

- If all configuration data can be passed as a single config parameter, there is one parameter — not three repository ports.
- If a helper function serves multiple concerns (e.g., rounding), it lives in one place, not duplicated per concern.
- Structural symmetry is not a goal. Minimizing code while preserving correctness is.

## How Extension Works

- New promotion type: add logic to `domain/pricing.py`. No adapter changes.
- New data source requirement (e.g., promotions from a database): introduce a port for that specific dependency at that time. Add an adapter implementing it. The domain gains one new parameter or protocol.
- New entry point: add a new adapter module. Domain is unchanged.

The key difference from strict hexagonal: you add architectural elements in response to real needs, not in anticipation of possible needs.

## Audit Trail

Same as strict hexagonal: the domain produces the audit trail as part of its pure computation. Audit entries are domain value objects returned in the pricing result.