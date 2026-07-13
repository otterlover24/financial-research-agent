# Goals

## Project Goal

This application seeks to help stock investors to perform investment research to decide whether to buy or sell a stock.

## Learning Goals

Refresh my knowledge on

- LangGraph
- evaluation
- tool use
- agentic RAG
- multi-agent system
- human-in-the-loop
- memory
- productionizing

# Constraints

- Use free data sources.
- User to provide own API key (bring your own key).
- Legally, the output should not consititue financial advice.

# Tech stack

- Poetry for Python dependency management
- LangGraph for LLM orchestration framework
- FastAPI for backend
- Postgres for database
- NextJS for frontend
- AWS for deployment

# Data sources and free limits

Research date: 2026-07-13. This is an engineering shortlist, not legal advice. Re-check each provider before production use because free-plan limits and data licenses change.

## Summary table

| Source                                                                                        | Best use in this project                                                                 | Free-tier limit found                                                                                       | Key terms / conditions                                                                                                                                                       | Fit                                                                             |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | Filings, filing metadata, standardized XBRL facts from 10-K/10-Q/8-K and similar reports | No API key required; SEC fair-access limit is no more than 10 requests/second across automated EDGAR access | Must comply with SEC privacy/security policy and automated access rules; use bulk ZIP files for large pulls                                                                  | Primary source for US-company filings and fundamentals                          |
| [FRED API](https://fred.stlouisfed.org/docs/api/fred/)                                        | Macro indicators, rates, inflation, employment, GDP, recession context                   | Free account/API key required; no specific hard quota found in the official docs reviewed                   | Every user/application should use its own API key; third-party series may have separate copyright or usage restrictions                                                      | Primary source for macro context                                                |
| [Alpha Vantage](https://www.alphavantage.co/premium/)                                         | Low-volume stock prices, technical indicators, company overview, news/sentiment          | Standard free usage limit is 25 API requests/day                                                            | Terms grant personal, non-commercial use unless otherwise agreed; commercial use requires contacting Alpha Vantage                                                           | Useful for demo only; too low for broad production use                          |
| [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs/pricing)      | Convenient normalized financial statements, ratios, profiles, market news                | Basic plan: 250 calls/day; 500 MB trailing 30-day bandwidth limit                                           | Personal-use license is non-commercial; no redistribution/display in multi-user tools without specific agreement                                                             | Useful fallback for normalized fundamentals, but licensing needs review         |
| [Twelve Data](https://twelvedata.com/pricing)                                                 | Quotes, time series, technical indicators, forex/crypto reference data                   | Basic plan: 8 API credits/minute and 800/day                                                                | Individual pricing is for personal, internal, non-commercial use; free tier cannot be used commercially; redistribution/external display requires explicit permission/add-on | Candidate for personal demo quotes; risky for public app display                |
| [Tiingo](https://www.tiingo.com/about/pricing)                                                | EOD prices, news, ETFs/mutual funds, limited fundamentals                                | Starter plan: 500 unique symbols/month, 50 requests/hour, 1,000 requests/day, 1 GB/month                    | Starter license is internal use only; Tiingo states internal use means personal use and no display/share with another person or organization                                 | Candidate for personal research workflows; not enough for public redistribution |

## Practical recommendation

- Use [SEC EDGAR](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) as the default authoritative source for US-company filings and reported financials. It is free, keyless, government-hosted, and better aligned with defensible research citations than vendor-normalized data.
- Use [FRED](https://fred.stlouisfed.org/docs/api/fred/) for macro context. Keep per-user API keys because FRED's API-key docs say users of an application should use their own key.
- Use vendor APIs only behind bring-your-own-key configuration. Do not hard-code shared keys, and do not silently pool one developer key across users.
- Treat most vendor free tiers as personal/internal-use only unless the provider explicitly grants public display, redistribution, or commercial-use rights.
- Cache carefully: store source URL, retrieval timestamp, provider, ticker/CIK, request parameters, and raw filing accession where applicable. Do not cache or redistribute vendor data beyond the provider's allowed retention/display terms.
- Build rate limiting per provider. Suggested conservative defaults: SEC `<= 5 req/s` with bulk downloads for backfills, Alpha Vantage `<= 25 req/day`, FMP `<= 250 req/day`, Twelve Data `<= 8 credits/min and <= 800/day`, Tiingo `<= 50 req/hour and <= 1,000/day`.
- Always show citations and timestamps in generated research. This supports auditability and helps keep the output clearly informational rather than personalized financial advice.

## Source-specific notes

- **SEC EDGAR**: Best legal/quality baseline for US public-company research. `data.sec.gov` APIs expose submissions and XBRL facts without authentication; SEC says the APIs update throughout the day and bulk ZIP files are available for large downloads. Use a descriptive `User-Agent`, respect fair access, and prefer CIK/accession identifiers over ticker-only lookups.
- **FRED**: Good for economic backdrop that can contextualize rates, inflation, consumer demand, unemployment, yield curve, and recession indicators. Watch third-party copyrights on individual series; FRED's terms say data-series owners can impose their own restrictions.
- **Alpha Vantage**: Simple integration surface, but the free limit is extremely tight for an agent that may make multiple tool calls per report. Good for manual demos or single-ticker experiments; not suitable as the sole market-data backend.
- **Financial Modeling Prep**: Convenient because it normalizes statements, ratios, profiles, and market news. Main risk is license scope: personal-use terms restrict commercial use, account sharing, third-party access, and display in multi-user applications.
- **Twelve Data**: Strong coverage for quotes/time series, but the free/basic terms are explicitly non-commercial and rate-limited by credits. Some endpoints consume more than one credit, so report-generation workflows need a budget guardrail.
- **Tiingo**: Better free quota than Alpha Vantage for personal workflows, but the license is internal-use only and does not fit a public/shared research app without additional rights.

## Avoid or defer

- Avoid relying on unofficial Yahoo Finance scraping libraries for core functionality. They are operationally fragile, can break without notice, and are harder to justify from a terms/compliance standpoint.
- Defer paid/enterprise feeds until the product needs real-time market data, broad exchange coverage, redistribution, or commercial display rights.

# Timeline

- Demo in 1 week
- v1 in another week

# Demo scope

## Demo objective

Demonstrate an end-to-end, single-user research workflow for one US-listed company at a time. The demo should help the user investigate an investment thesis with traceable evidence; it must not issue personalized buy/sell instructions or execute trades.

## Primary user flow

1. The user enters a ticker and an optional research question or thesis, such as `AAPL` and "Is services growth offsetting hardware cyclicality?"
2. The system resolves the ticker to a company/CIK and retrieves the latest available 3 years worth of 10-K and 10-Q data from SEC EDGAR.
3. A LangGraph workflow plans the research, retrieves relevant filing passages and financial facts, and identifies missing or conflicting evidence.
4. Before synthesis, the user can review the research plan and collected sources, then approve, edit, or cancel the report generation step.
5. The system produces a structured research brief with inline citations, source links, filing dates, and retrieval timestamps.

## Research coverage

- Company overview and business segments from the latest 10-K.
- Recent developments from the latest 10-Q.
- Three-year annual and recent quarterly trends for revenue, operating income, net income, cash flow, and relevant margins when SEC XBRL facts are available.
- Recent news that have material impact on stock valuation on the stock's investor relations, as well as web research.
- Evidence-backed strengths, risks, open questions, and bull/base/bear scenarios.
- Create DCF model for bull/base/bear scenarios in a single Microsoft Excel file.
- Price graph to optimize execution price by generating trade execution strategy including order type, price point, and quantity.

## Agent workflow

- **Research planner:** converts the user's question into a small set of research tasks and required evidence.
- **Filing researcher:** retrieves SEC facts and passages relevant to those tasks.
- **News researcher:** gathers news that have material impact on stock price valuation in the past 3 month
- **Skeptical reviewer:** flags unsupported claims, stale evidence, contradictions, and important unanswered questions.
- **Report synthesizer:** creates the final brief using only collected evidence and preserves source provenance.

These roles may be implemented as nodes in one LangGraph rather than independently deployed agents. The demo prioritizes visible orchestration, tool use, and failure handling over agent autonomy.

## Interface and storage

- A minimal NextJS page for ticker/question input, research-plan approval, progress, and report display.
  - Create a graph visualization for all the stages and the status of each agent.
- A FastAPI backend exposing the research workflow and run status.
- Postgres persistence for research runs, report output, and source metadata. API keys must remain user-provided secrets and must not be stored in plaintext or written to logs.
- Cache fundamentals and pricing data to reduce amount of querying required
- Clear loading, invalid-ticker, provider-rate-limit, missing-data, and partial-result states.

## Demo quality bar

- Every material factual claim in the report links to a collected source; uncited model knowledge is not presented as fact.
- The report distinguishes reported facts, model inferences, and scenario assumptions.
- A failed optional provider does not prevent an SEC-based report from completing.
- The UI and report display a prominent "informational research, not financial advice" notice.
- A small evaluation set covering at least three US companies checks ticker resolution, citation validity, answer groundedness, numerical consistency, and advice-policy wording.
- Unit/integration tests cover the happy path plus invalid ticker, SEC failure, missing XBRL facts, and optional-provider rate limiting.

## Explicitly out of scope for the demo

- Non-US companies, funds, options, crypto, and private companies.
- Real-time or intraday market data, comprehensive news coverage, and technical analysis.
- Portfolio construction, personalized recommendations, price targets, trade execution, or brokerage integration.
- Multi-user accounts, billing, collaboration, long-term conversational memory, and production-scale authorization.
- Production AWS deployment, high availability, broad observability, and exhaustive security/compliance review.

# v1 scope

- DCF model for base case with key parameters highlighted for user to adjust
- Long conversation memory
- Log of decision taken, actual PnL, and lessons learnt
- Multi-user account and billing
- AWS deployment
- Production-grade authentication and authorization
