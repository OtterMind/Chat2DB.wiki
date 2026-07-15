# Editions and Downloads

Chat2DB has three editions: **Community, Pro, and Enterprise**. They share the core database-client capabilities. Commercial editions add official AI, cloud services, collaboration, and governance around that core.

## Edition comparison

| Capability | Community | Pro (Online Personal) | Enterprise |
| --- | --- | --- | --- |
| Datasource connections, credentials, and database plugins | Included | Included | Included |
| SQL editing, completion, formatting, and execution | Included | Included | Included |
| DDL/DML, object management, and data editing | Included | Included | Included |
| Import/export, saved SQL, history, and tasks | Included | Included | Included |
| Dashboards, charts, and custom AI models | Included | Included | Included |
| Official Chat2DB AI and preset models | Not included | Included | Included |
| Official AI credits and cloud chat history | Not included | Included | Included |
| Chat2DB account, cloud storage, and multi-device access | Not included | Included | Included |
| Team datasources and shared assets | Not included | Not included | Included |
| Members, roles, permissions, approvals, and audit | Not included | Not included | Included |
| Organization data context and RAG | Not included | Not included | Included |

Community is a single-user, local-first product. It does not provide accounts, tenant isolation, or authorization boundaries between multiple users. Use Enterprise when the deployment requires shared services, team permissions, or organization governance.

## Downloads

### Community

- [GitHub Releases](https://github.com/OtterMind/Chat2DB/releases)
- [Community Quick Start](Community-Quick-Start)
- [Source repository](https://github.com/OtterMind/Chat2DB)

### Pro

- [Download Chat2DB Pro](https://chat2db.ai/download)
- [International documentation](https://chat2db.ai/resources/docs/start-guide/getting-started)
- [China documentation](https://chat2db-ai.com/resources/docs/start-guide/getting-started)

### Enterprise

- [Contact the Enterprise team](https://chat2db.ai/resources/docs/contact/contact)
- Enterprise deployment, licensing, and delivery details are defined by the applicable commercial agreement and delivery documentation.

## About Local

Local may remain available in China-specific download, offline, and delivery flows. It is not a fourth edition and must not be added as another column beside Community, Pro, and Enterprise.

For Local installation, activation, and maintenance, start from the [China documentation](https://chat2db-ai.com/resources/docs/start-guide/getting-started).

## Agent integration

- Community, Pro, and Enterprise can expose MCP capabilities. Enablement depends on the runtime and delivery mode.
- The current standalone `chat2db` CLI accepts `pro` and `local` as client selections. It does not expose a `community` selection.
- A `local` CLI argument describes a client runtime or delivery mode; it does not change the three-edition product model.

See the [User Guide](User-Guide) for the current CLI and MCP documentation.
