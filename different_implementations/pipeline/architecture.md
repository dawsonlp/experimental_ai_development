# Pipeline / Dataflow — Architecture

## Structural Approach

Pricing is modeled as a sequence of composable transformation steps. An order context flows through a pipeline of stages, each stage reading the current state, applying its transformation, and returning an updated state. The pipeline is assembled once and executed in order.

## Module Layout

```
src/
    pipeline.py         # Pipeline assembly and execution
    stages.py           # Individual stage functions
    models.py           # Data structures for input, output, context, and configuration
```

## Design Constraints

### Pipeline as a Sequence of Stages

The pricing calculation is expressed as an ordered list of stage functions. Each stage has the same signature: it accepts a pipeline context and returns an updated pipeline context. The pipeline executor calls each stage in sequence.

### Pipeline Context

A single context object carries all state through the pipeline:

- Original order and configuration (immutable)
- Running totals (evolving as stages execute)
- Applied adjustments list (appended to by each stage)
- Audit trail entries (appended to by each stage)

Each stage reads what it needs from the context and returns a new context with its updates. Stages do not communicate except through the context.

### Stage Independence

Each stage is a self-contained function. A stage does not call other stages. A stage does not know which stages came before or after it. A stage's correctness depends only on the context it receives.

### Fixed Stage Order

The pipeline order is defined in one place (the assembly function). The order is:

1. Validation
2. Line item totals and subtotal
3. Promotion evaluation and application
4. Tax calculation
5. Shipping calculation
6. Final price assembly

### No Conditional Stage Inclusion

All stages always execute. A stage that has nothing to do (e.g., no eligible promotions) returns the context unchanged. There is no dynamic stage selection or conditional pipeline construction.

## How Extension Works

Adding a new concern means writing a new stage function and inserting it at the correct position in the pipeline. Existing stages are not modified. Modifying an existing concern (e.g., changing tax logic) means editing only the relevant stage function.

## Audit Trail

Each stage appends its own audit entries to the context. The audit trail naturally reflects the pipeline execution order. The final stage collects the complete audit trail from the context into the result.