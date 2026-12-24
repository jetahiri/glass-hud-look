# 9. How an AI reaches the two layers

**Guide page 9 of 13** · [Contents](../README.md) · [Back](08-order-of-work.md) · [Next: Where the common tools fit](10-common-tools.md)

## 9.1 API and MCP

**An API** (application programming interface) is a way for one program to talk to another. Each has its own sign-in, addresses and data format, so each AI app needs custom code for each tool. Ten apps and ten tools could mean 100 separate connections.

**MCP** (Model Context Protocol) is a shared standard for connecting AI apps to tools and data. Each tool is wrapped once as an **MCP server**, and each app learns the standard once. That is closer to ten plus ten. An MCP server often sits on top of an existing API and does not replace it.

## 9.2 What an MCP server does

- **Describes what it offers.** The menu can include **tools** (actions the AI can call), **resources** (information to read) and **prompts** (ready-made templates).
- **Uses one message format**, called JSON-RPC.
- **States which versions and features it supports.** Under the current rules, dated July 28, 2026, every request carries its version ([specification](https://modelcontextprotocol.io/specification/2026-07-28), [changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog)). Earlier versions opened with a “handshake”, and you will still meet servers and guides that use it.
- **Runs locally or over the web.** Web servers can require a sign-in, and the standard describes how. Sign-in is optional in the standard, so check it for each server ([authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)).

The standard is public, but a server can be private to one company. Anthropic created MCP and donated it in December 2025 to the Agentic AI Foundation, part of the Linux Foundation. Its existing maintainers still make the technical decisions ([announcement](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)).

**MCP does not make an answer correct.** It carries the question and the reply. The meaning and the math come from the layers behind it.

## 9.3 Two doors, one AI

Picture one door to the context layer and another to the semantic layer. The AI reads what each door offers and picks the one that fits. Clear names and descriptions matter, because that is what it chooses from. For example:

- `find_data_asset`: “Explains what a table, field or metric means, who owns it and what feeds it. Does not return business figures.”
- `get_metric`: “Returns an official number for a named metric, business and period. Use this for any figure.”

The doors can be two servers, or two tools on one server. What matters is that their jobs stay separate.

## 9.4 One server or five?

For five businesses with similar data, a good starting point is one standard set of tables with a column for the business, and one server where the business is part of each request. Separate servers make more sense when the businesses have different systems, owners or strict security boundaries. In either case, the person’s sign-in should decide which business they can see.
