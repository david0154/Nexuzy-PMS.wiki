# Roadmap and Feature Status

This page is a summary, not a substitute for the detailed [requirement gap analysis](../GAP_ANALYSIS.md). Status is based on repository documentation and the 2026-11-11 code-level audit; it is not a fresh deployment test.

## Available / documented

- First-run property and administrator setup.
- Reservations, availability checks, booking edits/cancellation/reinstatement and group staggered stays.
- Room types, room rack/status and check-in validation.
- Restaurant menu, POS order types, KOT rounds, separate settlement and room posting.
- Guest folio, advance ledger/receipts, checkout preview/confirmation, final invoice PDF and financial audit safeguards.
- Expense ledger, profit-and-loss reporting and system health.
- Staff users/roles, SMTP diagnostics, portable backup/restore and optional Google Drive sync.
- Opt-in private-LAN mode, per-device sessions, LAN QR connection and Docker/source deployment paths.

## Partial or needs more verification

- Room master: duplicate/archive/history, bulk tools, floor master and room-block scheduling.
- Table master: full CRUD/archive, visual drag/drop layout, table reservation conflicts and order transfer.
- Menu: add-on groups, scheduled availability, richer variants and outlet-level configuration.
- Housekeeping assignment/inspection and maintenance lifecycle.
- Custom role/permission matrix, attendance and staff scheduling.
- Expanded reports, bulk import/export, scheduled backup/retention and restore test reports.
- Installer/update application and device-specific responsive testing.

## Explicitly requested enhancements not certified as shipped

1. **Automatic room allocation at check-in:** recommend and assign the best eligible room using room type, capacity, dates, occupancy and readiness; allow authorised reassign/unassign with audit history.
2. **Per-table restaurant QR ordering:** unique table-bound QR codes, guest menu/order submission, staff approval and KOT integration.
3. **Per-room guest service QR:** unique room-bound ordering/service requests with secure token validation.
4. **Improved table master and availability:** table CRUD, area layout, reservation conflict checks, table state transitions and safe order transfer.
5. **Further UI refinement:** consistent accessible colour system, clearer empty/loading/error states and tested mobile/tablet layouts.

These items are documented as requirements, not represented as completed code changes in this documentation-only update.

## Priority suggestion

- **P0:** validate financial/security controls against the current code and real staging workflows; protect property data and credentials.
- **P1:** finish room auto-allocation/reassignment and room/table master workflows; implement secure room/table QR ordering end-to-end.
- **P2:** expand inventory/purchasing, reports, bulk operations, backup scheduling and installer/update experience.

## Acceptance criteria for room auto-allocation

- Recalculate availability at assignment time inside a transaction.
- Match room type, capacity, requested dates, occupancy and room readiness.
- Exclude blocked, out-of-order, out-of-service and occupied/conflicting rooms.
- Handle concurrent check-ins without double assignment.
- Provide manual override only to authorised roles, with reason and audit entry.
- Support safe room reassignment and unassignment with history and guest/folio consistency.

## Acceptance criteria for table/room QR

- QR token is random, opaque, revocable and bound server-side to a property and table/room.
- Guest-facing page exposes only the menu/service actions needed; no guest/folio/staff data.
- Server verifies token validity and table/room state for every order.
- Orders enter the same validated POS/KOT pipeline as staff-created orders.
- Staff can pause ordering, rotate a token and audit suspicious/duplicate submissions.
- Tests cover expired/revoked tokens, cross-property access, duplicate requests and unavailable tables/rooms.
