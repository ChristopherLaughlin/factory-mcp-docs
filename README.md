# Factory MCP Servers

Remote [Model Context Protocol](https://modelcontextprotocol.io) servers that return **live, structured data from
official US government APIs** — no scraping, no estimates. Every response includes the upstream `source` URL and a
`retrieved_at` timestamp. When a value can't be determined, the tool returns a typed error instead of a guess, and
errored calls are never billed.

| Server | What it does | Endpoint | Docs |
| :--- | :--- | :--- | :--- |
| **mcp-sec-edgar** | Company financials (XBRL) and latest filings from SEC EDGAR | `https://mcp-sec-edgar.scorematic.workers.dev/mcp` | [/docs](https://mcp-sec-edgar.scorematic.workers.dev/docs) |
| **mcp-us-tariff** | HTS code lookup, base US import duty and Chapter 99 provisions from the USITC tariff schedule | `https://mcp-us-tariff.scorematic.workers.dev/mcp` | [/docs](https://mcp-us-tariff.scorematic.workers.dev/docs) |
| **mcp-uspto-trademark** | Trademark status by serial or registration number from USPTO TSDR | `https://mcp-uspto-trademark.scorematic.workers.dev/mcp` | [/docs](https://mcp-uspto-trademark.scorematic.workers.dev/docs) |

Transport: Streamable HTTP (stateless). `initialize` and `tools/list` are free.

**Try it free:** the first 5 successful tool calls per day (UTC) from each client IP are free, with no key or
payment.

**Two ways to pay after that:** an AI agent can pay **per call in USDC on Base via [x402](https://www.x402.org)** with no
account or API key, or you can buy a **Pro API key** (flat monthly subscription via Stripe). See
[Pricing & authentication](#pricing--authentication).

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

The `Authorization` header is only for a Pro API key; agents paying per call with x402 leave it out.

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
  Column 2 rate), plus the Chapter 99 headings the HTS line's footnotes reference.
- `lookup_chapter99_duties(country_of_origin?, query?, heading_prefix?, hts_code?, limit?)` — official Chapter 99
  provisions (Section 301/232, IEEPA etc.) with rate text as published; lists candidates, does not decide
  applicability.

### mcp-uspto-trademark — $0.03/call · Pro $29/month
- `get_trademark_status(serial_number | registration_number, include_history?, history_limit?)` — status, owner,
  dates, goods/services and optional prosecution history for one application or registration.
- `check_trademark_conflicts(mark_name, international_class?)` — **free; does not search** (see limitations).

Full input/output reference for each tool is on the server's `/docs` page.

## Pricing & authentication

Every server: the first **5 successful tool calls per day (UTC) per client IP are free** (no key, no payment).

| Server | Pay per call (x402, USDC on Base) | Pro API key (Stripe) | Free tools |
| :--- | :--- | :--- | :--- |
| mcp-sec-edgar | $0.02 per successful call | $29/month | — |
| mcp-us-tariff | $0.02 per successful call | $39/month | — |
| mcp-uspto-trademark | $0.03 per successful call | $29/month | `check_trademark_conflicts` |

- **Free try:** send `tools/call` with no `Authorization` or `X-PAYMENT` header. The first 5 successful calls per
  day (UTC) from your IP address are free (IPv6 is counted per /64); the `X-Free-Calls-Remaining` response header shows
  what's left. Calls that return an error don't use the allowance. One paid tool call per request.
- **Pay per call (x402):** no account or API key. Once the free calls are used, send `tools/call` without an
  `Authorization` header and the server answers **HTTP 402** with x402 v1 requirements: scheme `exact`, network `base`, asset USDC
  (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, 6 decimals), and `maxAmountRequired` in USDC units
  (`20000` = $0.02, `30000` = $0.03, for the one tool call in the request). Resend with the signed payment in the `X-PAYMENT`
  header (any x402 client library does this). The payment is verified before the tool runs and settled only if the
  call succeeds; the receipt comes back in `X-PAYMENT-RESPONSE`. Pay-per-call covers one paid `tools/call` per
  request: a JSON-RPC batch with more than one paid call is rejected with HTTP 400 (`x402_batch_not_supported`)
  before anything is charged. API-key requests may batch and are billed per successful call.
- **Pro plan (API key):** flat monthly price per server, self-serve via Stripe Checkout from each server's
  `/docs#pricing` page. The key is shown once and is scoped to that server. Send it as
  `Authorization: Bearer <API_KEY>`. Fair use: up to 10,000 successful calls per calendar month (UTC) and 60 calls per
  minute per subscription (30/minute on mcp-uspto-trademark). Lost your key? Each `/docs` page has a self-serve reset
  form that emails a one-time link to the address on your subscription.
- `initialize`, `tools/list` and free tools are never billed, and neither is a call that returns an error.

## Limitations (please read)

- **mcp-us-tariff** computes the **base HTS duty only**. Chapter 99 additional duties (Section 301, Section 232,
  IEEPA/reciprocal tariffs) are never added into the computed duty — `lookup_chapter99_duties` lists the official
  provisions as candidates but cannot decide whether one applies to a product. Antidumping/countervailing duties and
  MPF/HMF are not covered. For many origins the additional duties exceed the base duty. Specific/compound rates (e.g. ¢/kg) return an error instead of a number. Rules of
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
