# Chat2DB Wiki

Chat2DB is a database client and SQL workspace for developers, DBAs, analysts, and data teams. It combines database management, SQL development, data workflows, and AI-assisted tools.

This Wiki is the repository-level entry point for choosing an edition, starting Community, troubleshooting common problems, and contributing to the project. For full product tutorials, use the [international documentation](https://chat2db.ai/resources/docs/start-guide/getting-started) or the [China documentation](https://chat2db-ai.com/resources/docs/start-guide/getting-started).

## Choose an edition

### Community

Source available, single-user, and local-first. Community includes the core database client, custom AI model configuration, and MCP support. It does not provide accounts, tenant isolation, team collaboration, or multi-user authorization boundaries.

- [Start Community](Community-Quick-Start)
- [Develop Community from source](Community-Development)
- [GitHub Releases](https://github.com/OtterMind/Chat2DB/releases)

### Pro

The online personal edition. Pro adds official Chat2DB AI, cloud storage, an account, and multi-device access to the core database client.

- [Download Chat2DB Pro](https://chat2db.ai/download)
- [Product documentation](https://chat2db.ai/resources/docs/start-guide/getting-started)

### Enterprise

The team and organization edition. Enterprise adds team datasources, shared assets, members and roles, permissions, approvals, audit capabilities, and organization data context and RAG.

- [Enterprise contact](https://chat2db.ai/resources/docs/contact/contact)
- [Edition comparison](Editions-and-Downloads)

## Common destinations

| Goal | Go to |
| --- | --- |
| Choose the right edition | [Editions and Downloads](Editions-and-Downloads) |
| Run Community with Docker | [Community Quick Start](Community-Quick-Start) |
| Build Community from source | [Community Development](Community-Development) |
| Find database, AI, dashboard, or agent documentation | [User Guide](User-Guide) |
| Diagnose startup, driver, connection, or AI problems | [Troubleshooting](Troubleshooting) |
| Open an issue, contribute code, or report a vulnerability | [Contributing and Security](Contributing-and-Security) |

## Product boundaries

- The editions are **Community, Pro, and Enterprise**.
- Local may appear in China-specific download, offline, or delivery flows. It is not a fourth edition in the comparison model.
- Community HTTP services must bind to `127.0.0.1` or `::1`. Exposing Community directly to a LAN or the Internet is unsupported.
- Community 5.3.0 and later uses the repository's current [source-available license](https://github.com/OtterMind/Chat2DB/blob/main/LICENSE).
