# Strategy / Object-Oriented — Architecture

## Structural Approach

Pricing behavior is decomposed into discrete strategy objects selected and composed at runtime. Each promotion type, tax rule, and shipping rule is an object that implements a common interface. The pricing engine selects applicable strategies and delegates calculation to them.

## Module Layout

```
src/
    engine.py           # Pricing engine: orchestration and strategy dispatch
    promotions.py       # Promotion strategy interface and implementations
    tax.py              # Tax strategy interface and implementations
    shipping.py         # Shipping strategy interface and implementations
    models.py           # Data structures for input, output, and configuration
```

## Design Constraints

### Strategy Interface per Concern

Each pricing concern defines a protocol (Python `Protocol` or abstract base class):

- **Promotion strategy** — determines eligibility and computes discount for a given order
- **Tax strategy** — computes tax for a given region and post-discount total
- **Shipping strategy** — computes shipping cost for a given order

Each concrete strategy implements one of these interfaces. The engine works only with the interface; it does not know which concrete strategy it is invoking.

### Engine as Orchestrator

The pricing engine:

1. Validates the order
2. Computes subtotals
3. Iterates promotion strategies in precedence order, checking eligibility and applying those that qualify (respecting stacking limits)
4. Delegates tax computation to the region's tax strategy
5. Delegates shipping computation to applicable shipping strategies
6. Assembles the final result and audit trail

The engine contains no business rules. All pricing decisions are made inside strategy objects.

### One Class per Variant

Each promotion type (percentage, fixed, BOGO), each regional tax rule, and each shipping rule is a separate class. No class handles more than one variant. Selection of which class to use is driven by configuration data (e.g., a promotion's type field maps to a strategy class).

### Strategy Registration

A simple mapping (dict) from type identifiers to strategy classes is defined in each concern module. The engine looks up the strategy class by type identifier and instantiates it with the rule's configuration. No service locator, no dependency injection framework.

## How Extension Works

Adding a new promotion type means writing a new class that implements the promotion strategy interface and adding it to the registration map. No existing strategy class is modified. The engine is not modified.

## Audit Trail

Each strategy is responsible for returning audit information alongside its result (applied/not applied, reason, monetary effect). The engine collects these into the final audit trail in execution order.