# The Orchart MCP Server & Agent Skill

**Free remote MCP server, Markdown dossiers, and REST API** that translate stock prices and portfolios into plain-English valuation arithmetic and real economic structure across **1,400+ companies** and **350+ leaf industries**.

- **Remote MCP endpoint (Streamable HTTP):** `https://theorchart.com/mcp`
- **No API key required · Zero local installation**
- **Human citation dossiers:** `https://theorchart.com/company/AAPL`
- **Token-efficient Markdown:** `https://theorchart.com/company/AAPL.md`
- **OpenAPI 3.1 schema:** `https://theorchart.com/openapi.json`
- **LLM index:** `https://theorchart.com/llms.txt`

---

## Why This Exists

When a user asks an AI assistant *"what do you think of Apple?"* or *"review my portfolio"*, most agents fetch a quote and recite P/E, PEG, and P/S multiples.

**The Orchart** gives agents what raw quote APIs do not:

1. **Plain-English implied expectations** — e.g. *"At $327.68, earning 10%/yr requires Free Cash Flow to grow 12.93% per year for 10 years (vs 11% past 5Y CAGR)"* and *"to earn back today's price in 5 years from cash flow alone, FCF would have to grow 78.5% per year"*.
2. **True look-through portfolio exposure** — aggregates holdings by documented 10-K revenue segments (never scaling missing percentages to 100%), SEC geographic disclosures, currency exposure, and shared upstream supply-chain bottlenecks.
3. **Real sub-sector peers & quartiles** — compares each business against its actual economic leaf industry rather than broad GICS labels.
4. **Honest accounting & strict truth boundary** — real FCF (`OCF − CapEx`), SBC dilution share, net debt/EBITDA, explicit snapshot/FX dates, and `qualitative: null` whenever claims haven't been source-checked. Informative context only, never investment advice.

---

## Quick Start

### Claude Code / Claude Desktop

```bash
claude mcp add --transport http theorchart https://theorchart.com/mcp
```

Or add to your MCP config (`claude_desktop_config.json` / `.mcp.json`):

```json
{
  "mcpServers": {
    "theorchart": {
      "type": "http",
      "url": "https://theorchart.com/mcp"
    }
  }
}
```

### Cursor / Windsurf

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "theorchart": {
      "url": "https://theorchart.com/mcp"
    }
  }
}
```

### Agent Skill (OpenClaw, Claude Code, Codex, Cursor, etc.)

```bash
npx skills add theorchart/orchart-mcp --skill orchart
```

### ChatGPT Custom GPT Actions

Import `https://theorchart.com/openapi.json` directly into your GPT Action schema (no authentication required).

### Direct Markdown / cURL (Zero Setup)

```bash
curl -s https://theorchart.com/company/AAPL.md
curl -s "https://theorchart.com/api/v1/portfolio?tickers=NVDA,TSM,ASML,AAPL&format=md"
curl -s https://theorchart.com/compare/NVDA-vs-AMD.md
curl -s "https://theorchart.com/api/v1/exposure?q=lithography&format=md"
```

---

## Available MCP Tools (5)

| Tool | What it returns |
| --- | --- |
| `get_company_dossier(ticker)` | Plain-English implied growth & payback scenarios, fundamentals, sub-sector quartiles, leaf peers, 10-K revenue segments, SEC geography, value-chain flows, accounting flags, and verified disclosures. |
| `analyze_portfolio(holdings \| tickers)` | Weighted look-through sector exposure by documented revenue segments, SEC geography, currency exposure, weighted Reverse DCF expectations, shared bottlenecks, and concentration flags. |
| `compare_companies(tickers)` | Side-by-side comparison (up to 10 tickers) with FX-normalized USD market caps, valuation multiples, margins, growth, leverage, and implied growth. |
| `get_sector_context(sector_or_ticker)` | Taxonomy path, sub-sectors, companies ranked by USD market cap, sector valuation/margin quartiles, and upstream/downstream value-chain flows. |
| `find_exposure(query, limit?)` | Companies with direct (primary sector/theme) and indirect (revenue segment %) exposure to any technology, industry, or supply-chain bottleneck. |

---

## Real Output Example

### `get_company_dossier("AAPL")` (excerpt)

> **What Today's Price Implies (Model Scenarios, Not Forecasts)**
> - At $327.68, earning a 10%/yr return requires FCF to grow 12.93% per year for 10 years (vs 11% historical 5Y CAGR), assuming the business sells for 18 years of its Year-10 cash flow at the end.
> - If FCF keeps growing at its historical pace (11%/yr), it takes ~18 years of cumulative cash flow to earn back today's $327.68 price (after subtracting SBC, which equals 10.1% of FCF).
> - To earn back today's $327.68 price in 5 years from cash flow alone, FCF would have to grow 78.5% per year (at 0% growth it would take 38.9 years).
> - Of today's $327.68 price, 25.2% ($82.68) is supported by current profits with zero future growth (requiring an 11%/yr return); the remaining 74.8% is paying for future growth.
> - Compared with a 10-year US Treasury bond paying 4.3%/yr, this stock currently generates 2.86% in annual FCF per dollar invested (1.44pp less than Treasuries), with a 0.32% dividend yield.

### `analyze_portfolio(["NVDA", "TSM", "ASML", "AAPL"])` (excerpt)

> **True Look-Through Sector Exposure (segment coverage: 94.5%)**
> - Technology & Telecom: **94.03%** · Retail & Consumer: **5.98%**
> - Top sub-sectors: Fabrication `25%`, Lithography `25%`, Consumer Electronics `19.02%`, Compute `18.8%`, Digital Services `5.98%`, Networking `3.62%`, AI Chips `2.57%`
> - Weighted Implied 10Y Annual FCF Growth: **11.8%** · Weighted Net Margin: **43.8%**

---

## Disclaimer

The Orchart provides informative economic and financial context only — never investment advice, price targets, or buy/sell recommendations.
