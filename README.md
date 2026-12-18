# InterestRateHistory.com — Public MCP Server, Agent Skill & U.S. Interest Rate Reference

[![Canonical Site](https://img.shields.io/badge/web-interestratehistory.com-1e3a5f)](https://www.interestratehistory.com)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e)](https://www.interestratehistory.com/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

Independent historical U.S. interest-rate, Treasury yield curve, mortgage benchmark, and macroeconomic data reference covering **30-Year & 15-Year Fixed Mortgage Rates**, **U.S. Treasury Par & TIPS Real Yield Curves**, **10Y-2Y & 10Y-3M Yield Curve Spreads**, **Federal Reserve FOMC Policy Decisions**, **SOFR & EFFR Overnight Benchmarks**, and **U.S. CPI-U Inflation** (`1947–present`).

---

## Remote MCP Server (Streamable HTTP, Zero Install)

- **Endpoint:** `POST https://www.interestratehistory.com/mcp`
- **Protocol:** MCP Streamable HTTP (`2025-03-26`, JSON-RPC 2.0, stateless)
- **Registry ID:** `com.interestratehistory/interestratehistory`
- **Free Tools (8):** `get_live_interest_rates`, `get_rates_by_date`, `get_treasury_yield_curve`, `get_yield_spreads`, `get_fomc_rate_history`, `calculate_mortgage_payment`, `get_all_time_rate_extremes`, `calculate_real_interest_rate`
- **Metered Tools (2 — Pro Bearer API key or x402 Base Mainnet USDC):** `get_rate_history_series` (`$0.02` USDC), `batch_rates_by_dates` (`$0.05` USDC)

### Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "interestratehistory": {
      "type": "http",
      "url": "https://www.interestratehistory.com/mcp"
    }
  }
}
```

### Quick Test (`curl`)

```bash
curl -sS -X POST https://www.interestratehistory.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_live_interest_rates","arguments":{}}}'
```

---

## Agent Skill (`SKILL.md`)

Install with the Agent Skills CLI:

```bash
npx skills add ticklayer/interestratehistory
```

Or inspect the full specification at [`skills/interestratehistory/SKILL.md`](./skills/interestratehistory/SKILL.md) (byte-identical to [`https://www.interestratehistory.com/SKILL.md`](https://www.interestratehistory.com/SKILL.md)).

## Discovery & Machine Endpoints

| Endpoint | Description |
| :--- | :--- |
| `https://www.interestratehistory.com/llms.txt` | Structured directory for LLMs & agents |
| `https://www.interestratehistory.com/llms-full.txt` | Extended series catalog & reference guide |
| `https://www.interestratehistory.com/SKILL.md` | Agent Skill specification |
| `https://www.interestratehistory.com/openapi.json` | OpenAPI 3.1 schema for Commercial JSON API (`/api/pro/v1/*`) |
| `https://www.interestratehistory.com/.well-known/mcp.json` | MCP server card |
| `https://www.interestratehistory.com/.well-known/search?q=SOFR` | Full-catalog search API |
| `https://www.interestratehistory.com/<path>.md` | Clean Markdown mirror of any canonical page (e.g. `/30-year-mortgage.md`, `/date/2021-01-07.md`) |

## Disclaimer

InterestRateHistory.com is an independent historical interest-rate, Treasury yield, mortgage benchmark, and macroeconomic data reference. Published rates, yield spreads, real-rate adjustments, and mortgage payment calculations are provided for informational and research purposes only and do not constitute financial, mortgage, investment, tax, or legal advice. Displayed benchmarks reflect official government and wholesale survey releases and exclude lender fees, discount points, borrower credit adjustments, and closing costs.
