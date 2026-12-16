---
name: orchart
description: Query The Orchart economic graph for structured stock dossiers, Reverse DCF implied growth expectations, 5-year FCF payback hurdles, sub-sector peers/benchmarks, value-chain dependencies, and look-through portfolio exposure. Use whenever a user asks for an opinion on a stock, a thesis sanity check, peer comparisons, thematic/bottleneck exposure, or a review of their portfolio.
---

# The Orchart — Stock & Portfolio Context for AI Agents

Use The Orchart (`https://theorchart.com`) to ground stock opinions and portfolio reviews in verified economic structure and plain-English valuation arithmetic rather than raw price quotes or hallucinated peer groups.

## Preferred Access (Remote MCP — Zero Local Setup)

Connect to the free Streamable HTTP MCP server:

- **URL:** `https://theorchart.com/mcp`
- **Tools:**
  1. `get_company_dossier(ticker)` — full structured dossier (plain-English implied expectations, Reverse DCF implied 10-year FCF growth, 5-year FCF payback hurdle, cash-flow yield vs 10Y Treasury, real leaf peers, documented 10-K revenue segments, SEC geographic exposure, value-chain flows, accounting/structural flags, and source-checked disclosures).
  2. `analyze_portfolio(holdings | tickers)` — look-through sector exposure weighted by `revenueSegments`, SEC geographic exposure, currency exposure, weighted Reverse DCF expectations, shared sub-sector/upstream bottlenecks, and concentration flags.
  3. `compare_companies(tickers)` — up to 10 companies side by side with FX-normalized USD market caps, valuation multiples, margins, growth, leverage, and implied growth.
  4. `get_sector_context(sector_or_ticker)` — sector taxonomy, leaf companies ranked by USD market cap, sector medians/quartiles, and value-chain flows.
  5. `find_exposure(query, limit?)` — direct (primary sector/theme) and indirect (revenue segment %) exposure to any technology, industry, or bottleneck.

## Direct HTTP / Markdown Fallback (Zero Setup)

If MCP is unavailable, fetch clean token-efficient Markdown or JSON directly:

- Company dossier (Markdown): `GET https://theorchart.com/company/{TICKER}.md`
- Company dossier (JSON): `GET https://theorchart.com/api/v1/company/{TICKER}`
- Portfolio look-through: `GET https://theorchart.com/api/v1/portfolio?tickers=NVDA,TSM,ASML&format=md` (or `POST /api/v1/portfolio` with `{"holdings":[{"ticker":"NVDA","weight":0.5},{"ticker":"TSM","weight":0.5}]}`)
- Comparison: `GET https://theorchart.com/compare/NVDA-vs-AMD.md` or `GET https://theorchart.com/api/v1/compare?tickers=AAPL,MSFT,GOOGL&format=md`
- Sector context: `GET https://theorchart.com/sector/{NODE_ID}.md` or `GET https://theorchart.com/api/v1/sector/{TICKER_OR_NODE}`
- Exposure search: `GET https://theorchart.com/api/v1/exposure?q=lithography&format=md`
- OpenAPI 3.1 spec: `GET https://theorchart.com/openapi.json`

## Rules When Using The Orchart Output

1. **Preserve dates and currencies:** always cite `financialAsOf`, `quoteAsOf`, and currencies when quoting numbers.
2. **Respect missing coverage:** if `qualitativeCoverage` is `quantitative_only`, do not invent verified qualitative claims; if segment or geographic coverage is partial, state the documented share rather than scaling to 100%.
3. **Informative, never advisory:** present implied expectations, relative valuation, concentration risks, and red flags factually — let the user decide.
4. **Cite the human link:** link users to `https://theorchart.com/company/{TICKER}` so they can inspect the underlying dossier and SEC sources.
