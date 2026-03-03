---
name: sec-filing-analysis
description: Guide for analyzing SEC filings including 10-K, 10-Q, and 8-K reports with structured methodology
metadata:
  author: scrutari
  version: "1.0"
---

# SEC Filing Analysis

Analyze SEC filings -- 10-K annual reports, 10-Q quarterly reports, and 8-K current reports -- using a structured 5-step methodology that covers financial statement analysis, risk factor evaluation, and management discussion synthesis.

## When to Use This Skill

Use this skill when:

- A user asks to **analyze a specific SEC filing** (10-K, 10-Q, or 8-K)
- A user wants to understand **financial statements** within a filing (income statement, balance sheet, cash flow)
- A user asks about **risk factors** disclosed in a company's SEC filings
- A user wants to review **Management Discussion & Analysis (MD&A)** sections
- A user needs to identify **red flags** or **accounting concerns** in filings
- A user requests a **structured breakdown** of an annual or quarterly report

Do NOT use this skill when:

- The user only needs a stock quote or current price (use market-data tools directly)
- The user wants a broad company overview without filing-level detail (use the deep-dive skill instead)
- The user wants earnings call transcript analysis (use the earnings-review skill instead)
- The user wants to compare multiple companies (use the comp-analysis skill instead)

## Methodology

### Step 1: Identify the Filing

Determine which filing type the user needs analyzed and retrieve it.

#### Filing Types

- **10-K (Annual Report)**: Comprehensive annual overview including audited financial statements, risk factors, business description, MD&A, and executive compensation. Filed within 60 days of fiscal year end for large accelerated filers. This is the most complete picture of a company's financial condition.

- **10-Q (Quarterly Report)**: Quarterly financial update with unaudited financial statements, condensed MD&A, and updated risk factors. Filed within 40 days of quarter end for large accelerated filers. Three per year (Q1, Q2, Q3); the Q4 data is included in the 10-K.

- **8-K (Current Report)**: Event-driven filing for material events that shareholders should know about between regular reports. Includes earnings releases (Item 2.02), material agreements (Item 1.01), executive changes (Item 5.02), acquisitions (Item 2.01), and other significant events. Must be filed within 4 business days of the triggering event.

#### Retrieval

Use `search_filings` to locate the relevant filing by ticker and filing type. Retrieve the most recent filing unless the user specifies a particular period. Note the accession number, filing date, and reporting period for citation purposes.

### Step 2: Financial Statement Analysis

Analyze the three core financial statements contained in the filing. For each statement, extract key metrics and compute period-over-period changes.

#### Income Statement

- **Revenue**: Total revenue and revenue by segment or geography. Calculate year-over-year and sequential growth rates. Note any changes in revenue recognition policy.
- **Cost of Revenue / Gross Profit**: Gross margin percentage and trend. Identify drivers of margin expansion or contraction (input costs, pricing, mix shift).
- **Operating Expenses**: Break down by category (R&D, SGA, depreciation). Calculate each as a percentage of revenue. Flag unusual increases or decreases.
- **Operating Income**: Operating margin and its trajectory. Compare against industry peers if context is available.
- **Net Income**: Bottom-line profitability including tax rate, interest expense, and non-operating items. Distinguish GAAP from non-GAAP figures.
- **Earnings Per Share**: Basic and diluted EPS. Note the diluted share count and any significant changes from buybacks or issuance.

#### Balance Sheet

- **Cash and Equivalents**: Total liquidity including short-term investments. Calculate cash per share.
- **Accounts Receivable**: Days sales outstanding (DSO). Flag if DSO is increasing faster than revenue -- potential revenue quality concern.
- **Inventory**: Days inventory outstanding (DIO) for companies with physical goods. Rising inventory relative to sales can signal demand weakness.
- **Total Debt**: Short-term and long-term debt. Calculate net debt (total debt minus cash). Debt-to-equity ratio and debt-to-EBITDA ratio.
- **Shareholders' Equity**: Book value per share. Return on equity (ROE). Note any significant changes in retained earnings or accumulated other comprehensive income.
- **Working Capital**: Current ratio and quick ratio. Assess short-term liquidity adequacy.

#### Cash Flow Statement

- **Operating Cash Flow**: Quality of earnings -- compare operating cash flow to net income. A persistent gap where net income exceeds operating cash flow is a warning sign.
- **Capital Expenditures**: CapEx as a percentage of revenue. Maintenance vs. growth CapEx if disclosed. Free cash flow (operating cash flow minus CapEx).
- **Financing Activities**: Share repurchases, dividend payments, debt issuance or repayment. Net cash returned to shareholders.
- **Investing Activities**: Acquisitions, divestitures, and investment purchases. Large acquisition spend deserves scrutiny of the strategic rationale.
- **Free Cash Flow Conversion**: FCF as a percentage of net income. Healthy companies typically convert 80-100%+ of net income to free cash flow.

### Step 3: Risk Factor Analysis

Analyze the risk factors section (Item 1A in 10-K, Part II Item 1A in 10-Q) with a focus on what has changed.

- **New risks**: Identify any risk factors that appear for the first time in this filing. New risks are often the most informative because they reflect management's evolving concerns. Note exactly what was added and assess its materiality.

- **Removed risks**: Identify risk factors that were present in the prior filing but have been removed. Removal can signal that a risk has been mitigated or, in some cases, that it has materialized and is now disclosed elsewhere.

- **Modified language**: Compare the wording of continuing risk factors against the prior filing. Escalation of language (e.g., "may" becoming "likely," or a risk being moved higher in the order) can signal increased concern. De-escalation may indicate improving conditions.

- **Industry-specific risks**: Evaluate risks specific to the company's industry -- regulatory changes, competitive dynamics, technology disruption, supply chain dependencies, commodity price exposure.

- **Company-specific risks**: Evaluate risks unique to this company -- customer concentration, key person dependencies, litigation exposure, geographic concentration, intellectual property risks.

### Step 4: Management Discussion & Analysis

Analyze the MD&A section (Item 7 in 10-K, Part I Item 2 in 10-Q) for qualitative insights that complement the financial data.

- **Results explanation**: How does management explain the period's financial results? Are the explanations consistent with what the numbers show? Flag cases where management's narrative diverges from the data.

- **Forward-looking statements**: What does management say about expected future performance? Note specific guidance, outlook commentary, and the assumptions underlying forward projections. Assess whether the tone is confident, cautious, or hedging.

- **Known trends and uncertainties**: What trends does management identify as likely to affect future results? This is legally required disclosure and often contains valuable information about management's expectations.

- **Segment analysis**: For multi-segment companies, analyze performance and outlook by business segment. Identify which segments are driving growth and which are lagging. Note any changes in segment reporting structure.

- **Capital allocation priorities**: How does management plan to deploy capital? Growth investment (CapEx, R&D, acquisitions), shareholder returns (buybacks, dividends), or debt reduction. Note any changes in capital allocation strategy relative to prior periods.

### Step 5: Synthesis and Red Flags

Combine all findings into a cohesive assessment.

#### Bull Case

Summarize the strongest positive signals from the filing:
- Revenue growth acceleration or margin expansion
- Improving competitive position or expanding addressable market
- Strong free cash flow generation supporting shareholder returns
- Risk factors being removed or de-escalated
- Management guidance suggesting confidence in forward performance

#### Bear Case

Summarize the most concerning signals from the filing:
- Decelerating revenue growth or margin compression
- Rising debt levels or deteriorating cash flow conversion
- New or escalating risk factors
- Aggressive accounting choices or revenue recognition changes
- Management tone shifting toward caution

#### Red Flags

Specifically call out any red flags that warrant further investigation:
- Accounts receivable growing significantly faster than revenue
- Inventory buildup without corresponding revenue growth
- Frequent changes in accounting estimates or policies
- Large and growing gap between GAAP and non-GAAP earnings
- Unusual related-party transactions
- Auditor qualification or emphasis-of-matter paragraph
- Frequent restatements or material weakness disclosures
- Executive turnover, especially CFO departures

#### Key Metrics to Watch

Identify 3-5 specific metrics or developments that investors should monitor in the next filing to assess whether the company's trajectory is improving or deteriorating.

## Output Format

The final output is a structured markdown report with the following sections:

```
# SEC Filing Analysis: {TICKER} — {Filing Type} ({Period})

## Filing Overview
Filing type, date, period, accession number, and CIK.

## Financial Statement Summary
Key metrics from income statement, balance sheet, and cash flow statement
with period-over-period comparisons in tabular format.

## Risk Factor Assessment
New, removed, and modified risks with materiality assessment.

## MD&A Highlights
Management's explanation of results, forward outlook, and capital allocation.

## Investment Implications
Bull case, bear case, and red flags synthesis.

## Key Metrics to Watch
Specific items to monitor in the next filing.
```

## Important Notes

### Citations

Always cite specific sections and page numbers from the filing when referencing data points. Include the SEC accession number for direct linking. Example: "Revenue of $94.8B reported in Item 8, Financial Statements (10-K, Accession: 0000320193-25-000106)."

### Comparisons

Where possible, compare the current filing against the prior period (sequential) and year-ago period (year-over-year). Changes are more informative than absolute values in isolation.

### Accounting Policy Changes

Flag any changes in accounting policies, estimates, or methodologies disclosed in the notes to financial statements. Even seemingly minor changes (e.g., switching depreciation methods, changing useful life estimates) can materially affect reported results and comparability.

### Auditor Opinion

For 10-K filings, note the auditor's opinion and whether it contains any qualifications, emphasis-of-matter paragraphs, or going concern language. An unqualified ("clean") opinion is standard; anything else deserves prominent disclosure and analysis.
