# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.instilus/gpsr MCP server (v1.0.1). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `forge_business_valuation_estimate`, `forge_ebitda`, `forge_break_even`, `forge_profit_margin`, `forge_freelance_rate`, `forge_acquisition_affordability`, `forge_competitor_research_method`, `forge_shopify_store_audit` — the full captured surface, 8 of 8 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `biztally error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
