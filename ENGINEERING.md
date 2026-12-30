# Three ecommerce decisions

Original project by Aswan Alhamdani — [AswanAlhamdani.com](https://aswanalhamdani.com/)

## 1. What should stop an inventory update?

A matching SKU is only the first check. Match the inventory item to the correct location and verify that both counts represent available stock from comparable times. An old export can make a legitimate sale look like a discrepancy.

**Decision** — Keep mismatches in a review queue. Missing data stays unknown. An operator can check the location and obtain a fresh count before any adjustment.

**Trade-off** — The review takes time, but a missing row cannot silently set stock to zero. The demo generates no store writes.

[Input contracts](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/blob/main/docs/input-contracts.md) · [Recount test](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/blob/main/compare.cjs)

## 2. Can a balanced order still be wrong?

A customer can defer a refundable core charge. The amount paid today may match even if the ERP lost the future obligation.

**Decision** — Reconcile the deferred lines separately. Hold fulfillment if an obligation is missing or duplicated. When a response goes missing, query the original reference before retrying.

**Trade-off** — A hold adds a step to fulfillment. It preserves the opportunity to recover a missing charge without duplicating the order. A production integration also needs persistent identifiers and concurrency controls.

[Design record](https://github.com/aswanalhamdani/shift-parts/blob/main/decisions.md) · [Order tests](https://github.com/aswanalhamdani/shift-parts/blob/main/rules.test.js)

## 3. What does a calendar timeout mean for a paid booking?

A recorded payment and a confirmed booking answer different questions. A timeout leaves the calendar result unknown.

**Decision** — Keep the payment against the original order. Verify the hold before confirming availability. At the scheduled start, route unresolved captured funds to refund review.

**Trade-off** — A customer can spend time in a pending state. The workflow avoids promising a slot that the calendar never confirmed.

[State model](https://github.com/aswanalhamdani/reserveflow-commerce-orchestration/blob/main/docs/architecture.md) · [Boundary tests](https://github.com/aswanalhamdani/reserveflow-commerce-orchestration/blob/main/tests/engine.test.cjs)

[Back to profile](https://github.com/aswanalhamdani)
