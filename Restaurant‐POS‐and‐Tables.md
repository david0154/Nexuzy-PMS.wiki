# Restaurant POS, Tables, KOT and Room Service

## Current restaurant workflows

The POS supports dine-in, takeaway, delivery and room-service order types. Menu management includes categories and dishes, prices, tax rates, station assignment, availability and archive controls. The POS includes a table floor view. Kitchen tickets can be created for new order rounds; cancellation and reprint actions are audited. Restaurant bills can be settled separately or eligible orders can be posted to an active guest folio.

## Table operations

The current requirement audit describes table records and a floor-plan view, but full table master CRUD/archive, drag-and-drop layout editing, merge/split, order transfer and robust reservation-conflict workflows are not all complete. Do not assume those capabilities are available until verified in the running build.

## QR ordering requirement

A complete room/table QR experience should use a stable, opaque identifier per room or table rather than trusting a guest-supplied room number. The QR landing page should resolve the identifier server-side, show the correct property/menu, validate that the room/table is active, and attach orders to the correct service context. Staff must be able to disable or rotate a compromised QR token. Guests should not gain access to folios, guest identity, staff controls or payment records through a QR link.

**Status:** this repository's documented current feature set includes LAN connection QR access, but that is different from a permanent QR ordering code for every restaurant table or hotel room. Per-table/per-room guest ordering QR is a requested enhancement and is not certified as implemented by the existing audit.

## Recommended service flow

1. Staff select the correct table or room-service destination.
2. Create an order and add menu items with notes/modifiers supported by the current menu model.
3. Send the appropriate KOT and prepare items.
4. Review the bill and settle by an accepted payment method, or post eligible charges to the active room folio.
5. Verify restaurant reconciliation to avoid charging a separately paid bill again at hotel checkout.

## Restaurant settlement safeguards

Room posting must verify an active stay, correct room/guest, unpaid eligible order and same property. The operation must be idempotent so retries cannot duplicate folio charges. Separately settled restaurant bills should remain excluded from checkout charges.
