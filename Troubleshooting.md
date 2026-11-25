# Troubleshooting

## Application does not start

- Confirm the supported Node.js version and dependencies are installed.
- Run the installer script again if dependencies are incomplete.
- Check whether port 5000 is occupied; the launcher may select another port.
- Review the terminal output and data/launcher.log where available.

## Cannot connect from a phone or second PC

- Confirm both devices are on the same trusted private Wi-Fi/LAN.
- Enable Local Network access in Settings.
- Use the current host IP and configured port or scan the LAN connection QR.
- Check Windows firewall rules and Wi-Fi client isolation.
- Ensure the host computer is powered on and the PMS process is running.
- Do not expose the port through public router forwarding.

## Room is not available

Check reservation dates, room type/capacity, existing stays and reservations, and whether the room is dirty, blocked, out of service or out of order. Resolve the underlying status before attempting assignment; do not bypass availability safeguards.

## Restaurant charge missing or duplicated

Check the restaurant order's settlement state and whether it was paid separately or posted to the guest folio. Use the reconciliation view and audit history. Do not manually create a second charge to compensate for a display issue.

## Email is not delivered

Verify SMTP host, port, TLS mode, username and app password with the provider. Use the test-email diagnostic and inspect server logs without exposing credentials.

## Restore or migration problem

Stop staff use, preserve the current database and backup package, and reproduce the issue on a copy. Do not repeatedly restore over the only production database. Record the application version and migration output for support.

## Tests fail

Run tests in an isolated checkout with a disposable database. Never run seed/test fixtures against live hotel data. Capture the failing test name and redacted log output when reporting a defect.
