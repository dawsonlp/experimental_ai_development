# Rule Table / Data-Driven Interpreter — Coding Rules

## Style

- Four modules: `interpreter.py` (engine), `conditions.py` (condition evaluation), `effects.py` (effect application), `models.py` (data structures).
- No classes for business logic. Use functions. Use dataclasses for data.
- The interpreter, condition evaluator, and effect applicator are functions, not classes.

## Naming

- Entry point: `calculate_price` in `interpreter.py`.
- Condition evaluator: `evaluate_conditions(conditions, context) -> bool`.
- Effect applicator: `apply_effect(effect, context) -> EffectResult`.
- Rule model: `Rule` dataclass with fields: `rule_type`, `conditions`, `effect`, `precedence`, `stacking_group`, `valid_from`, `valid_to`, `active`, `description`.

## Rule Data Format

- Rules are frozen dataclasses or plain dicts with a defined schema.
- Conditions are lists of dicts: `{"field": str, "op": str, "value": any}`.
- Effects are dicts: `{"type": str, ...params}`.
- No callables, no lambdas, no code strings in rule data.

## Condition Evaluator

- A single function that iterates condition expressions and evaluates each against the context.
- Supported operators are a fixed set: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `not_in`.
- Field resolution: dot notation (e.g., `line_item.category`) is resolved by the evaluator from the context.
- Compound conditions (`and`, `or`) are supported by nesting.
- Adding a new operator requires a new branch in the evaluator. This should be rare.

## Effect Applicator

- A single function with a match on `effect["type"]`.
- Each effect type is a branch that computes and returns a monetary adjustment.
- The applicator is pure: it receives the current state and returns the adjustment. No mutation.
- Adding a new effect type means adding one branch.

## Interpreter Loop

- `calculate_price` validates inputs, builds the evaluation context, then runs rules through the interpret loop.
- The loop: filter by rule type → sort by precedence → evaluate conditions → apply effects → enforce stacking limits → record audit.
- The loop is the same for all rule types. Rule-type-specific behavior exists only in the effect applicator.

## Data

- All inputs are immutable. Use frozen dataclasses.
- The evaluation context is built once from the order and configuration, then passed to conditions and effects.
- Monetary values use `Decimal`.

## Audit Trail

- The interpreter loop records an audit entry for every rule evaluated: rule description, conditions met (bool), applied (bool), skip reason, monetary effect, running total.
- The audit trail is a list built during the loop and included in the result.

## Error Handling

- Validate inputs at the top of `calculate_price`.
- Raise `PricingError` for invalid inputs.
- Raise `RuleError` for malformed rules (unknown operator, unknown effect type, invalid field reference).
- No bare `except`.

## Testing Interface

- `calculate_price` is the primary public function.
- `evaluate_conditions` and `apply_effect` may be tested independently with constructed contexts.
- Rule data for tests is constructed inline — no external files.

## What Is Forbidden

- No rule-specific functions or classes (no `apply_percentage_discount` function separate from the effect applicator).
- No executable code in rule definitions (`eval`, `exec`, lambdas, callables).
- No dynamic code generation.
- No imports of external libraries beyond the standard library (except pytest in tests).
- No module-level mutable state.