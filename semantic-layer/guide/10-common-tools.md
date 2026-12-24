# 10. Where the common tools fit

**Guide page 10 of 13** · [Contents](../README.md) · [Back](09-how-ai-reaches-the-layers.md) · [Next: Easy things to get wrong](11-easy-to-get-wrong.md)

## 10.1 Tools for the context layer

| Tool | Layer | How definitions are written | How an AI connects |
| --- | --- | --- | --- |
| SQL Server graph tables | Context | Node and edge tables | Microsoft’s [SQL MCP Server](https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/overview) exposes tables, views and stored procedures. Its overview does not mention graph tables, so test this early. |
| Neo4j | Context | A dedicated graph database | [Official MCP server](https://neo4j.com/docs/mcp/current/tools/) that reads the structure and runs graph queries, with a read-only mode |
| Microsoft Fabric ontology (preview) | Context, linked to metrics | [Business concepts and relationships](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview), with metrics taken from a Power BI semantic model | A separate ontology MCP server |

## 10.2 Tools for the semantic layer

| Tool | Layer | How definitions are written | How an AI connects |
| --- | --- | --- | --- |
| Power BI semantic model | Semantic | Measures in DAX, Microsoft’s formula language | [Fabric IQ MCP server](https://learn.microsoft.com/en-us/fabric/iq/connectors/fabric-iq-mcp). The AI writes the DAX query, so tell it to use existing measures. |
| dbt Semantic Layer | Semantic | YAML | [dbt MCP server](https://docs.getdbt.com/docs/dbt-ai/mcp-available-tools) can list metrics and query them by name. Access depends on the plan. |
| Cube | Semantic | [YAML or JavaScript](https://docs.cube.dev/docs/introduction) | Cube’s own MCP server |

## 10.3 More tools for the semantic layer

| Tool | Layer | How definitions are written | How an AI connects |
| --- | --- | --- | --- |
| Looker | Semantic | [LookML](https://docs.cloud.google.com/looker/docs/what-is-lookml), its own language | [Looker-managed MCP server](https://docs.cloud.google.com/looker/docs/mcp), in preview |
| Snowflake semantic views | Semantic | [SQL or YAML](https://docs.snowflake.com/en/user-guide/views-semantic/overview) | [Managed MCP server](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp). Its Analyst tool returns the SQL without running it. |
| Databricks metric views | Semantic | [YAML](https://docs.databricks.com/aws/en/uc-semantics/metric-views/yaml-reference) | [Managed MCP servers](https://docs.databricks.com/aws/en/agents/mcp-tools/managed-mcp). Confirm that your metric views are reachable. |

## 10.4 How to choose

**How to choose:** start with what the company already owns and supports. If reports already run on Power BI, look at its semantic model first. SQL Server graph tables are enough to prove that lineage is useful before anyone buys a graph database.

**Ask who writes the final query.** With dbt, the AI can ask for a named metric and the engine writes the database query. Cube works in a similar way: the AI sends a simplified request, and Cube checks it before writing the real query. With Fabric IQ, the AI writes a DAX query that can use the governed measures. The more of the query the AI writes, the more room there is for variation, so test it harder.

The industry is also working on a shared YAML format so definitions can move between tools. It is called [Apache Ossie](https://ossie.apache.org/), formerly Open Semantic Interchange, and is still at an early stage.
