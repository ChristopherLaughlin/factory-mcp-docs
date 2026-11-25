# Factory MCP Servers

Remote [Model Context Protocol](https://modelcontextprotocol.io) servers that return **live, structured data from
official US government APIs** — no scraping, no estimates. Every response includes the upstream `source` URL and a
`retrieved_at` timestamp. When a value can't be determined, the tool returns a typed error instead of a guess, and
errored calls are never billed.

| Server | What it does | Endpoint | Docs |
| :--- | :--- | :--- | :--- |
| **mcp-sec-edgar** | Company financials (XBRL) and latest filings from SEC EDGAR | `https://mcp-sec-edgar.scorematic.workers.dev/mcp` | [/docs](https://mcp-sec-edgar.scorematic.workers.dev/docs) |
| **mcp-us-tariff** | HTS code lookup and base US import duty from the USITC tariff schedule | `https://mcp-us-tariff.scorematic.workers.dev/mcp` | [/docs](https://mcp-us-tariff.scorematic.workers.dev/docs) |
| **mcp-uspto-trademark** | Trademark status by serial number from USPTO TSDR | `https://mcp-uspto-trademark.scorematic.workers.dev/mcp` | [/docs](https://mcp-uspto-trademark.scorematic.workers.dev/docs) |

Transport: Streamable HTTP (stateless). `initialize` and `tools/list` are free.

## Quick start

Add a server to any MCP client that supports remote servers:

```json
{
  "mcpServers": {
    "mcp-sec-edgar": {
      "url": "https://mcp-sec-edgar.scorematic.workers.dev/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Or call a tool over JSON-RPC:

```bash
curl -s https://mcp-us-tariff.scorematic.workers.dev/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -H 'mcp-protocol-version: 2025-06-18' \
  -H 'authorization: Bearer YOUR_API_KEY' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"calculate_import_duty","arguments":{"hts_code":"8544.11.00","country_of_origin":"MX","customs_value_usd":10000}}}'
```

## Tools

### mcp-sec-edgar — $0.02/call · Pro $29/month
- `get_company_financials(ticker, metrics[], periods, frequency)` — reported values for aliases such as `revenue`,
  `net_income`, `total_assets`, `eps_diluted`, `operating_cash_flow`, or raw XBRL concepts (`us-gaap:Revenues`).
- `get_latest_filings(ticker, form_types[], limit)` — recent EDGAR filings with document and index URLs.

### mcp-us-tariff — $0.02/call · Pro $39/month
- `lookup_hts_code(query, limit)` — search the Harmonized Tariff Schedule by keyword or code.
- `calculate_import_duty(hts_code, country_of_origin, customs_value_usd)` — base HTS duty (general, FTA special, or
  Column 2 rate).

### mcp-uspto-trademark — $0.03/call · Pro $29/month
- `get_trademark_status(serial_number)` — status, owner, dates, goods/services for one application.
- `check_trademark_conflicts(mark_name, international_class?)` — **free; does not search** (see limitations).

Full input/output reference for each tool is on the server's `/docs` page.

## Pricing & authentication

- **Pro plan (API key):** flat monthly price per server, self-serve via Stripe Checkout from each server's
  `/docs#pricing` page (when enabled on that deployment). The key is shown once and is scoped to that server. Send it
  as `Authorization: Bearer <API_KEY>`.
- **Pay per call (x402):** agents can pay per successful call in USDC on Base via the
  [x402](https://www.x402.org) `X-PAYMENT` header. An unpaid call returns HTTP 402 with the exact payment
  requirements. Each server's `/` and `/docs` pages show whether x402 is currently enabled.

## Limitations (please read)

- **mcp-us-tariff** computes the **base HTS duty only**. It does **not** include Chapter 99 additional duties
  (Section 301, Section 232, IEEPA/reciprocal tariffs), antidumping/countervailing duties, or MPF/HMF — for many
  origins these exceed the base duty. Specific/compound rates (e.g. ¢/kg) return an error instead of a number. Rules of
  origin are not verified. Not a customs ruling.
- **mcp-uspto-trademark** cannot search for conflicts: the USPTO publishes no official public trademark search API, so
  `check_trademark_conflicts` returns an explanation and the manual search link (never billed). `get_trademark_status`
  depends on the operator's USPTO TSDR API key; without it the tool returns `upstream_auth_required` (not billed).
  Not a clearance search or legal advice.
- **mcp-sec-edgar** returns only what filers tagged in XBRL; unreported metrics are listed in `missing_metrics`.
  Standalone fiscal Q4 values are often not reported. Not investment advice.

## Data sources

- SEC EDGAR APIs — https://www.sec.gov/search-filings/edgar-application-programming-interfaces
- USITC Harmonized Tariff Schedule — https://hts.usitc.gov/
- USPTO TSDR — https://developer.uspto.gov/
