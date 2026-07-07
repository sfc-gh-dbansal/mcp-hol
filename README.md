# Cortex Agents + MCP Hands-On Lab

A logistics-themed hands-on lab that builds a governed AI pipeline end-to-end: from raw data to a ChatGPT custom connector powered by Snowflake's managed MCP server.

## The Story

A logistics operations manager wants to ask ChatGPT:

> *"Which carrier has the worst on-time delivery rate, and why are shipments delayed?"*

The **metric half** (structured SQL) is handled by **Cortex Analyst**. The **narrative half** (unstructured text retrieval) is handled by **Cortex Search**. A **Snowflake-managed MCP server** exposes both tools to ChatGPT so the attendee sees how an external AI client can retrieve governed Snowflake context — no custom infrastructure required.

## Notebooks

| # | Notebook | Description | Time |
|---|----------|-------------|------|
| 01 | [Setup and Data](01_Setup_and_Data.ipynb) | Create role, database, schemas, warehouse. Load SHIPMENTS (structured) and DELIVERY_INCIDENTS (unstructured). | ~10 min |
| 02 | [Cortex Analyst](02_Cortex_Analyst.ipynb) | Build a semantic view over SHIPMENTS with dimensions and metrics. Query with `SEMANTIC_VIEW()`. | ~10 min |
| 03 | [Cortex Search](03_Cortex_Search.ipynb) | Create a hybrid retrieval search service over delivery incident reports. | ~8 min |
| 04 | [Cortex Agent + MCP](04_Cortex_Agent_and_MCP.ipynb) | Build a Cortex Agent, create a Snowflake-managed MCP server, configure OAuth, and connect ChatGPT. | ~15 min |

## What You Will Build

- **Cortex Analyst** semantic view for text-to-SQL over shipment metrics
- **Cortex Search** service for hybrid retrieval over incident reports
- **Cortex Agent** for in-database orchestration via `DATA_AGENT_RUN`
- **Snowflake-managed MCP server** exposing Analyst, Search, and SQL execution tools
- **OAuth integration** + network policy for external MCP clients
- **ChatGPT custom connector** that asks governed questions over Snowflake data

## Prerequisites

- Snowflake account with Cortex AI enabled
- `ACCOUNTADMIN` role (or equivalent privileges)
- ChatGPT Plus/Team/Enterprise (for custom connectors)

## Getting Started

1. Open Snowsight and create a new SQL Notebook
2. Import and run the notebooks in order (01 → 04)
3. Follow the instructions in Notebook 04 to connect ChatGPT

## Resources

- [MCP HOL Deck](MCP%20HOL%20Deck.pdf) — Presentation slides
- [Snowflake MCP Documentation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp)
