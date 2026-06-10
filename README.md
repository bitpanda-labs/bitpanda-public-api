# Bitpanda Public API

Community hub for the **Bitpanda Public API** and **MCP server** — the place for bug reports, feature requests, questions, and release announcements.

> **Docs:** [MCP Tools](./docs/mcp-tools.md) · [OpenAPI Spec](./docs/openapi.yaml) · [Changelog](./CHANGELOG.md)

## What is this repository?

The Bitpanda Public API gives developers programmatic access to Bitpanda's trading, portfolio, earn, and market-data features. It is available as both a **REST API** and an **MCP (Model Context Protocol) server**, enabling AI assistants and agentic workflows to interact with Bitpanda directly.

**There is no source code here.** This repository is a community space — the implementation lives in Bitpanda's internal systems. Use [Issues](../../issues) for bugs and [Discussions](../../discussions) for questions.

---

## Authentication

All requests require a **Bitpanda API key**. Generate one at [app.bitpanda.com/my-account/apikey](https://app.bitpanda.com/my-account/apikey) under the **Bitpanda** tab.

Pass it as a header on every request:

```http
x-api-key: <your-api-key>
```

---

## REST API Quickstart

```bash
BASE_URL="https://api.public.bitpanda.com"
API_KEY="<your-api-key>"

# List tradeable assets
curl "$BASE_URL/assets" \
  -H "x-api-key: $API_KEY"

# Current price for a specific asset
curl "$BASE_URL/assets/<asset-id>/ticker" \
  -H "x-api-key: $API_KEY"

# Your portfolio holdings (valued in EUR by default)
curl "$BASE_URL/portfolio/holdings" \
  -H "x-api-key: $API_KEY"
```

See [docs/openapi.yaml](./docs/openapi.yaml) for the full endpoint reference.

---

## MCP Server Quickstart

The Bitpanda MCP server lets AI assistants (Claude, Cursor, Windsurf, etc.) read your portfolio and execute trades through natural language.

**Claude Desktop — add to `claude_desktop_config.json`:**

```json
{
  "mcpServers": {
    "bitpanda": {
      "type": "http",
      "url": "https://mcp.public.bitpanda.com",
      "headers": {
        "x-api-key": "<your-api-key>"
      }
    }
  }
}
```

Once connected, you can ask:

- *"What's the current price of Bitcoin?"*
- *"Show my portfolio performance over the last month."*
- *"What earn products are available for ETH and what APR do they offer?"*
- *"Buy €50 of SOL at the best available price."*

See [docs/mcp-tools.md](./docs/mcp-tools.md) for the complete tool catalog with parameters and [examples/mcp-prompts.md](./examples/mcp-prompts.md) for ready-to-use prompt examples.

---

## Repository layout

```
README.md                         # This file
CHANGELOG.md                      # Updated on each production deploy
docs/
  openapi.yaml                    # Public OpenAPI spec
  mcp-tools.md                    # MCP tool catalog
examples/
  mcp-prompts.md                  # Example AI assistant prompts
  rest-api.md                     # Example REST API calls
.github/
  ISSUE_TEMPLATE/                 # Bug, feature, and MCP feedback templates
  DISCUSSION_TEMPLATE/            # Discussion category templates
```

---

## Getting help

| Channel | Use for |
|---------|---------|
| [Issues](../../issues) | Bug reports, unexpected API behaviour, MCP tool problems |
| [Discussions → Q&A](../../discussions/categories/q-a) | How-to questions, integration help |
| [Discussions → Announcements](../../discussions/categories/announcements) | Release notes, breaking-change warnings |
| [Discussions → Show & Tell](../../discussions/categories/show-and-tell) | Share projects built with the API or MCP |

When filing a bug, please use the issue templates — they ask for the information we need to triage quickly.