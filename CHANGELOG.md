# Changelog

Version notes describe behavior and limits. Signed, notarized downloads and checksums are available on [GitHub Releases](https://github.com/DashSpeare/DashSpeareMac/releases).

## [0.2.0](https://github.com/DashSpeare/DashSpeareMac/releases/tag/v0.2.0) — 2026-12-28

Build **2** · macOS **26.5 or later** · English and Vietnamese.

### Licensing and capacity

- Pro licensing for one named user on up to two Macs, with license activation, status checks and deactivation in the app.
- Purchase recovery, license details and device management through the [License Manager](https://dashspeare.com/license-manager).
- Free includes 10 saved Analyses, 3 Reports and 3 pages per Report. Measures, calculated fields, cards and slicers remain unmetered. Existing work remains editable when a creation limit is reached.
- Pro removes these analysis and report capacity limits. Database connections, queries and the core workspace remain available in Free.
- Pro app access is perpetual. Includes 12 months of updates and email support; an optional extension adds 12 months without an automatic renewal. Coverage expiry does not revoke perpetual app access.

## [0.1.0] — 2026-12-27

Build **1** · macOS **26.5 or later** · English and Vietnamese.

### Added

- A native Mac workspace for saved connections, catalog browsing, SQL editing, query history, execution plans and result inspection.
- Result filtering, sorting, profiling and charts, with cancellation and engine-specific controls.
- Reviewed row edits on supported read/write connections.
- Relationships, measures and calculated fields for reusable analysis.
- Report pages with charts, tables, matrices, metric cards and interactive slicers.
- DashSpeare report files, PDF, PowerPoint and web-page exports.
- Local SQLite and DuckDB databases and supported CSV, Excel, JSON and Parquet workflows.
- SSH and proxy connection settings, encrypted connections and macOS Keychain credential storage.
- Optional contextual assistance with a visible context summary and approval for database reads.
- A built-in Sample Store with invented data for learning the workflow.

### Before relying on a workflow

- PostgreSQL and SQL Server are the main engines. Other engine capabilities and limits vary; read [database support](https://github.com/DashSpeare/DashSpeareMac/blob/main/docs/database-support.mdx) and the disclosure in the connection form.
- Production connections stay read-only. Staging opens read-only; temporary writes are available only for PostgreSQL, MySQL and SQL Server. Use restricted database permissions as well as app-level checks.
- Pending grid edits are lost if the app or Mac stops unexpectedly. Deleted rows cannot be recovered after commit through the editor.
- MongoDB and ClickHouse row deletes use the row key and do not detect every concurrent change.
- Scheduled exports and alerts require the app to remain open and the Mac awake; exports also require their connection to be connected.
- Extracts are not encrypted on disk. Shared report files can contain SQL and values; folder access controls who can read them. Team Folder behavior has not been established on every sync or file-server service.
- Row rules and hidden columns match by table name, including the same name in another database. Check their scope on the connection you are using.
- Power BI and Tableau file imports and exports have been exercised with invented sample files. Read [report exchange](https://github.com/DashSpeare/DashSpeareMac/blob/main/docs/report-exchange.mdx) for omissions, including row-level security on export. Validate totals after exchanging a report.
- DashSpeare 0.1.0 needs no license activation.

See the [documentation](https://github.com/DashSpeare/DashSpeareMac/blob/main/docs/index.mdx) for installation, privacy boundaries and troubleshooting.
