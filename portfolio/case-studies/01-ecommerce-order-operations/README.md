# Case Study 01 — E-commerce Order Operations

**Status:** Workbook draft created; independent QA and formula tests still pending  
**Type:** Independent practice project using fictional records  
**Tools:** Microsoft Excel, Google Sheets; AI-assisted drafting with manual validation

## Business problem
A small online store needs one reliable place to track orders, payment collection, courier progress, returns and refunds.

## Draft workbook structure
- `Orders`: order details, order totals, payment method/status, courier tracking, delivery status and COD reconciliation.
- `Returns_Refunds`: return reasons, item condition, refund amount and refund status.
- `Daily_Summary`: order count, order value, courier status counts, COD collected/outstanding and refund totals.
- `Formula_Guide`: plain-language explanation of key formulas.
- `QA_Checklist`: manual validation steps and current review status.
- `Read_Me`: scope and limitations.

## Raw sample data
[Inspect the fictional order records](./data/orders_raw.csv).

## Key calculations
- Order total = Quantity × Unit Price − Discount + Delivery Fee.
- COD due = COD order total − amount collected, with a floor of zero.
- Summary metrics use COUNTA, SUM, COUNTIF and SUMIF.

## Quality assurance
The workbook includes dropdown validation for payment and courier status. The QA checklist is intentionally marked **Not yet reviewed** until formulas and reconciliation tests are checked in Excel or Google Sheets.

## Next validation steps
1. Compare at least three order totals with manual calculations.
2. Check that non-COD rows show zero COD due.
3. Reconcile COD collected + COD due against each COD order total.
4. Recalculate delivered, returned and in-transit counts manually.
5. Reconcile pending and processed refund totals against the return register.
6. Record test results and add screenshots before marking the project complete.

> This is an independent practice project, not paid client work. All customer aliases and transaction records are fictional. An AI-assisted first draft was manually structured; formula validation is still pending.
