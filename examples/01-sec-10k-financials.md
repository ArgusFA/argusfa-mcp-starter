# Example 01: SEC Form 10-K Financials & Source Provenance (`get_financials` + `get_sources`)

Retrieve standardized annual income statement figures for Apple Inc. (`AAPL`) from SEC XBRL filings, then expand the stable `sources[].ref` identifier into full filing metadata.

## 1. MCP Tool Call (`get_financials`)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_financials",
    "arguments": {
      "symbol": "AAPL",
      "statement": "income",
      "period": "annual",
      "limit": 1
    }
  }
}
```

## 2. Equivalent `argusfa` CLI Command

```bash
argusfa get-financials --symbol AAPL --statement income --period annual --limit 1
```

## 3. Reproducible `consumer-result-v1` Response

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
      "arguments": {
        "symbol": "AAPL"
      },
      "reason": "Differences from the prior comparable period."
    }
  ],
  "error": null
}
```

## 4. Expand Full Provenance (`get_sources`)

Pass the stable `sources[].ref` value (never the short `"s1"` label) to `get_sources` to inspect the exact SEC filing metadata:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_sources",
    "arguments": {
      "refs": [
        "evidence:filed:0000320193:0000320193-26-000026:us-gaap:RevenueFromContractWithCustomerExcludingAssessedTax:USD:full_year:2026-09-26"
      ]
    }
  }
}
```

Equivalent `argusfa` CLI command:

```bash
argusfa get-sources --refs '["evidence:filed:0000320193:0000320193-26-000026:us-gaap:RevenueFromContractWithCustomerExcludingAssessedTax:USD:full_year:2026-09-26"]'
```

## Provenance Rules

- Values missing from the filing under the standard XBRL concept remain `null` with `"note": "not_reported"`, never `0`.
- Restated figures from amended reports (`/A`) carry `"restated": true` and a `restated_from` note.
- Live public page: [https://www.argusfa.com/en/stocks/aapl/](https://www.argusfa.com/en/stocks/aapl/).
