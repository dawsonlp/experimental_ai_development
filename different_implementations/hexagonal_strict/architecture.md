# Strict Hexagonal Architecture

## Structural Approach

Full ports-and-adapters implementation with explicit boundaries between domain, application, and infrastructure layers. Every external concern is abstracted behind a port (interface). The domain layer has zero knowledge of the outside world. The application layer orchestrates through ports. Adapters provide concrete implementations.

## Module Layout

```
src/
    domain/
        models.py           # Entities, value objects, domain events
        pricing_service.py  # Pure domain logic: promotion, tax, shipping calculations
        ports.py            # Inbound and outbound port definitions
        exceptions.py       # Domain-specific exceptions
    application/
        use_cases.py        # Application service: orchestrates domain through ports
    adapters/
        inbound/
            pricing_adapter.py  # Inbound adapter: accepts requests, calls use case
        outbound/
            promotion_repository.py  # Outbound adapter: provides promotion data
            tax_repository.py        # Outbound adapter: provides tax rule data
            shipping_repository.py   # Outbound adapter: provides shipping rule data
```

## Design Constraints

### Domain Layer (Innermost)

The domain layer contains:

- **Entities and value objects** — `Order`, `LineItem`, `Money`, `Adjustment`, `AuditEntry`, `PricingResult`
- **Domain service** — pure functions that compute prices given all required data as parameters. No I/O, no ports, no framework imports.
- **Port definitions** — interfaces (Protocols) that the domain declares for data it needs but does not fetch

The domain layer imports nothing from application or adapters. It defines what it needs; other layers provide it.

### Application Layer (Middle)

The application layer contains:

- **Use cases** — orchestrate the pricing workflow by loading data through outbound ports, calling domain services, and returning results through inbound ports
- The use case receives port implementations via constructor injection

The application layer imports from domain only. It never imports from adapters.

### Adapter Layer (Outermost)

Adapters implement the ports defined by the domain:

- **Inbound adapters** — translate external requests into domain calls (in this experiment: direct function calls from tests, not HTTP)
- **Outbound adapters** — provide data to the domain. In this experiment, they wrap in-memory data structures to satisfy port interfaces

Adapters import from domain (for port interfaces and models). They never import from application internals.

### Port Definitions

Ports are Python `Protocol` classes defined in the domain layer:

- `PromotionRepository` — provides promotion rules
- `TaxRepository` — provides regional tax rules  
- `ShippingRepository` — provides shipping rules

Each port defines the minimal interface needed by the domain. Ports are named from the domain's perspective (what the domain needs), not from the adapter's perspective (what the adapter provides).

### Dependency Rule

Dependencies point inward only:

```
Adapters → Application → Domain
```

No layer may import from a layer further out. The domain is self-contained.

## How Extension Works

- New promotion type: add domain logic in `pricing_service.py`, add new value objects if needed in `models.py`. No adapter changes unless the data shape changes.
- New data source: add a new outbound adapter implementing an existing port. Domain and application layers are unchanged.
- New entry point: add a new inbound adapter. Domain and application layers are unchanged.

## Audit Trail

The domain service produces the audit trail as part of its pure computation. Audit entries are domain value objects. The audit trail flows outward through the application layer and inbound adapter as part of the pricing result. No adapter logic is involved in audit assembly.