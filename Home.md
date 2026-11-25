# Nexuzy PMS Documentation Wiki

Welcome to the operator, administrator and deployment guide for Nexuzy PMS.

## Quick navigation

- [Application overview and scope](../ABOUT.md)
- [Installation and first-time setup](Installation-and-Setup.md)
- [Front desk, reservations and room operations](Front-Desk-and-Rooms.md)
- [Restaurant POS, tables, KOT and room service](Restaurant-POS-and-Tables.md)
- [Billing, GST, folios and reports](Billing-Finance-and-Reports.md)
- [Administration, staff, security and LAN](Administration-and-Security.md)
- [Backups, restore and deployment](Backup-and-Deployment.md)
- [Known gaps and roadmap](Roadmap-and-Feature-Status.md)
- [Troubleshooting](Troubleshooting.md)

## Application summary

Nexuzy PMS is a Node.js/Express and SQLite hospitality management application. It is designed to run locally on a property host. Staff can use the host computer, and administrators may enable private-LAN access for other authorised devices.

Core modules include setup, authentication, rooms, reservations, group bookings, stays, folios, restaurant, housekeeping, maintenance, cashier, inventory, night audit, reports, backup and settings.

## Read this before production use

This documentation describes the repository state and does not certify a particular hotel installation. Consult [the gap analysis](../GAP_ANALYSIS.md) for item-by-item status. Test the exact packaged build with a copy of the property's database before upgrading. Never run seed/test commands against production data.

## Version and support

The authoritative version is in the root package.json. Project site: https://nexuzy.in. Source and issue tracker: https://github.com/david0154/Nexuzy-PMS.

