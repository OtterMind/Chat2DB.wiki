# User Guide

This page routes common tasks to the maintained product documentation. The Wiki does not duplicate the full tutorials because copied procedures become stale independently of the product docs.

## Product documentation

- [International documentation](https://chat2db.ai/resources/docs/start-guide/getting-started)
- [China documentation](https://chat2db-ai.com/resources/docs/start-guide/getting-started)

## Common tasks

| Task | Documentation |
| --- | --- |
| Install Chat2DB and complete the first-run workflow | [Getting Started](https://chat2db.ai/resources/docs/start-guide/getting-started) |
| Connect MySQL, PostgreSQL, Oracle, SQL Server, Redis, and other databases | [Database Connections](https://chat2db.ai/resources/docs/connection/support-database) |
| Manage workspaces, database objects, and table data | [Database Management](https://chat2db.ai/resources/docs/connection-manage/workspace) |
| Import and export data | [Import and Export](https://chat2db.ai/resources/docs/connection-manage/export-import) |
| Use Text2SQL, SQL optimization, and other AI tools | [AI Chat](https://chat2db.ai/resources/docs/ai-chat/text2sql) |
| Create charts and dashboards | [Dashboards](https://chat2db.ai/resources/docs/dashboard/Common-operations-dashboard) |
| Use team collaboration features | [Teamwork](https://chat2db.ai/resources/docs/teamwork/teamwork) |
| Install the CLI and work with datasources or SQL | [CLI Overview](https://chat2db.ai/resources/docs/cli/overview) |
| Connect an agent through MCP | [MCP and Agent Integration](https://chat2db.ai/resources/docs/cli/mcp-agent) |

## MCP and CLI are different surfaces

- MCP is a protocol endpoint through which the Chat2DB runtime exposes tools to agents.
- The `chat2db` CLI is a separate command-line program for client lifecycle, MCP, datasource, and SQL workflows.
- The current CLI accepts `pro` and `local` as client selections. It does not accept `community`.
- Community provides MCP capabilities, but MCP support does not imply that a Community CLI client has been released.

## When documentation is missing

Search the [product documentation](https://chat2db.ai/resources/docs/start-guide/getting-started) and existing [GitHub Discussions](https://github.com/OtterMind/Chat2DB/discussions) first. For a reproducible software defect, collect the information listed in [Troubleshooting](Troubleshooting) and open an issue.
