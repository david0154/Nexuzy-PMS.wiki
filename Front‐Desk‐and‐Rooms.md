# Front Desk, Reservations and Rooms

## Reservation lifecycle

The application supports reservation creation and availability checks, booking management, date/rate changes with price-difference confirmation, cancellation and reinstatement. Reservation records include status and audit/document history. Group bookings support independent room schedules and staggered room check-in/out.

## Availability and assignment

Availability checks and transactional overlap validation are important safeguards against double booking. Rooms marked blocked, out of service or out of order are excluded from sale in the audited build. Check-in validates the booking and room, records the staff member, and activates the guest folio.

**Automatic room assignment requirement:** choose a room only after rechecking the requested room type, capacity, dates, occupancy, maintenance/housekeeping state and existing reservations inside a transaction. If no eligible room exists, keep the booking unassigned and show a clear reason. Reassignment and unassignment must require permission, retain an audit trail and never silently change a checked-in guest's room.

The latest gap analysis does not certify a complete automatic room-allocation workflow. Treat automatic allocation, a full room-change history screen, bulk room tools and room block scheduling as incomplete until implemented and tested in the application.

## Room status and housekeeping

Room status and housekeeping readiness are separate concepts. A room should not be sellable merely because its previous guest checked out. The checkout process marks the room dirty and creates a housekeeping task in the audited feature set. Staff complete cleaning/inspection according to the property's operating procedure.

## Safe front-desk workflow

1. Search the guest/reservation and confirm dates, room type and guest count.
2. Recheck availability before confirming or assigning a room.
3. Verify advance/payment requirements and guest identity according to property policy.
4. At check-in, confirm room readiness and record the assigned room and staff user.
5. During the stay, post legitimate charges to the guest folio and use restaurant room-posting controls.
6. At checkout, review the complete bill preview and settlement before finalising.

## Group stays

Group bookings support a master booking with room-wise arrival/departure. Check in only the rooms whose guests have arrived and check out only the rooms that have departed. The group must not be closed while active rooms remain.
