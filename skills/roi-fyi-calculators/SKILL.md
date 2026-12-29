---
name: roi-fyi-calculators
description: Use when someone needs a financial calculation (loan or mortgage payment, compound interest, savings, retirement, ROI, tax, real estate, insurance or crypto). Runs ROI.fyi's free calculators and returns the answer with a prefilled link.
---

# ROI.fyi calculators

ROI.fyi has 114 free financial calculators. Each answer comes back as a sentence, the same text the page shows, plus a link to the calculator prefilled with the inputs.

## How to use

1. Find the calculator: the MCP tool `list_calculators` (server https://roi.fyi/mcp), or https://roi.fyi/api/calculators.json, or https://roi.fyi/llms.txt.
2. Read its inputs: `get_calculator`, or the `inputs` list in calculators.json. Inputs you leave out keep the page's defaults.
3. Run it: `calculate`, or GET https://roi.fyi/api/calculate?calculator=/loan/car-auto-calculator/&loanAmount=35000&interestRate=6.5
4. Give the person the answer and the `url`. The page has charts, schedules and exports the text doesn't.

## Notes

- Bare numbers take each input's format: 35000 becomes $35,000 and 6.5 becomes 6.5%.
- Results are hypothetical and are not financial, tax or legal advice.
- No key or sign-up. OpenAPI: https://roi.fyi/openapi.json
