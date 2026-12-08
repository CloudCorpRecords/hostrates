# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.izhost/mcp MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `check_domain_availability`, `get_domain_pricing`, `get_cloud_server_pricing`, `get_email_pricing`, `get_mail_relay_pricing`, `get_web_hosting_pricing`, `get_ssl_products`, `list_services` — the full captured surface, 8 of 8 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `hostrates error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
