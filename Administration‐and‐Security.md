# Administration, Staff, Security and Local Network

## Staff access

Administrators can create staff logins, assign roles, activate/deactivate accounts and reset passwords. Server-side role checks protect sensitive routes. Deactivation revokes that user's sessions in the audited build. Use individual accounts and least-privilege roles; never share the administrator account.

Granular permission-matrix editing and custom role CRUD are not fully implemented according to the requirement audit.

## System settings and health

Settings include property identity, staff access, backups, email, local network, desktop shortcut, update information and uninstall controls. The system health view reports database, storage, backup, SMTP, network and background-job status available in this build.

## SMTP

The mail module uses Nodemailer and supports common SMTP providers and custom mail servers. Configure SMTP credentials privately and use the built-in test-email diagnostic. Never commit credentials to source control.

## Local network mode

LAN access is disabled by default and can be enabled by an administrator in Settings. Staff devices on the same trusted private network connect to the host's URL/QR and sign in with their own accounts. The host owns the database; client devices do not maintain a writable copy.

- Keep the configured port limited to trusted private networks.
- Do not forward the PMS port from a public router.
- Plain HTTP on a private LAN is not encrypted; use an appropriate HTTPS reverse-proxy/certificate design if required by the property's security policy.
- Disable LAN access when it is not needed.
- Review active sessions and revoke lost or untrusted devices.
- On Windows, the repository includes enable-lan-firewall.bat for the documented private-network firewall rule.

## Audit and data protection

Financial and important status actions are audited. Audit coverage is not exhaustive for every master-data operation. Keep database files, uploaded guest/property documents and backups private. Apply least privilege to operating-system accounts and protect backup destinations.

## Security reporting

Follow the repository's [SECURITY.md](../../SECURITY.md) for responsible disclosure. Do not publish credentials, guest data or exploitable details in public issues.
