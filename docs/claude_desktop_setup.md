# Claude Desktop Setup

Connect Claude Desktop on the same Mac to Trading Journal's existing MCP servers. This setup uses a local `mcp-remote` bridge; it does not require a public URL or another portfolio database.

These are setup instructions, not evidence of a completed Claude session. The independent Python CLI is the verified external client. The [graduate project report](reports/Trading_Journal_MCP_Graduate_Project_Report.pdf), Appendix E, includes the graphical connection workflow and detailed limitations.

## Connection Workflow

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Desktop
    participant Bridge as Local mcp-remote bridge
    participant MCP as Trading Journal MCP endpoint
    participant Service as Application service
    User->>Claude: Request portfolio summary
    Claude->>Bridge: Launch local stdio process
    Bridge->>MCP: Initialize over Streamable HTTP
    MCP-->>Bridge: Advertise capabilities
    Bridge-->>Claude: Expose tools and schemas
    Claude->>Bridge: Approved tool request
    Bridge->>MCP: Forward request over HTTP
    MCP->>Service: Run shared application logic
    Service-->>MCP: Return data or domain error
    MCP-->>Bridge: MCP result
    Bridge-->>Claude: Tool result
    Claude-->>User: Explain result
```

## 1 Start Trading Journal

From macOS Terminal, enter the project directory and start the application using the existing virtual environment:

```sh
cd /Users/deepaksingla/Documents/Trading/TradeAnalyser
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Leave this terminal running. If the application is already running, do not launch a second copy. Confirm that [the dashboard](http://127.0.0.1:8000/) opens. See the [main README](../README.md) for first-time installation.

Claude does not start the Python application in this configuration. Both applications must run on the same Mac; `127.0.0.1` always refers to the client machine itself.

## 2 Check Node and npx

```sh
node --version
command -v npx
```

The sample configuration uses `/usr/local/bin/npx`, the path recorded on this Mac. If your result differs, update every `command` entry in the example and ensure its directory is included in `env.PATH`. Install a supported Node.js release from [Node.js](https://nodejs.org/) if needed.

The first bridge launch can download a third-party npm package. The example uses `mcp-remote@latest`, so it is not a version-pinned interoperability result. Trading Journal itself remains Python-based.

## 3 Configure Local Servers

In the macOS Claude menu, choose **Settings > Developer > Edit Config**, as described in the [official local MCP setup guide](https://modelcontextprotocol.io/docs/develop/connect-local-servers). The configuration file is:

```text
~/Library/Application Support/Claude/claude_desktop_config.json
```

Use [claude_desktop_config.example.json](claude_desktop_config.example.json). If no servers are configured, its complete JSON can be used as the configuration. Otherwise merge the five named entries into the existing `mcpServers` object without removing other settings.

| Configuration name | MCP endpoint | Capability |
|---|---|---|
| `trading-journal` | `http://127.0.0.1:8000/mcp/` | Accounts, positions, trades, journal context, P&L |
| `trading-market` | `http://127.0.0.1:8000/market-data-mcp/` | Quote capabilities and snapshots |
| `trading-news` | `http://127.0.0.1:8000/news-mcp/` | Symbol and portfolio news |
| `trading-broker` | `http://127.0.0.1:8000/broker-mcp/` | Broker status; adapter is not configured |
| `trading-preview` | `http://127.0.0.1:8000/trading-mcp/` | Capability flags and preview-only validation |

Use trailing slashes and the actual running port. `/mcp-console` and `/` are HTML pages, not MCP endpoints. Adding these entries does not enable broker synchronization or order submission.

The local command configuration is different from a web custom connector. [Anthropic documents](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) that custom remote connectors originate from its cloud, which cannot reach this Mac using `127.0.0.1`. Use the Developer configuration for this local demonstration.

## 4 Restart and Demonstrate

Quit Claude Desktop completely with **Command Q**, then reopen it. Inspect local-server status and any startup errors. Start a new conversation and enable the relevant tools if required by the installed interface.

Example requests:

- "Use trading-journal to list my accounts and open positions. Do not modify any data." Expected tools: `list_accounts`, then `list_positions`.
- "Use trading-journal to show my portfolio summary and realized and unrealized P&L." Expected tool: `get_portfolio_summary`.
- "Use trading-market to get AAPL and MSFT snapshots and show the provider, feed, and timestamp." Expected tools: `get_market_data_capabilities` and `get_equity_snapshots`.
- "Use trading-news to retrieve five recent articles for AAPL." Expected tool: `get_symbol_news`.

Approve only requests appropriate to the demonstration. A populated server list alone is not proof of connectivity; inspect an actual successful tool result. Resource and prompt presentation depends on the Claude version. The [CLI instructions](../README.md) demonstrate these primitives independently.

## Authentication and Privacy

The sample assumes the optional `TRADING_JOURNAL_DEMO_PASSWORD` gate is disabled. If enabled, MCP requests need the application's HTTP Basic authorization header. Use the bridge's documented protected header configuration, including its [header-file option](https://github.com/punkpeye/mcp-remote). Do not put passwords, authorization tokens, or Alpaca keys in the committed sample. Restrict access to any local credential file and keep it outside Git.

Alpaca keys remain in Trading Journal's environment or local settings store. They are not needed in the Claude configuration. A successful MCP connection does not guarantee a market quote; provider credentials, entitlements, availability, and symbol support still apply.

Journal tools include `add_opening_holding` and `add_manual_trade`, which modify the shared database. Saying "do not modify data" is not enforced read-only authorization. Use synthetic portfolio data and decline write calls during a read demonstration. This setup creates no separate per-user accounts or portfolios.

Although the bridge connection is local, returned portfolio data can be sent to Anthropic for model processing. Local transport does not imply local AI inference. Do not disable the application's MCP host protections or expose this loopback HTTP recipe publicly.

## Troubleshooting

| Symptom | Check |
|---|---|
| No servers listed | Edit the local Developer configuration, not web connectors, and fully restart Claude. |
| Executable not found | Check the absolute `npx` path and `env.PATH`. |
| Connection refused | Keep Trading Journal running on the same Mac and port. |
| HTTP 401 | Configure the app's optional demo authentication through a protected bridge header. |
| HTTP 404 or HTML response | Use an MCP endpoint from the table, not a browser page. |
| Market tool error | Check Alpaca settings, feed entitlements, provider status, and supported symbols. |

## Related Deliverables

- [Completed graduate project report PDF](reports/Trading_Journal_MCP_Graduate_Project_Report.pdf)
- [Editable graduate project report Word document](reports/Trading_Journal_MCP_Graduate_Project_Report.docx)
- [mcp-remote transport and configuration reference](https://github.com/punkpeye/mcp-remote)

Setup documentation updated December 1, 2026. The report retains the original November 24, 2026 implementation and test evidence; its Claude appendix is a configuration guide, not a successful-session transcript.
