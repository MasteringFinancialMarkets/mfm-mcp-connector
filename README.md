# MFM connector for AI assistants (MCP)

Connect your AI assistant (Claude, ChatGPT, Gemini or any client of the Model Context Protocol) to **Mastering Financial Markets**. It then reads the financial statements of listed companies from the official filings, with the source and the date of every figure, together with the audit controls recorded for each company and the long-term part of the price of stock markets.

| | |
|---|---|
| Server address | `https://masteringfinancialmarkets.com/ai/mcp` |
| Transport | Streamable HTTP |
| Account | a free MFM account with a confirmed email; the app asks you to sign in (OAuth) |
| Official MCP registry | `com.masteringfinancialmarkets/mfm` ([server.json](server.json)) |
| Step-by-step guide with screenshots | https://masteringfinancialmarkets.com/en/connect-ai/ |

## Connect

**Claude (claude.ai, desktop and mobile).** Menu → Customize → Connectors → «+ Add» → «Add custom connector». Name: `MFM`; MCP server URL: the address above; then «Connect» and sign in to MFM.

**Claude Code**

```bash
claude mcp add --transport http mfm https://masteringfinancialmarkets.com/ai/mcp
```

**ChatGPT (computer app).** Settings → Plugins → «Add» → «Add MCP server»: name `MFM`, type «Streamable HTTP», the address above → «Save», then sign in to MFM. From the website or a phone it takes developer mode: see the guide.

**Gemini CLI**

```bash
gemini mcp add --transport http mfm https://masteringfinancialmarkets.com/ai/mcp
```

then `/mcp auth mfm`. The custom apps of the Gemini app are documented by Google for some countries only; see the guide.

## Tools

Twelve tools only read. Three send something to MFM, and only when you ask explicitly. None of them can change financial data or official audits.

| Tool | What it does | Reads / sends |
|---|---|---|
| `search` | Search companies, pages and published datasets by name, ticker, ISIN or keyword | reads |
| `fetch` | Read one part of a published company profile, document or dataset | reads |
| `screen_companies` | Select companies by the parameters you choose (latest twelve months of each profile) | reads |
| `list_datasets` | Browse the catalogue of public datasets, also by verification level | reads |
| `market_series` | Every aggregated series of one market in one request (open data) | reads |
| `long_term_calculator` | Recompute the long-term part of a price with the premium and the growth you choose (formula v47) | reads |
| `portfolio_calculator` | The site's portfolio calculator on the positions you write; nothing is stored | reads |
| `accumulation_plan` | Simulate a past monthly accumulation plan on the open-data series | reads |
| `bond_calculator` | Price, yield, duration and convexity from the cash flows you supply | reads |
| `eur_usd_fx_calculator` | Local price return and ECB exchange-rate effect on the lots you enter | reads |
| `quota_status` | Your account's quotas and speed limits; nothing is consumed | reads |
| `list_user_proposals` | Browse the public register of user proposals | reads |
| `request_update` | Ask MFM to update or fully compute a company | sends, on request |
| `submit_feedback` | Report a technical data error, with the official source | sends, on request |
| `submit_peer_review` | Review a public user proposal | sends, on request |

Every tool declares its title and whether it is read-only (`readOnlyHint`, `destructiveHint`).

## Example questions

- «Connect to MFM and show me the net income and the owner earnings of Microsoft over the last five fiscal years, with the filing and its date for each figure.»
- «Which audit controls did MFM record for Toyota Motor, with their dates and outcomes?»
- «How far is the S&P 500 price above its long-term part on the six measures, and which one is the reference?»
- «Select the German and French companies with a return on equity above 15% in the latest twelve months and list the sources.»
- «Run the MFM portfolio calculator on these holdings: …»

## How your AI should answer

- Say which earnings measure and which formula a figure uses, and quote the filing and its date.
- Report each company's verification level (1, 2 or 3) and the controls actually recorded; a level is not a certificate of correctness.
- A missing figure is «not available» with its reason, never zero.
- Description only: no investment advice, no recommendations, no price forecasts.

## Data under licence

Data under licence are never published by MFM. Your AI can download them itself, from the official source or from any provider it has access to, and apply the formulas and parameters published by MFM. For example, live share prices can be fetched directly by your AI. Prices are only one example: the same holds for every item under licence.

## More

- Instructions for AI: https://masteringfinancialmarkets.com/llms.txt and https://masteringfinancialmarkets.com/ai-agents.json
- Audit page: https://masteringfinancialmarkets.com/en/audit/
- Terms of use: https://masteringfinancialmarkets.com/en/legal/. This repository contains documentation only, no data and no code of the site.
