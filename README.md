<p align="center">
  <img src="docs/images/app-icon.png" alt="DashSpeare app icon" width="112" />
</p>

<h1 align="center">DashSpeare</h1>
<p align="center"><strong>The native data workspace for Mac — from database to insight.</strong></p>
<p align="center">Connect to your data. Write a query. Explore the result. Build a report.<br />Keep the whole workflow in one Mac app.</p>

<p align="center">
  <a href="https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.1.0/DashSpeare-0.1.0-1.dmg">Download 0.1.0</a> ·
  <a href="docs/index.mdx">Documentation</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://dashspeare.com">Website</a>
</p>

**Available now: 0.1.0 · Build 1 · macOS 26.5+**

Universal app for **Apple silicon and Intel**, with **English and Vietnamese**. Developer ID signed and Apple notarized. No license activation required.

[Release notes](https://github.com/DashSpeare/DashSpeareMac/releases/tag/v0.1.0) · [Verify your download](docs/installation.mdx#verify-a-download) · [Five-minute quickstart](docs/quickstart.mdx)

This repository is the home for DashSpeare downloads, documentation, update feed and user feedback. DashSpeare is proprietary software; application source is not distributed here.

## Start with a question. Finish with an insight.

| Your task | In DashSpeare |
| --- | --- |
| **Connect and discover** | Save connections, browse schemas and tables, use SSH or a proxy, and keep passwords in the macOS Keychain. |
| **Write and understand SQL** | Completion, saved queries, query history, execution plans and cancellation beside the results. |
| **Work with rows** | Filter, sort, copy and stage changes in the result grid; review the statements before committing supported edits. |
| **Explore a result** | Profile columns, inspect distributions and turn a result into a chart without moving it to another app. |
| **Model once** | Define relationships, measures and calculated fields for reuse in charts and reports. |
| **Build a report** | Arrange charts, tables, matrices and metric cards on pages; connect slicers and selections. |
| **Share your findings** | Save a DashSpeare report, export PDF, PowerPoint or a web page, or exchange supported report definitions with other tools. |
| **Work with files** | Open SQLite and DuckDB databases or analyze CSV, Excel, JSON and Parquet data on your Mac. |
| **Ask in context** | Use a model on your Mac or a provider you configure, with a visible context summary and approval for database reads. |

Capabilities depend on the engine and connection permissions. [Database support](docs/database-support.mdx) explains engine-specific capabilities, supported operations and service-specific limits.

## Get started

**Available now: DashSpeare 0.1.0 · Build 1.** [Download the signed, notarized DMG](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.1.0/DashSpeare-0.1.0-1.dmg) · [SHA-256 checksum](https://github.com/DashSpeare/DashSpeareMac/releases/download/v0.1.0/DashSpeare-0.1.0-1.dmg.sha256). The app is a universal binary for Apple silicon and Intel Macs.

To install:

1. Download the DMG and its matching `.sha256` file from the same release.
2. Open the DMG and drag **DashSpeare** to **Applications**.
3. Open DashSpeare from Applications. Choose **Try the Sample Store** to explore invented shop data, or **File ▸ New Connection…** to connect your own database.

See [installation and download verification](docs/installation.mdx) and the [five-minute quickstart](docs/quickstart.mdx). A Mac running **macOS 26.5 or later** is required. DashSpeare 0.1.0 requires no license activation.

## From database to report

1. **Connect:** enter your database details and use **Test Connection**.
2. **Query:** read a table or run a small query; inspect its results and execution plan where supported.
3. **Explore:** profile the columns and choose a chart for the question you are answering.
4. **Report:** choose **Add to Report**, arrange the page and add a slicer.
5. **Share:** review the export scope, then save a report file or export the page.

The built-in **Sample Store** lets you try this without providing database credentials. Its records are fictional and stay visibly identified as sample data.

## Read the guides

| Get connected | Work with data | Understand and share |
| --- | --- | --- |
| [Install and update](docs/installation.mdx) | [Queries and row edits](docs/querying.mdx) | [Charts and reports](docs/reports.mdx) |
| [Your first workflow](docs/quickstart.mdx) | [Data files and exports](docs/data-files.mdx) | [Report exchange](docs/report-exchange.mdx) |
| [Connections, SSH and TLS](docs/connections.mdx) | [Privacy and safety](docs/privacy-and-safety.mdx) | [The contextual assistant](docs/assistant.mdx) |
| [Database support](docs/database-support.mdx) | [Troubleshooting](docs/troubleshooting.mdx) | [Help and feedback](SUPPORT.md) |

## What changed

**0.1.0 · Build 1 · December 27, 2026** — the first public release:

- A native workspace for database connections, SQL, result exploration and reports.
- Reusable relationships and measures, charts, report pages and interactive slicers.
- Local data-file workflows, reviewed row edits, exports and contextual assistance.

Read the [full version notes and limitations](CHANGELOG.md). Release availability and downloadable files are recorded on [GitHub Releases](https://github.com/DashSpeare/DashSpeareMac/releases).

## Keep control of your data

New connections open read-only by default. Production connections remain read-only. Staging writes are time-limited and available only on supported engines. Use database accounts with the least permissions needed: read-only checks cannot prove that every server-side function or view has no side effects.

Passwords and provider keys are stored in Keychain. An export, a shared report or a message to an external model can contain database values; inspect the scope before sending it. See [privacy and safety](docs/privacy-and-safety.mdx).

## Help improve DashSpeare

- [Report a bug](https://github.com/DashSpeare/DashSpeareMac/issues/new?template=bug_report.yml): include the app version/build, macOS version and steps using invented data.
- [Request a feature](https://github.com/DashSpeare/DashSpeareMac/issues/new?template=feature_request.yml): describe the task, the obstacle and the result you need.
- [Ask for help](SUPPORT.md): use the built-in Help book or contact support@dashspeare.com.
- [Report a security issue privately](SECURITY.md).

Issues and attachments are public. Never include credentials, private server addresses, connection strings, customer data or unreviewed logs.
