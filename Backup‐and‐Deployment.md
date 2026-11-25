# Backups, Restore and Deployment

## Portable .nxp backup

The application supports exporting a complete property snapshot as a checksum-protected .nxp package from Settings & Backup. To restore on another computer, open Settings & Backup, select the package and use the restore workflow.

Before restoring, confirm the target property and take a separate copy of its current database. Keep backup files encrypted or in access-controlled storage. Test restoration periodically on a non-production machine.

## Google Drive backup

The application includes Google Drive sync to a designated folder. Configure the folder and credentials in the application settings, then test a backup and verify the resulting file in the destination account.

## Deployment options

- Windows source install: install.bat / start.bat.
- Linux/macOS source install: install.sh / start.sh.
- Docker: docker compose up -d.
- Linux systemd service example: deploy/nexuzy-pms.service.
- Installer packaging scripts: npm run build:installer and npm run build:installers where platform build prerequisites are installed.

## Verification commands

    npm run migrate
    npm run lint
    npm test
    npm run release:package
    npm run verify

Run tests and seed commands only in an isolated disposable/test database. Never run destructive test fixtures against a hotel's production database.

## Release workflow

The repository contains GitHub Actions CI and tagged release workflows. The release workflow builds platform assets and checksums for version tags. Read [CHANGELOG.md](../../CHANGELOG.md) and [installer/README.md](../../installer/README.md) for the current build details.

## Data that must not be committed

Do not commit .env, live data/, real guest documents, production databases, private keys, SMTP/API credentials or operational backups containing customer data. The repository's package/ignore rules should be reviewed before every release.
