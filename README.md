# DashSpeare

Native SQL client, database management and business intelligence for Mac.

[Download for Mac](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.2.0/DashSpeare-0.2.0-2.dmg) · [Website](https://dashspeare.com/) · [Documentation](docs/index.mdx) · [Support](SUPPORT.md)

## Changelog

### 0.2.0 · Build 2 — December 28, 2026

Available for **macOS 26.5 or later**, on **Apple silicon and Intel**. English and Vietnamese. Developer ID signed and Apple notarized.

- Pro licensing for one named user on up to two Macs, with activation, status checks and deactivation in the app.
- [License Manager](https://dashspeare.com/license-manager) for purchase recovery, license details and device management.
- Free includes 10 saved Analyses, 3 Reports and 3 pages per Report. Existing work remains editable at the creation limit; Pro removes these capacity limits.
- Pro app access is perpetual, with 12 months of updates and email support. Optional coverage extensions add 12 months without automatic renewal.

[Full changelog](CHANGELOG.md) · [Release notes](https://github.com/DashSpeare/DashSpeareMac/releases/tag/v0.2.0) · [SHA-256 checksum](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.2.0/DashSpeare-0.2.0-2.dmg.sha256)

### 0.1.0 · Build 1 — December 27, 2026

First public release. Available for **macOS 26.5 or later**, on **Apple silicon and Intel**. English and Vietnamese. Developer ID signed and Apple notarized; no license activation required.

- Database connections, schema browsing, SQL editing, query history and execution plans.
- Result grids, column profiling, chart building and reviewed row edits on supported connections.
- Semantic relationships, measures, report pages, dashboards and interactive slicers.
- Local data files, report exchange, PDF and PowerPoint exports, and optional contextual assistance.

[Full changelog and known limitations](CHANGELOG.md) · [Release notes](https://github.com/DashSpeare/DashSpeareMac/releases/tag/v0.1.0) · [SHA-256 checksum](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.1.0/DashSpeare-0.1.0-1.dmg.sha256)

## Database queries, analysis and reports

DashSpeare brings database management, SQL development, data visualization and reporting into one native macOS workspace. Browse a schema, run SQL, inspect the result and use the same data in a chart or report.

![DashSpeare report dashboard on macOS with revenue charts, metric cards and region and channel slicers](docs/images/dashspeare-report-dashboard.webp)

*Report pages with charts, metrics and interactive filters. All screenshots show the built-in Sample Store with fictional data.*

### SQL editor and database management

Browse tables and schemas, write SQL with completion, reuse saved queries and inspect execution plans where supported. Filter, sort and copy rows in the result grid. Supported row edits are staged for review before commit.

![DashSpeare SQL client for Mac showing a query, database navigator and result grid](docs/images/dashspeare-sql-client.webp)

### Data visualization and business intelligence

Profile columns, inspect distributions and build charts from query results. Define relationships, measures and calculated fields for reuse in reports. Arrange charts, tables, matrices and metric cards on report pages, with slicers and linked selections.

![DashSpeare chart builder showing a time-series visualization and field configuration](docs/images/dashspeare-chart-builder.webp)

### Local analysis and report exports

Work with SQLite and DuckDB databases and supported CSV, Excel, JSON and Parquet files. Save DashSpeare reports or export PDF, PowerPoint and web pages. Import and export of other report formats have format-specific limitations; see the [report exchange guide](docs/report-exchange.mdx).

### Contextual assistance

Use an optional model on your Mac or a provider you configure. Review the context summary and approve database reads before sharing context. Core database, chart and report workflows do not require an assistant provider.

## Database support

**PostgreSQL and SQL Server** are the main database workflows for 0.1.0. DashSpeare also offers local SQLite and DuckDB workflows, MySQL and MariaDB connections, and connections across other database families.

Catalog browsing, SQL dialects, editing, cancellation and service support differ by engine. Check the [database support guide](docs/database-support.mdx) for the operations and server versions you need.

## Installation

1. Download the [DMG](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.1.0/DashSpeare-0.1.0-1.dmg) and matching [checksum](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.1.0/DashSpeare-0.1.0-1.dmg.sha256).
2. Open the DMG and drag **DashSpeare** to **Applications**.
3. Open the app and choose **Try the Sample Store**, or **File ▸ New Connection…** to connect a database.

See [download verification and updates](docs/installation.mdx) and the [quickstart](docs/quickstart.mdx). To check for a new version, choose **DashSpeare ▸ Check for Updates…**.

## Documentation

| Database work | Analysis and reporting | Privacy and support |
| --- | --- | --- |
| [Connections, SSH and TLS](docs/connections.mdx) | [Charts and reports](docs/reports.mdx) | [Privacy and safety](docs/privacy-and-safety.mdx) |
| [SQL queries and row edits](docs/querying.mdx) | [Data files and exports](docs/data-files.mdx) | [Contextual assistant](docs/assistant.mdx) |
| [Database support](docs/database-support.mdx) | [Report exchange](docs/report-exchange.mdx) | [Troubleshooting](docs/troubleshooting.mdx) |

## Data safety

New connections open read-only by default. Production connections stay read-only; temporary staging writes are limited to supported engines. Use database accounts with appropriate permissions as well as app-level controls.

Passwords and provider keys are stored in macOS Keychain. Exports, shared reports and external model requests can contain database values. Review their scope and destination before sharing.

## Support and feedback

[Report a bug](https://github.com/DashSpeare/DashSpeareMac/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/DashSpeare/DashSpeareMac/issues/new?template=feature_request.yml) · [Contact support](SUPPORT.md) · [Report a security issue privately](SECURITY.md)

Public issues must not contain credentials, private server addresses or customer data. For help, email **support@dashspeare.com**.

DashSpeare is proprietary software. This repository provides official downloads, documentation, release notes and the update feed. Application source code is not distributed here.
