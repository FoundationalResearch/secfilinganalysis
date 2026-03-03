# @foundationalresearch/secfilinganalysis

[![npm version](https://img.shields.io/npm/v/@foundationalresearch/secfilinganalysis.svg)](https://www.npmjs.com/package/@foundationalresearch/secfilinganalysis)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**Structured SEC filing analysis skill for LLM-powered agents -- 10-K, 10-Q, and 8-K analysis with financial statement, risk factor, and MD&A methodology.**

## Install

```bash
npx skills add FoundationalResearch/skills@sec-filing-analysis
```

Works with **Claude Code, Cursor, GitHub Copilot, Codex, Gemini, Windsurf**, and [20+ other agents](https://skills.sh).

> Part of the [FoundationalResearch Skills](https://github.com/FoundationalResearch/skills) collection — 14 professional financial analysis skills for AI agents.

---

## What is this?

`@foundationalresearch/secfilinganalysis` is a standalone AI agent skill that instructs any LLM-powered coding agent to perform structured analysis of SEC filings. It provides a detailed 5-step methodology for dissecting 10-K annual reports, 10-Q quarterly reports, and 8-K current reports -- covering financial statement analysis, risk factor evaluation, management discussion review, and red flag identification.

This skill is designed to work with **any LLM-powered agent**:

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) by Anthropic
- [Cursor](https://cursor.sh/) AI code editor
- [Codex](https://openai.com/index/codex/) by OpenAI
- [Windsurf](https://codeium.com/windsurf) by Codeium
- Any agent that supports custom skills, system prompts, or context files

Originally developed as part of the [Scrutari](https://github.com/FoundationalResearch/scrutari) financial analysis platform, this skill has been extracted into a standalone package so any agent can leverage the same proven filing analysis methodology.

---

## The Methodology

The skill follows a 5-step methodology that mirrors how a professional equity analyst reviews SEC filings. Each step builds on the previous, producing a comprehensive assessment that covers quantitative metrics and qualitative insights.

```
    +-------------------+
    | 1. IDENTIFY       |   Determine filing type (10-K, 10-Q, 8-K)
    |    THE FILING     |   and retrieve from EDGAR
    +---------+---------+
              |
    +---------v---------+
    | 2. FINANCIAL      |   Income Statement: revenue, margins, EPS
    |    STATEMENTS     |   Balance Sheet: liquidity, debt, equity
    +---------+---------+   Cash Flow: FCF, CapEx, shareholder returns
              |
    +---------v---------+
    | 3. RISK FACTOR    |   New risks, removed risks, modified language
    |    ANALYSIS       |   Industry-specific and company-specific risks
    +---------+---------+
              |
    +---------v---------+
    | 4. MD&A           |   Results explanation, forward outlook
    |    REVIEW         |   Segment analysis, capital allocation
    +---------+---------+
              |
    +---------v---------+
    | 5. SYNTHESIS      |   Bull case, bear case, red flags
    |    & RED FLAGS    |   Key metrics to watch going forward
    +-------------------+
```

### Step 1: Identify the Filing

Determines the filing type and retrieves it from SEC EDGAR. Supports the three most common filing types:

- **10-K**: Comprehensive annual report with audited financial statements, complete risk factors, full MD&A, executive compensation, and business description. The most complete picture of a company's financial condition.
- **10-Q**: Quarterly financial update with unaudited statements, condensed MD&A, and updated risk factors. Three per year; Q4 data is captured in the annual 10-K.
- **8-K**: Event-driven filing for material events -- earnings releases, material agreements, executive changes, acquisitions, and other significant developments.

### Step 2: Financial Statement Analysis

Analyzes the three core financial statements with specific metrics for each:

**Income Statement** -- Revenue and segment breakdown, gross margin trends, operating expense ratios, operating and net margins, GAAP vs. non-GAAP earnings, and EPS with diluted share count.

**Balance Sheet** -- Cash and liquidity position, receivables quality (DSO), inventory levels (DIO), debt profile and leverage ratios (debt-to-equity, debt-to-EBITDA), shareholders' equity and book value, working capital adequacy.

**Cash Flow Statement** -- Operating cash flow vs. net income comparison (earnings quality), capital expenditures and free cash flow, financing activities (buybacks, dividends, debt), investing activities (acquisitions, divestitures), and FCF conversion rate.

### Step 3: Risk Factor Analysis

Performs differential analysis of risk factors against prior filings:

- **New risks** added for the first time -- often the most informative
- **Removed risks** that were present in prior filings
- **Modified language** that signals escalation or de-escalation of known risks
- **Industry-specific risks**: regulatory, competitive, technological, supply chain
- **Company-specific risks**: customer concentration, key person dependency, litigation, IP

### Step 4: Management Discussion & Analysis

Extracts qualitative insights from the MD&A section:

- How management explains the period's results and whether the narrative is consistent with the numbers
- Forward-looking statements, guidance, and underlying assumptions
- Known trends and uncertainties management expects to affect future results
- Segment-level performance and outlook for multi-segment companies
- Capital allocation priorities: growth investment, shareholder returns, or debt reduction

### Step 5: Synthesis and Red Flags

Combines all findings into an actionable assessment:

- **Bull case**: Strongest positive signals (growth acceleration, margin expansion, improving risk profile)
- **Bear case**: Most concerning signals (decelerating growth, rising leverage, new risk factors)
- **Red flags**: Specific items warranting further investigation (receivables outpacing revenue, GAAP/non-GAAP divergence, auditor qualifications, executive turnover)
- **Key metrics to watch**: 3-5 specific items to monitor in the next filing

---

## Filing Coverage

| Filing Type | Frequency | Key Sections Analyzed |
|-------------|-----------|----------------------|
| **10-K** | Annual | Audited financials, Item 1A risk factors, Item 7 MD&A, auditor opinion, executive compensation |
| **10-Q** | Quarterly | Unaudited financials, updated risk factors, condensed MD&A |
| **8-K** | Event-driven | Earnings releases (Item 2.02), material agreements (Item 1.01), executive changes (Item 5.02) |

---

## Usage

### Claude Code

Copy `SKILL.md` into your project's `.claude/commands/` directory, or reference it in your `CLAUDE.md`:

```bash
# Option 1: Copy to commands directory
mkdir -p .claude/commands
cp node_modules/@foundationalresearch/secfilinganalysis/SKILL.md .claude/commands/sec-filing-analysis.md

# Option 2: Reference in CLAUDE.md
echo "For SEC filing analysis, follow the methodology in node_modules/@foundationalresearch/secfilinganalysis/SKILL.md" >> CLAUDE.md
```

Then in Claude Code, use it directly:

```
> /sec-filing-analysis AAPL 10-K
> Analyze the latest 10-Q for MSFT
> Review NVDA's most recent 8-K earnings release
```

### Cursor

Add the skill to your Cursor rules:

```bash
mkdir -p .cursor/rules
cp node_modules/@foundationalresearch/secfilinganalysis/SKILL.md .cursor/rules/sec-filing-analysis.md
```

Then ask Cursor to analyze an SEC filing and it will follow the methodology.

### Codex

Include the skill content in your project context. Codex will pick up `SKILL.md` when it is present in the repository:

```bash
cp node_modules/@foundationalresearch/secfilinganalysis/SKILL.md ./SKILL-sec-filing-analysis.md
```

### Any LLM Agent

Include the contents of `SKILL.md` in your system prompt, agent context, or knowledge base. The skill is written in plain markdown with structured instructions that any LLM can follow.

```javascript
import { readFileSync } from 'fs';

const skill = readFileSync(
  'node_modules/@foundationalresearch/secfilinganalysis/SKILL.md',
  'utf-8'
);

// Add to your agent's system prompt or context
const systemPrompt = `You have the following skill available:\n\n${skill}`;
```

---

## Example Output

An SEC filing analysis produces a report structured like this:

```markdown
# SEC Filing Analysis: AAPL — 10-K (FY2025)

## Filing Overview
- **Filing Type**: 10-K (Annual Report)
- **Filing Date**: November 1, 2025
- **Period**: Fiscal Year Ended September 27, 2025
- **Accession Number**: 0000320193-25-000106
- **CIK**: 0000320193

## Financial Statement Summary

| Metric              | FY2025     | FY2024     | YoY Change |
|---------------------|------------|------------|------------|
| Revenue             | $394.3B    | $378.3B    | +4.2%      |
| Gross Margin        | 46.2%      | 45.1%      | +1.1pp     |
| Operating Income    | $121.0B    | $114.3B    | +5.9%      |
| Net Income          | $101.2B    | $95.4B     | +6.1%      |
| EPS (Diluted)       | $6.72      | $6.24      | +7.7%      |
| Free Cash Flow      | $108.8B    | $101.4B    | +7.3%      |
| Net Debt            | $49.2B     | $54.8B     | -10.2%     |

## Risk Factor Assessment
Two new risk factors identified related to AI regulatory compliance
and supply chain geographic concentration. Antitrust language
escalated from "potential" to "ongoing" proceedings...

## MD&A Highlights
Management attributes revenue growth to Services segment expansion
(+14% YoY) partially offset by flat iPhone revenue. Forward commentary
emphasizes AI integration across product lines...

## Investment Implications
**Bull case**: Services margin expansion continues, AI features drive
upgrade cycle, FCF supports accelerated buyback.
**Bear case**: iPhone growth stagnation, regulatory headwinds in EU
and China, premium pricing pressure from competitors.
**Red flags**: None identified. Clean auditor opinion. GAAP/non-GAAP
gap remains minimal.

## Key Metrics to Watch
1. Services revenue growth rate (currently 14% — watch for deceleration)
2. iPhone ASP trajectory as AI features roll out
3. China revenue mix given regulatory and competitive dynamics
4. Gross margin sustainability above 46%
5. Capital return program pace vs. net debt reduction
```

*Note: The example above is illustrative. Actual output will reflect real-time data and filings available at the time of execution.*

---

## Also available on npm

```bash
npm install @foundationalresearch/secfilinganalysis
```

Or with other package managers:

```bash
yarn add @foundationalresearch/secfilinganalysis
pnpm add @foundationalresearch/secfilinganalysis
```

This is a content-only package (no executable code). It installs `SKILL.md`, `README.md`, and `LICENSE`.

---

## Related Skills

Other skills from the `@foundationalresearch` collection:

| Package | Description |
|---------|-------------|
| [`@foundationalresearch/deepdive`](https://www.npmjs.com/package/@foundationalresearch/deepdive) | Comprehensive deep-dive company analysis with multi-stage research pipeline |
| [`@foundationalresearch/earningsreview`](https://www.npmjs.com/package/@foundationalresearch/earningsreview) | Quarterly earnings analysis with transcript parsing and estimate comparison |
| [`@foundationalresearch/companalysis`](https://www.npmjs.com/package/@foundationalresearch/companalysis) | Side-by-side competitive comparison of multiple companies |
| [`@foundationalresearch/thesisgen`](https://www.npmjs.com/package/@foundationalresearch/thesisgen) | Concise investment thesis generation with bull/bear cases |
| [`@foundationalresearch/earningscallanalysis`](https://www.npmjs.com/package/@foundationalresearch/earningscallanalysis) | Earnings call transcript analysis with sentiment and theme extraction |
| [`@foundationalresearch/technicalanalysis`](https://www.npmjs.com/package/@foundationalresearch/technicalanalysis) | Technical chart pattern and indicator analysis |
| [`@foundationalresearch/dcfvaluation`](https://www.npmjs.com/package/@foundationalresearch/dcfvaluation) | Discounted cash flow valuation modeling |
| [`@foundationalresearch/macroenvironment`](https://www.npmjs.com/package/@foundationalresearch/macroenvironment) | Macroeconomic environment analysis and impact assessment |

---

## Contributing

Contributions are welcome. Please open an issue to discuss proposed changes before submitting a pull request.

## License

[MIT](LICENSE) -- Copyright (c) 2026 FoundationalResearch
