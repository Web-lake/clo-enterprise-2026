<h1 align="center">Clo Enterprise 2026 - Document Management Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Clo Enterprise 2026 - document management, audit trails, role-based permissions, PDF export</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Clo Enterprise 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://web-lake.github.io/clo-enterprise-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a retention policy editor under Admin > Compliance that schedules automatic archival of documents older than a configurable number of days.
* Fixed an issue where PDF export dropped embedded font subsets when exporting documents with more than 200 pages.
* Improved search indexing speed by roughly 40 percent on repositories containing over 500,000 documents.
* Added CSV export to the Audit Log viewer so permission changes can be pulled into external reporting tools.
* Removed the legacy Clo Sync 2019 tray helper, which is now superseded by the built-in background indexer service.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4.2 | 2026-02-11 | Retention policy editor, PDF font fix, faster indexing |
| 2026.4.1 | 2026-01-20 | Audit log CSV export, permission inheritance fixes |
| 2026.4 | 2025-12-09 | Background indexer service, new storage layout |
| 2026.3.7 | 2025-10-28 | Batch PDF export, role cloning, OCR corrections |
| 2026.3.6 | 2025-09-15 | Audit viewer filters, LDAP sync improvements |

## Core features

* Central document repository with versioned check-in and check-out for all standard office file types.
* Immutable audit trails recording every view, edit, download, and permission change with user and timestamp.
* Role-based permissions with folder-level and document-level granularity.
* PDF export with selectable page ranges, watermarking, and batch queue support.
* Full-text search across document content and metadata, including scanned PDFs via OCR.
* Active Directory and LDAP synchronization for user accounts and group membership.
* Scheduled backup jobs that write compressed repository snapshots to local or network paths.
* Compliance reporting that exports audit summaries and retention status to PDF and CSV.
​
## Migration from previous versions

Clo Enterprise 2026 changes the on-disk repository layout to a content-addressed store, and the previous flat `\Data\Docs` structure is no longer read directly. The legacy Clo Sync tray helper has been removed, and permission inheritance rules stored in the old XML settings files are now held in the repository database, so custom override lists should be reviewed after upgrade.

Before upgrading, run a full backup from Admin > Backup or copy your existing `C:\ProgramData\Clo\` folder to a separate drive. After installing version 2026.4.2, open Admin > Migration and import the settings from the backup location; the import converts legacy repository paths and permission overrides automatically. Keep the backup until you have confirmed audit trails and role assignments are intact.

## FAQ

### Does upgrading to 2026.4.2 overwrite my existing role definitions?

No. Role definitions are imported from the previous settings store during migration and remain editable afterward. Only inheritance overrides require manual review.

### Can I run the migration import more than once?

Yes, Admin > Migration can be re-run against the same backup folder, but each run replaces imported settings. Take a fresh backup before re-running it.

### Which Windows Server versions host the repository database?

The repository database runs on the same host as the Clo Enterprise 2026 service. Supported hosts are Windows 10, Windows 11, and Windows Server 2022.

### How long are audit trail entries kept by default?
​
Audit entries are kept indefinitely unless a retention policy is configured under Admin > Compliance. Retention policy runs are themselves logged in the audit trail.

## Notes

Clo Enterprise 2026 is an independent product. Windows is a trademark of Microsoft Corporation. Other product names mentioned in these release notes are the property of their respective owners and are referenced for identification purposes only.

<!-- m:5ea6ace49c -->
