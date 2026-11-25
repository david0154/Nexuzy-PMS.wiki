# Installation and First-Time Setup

## Requirements

- 64-bit Windows, Linux or macOS for the source scripts; Docker is also supported.
- A supported Node.js runtime as declared in package.json (currently Node.js >=18.17).
- For a desktop-style app window, Chrome, Edge, Brave or Chromium is used when available; otherwise the launcher falls back to the default browser.

## Windows from source

1. Download or clone the repository.
2. Run install.bat.
3. Start with start.bat or the Nexuzy PMS desktop shortcut.
4. On first launch, complete the setup wizard.

## Linux and macOS from source

    chmod +x install.sh start.sh
    ./install.sh
    ./start.sh

## Docker

    docker compose up -d

Open http://localhost:5000 and complete first-time setup. Confirm the compose volume and backup strategy before using real property data.

## First-time setup wizard

The production setup flow creates the local database and asks for property details such as property name, address, contact information, optional GSTIN and logo, bank/UPI details, tax settings and the first administrator account. Use a unique strong administrator password and keep the credentials in a secure password manager.

## Demo data

For evaluation only, npm run seed creates demonstration data. Do not run it against a live hotel database. Demo credentials are not suitable for production and must never be reused.

## Port selection

The default target is port 5000. The desktop launcher can try subsequent ports when the default is occupied and records the selected port in runtime metadata. Check the startup log if the application opens on a different port.

## Upgrade checklist

1. Schedule a maintenance window and stop staff activity.
2. Create and verify a fresh .nxp backup.
3. Keep a copy of the current application and database.
4. Apply the new release using its documented upgrade procedure.
5. Run npm run migrate where the release instructions require it.
6. Run npm run lint, npm test and npm run verify in a test/release workspace, not against live data.
7. Verify login, room availability, booking, POS, folio, invoice PDF and backup restore before reopening.
