# 13. Glossary and sources

**Guide page 13 of 13** · [Contents](../README.md) · [Back](12-check-yourself.md) · [Next: the diagrams](../diagrams.md)

## 13.1 Glossary, A to I

| Term | Plain meaning |
| --- | --- |
| API | A way for one program to talk to another, with its own rules |
| Data dictionary | A list of fields and what each one means |
| DAX | The formula language used in Power BI models |
| Dimension | A way to split a number, such as by business or quarter |
| Engine | Software that turns a definition into a query |
| Graph | Data stored as things (nodes) and links (edges) |
| IDE | Integrated development environment: a program for writing, running and checking code, such as VS Code |

## 13.2 Glossary, L to Y

| Term | Plain meaning |
| --- | --- |
| Lineage | Where data came from, how it changed and what it feeds |
| MCP | A shared standard for connecting AI apps to tools and data |
| Metadata | Data about data |
| Metric or measure | A calculated number with an agreed definition |
| Ontology | A formal map of business concepts and how they relate |
| Semantic layer | Agreed metric definitions plus the engine that uses them |
| SQL | The language used to query most business databases |
| YAML | A plain text format of names and values, often used for definitions |

## 13.3 Sources

**MCP**

- [MCP specification, July 28, 2026](https://modelcontextprotocol.io/specification/2026-07-28)
- [What changed in that version](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [MCP joins the Agentic AI Foundation](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)

**Microsoft**

- [SQL Server graph architecture](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-architecture?view=sql-server-ver17)
- [MATCH in SQL Server graph queries](https://learn.microsoft.com/en-us/sql/t-sql/queries/match-sql-graph?view=sql-server-ver17)
- [Row-level security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security?view=sql-server-ver17)
- [SQL MCP Server](https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/overview)
- [Data lineage](https://learn.microsoft.com/en-us/purview/concept-data-lineage)
- [DAX overview](https://learn.microsoft.com/en-us/dax/dax-overview)
- [Fabric IQ MCP server](https://learn.microsoft.com/en-us/fabric/iq/connectors/fabric-iq-mcp)
- [Fabric ontology (preview)](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview)

## 13.4 More sources

**Other tools**

- [Neo4j MCP tools](https://neo4j.com/docs/mcp/current/tools/)
- [dbt MCP tools](https://docs.getdbt.com/docs/dbt-ai/mcp-available-tools) and [dbt metric definitions](https://docs.getdbt.com/docs/build/latest-metrics-spec)
- [Cube introduction](https://docs.cube.dev/docs/introduction)
- [LookML](https://docs.cloud.google.com/looker/docs/what-is-lookml) and [Looker MCP server](https://docs.cloud.google.com/looker/docs/mcp)
- [Snowflake semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/overview) and [Snowflake MCP server](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp)
- [Databricks metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/) and [Databricks MCP servers](https://docs.databricks.com/aws/en/agents/mcp-tools/managed-mcp)
- [Apache Ossie](https://ossie.apache.org/)

**Research**

- [Knowledge graphs and AI accuracy on business databases, 2023](https://arxiv.org/abs/2311.07509v1)
- [Semantic layer vs. text-to-SQL, 2026](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026), published by dbt Labs
- [Non-determinism of “deterministic” AI settings](https://arxiv.org/pdf/2408.04667v5)
