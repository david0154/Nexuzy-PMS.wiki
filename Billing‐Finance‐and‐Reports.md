# Billing, GST, Folios and Reports

## Guest folio

A guest folio is the chronological account of approved room and service charges, taxes, payments, advances, refunds and adjustments. The application records source/reference information and supports reversal/adjustment records rather than silently rewriting posted financial history.

## Advances and booking documents

The application distinguishes quotations/pro forma documents, booking confirmations, advance receipts, payment receipts, final tax invoices and credit/refund records. Confirmation conditions can depend on the configured advance policy. Multiple advance payments and payment methods are supported in the audited feature set.

## Checkout

The checkout flow provides a bill preview with charges, tax, restaurant references, discounts/credits/refunds and settlement information. Staff confirmation snapshots the bill. Checkout is guarded against unexplained outstanding balances unless an authorised override policy applies. The folio is locked after checkout and corrections use controlled reversal/credit-note paths.

## Restaurant reconciliation

Restaurant bills paid separately must not be charged again at hotel checkout. Eligible room-posted restaurant orders should appear once in the folio. The repository documents a restaurant reconciliation endpoint and checkout reconciliation summary.

## GST and invoices

Server-generated PDFs include property invoice details and tax breakdown based on configured property and menu/room tax settings. Configure GSTIN, HSN/SAC and tax treatment only after review by a qualified Indian tax professional. This software documentation is not tax or legal advice.

## Expenses and profitability

The expense ledger records operating costs such as salaries, groceries, utilities and maintenance, with category/vendor/payment mode and period totals. Reports include profit and loss with revenue excluding GST, taxes, expenses, monthly profit and margin for a selected date range.

## Reports

The application includes dashboard and operational/financial reports, but the gap analysis identifies missing or partial dedicated reports such as booking conversion, table utilisation, KOT timing, housekeeping downtime, expanded stock movement and some reconciliation exports. Consult [Roadmap and Feature Status](Roadmap-and-Feature-Status.md).
