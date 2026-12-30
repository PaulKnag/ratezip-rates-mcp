# RateZip Bank Deposit, Mortgage, and Auto Insurance Research

[![RateZip MCP connector](https://glama.ai/mcp/connectors/com.ratezip/rates/badges/score.svg)](https://glama.ai/mcp/connectors/com.ratezip/rates)

Open-source companion & plugin package for RateZip's hosted Model Context Protocol (MCP) server (`com.ratezip/rates`), including the ten-tool Grok Bot marketplace submission (package version **1.2.1**) and the canonical twelve-tool public server (`https://mcp.ratezip.com/mcp`, server **1.3.0**).

**Canonical public endpoint (12 tools):** `https://mcp.ratezip.com/mcp`  
**Grok Bot marketplace endpoint (10 tools):** `https://mcp.ratezip.com/mcp/grok-marketplace`  
**Transport:** Streamable HTTP  
**Authentication:** none; no RateZip account or API key required (zero PII)  
**Publisher:** Peklava LLC d/b/a RateZip (NMLS ID 1592292)  
**Package license:** [MIT](LICENSE)

## One-Click Connect (`https://mcp.ratezip.com/mcp`)

- **Claude:** [Add from Claude Connectors Directory](https://claude.ai/directory/connectors/ratezip-bank-deposit-and-mortgage-rates)
- **ChatGPT:** [Add from ChatGPT App Directory](https://chatgpt.com/plugins/plugin_asdk_app_6a79013a1fb4819182b4358e06dba242)
- **Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=ratezip-rates&config=eyJ1cmwiOiJodHRwczovL21jcC5yYXRlemlwLmNvbS9tY3AifQ==)
- **VS Code:** [Add to VS Code](vscode:mcp/install?%7B%22name%22%3A%22ratezip-rates%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.ratezip.com%2Fmcp%22%7D)
- **Claude Code CLI:** `claude mcp add --transport http ratezip-rates https://mcp.ratezip.com/mcp`
- **Google Antigravity:** `agy plugin install https://github.com/Peklava-LLC/ratezip-antigravity-plugin`
- **Microsoft Copilot & Grok:** [Copilot Guide](https://mcp.ratezip.com/copilot) · [Grok Guide](https://mcp.ratezip.com/grok)

### OpenAI Responses API (5 lines, no auth)

```python
from openai import OpenAI

resp = OpenAI().responses.create(
    model="gpt-5",
    tools=[{
        "type": "mcp",
        "server_label": "ratezip_rates",
        "server_url": "https://mcp.ratezip.com/mcp",
        "require_approval": "never",
    }],
    input="Compare today's live HELOC rates (with Fed Prime) and 12-month CD rates for $50,000, with sources and timestamps.",
)
```

### Why Ground Financial Prompts with MCP?

In RateZip's live weekly [AI Rate Accuracy Benchmark](https://www.ratezip.com/data/ai-rate-accuracy) (8 weeks tracked, 1,485+ scored answers, updated December 30, 2026):

| Mode | Exact / Close Rate | Material Error Rate | Avg Dollar Error (Auto/Home) |
|---|---|---|---|
| **Model Memory (No Web)** | 4% to 28% | 16% to 20% | $603 to $3,180 |
| **Default Web Search** | 52% to 56% | 12% to 28% | $1,384 to $5,512 |
| **With RateZip MCP (`mcp.ratezip.com/mcp`)** | **100% (17/17)** | **0%** | **$0.00 (0 bps)** |

The canonical `/mcp` endpoint serves all ten research tools listed below plus `get_reverse_mortgage_rates` (daily U.S. Treasury 10-Yr/1-Yr CMT, NY Fed 30-Day SOFR, observed FHA HECM & proprietary jumbo quotes, and 2026/2027 FHA caps) and `match_live_offers` (zero-PII, 38-state NMLS #1592292 live comparison links). `get_mortgage_rates(loan_type="HELOC")` also returns the official Federal Reserve H.15 Bank Prime Loan Rate (`DPRIME`) alongside multi-lender HELOC observations.

The [November 22, 2026 coverage update](docs/rate-watch-2026-11-22.md) lists the rates, account terms, and date of the weekly deposit comparison served by `get_rate_watch_report`.

## Package and connection

This repository's root is an [Agent Plugin](https://agent-plugins.org/):

- [`plugin.json`](plugin.json) identifies the plugin and its license.
- [`mcp.json`](mcp.json) connects to the hosted MCP endpoint.
- [`skills/ratezip-rates/SKILL.md`](skills/ratezip-rates/SKILL.md) explains tool selection, rate provenance, auto-benchmark boundaries, and calculation assumptions.

Use the repository root in clients that support Agent Plugins. [Cursor documents support for this format](https://cursor.com/docs/reference/plugins). In a client that accepts a remote MCP connector, enter the endpoint above and select Streamable HTTP with no authentication. No local server, install script, executable hook, or credential is bundled.

## Connect directly in Grok Bot

1. In the Grok Bot desktop app, open **Connect apps** and choose **Add a custom connector** if your workspace allows custom connectors.
2. Name it **RateZip**, choose **Remote HTTPS** and enter the server URL `https://mcp.ratezip.com/mcp/grok-marketplace`.
3. Leave the optional credentials blank and select **Add plugin**.
4. Try the home equity example below. For $100,000 at 8% over 120 months with zero fees, the monthly principal and interest should be **$1,213.28**.

[See Grok Bot's connector instructions](https://docs.grok.com/grok-bot/computer-and-apps).

For marketplace review, use the dedicated endpoint in [mcp.json](mcp.json). It exposes exactly the ten tools listed below. Other RateZip endpoints and the general service registry entry in [server.json](server.json) have separate tool catalogs.

## Ten read-only tools

| Tool | Purpose |
|---|---|
| `compare_deposit_options` | Compare published deposit options against a balance, product, holding period, state, and explicitly requested fee or direct-deposit requirements. Unknown terms remain unknown. |
| `get_savings_rates` | Retrieve published savings and money-market APYs. An optional balance resolves published balance tiers. |
| `get_cd_rates` | Retrieve published CD APYs by term, with minimums and conditions. |
| `get_rate_watch_report` | Rank observed deposit APYs and separately labeled money market fund 7-day SEC yields, compare against a historical snapshot and the latest FOMC decision, watch institutions, and flag threshold crossings. |
| `get_mortgage_rates` | Retrieve published mortgage or HELOC note rates and APRs by loan type, with source conditions and optional conforming-versus-jumbo context. |
| `compare_home_equity_payments` | Compare one to eight hypothetical home equity loan or HELOC payment scenarios using supplied amounts, note rates, terms, and fee assumptions. |
| `calculate_deposit_earnings_difference` | Illustrate the earnings difference between two APYs for an explicit balance and period. |
| `get_state_auto_benchmarks` | Retrieve audited 2024–2026 sample auto insurance price spreads and cheapest open-market carrier win counts from 10 official US state insurance department (`.gov`) publications (CA, TX, MD, KY, NV, AL, OK, ND, WV, and DC), or return an explicit unavailable notice with the NAIC regulator directory for other states. |
| `check_auto_carrier_quality` | Look up verified AM Best or Demotech financial strength rating standing (`active`, `withdrawn`, or `not rated`), underwriting subsidiary/eligibility notes, public regulatory context, and NAIC Consumer Insurance Search guidance for a US auto insurer. |
| `compare_auto_quotes` | Normalize one to ten caller-supplied auto insurance quotes (monthly, 6-month, or annual, plus optional fees) to annualized and monthly-equivalent cost, rank them, flag coverage downgrades against an optional current policy, and attach verified carrier standing context when recognized. |

All ten tools are read-only (`readOnlyHint: true`, `destructiveHint: false`). They do not open accounts, submit applications, initiate lender or insurer inquiries, or require personal identifiers. Rates and benchmarks carry source URLs, observation timestamps, freshness information, and published conditions. The skill requires the assistant to preserve those qualifications and distinguish published data or mathematical illustrations from personal quotes or endorsements.

## Try it

- "Compare published savings rates for a $50,000 balance and show each source and observation date."
- "Show published 12-month CD rates, including minimum deposits and conditions."
- "Run the weekly deposit rate watch report and flag major moves."
- "Illustrate a hypothetical $100,000 home equity loan at an 8% annual note rate over 120 months. Assume zero upfront and financed fees."
- "Show official state auto insurance price benchmarks for Texas, and check financial strength standing for Progressive."
- "Compare two 6-month auto quotes ($920 vs $1,080) against my current $1,150 6-month policy and flag any deductible or liability coverage downgrades."

For the home equity example, call `compare_home_equity_payments` with:

```json
{
  "scenarios": [
    {
      "label": "Hypothetical verification",
      "product_type": "home_equity_loan",
      "amount_borrowed": 100000,
      "annual_interest_rate_percent": 8,
      "repayment_months": 120,
      "fees": { "upfront_cash": 0, "financed": 0 }
    }
  ]
}
```

Expected monthly principal and interest: **$1,213.28**. The result is a payment illustration, not a lender offer or APR. Other costs are excluded. Omitted fees in other scenarios remain unknown, not zero; HELOC comparisons show both interest-only and repayment phases when supplied.

## Open-source scope

The plugin manifest, connection configuration, skill, and documentation in this repository are available under the MIT license. This is a client plugin for a remotely operated service; it does not contain the hosted MCP backend, rate-collection infrastructure, or provider integrations. Those service implementations remain privately operated by Peklava LLC. The MIT license covers this repository's package, not the separately operated service or third-party data.

The older Claude-oriented package remains in the historical `claude/plugin-bundle` branch. Use `main` for this current package. Existing [`server.json`](server.json) and [`glama.json`](glama.json) retain the service's registry metadata.

[RateZip](https://www.ratezip.com) · [Methodology](https://www.ratezip.com/methodology) · [Terms](https://www.ratezip.com/rates-terms) · [Privacy](https://www.ratezip.com/privacy-and-security) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.ratezip)

Questions or data issues: press@ratezip.com.
