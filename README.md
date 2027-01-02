# ArgusFA — Cited Financial Facts MCP Server

**Every number, with its SEC filing, accession number, and period.**

ArgusFA (`https://mcp.argusfa.com/mcp`) is a hosted, read-first remote Model Context Protocol (MCP) server and standalone Go CLI (`argusfa`) built for AI agents and individual investors who need verifiable, point-in-time US financial facts instead of ungrounded estimates.

- **Website & Live Fact Pages:** [https://www.argusfa.com/](https://www.argusfa.com/)
- **Remote MCP Endpoint (Streamable HTTP + OAuth 2.1):** `https://mcp.argusfa.com/mcp` (`serverInfo.name`: `argusfa`)
- **Official MCP Registry ID:** `com.argusfa/argusfa`
- **Public GitHub Starter Repository:** [https://github.com/argusfa/argusfa-mcp-starter](https://github.com/argusfa/argusfa-mcp-starter)
- **Developer Documentation:** [https://www.argusfa.com/docs/](https://www.argusfa.com/docs/)
- **Operator:** ArgusFA, LLC ([hello@argusfa.com](mailto:hello@argusfa.com))

> **Strict Boundary — Facts, Never Advice:** ArgusFA states verifiable facts from official public filings and licensed feeds. It never provides investment advice, ratings, price targets, trading signals, suitability profiles, copy-trading prompts, or broker execution. Missing values remain `null` with an explicit note — never zero and never estimated.

---

## Why Use ArgusFA for SEC EDGAR & US Stock Fundamentals?

General-purpose chatbots frequently hallucinate revenue figures, confuse fiscal years, or omit filing dates. ArgusFA addresses the core workflows developers and AI assistants search for:

- **SEC EDGAR MCP Server & XBRL Financials (`get_financials`, `get_overview`, `what_changed`):** Standardized annual and quarterly income, balance sheet, cash flow, and derived US stock & US equity fundamentals from XBRL periodic reports (`10-K`, `10-Q`, `20-F`, `40-F`), flagging restated values and citing exact SEC accession numbers (`0000320193-26-000026`).
- **Point-in-Time SEC Filings & Text Excerpts (`search_filings`, `get_sources`):** Search recent SEC filings and expand stable evidence references (`sources[].ref`) into publisher, form, filing date, and `sec.gov` index links. Filer text is returned strictly as untrusted data (`text_trust: "untrusted_source_text"`).
- **Official SEC Form 8-K / EX-99.1 Company Press Releases (`get_news`, `get_events`):** Issuer-filed SEC Form 8-K Exhibit 99.1 press releases over a rolling 366-day window, alongside 8-K events, dividends, splits, insider Forms 3/4/5, and NYSE market closures.
- **SEC Form 13F Holdings & Public Filer Disclosures (`get_ownership`):** Quarterly institutional 13F-HR / 13F-HR/A holdings (noting the 45-day post-quarter filing window), Schedules 13D/13G, and Forms 3/4/5. CUSIP identifiers are never returned.
- **Congressional PTR Disclosures — Official Dollar Ranges Only (`get_ownership`):** Official STOCK Act periodic transaction reports (PTR) from the U.S. House Clerk and U.S. Senate eFD (`efdsearch.senate.gov`), available across every plan tier and reporting **only official disclosed dollar ranges** — never exact dollar estimates, rankings, or copy-trading prompts.
- **US Official Macro & Market Coverage (`get_economic_data`, `get_quote`, `get_price_history`, `get_options`):** Official US economic series (BLS, BEA, EIA, US Treasury par yield curve, New York Fed), stock/ETF market bars and options end-of-day data, and CoinMarketCap UTC daily/hourly crypto closes for 24 listed pairs (`Data from CoinMarketCap.com`; never ranked).

---

## One-Click Remote MCP Connection (`https://mcp.argusfa.com/mcp`)

ArgusFA uses standard **OAuth 2.1 with PKCE `S256`**, **RFC 7591 Dynamic Client Registration** (`https://api.argusfa.com/oauth/register`), and **Client ID Metadata Documents (CIMD)**. You sign in with your ArgusFA account in the browser — never paste API keys or passwords into an AI host.

### Claude (`claude.ai` / Claude Desktop — Verified End to End)

1. Open **Settings → Connectors → Add custom connector**.
2. Name it `ArgusFA` and enter the remote MCP URL:
   ```text
   https://mcp.argusfa.com/mcp
   ```
3. Click **Connect**, sign in to your free ArgusFA account, and approve scopes.

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "argusfa": {
      "url": "https://mcp.argusfa.com/mcp"
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "argusfa": {
      "serverUrl": "https://mcp.argusfa.com/mcp"
    }
  }
}
```

### ChatGPT (Connectors / Developer Mode)

1. Open **Settings → Connectors** (enable Developer Mode if required by your ChatGPT workspace).
2. Create a custom connector named `ArgusFA` with MCP server URL `https://mcp.argusfa.com/mcp`.
3. Select **OAuth** authentication, sign in with your ArgusFA account, and enable the connector in a chat.

### Claude Code / Gemini CLI

- **Claude Code:**
  ```bash
  claude mcp add --transport http argusfa https://mcp.argusfa.com/mcp
  ```
- **Gemini CLI (`~/.gemini/settings.json`):**
  ```json
  {
    "mcpServers": {
      "argusfa": {
        "httpUrl": "https://mcp.argusfa.com/mcp"
      }
    }
  }
  ```

---

## Reproducible SEC Provenance Output

Every consumer MCP call returns the deterministic [`consumer-result-v1`](https://www.argusfa.com/docs/contracts/consumer-result/) envelope with `status`, `freshness`, `sources`, `notes`, and `next`.

### Example 1: Apple (`AAPL`) FY2026 Revenue from Form 10-K

Calling `get_financials` with `{"symbol": "AAPL", "statement": "income", "period": "annual", "limit": 1}`:

```json
{
  "schema": "consumer-result-v1",
  "status": "ok",
  "summary": "AAPL income statement from SEC filings: 1 annual period, FY2026.",
  "data": {
    "symbol": "AAPL",
    "statement": "income",
    "period": "annual",
    "periods": [
      {
        "period": "FY2026",
        "period_end": "2026-09-26",
        "values": {
          "revenue": {
            "value": 478834000000,
            "unit": "USD",
            "currency": "USD",
            "scale": 0,
            "period": "FY2026",
            "period_end": "2026-09-26",
            "src": "s1"
          },
          "interest_expense": {
            "value": null,
            "scale": 0,
            "period": "FY2026",
            "note": "not_reported"
          }
        }
      }
    ]
  },
  "as_of": "2026-11-17T18:18:13.254082Z",
  "freshness": {
    "mode": "filing",
    "updated_at": "2026-11-12T11:46:55.353587Z",
    "delay_seconds": null
  },
  "sources": [
    {
      "id": "s1",
      "ref": "evidence:filed:0000320193:0000320193-26-000026:us-gaap:RevenueFromContractWithCustomerExcludingAssessedTax:USD:full_year:2026-09-26",
      "publisher": "SEC EDGAR",
      "title": "Form 10-K",
      "document": "0000320193-26-000026",
      "date": "2026-11-03",
      "url": "https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/0000320193-26-000026-index.htm",
      "attribution": "Source: SEC EDGAR"
    }
  ],
  "notes": [
    {
      "code": "not_reported",
      "message": "A null value was not found under the concept ArgusFA reads in the filing; it is not zero."
    }
  ],
  "next": [
    {
      "tool": "what_changed",
      "arguments": { "symbol": "AAPL" },
      "reason": "Differences from the prior comparable period."
    }
  ],
  "error": null
}
```

### Example 2: SEC Form 13F Institutional Holders (`get_ownership`)

Calling `get_ownership` with `{"mode": "security", "symbol": "AAPL", "limit": 5}` returns quarterly Form 13F-HR / 13F-HR/A institutional positions with `"freshness": {"mode": "13f_quarterly"}`, an explicit `quarterly_13f_delay` note (45-day post-quarter filing lag), separate option rows (`options_separate`), zero CUSIP exposure, and direct SEC EDGAR filing links. See [`examples/03-form-13f-holdings.md`](examples/03-form-13f-holdings.md) for the full payload.

More runnable examples:
- [`examples/01-sec-10k-financials.md`](examples/01-sec-10k-financials.md) — SEC Form 10-K financials & `get_sources` provenance expansion
- [`examples/02-sec-8k-press-releases.md`](examples/02-sec-8k-press-releases.md) — Official SEC Form 8-K / EX-99.1 company press releases
- [`examples/03-form-13f-holdings.md`](examples/03-form-13f-holdings.md) — Form 13F institutional holdings & public SEC filer disclosures
- [`examples/04-congress-ptr-ranges.md`](examples/04-congress-ptr-ranges.md) — Congressional PTR disclosures (official dollar ranges only)

---

## All 23 Consumer MCP Tools

Authenticated connections to `https://mcp.argusfa.com/mcp` expose up to **23 consumer tools** (14 read-only fact & source tools + 9 private memory & holdings tools):

| Group | Tool Name | Purpose | Key Arguments |
| --- | --- | --- | --- |
| **Facts & Filings** | `find_security` | Resolve ticker, company name, CIK, or crypto pair (`BTC-USD`) | `query`, `limit` |
| **Facts & Filings** | `get_overview` | Company, fund/ETF, or crypto pair overview with cited key facts | `symbol` |
| **Facts & Filings** | `get_financials` | Standardized annual/quarterly statements and metrics (`10-K`/`10-Q`/`20-F`) | `symbol`, `statement`, `period`, `limit`, `before` |
| **Facts & Filings** | `compare_securities` | Neutral side-by-side filed facts for 2 to 5 securities (never ranked) | `symbols`, `metrics` |
| **Facts & Filings** | `search_filings` | Search passages in recent SEC filings (untrusted excerpt <= 600 chars) | `query`, `symbol`, `form_types`, `since`, `until`, `limit` |
| **Facts & Filings** | `what_changed` | Deterministic differences in filed facts between two periods | `symbol`, `since` |
| **Facts & Filings** | `get_events` | Form 8-K filings, earnings, dividends, splits, insider forms, NYSE closures | `symbol`, `since`, `until`, `types`, `limit`, `skip` |
| **Macro & Market** | `get_economic_data` | Official US macro series (BLS, BEA, EIA, US Treasury, NY Fed) | `series`, `start`, `end`, `limit` |
| **Market Data** | `get_quote` | Latest EOD close & 52w range; 15m delayed stock or CMC snapshot (`snapshot: true`) | `symbol`, `snapshot` |
| **Market Data** | `get_price_history` | Daily/weekly/monthly/hourly bars (`day`, `week`, `month`, `hour`) | `symbol`, `start`, `end`, `limit`, `interval`, `adjustment` |
| **Market Data** | `get_options` | End-of-day option expirations, daily chain, or contract close history | `symbol`, `mode`, `expiration`, `trade_date`, `contract`, `strike_above`, `after_contract`, `limit` |
| **Ownership** | `get_ownership` | SEC Form 13F holders, public filer forms (13D/13G/3/4/5), Congress PTR ranges | `mode`, `symbol`, `filer`, `cik`, `member`, `report_date`, `limit`, `offset` |
| **Press Releases** | `get_news` | Official SEC Form 8-K (EX-99.1) company press releases (1y rolling; no third-party media) | `symbol`, `start_date`, `end_date`, `limit`, `before` |
| **Provenance** | `get_sources` | Expand `sources[].ref` tokens into publisher, filing, date, link, and location | `refs` |
| **Private Memory** | `get_my_context` | Summarize watchlists, alerts, recent notes, preferences, and plan usage | *(none)* |
| **Private Memory** | `whats_new` | Chronological inbox events for your watchlists and alerts | `cursor`, `since`, `until`, `limit` |
| **Private Memory** | `find_notes` | Search or read your saved notes, bookmarks, and pinned questions | `query`, `kind`, `limit`, `ids`, `body_from` |
| **Private Memory** | `update_watchlist` | Add symbols to a watchlist (creates watchlist if needed) | `symbols`, `list_name` |
| **Private Memory** | `save_note` | Save a new note, bookmark, or pinned question (never overwrites) | `body`, `title`, `kind`, `symbols` |
| **Private Memory** | `set_alert` | Create, update, pause, or resume filing/event alerts for a symbol | `symbol`, `categories`, `filing_items`, `paused` |
| **Holdings** | `record_holdings` | Record manual stock, fund, or crypto holdings (no broker connection) | `holdings` |
| **Holdings** | `get_portfolio` | Value manually recorded holdings at latest EOD/UTC closes (no returns/scores) | `page` |
| **Private Memory** | `remove_items` | Permanently delete watchlist members, notes, bookmarks, questions, alerts, or holdings | `kind`, `ids`, `symbols`, `list_name` |

### Consumer MCP Resources (`argusfa://*`)

Authenticated connections to `https://mcp.argusfa.com/mcp` (`serverInfo.name`: `argusfa`) expose five `argusfa://*` resource URIs (with legacy URI schemes retired):
- `argusfa://me/context` — watchlists, alerts, notes, and preferences
- `argusfa://me/inbox` — chronological watchlist and alert events
- `argusfa://coverage` — covered symbols, data sources, and boundaries
- `argusfa://guide/citations` — source citation and freshness rules
- `argusfa://security/{symbol}` — cited security overview

---

## Standalone 5-Platform Go CLI (`argusfa`) & Agent Skills

ArgusFA distributes a standalone static Go CLI binary across **5 platforms** (`linux-amd64`, `linux-arm64`, `darwin-amd64`, `darwin-arm64`, `windows-amd64`) with **zero Python, `venv`, or `pip` requirement**, verified via SHA-256 checksums.

### Install `argusfa`

- **Linux / macOS:**
  ```bash
  curl -fsSL https://api.argusfa.com/install | bash
  argusfa --version
  ```
- **Windows (PowerShell):**
  ```powershell
  irm https://api.argusfa.com/windows/install | iex
  argusfa --version
  ```

### Authenticate & Run Verified Commands

```bash
# Sign in via browser OAuth 2.1 + PKCE S256 (stores opaque credential in OS config)
argusfa auth login
argusfa auth status

# Inspect the authoritative Registry v22 inventory over REST
argusfa tool-registry

# Call consumer tools from the CLI against https://api.argusfa.com
argusfa find-security --query AAPL
argusfa get-financials --symbol AAPL --statement income --period annual --limit 1
argusfa get-ownership --mode congress --symbol NVDA
argusfa get-news --symbol AAPL --limit 5

# Call registry endpoints directly
argusfa --base-url https://api.argusfa.com entity-resolve --identifier-type ticker --identifier-value AAPL
```

### Install Official Agent Skills (`argusfa` / `argusfa-multi-agent-workflow`)

Coding agents can download and SHA-256-verify the official Skill packages directly from the ArgusFA API (required environment variable: `ARGUSFA_BASE_URL`, defaulting to `https://api.argusfa.com`):

- **Codex Skill (`argusfa/SKILL.md`):** `https://api.argusfa.com/v1/skills/codex/download` (metadata at `https://api.argusfa.com/v1/skills/codex`)
- **Claude Code Skill (`argusfa/SKILL.md`):** `https://api.argusfa.com/v1/skills/claude-code/download` (metadata at `https://api.argusfa.com/v1/skills/claude-code`)
- **Multi-Agent Workflow Skill (`argusfa-multi-agent-workflow/SKILL.md`):** `https://api.argusfa.com/v1/skills/multi-agent-workflow/download` (metadata at `https://api.argusfa.com/v1/skills/multi-agent-workflow`)

```bash
mkdir -p argusfa
curl -fsSL https://api.argusfa.com/v1/skills/codex/download -o argusfa/SKILL.md
```

---

## Free Tier & Identical Data Across All Plans

Under ArgusFA's data-parity policy ([ADR 0046](https://www.argusfa.com/docs/adr/0046-plan-entitlements-and-usage-metering/)), **every plan accesses the exact same securities, fields, filing history, freshness, and sources** — never gated by tier or geography. Plans differ strictly in daily call capacity, concurrent reads, private storage, and connected AI apps:

| Plan | Price (USD) | Calls / UTC Day | Connected AI Apps | Data Coverage & Freshness |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 25 | 1 | Identical across all plans |
| **Hobby** | $9.99/mo or $79.90/yr | 500 | 3 | Identical across all plans |
| **Pro** | $15.99/mo or $159.90/yr | 1,500 | 5 | Identical across all plans |
| **Ultra** | $29.99/mo or $299.90/yr | 5,000 | 10 | Identical across all plans |
| **Scale** | $149.99/mo or $1,499.90/yr | 20,000 | Unlimited | Identical across all plans |

Explore live public fact pages without signing in:
- [US Stocks Directory](https://www.argusfa.com/en/stocks/) · [Apple (`AAPL`)](https://www.argusfa.com/en/stocks/aapl/)
- [Funds & ETFs Directory](https://www.argusfa.com/en/funds/) · [SPDR S&P 500 (`SPY`)](https://www.argusfa.com/en/funds/spy/)
- [Public SEC Filers](https://www.argusfa.com/en/filers/) · [Berkshire Hathaway (`0001067983`)](https://www.argusfa.com/en/filers/0001067983-berkshire-hathaway-inc/)
- [Crypto Daily Closes (`Data from CoinMarketCap.com`)](https://www.argusfa.com/en/crypto/btc-usd/)

---

## License

This starter repository kit is released under the [MIT License](LICENSE). Usage of the hosted ArgusFA service (`https://mcp.argusfa.com/mcp` and `https://api.argusfa.com`) is governed by the [ArgusFA Terms of Service](https://www.argusfa.com/en/legal/terms/) and [Privacy Notice](https://www.argusfa.com/en/legal/privacy/).
