# Monolithic Control Flow — Architecture

## Structural Approach

All pricing logic resides in a single module with one primary entry-point function. Conditional branches within this function handle every concern: promotion evaluation, tax calculation, shipping, and audit trail assembly.

## Module Layout

```
src/
    pricing.py          # All pricing logic: entry point + helpers
    models.py           # Data structures for input, output, and configuration
```

## Design Constraints

### Single Entry Point

One function accepts an order and all configuration (promotions, tax rules, shipping rules) and returns the complete pricing result. There is no dispatch, no strategy selection, and no pipeline assembly.

### Inline Decision Logic

All business decisions — eligibility checks, stacking, tax computation, shipping — are expressed as explicit conditional branches (`if`/`elif`/`else`) within the pricing function or its private helpers. Helpers are permitted only to reduce line count; they do not represent architectural boundaries.

### Flat Call Hierarchy

The call graph is shallow: the entry function calls private helpers, helpers do not call each other except for trivial utilities (e.g., rounding). There are no layers, no dependency injection, and no abstraction boundaries.

### Data In, Data Out

The entry function is a pure function. It receives all inputs as parameters and returns a result object. No module-level state, no singletons, no mutation of inputs.

### Configuration as Data

Promotion definitions, tax tables, and shipping rules are passed as plain data structures (lists of dataclasses/dicts). The pricing function reads them; it does not manage their lifecycle.

## How Extension Works

Adding a new promotion type means adding a new conditional branch in the promotion evaluation section. Adding a new tax rule means adding a branch in the tax section. There is no registration, no plugin system, and no polymorphism. The function grows.

## Audit Trail

The audit trail is assembled as a side-product of the main calculation. As each decision is made (promotion applied, promotion skipped, tax computed), an entry is appended to an in-progress audit list that is returned alongside the final price.