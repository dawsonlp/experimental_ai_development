# Rule Table / Data-Driven Interpreter — Architecture

## Structural Approach

All pricing logic is expressed as declarative rule data evaluated by a generic interpreter engine. Promotions, tax rules, and shipping rules are rows in rule tables — structured data with conditions and effects. The engine iterates rules, evaluates conditions against the order, and applies effects. No rule-specific code exists; the engine is general-purpose.

## Module Layout

```
src/
    interpreter.py      # Generic rule evaluation engine
    conditions.py       # Condition evaluator: interprets condition expressions
    effects.py          # Effect applicator: interprets effect expressions
    models.py           # Data structures for rules, input, output, and configuration
```

## Design Constraints

### Rules as Data

Every pricing rule (promotion, tax, shipping) is a data structure with:

- **Type** — what kind of rule (promotion, tax, shipping)
- **Conditions** — a list of condition expressions that must all be true for the rule to apply (e.g., `{"field": "category", "op": "in", "value": ["Electronics", "Clothing"]}`)
- **Effect** — what happens when the rule applies (e.g., `{"type": "percentage_discount", "value": "10"}`)
- **Metadata** — precedence, stacking group, validity dates, description

Rules are not code. They contain no lambdas, no callables, no executable strings. They are pure structured data.

### Generic Interpreter

The interpreter does not know about specific promotion types, tax jurisdictions, or shipping policies. It knows how to:

1. Evaluate a list of condition expressions against an order context
2. Apply an effect expression to produce a monetary adjustment
3. Respect rule metadata (precedence, stacking, validity)

The interpreter is the same regardless of how many rule types exist.

### Condition Language

Conditions use a small, fixed vocabulary of operators:

- Comparison: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`
- Set membership: `in`, `not_in`
- Logical: `and`, `or` (for compound conditions)

Conditions reference fields from the order context (e.g., `customer_segment`, `region`, `subtotal`, `line_item.category`). The condition evaluator resolves field references and applies operators. No new code is needed for new conditions — only new data.

### Effect Types

Effects use a fixed set of effect types:

- `percentage_discount` — reduce by a percentage
- `fixed_discount` — reduce by a fixed amount
- `bogo_half_off` — apply BOGO 50% logic
- `tax` — apply a tax rate with a specified rounding rule
- `flat_shipping` — apply a flat shipping charge
- `free_shipping_threshold` — waive shipping if threshold met
- `category_surcharge` — apply a surcharge for specific categories

Adding a genuinely new effect type requires adding a case to the effect applicator. Adding a new rule that uses existing effect types requires only new data.

### Evaluation Order

The interpreter processes rules in a defined order:

1. Filter rules by type (promotions first, then tax, then shipping)
2. Within each type, sort by precedence
3. Evaluate conditions for each rule
4. Apply effects for qualifying rules, respecting stacking limits

## How Extension Works

Adding a new promotion with existing condition and effect types means adding a new rule data entry. No code changes. Adding a new effect type means adding one branch to the effect applicator. The interpreter and condition evaluator remain unchanged.

## Audit Trail

The interpreter naturally produces audit data as it evaluates: for each rule, it records whether conditions were met, whether the rule was applied or skipped (and why), and the monetary effect. The evaluation loop is the audit loop.