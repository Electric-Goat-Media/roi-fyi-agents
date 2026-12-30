# ROI.fyi calculators for AI agents

<img src="logo.png" alt="ROI.fyi logo" width="96" align="right">

Connect Claude, Codex, Gemini CLI, Cursor, VS Code, Kiro or any MCP client to [ROI.fyi](https://roi.fyi/)'s 114 free financial calculators. Ask about a car loan, a mortgage, compound interest, a Roth conversion or a coffee shop's payback period, and you get the answer as a sentence plus a link to the calculator, prefilled with your numbers.

This repository holds setup files only. The MCP server runs at `https://roi.fyi/mcp` (Streamable HTTP). There is no API key, no sign-up and no cost. The tools are read-only.

- **MCP server:** `https://roi.fyi/mcp` ([MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=fyi.roi): `fyi.roi/calculators`)
- **REST API:** `GET https://roi.fyi/api/calculate` ([OpenAPI](https://roi.fyi/openapi.json))
- **Agent skill:** [`skills/roi-fyi-calculators/SKILL.md`](skills/roi-fyi-calculators/SKILL.md)
- **Calculator list:** [calculators.json](https://roi.fyi/api/calculators.json) and [llms.txt](https://roi.fyi/llms.txt)

## Tools

| Tool | What it does |
| --- | --- |
| `list_calculators` | Lists calculators, filtered by keyword ("mortgage", "roth", "coffee shop") or section. |
| `get_calculator` | Returns one calculator's inputs, with defaults and choices, and its answer at the defaults. |
| `calculate` | Runs a calculator with your inputs. Returns the answer and the prefilled link. Inputs you leave out keep the page's defaults. |

## Example

Ask your agent: "What's the payment on a $400,000 house with 20% down at 6.5% for 30 years?"

The agent calls `calculate` with:

```json
{
  "calculator": "/real-estate/mortgage-calculator/",
  "inputs": { "price": "400000", "down": "20%", "interestRate": "6.5", "loanYears": "30" }
}
```

And gets back:

> Buying a $400,000 home with 20% down ($80,000) over 30 years at 6.5% costs $2,022.62 a month in principal and interest, $728,142.36 over the loan, or $2,460.12 with $3,250 a year in property tax, $2,000 in home insurance, 0.5% PMI and $0 a month in HOA fees. With 20% down there is no PMI.
>
> Mortgage Loan Calculator on ROI.fyi with these numbers (charts, schedule, exports): https://roi.fyi/real-estate/mortgage-calculator/?price=$400,000&down=20%25&interestRate=6.5%25&loanYears=30

The same call over the REST API:

```
GET https://roi.fyi/api/calculate?calculator=/loan/car-auto-calculator/&loanAmount=25000&interestRate=5&loanYears=5
```

```json
{
  "calculator": "/loan/car-auto-calculator/",
  "title": "Auto Loan Calculator",
  "answer": "An auto loan for $25,000 over 5 years at 5% interest costs $28,306.85 with payments of $471.78 per month.",
  "url": "https://roi.fyi/loan/car-auto-calculator/?loanAmount=$25,000&interestRate=5%25&loanYears=5",
  "inputs": { "loanAmount": "$25,000", "interestRate": "5%", "loanYears": "5" }
}
```

## Install

### Claude Code

Add the MCP server:

```bash
claude mcp add --transport http roi-fyi https://roi.fyi/mcp
```

Or install the plugin, which adds the server and the skill:

```bash
claude plugin marketplace add Electric-Goat-Media/roi-fyi-agents
claude plugin install roi-fyi@roi-fyi
```

### Claude on the web and desktop

Open **Settings > Connectors > Add custom connector**, name it ROI.fyi and use the URL `https://roi.fyi/mcp`. No sign-in is needed.

### Codex

```bash
codex mcp add roi-fyi --url https://roi.fyi/mcp
```

Or in `~/.codex/config.toml`:

```toml
[mcp_servers.roi-fyi]
url = "https://roi.fyi/mcp"
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Electric-Goat-Media/roi-fyi-agents
```

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=roi-fyi&config=eyJ1cmwiOiJodHRwczovL3JvaS5meWkvbWNwIn0%3D), or add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "roi-fyi": { "url": "https://roi.fyi/mcp" } } }
```

### VS Code

```bash
code --add-mcp '{"name":"roi-fyi","type":"http","url":"https://roi.fyi/mcp"}'
```

Or in `.vscode/mcp.json`:

```json
{ "servers": { "roi-fyi": { "type": "http", "url": "https://roi.fyi/mcp" } } }
```

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=roi-fyi&config=%7B%22url%22%3A%22https%3A%2F%2Froi.fyi%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Or add this to `~/.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "roi-fyi": { "url": "https://roi.fyi/mcp" } } }
```

### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "roi-fyi": { "serverUrl": "https://roi.fyi/mcp" } } }
```

### Clients without remote MCP support

Use [mcp-remote](https://www.npmjs.com/package/mcp-remote) as a local bridge:

```json
{ "mcpServers": { "roi-fyi": { "command": "npx", "args": ["-y", "mcp-remote", "https://roi.fyi/mcp"] } } }
```

### Agent skill only

```bash
npx skills add Electric-Goat-Media/roi-fyi-agents
```

The skill tells an agent when to reach for the calculators and how to call them over MCP or plain HTTP. It also works on its own with any agent that can make a GET request.

## Calculators

Every calculator is a page on roi.fyi with charts, tables and exports. The MCP server and the API run the same code as the page, so the answers match.

<details>
<summary>Return on investment (1)</summary>

- [Investment Calculator](https://roi.fyi/)

</details>

<details>
<summary>Simple (17)</summary>

- [Annualized Return Calculator](https://roi.fyi/simple/annualized-return-calculator/)
- [APR Calculator](https://roi.fyi/simple/apr-calculator/)
- [APY Calculator](https://roi.fyi/simple/apy-calculator/)
- [Break-Even Calculator](https://roi.fyi/simple/break-even-calculator/)
- [CAGR Calculator](https://roi.fyi/simple/cagr-calculator/)
- [Compound Interest Calculator](https://roi.fyi/simple/compound-interest-calculator/)
- [Future Value Calculator](https://roi.fyi/simple/future-value-calculator/)
- [Interest Rate Calculator](https://roi.fyi/simple/interest-rate-calculator/)
- [IRR Calculator](https://roi.fyi/simple/irr-calculator/)
- [NPV Calculator](https://roi.fyi/simple/npv-calculator/)
- [Payback Period Calculator](https://roi.fyi/simple/payback-period-calculator/)
- [Percentage Calculator](https://roi.fyi/simple/percentage-calculator/)
- [Present Value Calculator](https://roi.fyi/simple/present-value-calculator/)
- [Rate of Return Calculator](https://roi.fyi/simple/rate-of-return-calculator/)
- [Rule of 72 Calculator](https://roi.fyi/simple/rule-of-72-calculator/)
- [Simple Interest Calculator](https://roi.fyi/simple/simple-interest-calculator/)
- [Simple ROI Calculator](https://roi.fyi/simple/)

</details>

<details>
<summary>Retirement (20)</summary>

- [401(k) Calculator](https://roi.fyi/retirement/401k-calculator/)
- [403(b) Calculator](https://roi.fyi/retirement/403b-calculator/)
- [457 Calculator](https://roi.fyi/retirement/457-calculator/)
- [Annuity Calculator](https://roi.fyi/retirement/annuity-calculator/)
- [Capital Gains Tax Calculator](https://roi.fyi/retirement/capital-gains-tax-calculator/)
- [Coast FIRE Calculator](https://roi.fyi/retirement/coast-fire-calculator/)
- [Dividend Calculator](https://roi.fyi/retirement/dividend-calculator/)
- [FIRE Calculator](https://roi.fyi/retirement/fire-calculator/)
- [How Long Will My Money Last Calculator](https://roi.fyi/retirement/how-long-will-my-money-last-calculator/)
- [Inflation Calculator](https://roi.fyi/retirement/inflation-calculator/)
- [Pension Calculator](https://roi.fyi/retirement/pension-calculator/)
- [RMD Calculator](https://roi.fyi/retirement/rmd-calculator/)
- [Roth Conversion Calculator](https://roi.fyi/retirement/roth-conversion-calculator/)
- [Roth IRA Calculator](https://roi.fyi/retirement/roth-ira-calculator/)
- [High-Yield Savings Account Calculator](https://roi.fyi/retirement/savings-account-hysa-calculator/)
- [Savings Bond Calculator](https://roi.fyi/retirement/savings-bond-calculator/)
- [Social Security Calculator](https://roi.fyi/retirement/social-security-calculator/)
- [TSP Calculator](https://roi.fyi/retirement/tsp-calculator/)
- [401(k) and IRA Withdrawal Tax Calculator](https://roi.fyi/retirement/withdrawal-tax-calculator/)
- [Retirement Calculator](https://roi.fyi/retirement/)

</details>

<details>
<summary>Loans (21)</summary>

- [Aircraft Loan Calculator](https://roi.fyi/loan/aircraft-loan-calculator/)
- [Loan Amortization Calculator](https://roi.fyi/loan/amortization-calculator/)
- [Boat Loan Calculator](https://roi.fyi/loan/boat-loan-calculator/)
- [Business Loan Calculator](https://roi.fyi/loan/business-loan-calculator/)
- [Auto Loan Calculator](https://roi.fyi/loan/car-auto-calculator/)
- [Credit Card Interest Calculator](https://roi.fyi/loan/credit-card-interest-calculator/)
- [Debt Payoff Calculator](https://roi.fyi/loan/debt-payoff-calculator/)
- [FHA Loan Calculator](https://roi.fyi/loan/fha-loan-calculator/)
- [Home Equity Loan Calculator](https://roi.fyi/loan/home-equity-calculator/)
- [Home Loan Calculator](https://roi.fyi/loan/home-mortgage-calculator/)
- [Interest-Only Loan Calculator](https://roi.fyi/loan/interest-only-loan-calculator/)
- [IRS Payment Plan Calculator](https://roi.fyi/loan/irs-payment-plan-calculator/)
- [Land Loan Calculator](https://roi.fyi/loan/land-loan-calculator/)
- [Loan Repayment Calculator](https://roi.fyi/loan/loan-repayment-calculator/)
- [Motorcycle Loan Calculator](https://roi.fyi/loan/motorcycle-loan-calculator/)
- [Personal Loan Calculator](https://roi.fyi/loan/personal-loan-calculator/)
- [RV Loan Calculator](https://roi.fyi/loan/recreational-vehicle-calculator/)
- [Refinance Calculator](https://roi.fyi/loan/refinance-calculator/)
- [Student Loan Calculator](https://roi.fyi/loan/student-loan-calculator/)
- [VA Loan Calculator](https://roi.fyi/loan/va-loan-calculator/)
- [Loan Calculator](https://roi.fyi/loan/)

</details>

<details>
<summary>Real estate (15)</summary>

- [Airbnb Calculator](https://roi.fyi/real-estate/airbnb-calculator/)
- [Cap Rate Calculator](https://roi.fyi/real-estate/cap-rate-calculator/)
- [House Flip Calculator](https://roi.fyi/real-estate/house-flip-calculator/)
- [Mortgage Loan Calculator](https://roi.fyi/real-estate/mortgage-calculator/)
- [Property Tax Calculator](https://roi.fyi/real-estate/property-tax-calculator/)
- [Rent vs. Buy Calculator](https://roi.fyi/real-estate/rent-vs-buy-calculator/)
- [Rental Property Calculator](https://roi.fyi/real-estate/rental-property-calculator/)
- [Solar Panel Calculator](https://roi.fyi/real-estate/solar-panel-calculator/)
- [Real Estate ROI Calculator](https://roi.fyi/real-estate/)
- [Rent vs. Buy Calculator: New York, NY](https://roi.fyi/real-estate/rent-vs-buy-calculator/new-york/)
- [Rent vs. Buy Calculator: Bay Area](https://roi.fyi/real-estate/rent-vs-buy-calculator/bay-area/)
- [Rent vs. Buy Calculator: California](https://roi.fyi/real-estate/rent-vs-buy-calculator/california/)
- [Rent vs. Buy Calculator: Chicago, IL](https://roi.fyi/real-estate/rent-vs-buy-calculator/chicago/)
- [Rent vs. Buy Calculator: Seattle, WA](https://roi.fyi/real-estate/rent-vs-buy-calculator/seattle/)
- [Rent vs. Buy Calculator: Los Angeles, CA](https://roi.fyi/real-estate/rent-vs-buy-calculator/los-angeles/)

</details>

<details>
<summary>Insurance (10)</summary>

- [Car Insurance Calculator](https://roi.fyi/insurance/car-auto-calculator/)
- [Disability Insurance Calculator](https://roi.fyi/insurance/disability-insurance-calculator/)
- [Health Insurance Calculator](https://roi.fyi/insurance/health-calculator/)
- [Homeowners Insurance Calculator](https://roi.fyi/insurance/homeowners-calculator/)
- [HSA Calculator](https://roi.fyi/insurance/hsa-calculator/)
- [Life Insurance Calculator](https://roi.fyi/insurance/life-insurance-calculator/)
- [PMI Calculator](https://roi.fyi/insurance/pmi-calculator/)
- [Renters Insurance Calculator](https://roi.fyi/insurance/renters-insurance-calculator/)
- [Title Insurance Calculator](https://roi.fyi/insurance/title-insurance-calculator/)
- [Insurance Calculator](https://roi.fyi/insurance/)

</details>

<details>
<summary>Crypto (1)</summary>

- [Crypto Tax Calculator](https://roi.fyi/crypto/crypto-tax-calculator/)

</details>

<details>
<summary>Small business (29)</summary>

- [AI Search Optimization ROI Calculator (AEO and GEO)](https://roi.fyi/small-business/ai-search-optimization-roi-calculator/)
- [ATM Business Calculator](https://roi.fyi/small-business/atm-business-calculator/)
- [Automation and AI ROI Calculator](https://roi.fyi/small-business/automation-roi-calculator/)
- [Car Wash Calculator](https://roi.fyi/small-business/car-wash-calculator/)
- [Cleaning Business Profit Calculator: Is a Cleaning Business Profitable?](https://roi.fyi/small-business/cleaning-business-profit-calculator/)
- [Coffee Shop Profit Calculator: How Much Does a Coffee Shop Make?](https://roi.fyi/small-business/coffee-shop-profit-calculator/)
- [Customer Lifetime Value Calculator: LTV, CAC and Ratio](https://roi.fyi/small-business/customer-lifetime-value-calculator/)
- [Direct Mail ROI Calculator](https://roi.fyi/small-business/direct-mail-roi-calculator/)
- [Ecommerce Profit Calculator](https://roi.fyi/small-business/ecommerce-profit-calculator/)
- [Email Marketing ROI Calculator](https://roi.fyi/small-business/email-marketing-roi-calculator/)
- [Employee Cost Calculator: True Cost and ROI of a Hire](https://roi.fyi/small-business/employee-cost-calculator/)
- [Energy Efficiency Calculator: Savings and ROI](https://roi.fyi/small-business/energy-efficiency-calculator/)
- [Equipment Rental Business Profit Calculator](https://roi.fyi/small-business/equipment-rental-business-calculator/)
- [Equipment ROI Calculator](https://roi.fyi/small-business/equipment-roi-calculator/)
- [Food Truck Calculator](https://roi.fyi/small-business/food-truck-calculator/)
- [Franchise Calculator](https://roi.fyi/small-business/franchise-calculator/)
- [Laundromat Calculator](https://roi.fyi/small-business/laundromat-calculator/)
- [Marketing ROI Calculator](https://roi.fyi/small-business/marketing-roi-calculator/)
- [Restaurant Profit Calculator](https://roi.fyi/small-business/restaurant-profit-calculator/)
- [ROAS Calculator: Break-Even ROAS and PPC ROI](https://roi.fyi/small-business/roas-calculator/)
- [Self-Employment Tax Calculator](https://roi.fyi/small-business/self-employment-tax-calculator/)
- [Self Storage Investment Calculator](https://roi.fyi/small-business/self-storage-investment-calculator/)
- [SEO ROI Calculator](https://roi.fyi/small-business/seo-roi-calculator/)
- [Social Media ROI Calculator](https://roi.fyi/small-business/social-media-roi-calculator/)
- [Software ROI Calculator](https://roi.fyi/small-business/software-roi-calculator/)
- [Startup Cost Calculator](https://roi.fyi/small-business/startup-cost-calculator/)
- [Training ROI Calculator](https://roi.fyi/small-business/training-roi-calculator/)
- [Vending Machine Calculator](https://roi.fyi/small-business/vending-machine-calculator/)
- [Small Business ROI Calculator](https://roi.fyi/small-business/)

</details>

Stock and coin backtests, the Monte Carlo retirement simulator and the 4% rule page run on the website only.

## Files in this repository

| File | Used by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code plugin and marketplace |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org/) format (Kiro, Codex) |
| `gemini-extension.json` | Gemini CLI extension |
| `server.json` | MCP Registry entry, as published |
| `skills/roi-fyi-calculators/SKILL.md` | Agent skill ([Agent Skills](https://agentskills.io/) format) |
| `llms-install.md` | Setup steps for agents that install MCP servers themselves |

## Notes

- Results are hypothetical. They are not financial, tax or legal advice.
- Rates and limits the calculators use (IRS limits, tax brackets, Federal Reserve loan rates, Social Security figures) are updated on the site on a schedule.
- Support: questions, problems or a calculator you'd like to see go to [roi.fyi/contact](https://roi.fyi/contact/) or hello@roi.fyi.
- Privacy: the MCP server and API need no account or key. See the [privacy policy](https://roi.fyi/privacy-policy/).

## License

The files in this repository are MIT licensed. The calculators and site content belong to Electric Goat Media, LLC.
