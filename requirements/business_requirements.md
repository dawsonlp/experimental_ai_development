# Business Requirements: Order Pricing and Promotions Rules Engine

**Document Type:** Business Requirements
**Audience:** Stakeholders, Product Owners
**Version:** 1.0

---

## 1. Overview

The system computes the final price for customer orders by applying promotions, discounts, taxes, and shipping rules. It must produce transparent, auditable pricing decisions and support a variety of customer segments, regional policies, and promotional strategies.

---

## 2. Core Pricing

### 2.1 Order Structure

An order consists of one or more line items. Each line item has:

- A unit price
- A quantity
- A product category (e.g., Electronics, Clothing, Food, Furniture)

### 2.2 Price Calculation

The system must compute:

- **Line item totals** — unit price × quantity for each line item
- **Subtotal** — sum of all line item totals before adjustments
- **Discount amounts** — reductions from applicable promotions
- **Tax amounts** — taxes applied after discounts
- **Shipping cost** — based on order characteristics
- **Final price** — the amount the customer owes after all adjustments

### 2.3 Calculation Output

For every order, the system must return:

| Output | Description |
|--------|-------------|
| **Final price** | The total amount owed |
| **Applied adjustments** | A list of every promotion, tax, and shipping charge applied, including the monetary effect of each |
| **Intermediate totals** | Subtotal, post-discount total, post-tax total — sufficient for independent verification |

---

## 3. Promotions

### 3.1 Percentage Discount

A flat percentage discount applied to eligible line items or the entire order.

- Eligibility may be restricted by product category, minimum order value, or customer segment.

### 3.2 Fixed Amount Discount

A fixed monetary discount applied to the order total or to specific line items.

- Eligibility may be restricted by product category, minimum order value, or customer segment.

### 3.3 Buy One Get One 50% Off (BOGO 50%)

When a customer purchases two or more qualifying items, the lowest-priced qualifying item receives a 50% discount.

- Eligibility rules define which items qualify (e.g., by category or specific product).
- If more than two qualifying items are present, the discount applies to every second item (sorted by price ascending), each at 50% off.

### 3.4 Promotion Eligibility

Each promotion defines its own eligibility criteria. Eligibility criteria may include any combination of:

- Product category restrictions
- Minimum order value thresholds
- Customer segment restrictions
- Regional restrictions
- Date/time validity windows (see Section 5)

### 3.5 Promotion Stacking

Multiple promotions may apply to a single order, subject to the following rules:

- **Stacking limit:** A configurable maximum number of promotions that may apply to a single order.
- **Precedence:** When more promotions are eligible than the stacking limit allows, promotions are applied in precedence order. Precedence is defined per promotion.
- **Application order matters:** Promotions are applied sequentially in precedence order. Each promotion operates on the running total after prior promotions have been applied.
- **No double-dipping:** A single line item may not receive the same promotion more than once.

---

## 4. Tax Rules

### 4.1 Basic Tax

Tax is calculated on the post-discount order total.

### 4.2 Regional Tax

Tax rules vary by customer region. The system must support:

- **Different tax rates** per region
- **Rounding rules** that vary by region (e.g., round half-up vs. round half-even, rounding to nearest cent vs. nearest five cents)
- **Category exemptions** — certain product categories may be tax-exempt in certain regions (e.g., food exempt from sales tax in some jurisdictions)

### 4.3 Tax Transparency

Every tax amount must be reported as a separate adjustment in the output, including which region's rules were applied and the effective rate.

---

## 5. Coupon and Promotion Validity

### 5.1 Expiration

Each promotion or coupon may have:

- A **start date** — the promotion is not valid before this date
- An **expiration date** — the promotion is not valid on or after this date

### 5.2 Invalidation

Promotions may be invalidated before their expiration date. An invalidated promotion must not be applied to any order, regardless of the expiration date.

### 5.3 Temporal Evaluation

The system must evaluate promotion validity against the order's pricing timestamp (the time at which the order is priced), not against any other time reference.

---

## 6. Shipping

### 6.1 Shipping Cost Calculation

Shipping cost is determined by order characteristics. The system must support:

- **Flat-rate shipping** — a fixed cost regardless of order contents
- **Threshold-based free shipping** — shipping is waived when the post-discount subtotal meets or exceeds a configurable threshold
- **Category-based surcharges** — additional shipping charges for items in specific categories (e.g., oversized items, hazardous materials)

### 6.2 Shipping Transparency

Shipping charges and any surcharges must appear as separate adjustments in the output.

---

## 7. Customer Segments

### 7.1 Segment Definitions

The system must support the following customer segments:

| Segment | Description |
|---------|-------------|
| **Standard** | Default segment for all customers |
| **VIP** | Loyalty or high-value customers |
| **Wholesale** | Bulk or business-to-business customers |

### 7.2 Segment-Specific Behavior

Customer segment may affect:

- **Promotion eligibility** — certain promotions are restricted to or excluded from specific segments
- **Pricing rules** — segments may receive different base discount rates (e.g., Wholesale receives a standing percentage discount before other promotions)
- **Shipping rules** — segments may have different free shipping thresholds or shipping rates
- **Stacking limits** — segments may have different promotion stacking limits

### 7.3 Segment Assignment

Each customer has exactly one segment. The segment is provided as a customer attribute on the order; the system does not determine or change segment membership.

---

## 8. Audit Trail

### 8.1 Purpose

The system must produce a detailed record of every pricing decision for each order. This record supports dispute resolution, compliance review, and operational debugging.

### 8.2 Audit Content

For every order priced, the audit trail must include:

- **Which rules were evaluated** — every promotion, tax rule, and shipping rule considered
- **Which rules applied** — and which did not, with the reason for exclusion (e.g., eligibility not met, expired, invalidated, exceeded stacking limit)
- **Application order** — the sequence in which applied rules were executed
- **Monetary effect** — the dollar amount of each applied adjustment
- **Running totals** — the order total after each adjustment step

### 8.3 Audit Integrity

The audit trail must be consistent with the final price. Replaying the audit trail's adjustments against the subtotal must produce the same final price.

---

## 9. Input Requirements

### 9.1 Order Inputs

| Field | Required | Description |
|-------|----------|-------------|
| Line items | Yes | At least one line item with unit price, quantity, and category |
| Customer segment | Yes | One of: Standard, VIP, Wholesale |
| Customer region | Yes | Region identifier for tax determination |
| Applicable promotion/coupon codes | No | Zero or more promotion identifiers to consider |
| Pricing timestamp | Yes | The date/time at which the order is being priced |

### 9.2 Validation

The system must reject invalid orders and report the reason. Invalid orders include:

- Orders with no line items
- Line items with non-positive price or non-positive quantity
- Unrecognized customer segment
- Unrecognized customer region
- Missing pricing timestamp

---

## 10. Business Rules Summary

The following precedence governs the pricing calculation:

1. Compute line item totals and subtotal
2. Apply eligible promotions in precedence order, respecting stacking limits
3. Compute taxes on the post-discount total using region-specific rules
4. Compute shipping charges based on post-discount subtotal and item categories
5. Compute final price as: post-discount total + taxes + shipping
6. Produce audit trail and output

---

## 11. Glossary

| Term | Definition |
|------|------------|
| **Adjustment** | Any modification to the order total: discount, tax, shipping charge, or surcharge |
| **Eligibility** | The set of conditions that must be met for a promotion to apply |
| **Final price** | The amount the customer owes after all adjustments |
| **Intermediate total** | A computed total at a specific stage of the pricing pipeline (e.g., post-discount, post-tax) |
| **Line item** | A single product entry in an order, with unit price, quantity, and category |
| **Precedence** | The defined priority ordering that determines which promotions apply when stacking limits are reached, and the order in which promotions are applied |
| **Pricing timestamp** | The authoritative time used to evaluate time-dependent rules |
| **Stacking** | The application of multiple promotions to a single order |
| **Subtotal** | The sum of all line item totals before any adjustments |