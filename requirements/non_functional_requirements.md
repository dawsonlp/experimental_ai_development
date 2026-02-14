# Non-Functional Requirements: Order Pricing and Promotions Rules Engine

**Document Type:** Non-Functional Requirements
**Audience:** Product Owners, Architects, Engineers
**Version:** 1.0

---

## 1. Overview

This document defines the non-functional requirements for the Order Pricing and Promotions Rules Engine. These requirements apply equally to all structural variants and establish the quality attributes the system must satisfy independent of its internal architecture.

---

## 2. Performance

### 2.1 Single Order Latency

The system must compute the final price for a single order within **50 milliseconds** (wall-clock time), including all promotion evaluation, tax calculation, shipping computation, and audit trail generation.

This budget applies to orders of typical complexity:

- Up to 20 line items
- Up to 10 candidate promotions
- One customer segment and one region

### 2.2 Batch Throughput

The system must be capable of pricing **1,000 orders per second** when processing orders in batch. Orders within a batch are independent and may be processed concurrently.

### 2.3 Large Order Handling

Orders containing up to **100 line items** with up to **20 candidate promotions** must complete within **200 milliseconds**.

### 2.4 Performance Stability

Performance must not degrade by more than **20%** as the number of configured promotions, tax rules, or shipping rules increases from the baseline set to **5× the baseline set**.

---

## 3. Correctness

### 3.1 Monetary Precision

All monetary values must be represented with sufficient precision to avoid rounding drift across calculation steps.

- Internal calculations must use at minimum **4 decimal places** of precision.
- Final output values must be rounded to **2 decimal places** using the rounding rule specified by the applicable region (see Business Requirements §4.2).
- Rounding must occur only at output boundaries, not at intermediate steps, unless intermediate rounding is required by a region's tax rules.

### 3.2 Determinism

Given identical inputs (order, promotions, tax rules, shipping rules, and pricing timestamp), the system must produce **identical outputs** on every invocation. There must be no dependence on execution order randomness, thread scheduling, or mutable shared state.

### 3.3 Audit Consistency

The audit trail must be mathematically consistent with the final price. Specifically:

- Starting from the subtotal and replaying each adjustment in the audit trail must yield the reported final price.
- No adjustments may be present in the audit trail that are not reflected in the final price, and vice versa.

---

## 4. Data Constraints

### 4.1 Monetary Values

- Unit prices: non-negative, maximum **$999,999.99**
- Quantities: positive integers, maximum **10,000** per line item
- Discount percentages: **0% to 100%** inclusive
- Tax rates: **0% to 100%** inclusive

### 4.2 Order Limits

- Minimum **1** line item per order
- Maximum **100** line items per order
- Maximum **50** candidate promotions per order

### 4.3 Promotion Configuration

- Stacking limit: configurable, minimum **1**, maximum **20**
- Precedence values: unique integers within a given evaluation context
- Date ranges: start date must be before or equal to expiration date

### 4.4 Region Configuration

- Tax rates: defined per region, per product category
- Rounding rules: one of a defined set (round half-up, round half-even, round to nearest five cents)
- At least one default region must exist

---

## 5. Testability

### 5.1 Shared Test Suite

All structural variants must pass the same shared test suite. The test suite is the authoritative specification of correct behavior.

### 5.2 Test Isolation

The pricing engine must be testable without external dependencies. No database, network service, file system access, or clock dependency may be required to execute the test suite.

- Time-dependent behavior must be testable by injecting the pricing timestamp as an input parameter.
- Promotion, tax, and shipping rule configurations must be passable as in-memory data structures.

### 5.3 Intermediate Observability

The system must expose intermediate totals (subtotal, post-discount total, post-tax total) in its output to enable fine-grained test assertions at each stage of the calculation.

### 5.4 Audit Replay Testing

It must be possible to write tests that replay the audit trail and verify it produces the same final price, independent of the pricing engine itself.

---

## 6. Reliability

### 6.1 Input Validation

The system must validate all inputs before processing and return clear, specific error messages for invalid inputs. Invalid inputs must never cause unhandled exceptions, undefined behavior, or partial results.

### 6.2 Graceful Handling of Edge Cases

The system must handle the following without error:

- An order where no promotions are eligible
- An order where all promotions are expired or invalidated
- A promotion whose discount would exceed the order total (the order total must not go below zero)
- A line item with quantity of 1 in a BOGO promotion (no discount applies)
- A region with a 0% tax rate
- An order where the free shipping threshold is exactly met

### 6.3 No Partial Results

The system must either return a complete, correct pricing result or return an error. It must never return a partial result (e.g., a final price without an audit trail, or an audit trail that is incomplete).

---

## 7. Maintainability

### 7.1 Structural Consistency

Each implementation variant must maintain internal structural consistency throughout its evolution. Changes must follow the variant's defined architectural pattern and coding rules.

### 7.2 Change Locality

When a single business rule changes (e.g., a new promotion type is added), the implementation should require changes in a small, predictable set of locations. This is not enforced programmatically but is a measured quality attribute of the experiment.

### 7.3 Regression Resistance

After any change, the full test suite must continue to pass. Regressions introduced during a change count against the variant's cost-to-test-pass metric.

---

## 8. Extensibility

### 8.1 New Promotion Types

The system must be structured so that adding a new promotion type does not require modification of existing promotion logic. New types may require new code, but existing promotion calculations must remain untouched.

### 8.2 New Regions

Adding a new region with its own tax rates, rounding rules, and exemptions must not require changes to the core pricing logic.

### 8.3 New Customer Segments

Adding a new customer segment must not require changes to existing segment-specific rules. Existing segments' behavior must be unaffected.

### 8.4 New Shipping Rules

Adding a new shipping rule type (e.g., weight-based shipping) must be possible without modifying existing shipping calculations.

---

## 9. Portability and Dependencies

### 9.1 Language

All implementations must be written in **Python 3.13.x**.

### 9.2 Dependency Minimalism

Implementations should minimize external dependencies. The pricing engine's core logic must not depend on frameworks, web servers, or database drivers.

Permitted dependencies:

- Python standard library
- Test framework (pytest)
- Type checking tools (optional)

Additional dependencies require explicit justification.

### 9.3 No External Services

The pricing engine must operate entirely in-process. It must not require network calls, database connections, file I/O, or any external service to compute a price.

---

## 10. Security

### 10.1 Input Bounds

The system must enforce input bounds (Section 4) to prevent resource exhaustion from adversarial or malformed inputs.

### 10.2 No Code Injection

Promotion rules, tax rules, and shipping rules must not be defined as executable code strings (e.g., `eval()` or dynamic code generation). Rule evaluation must use structured data and defined evaluation logic.

---

## 11. Observability

### 11.1 Structured Output

All output (pricing result, audit trail, error messages) must be structured data (e.g., dictionaries, dataclasses, or equivalent). No output should require string parsing to consume programmatically.

### 11.2 Error Reporting

Error messages must identify:

- Which validation rule was violated
- Which input field is invalid
- The invalid value (when safe to include)

---

## 12. Constraints Summary

| Attribute | Requirement |
|-----------|-------------|
| Single order latency | ≤ 50 ms (typical order) |
| Batch throughput | ≥ 1,000 orders/sec |
| Large order latency | ≤ 200 ms (100 items, 20 promotions) |
| Monetary precision | 4 decimal places internal, 2 decimal places output |
| Determinism | Identical inputs → identical outputs, always |
| External dependencies | None at runtime |
| Language | Python 3.13.x |
| Max line items | 100 per order |
| Max candidate promotions | 50 per order |
| Max stacking limit | 20 |