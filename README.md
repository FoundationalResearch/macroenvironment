# @foundationalresearch/macroenvironment

[![npm version](https://img.shields.io/npm/v/@foundationalresearch/macroenvironment.svg)](https://www.npmjs.com/package/@foundationalresearch/macroenvironment)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Macro environment analysis skill for AI-powered financial agents.** Provides a structured 7-step methodology for analyzing economic indicators, interest rates, inflation, Fed policy, global conditions, and their impact on markets and sectors.

This is a standalone agent skill -- a plain Markdown file that any LLM agent can use as instructions. It works with Claude Code, Cursor, Codex, Windsurf, and any tool that supports prompt files or system instructions.

---

## Install

```bash
npx skills add FoundationalResearch/skills@macro-environment
```

Works with **Claude Code, Cursor, GitHub Copilot, Codex, Gemini, Windsurf**, and [20+ other agents](https://skills.sh).

> Part of the [FoundationalResearch Skills](https://github.com/FoundationalResearch/skills) collection -- 14 professional financial analysis skills for AI agents.

---

## What This Skill Does

When a user asks about macroeconomic conditions, this skill guides the agent through a comprehensive, institutional-grade analysis framework:

1. **Economic Regime Classification** -- Identify whether the economy is in a Goldilocks, Reflation, Stagflation, or Deflation regime
2. **Key Economic Indicators** -- Assess leading, coincident, and lagging indicators
3. **Monetary Policy Assessment** -- Analyze Fed policy stance, rate path, and balance sheet
4. **Fiscal Policy Environment** -- Evaluate government spending, deficits, and tax policy
5. **Global Context** -- Consider international growth, currencies, commodities, and geopolitics
6. **Sector Impact Analysis** -- Map macro conditions to sector winners and losers
7. **Market Cycle Positioning** -- Determine early/mid/late cycle or recession positioning

The skill activates when users ask about interest rates, inflation, GDP, recession risk, the Fed, or how macro conditions affect specific stocks or sectors.

---

## Economic Regime Framework

The skill classifies the current environment into one of four regimes:

| Regime | Growth | Inflation | Typical Policy |
|--------|--------|-----------|----------------|
| Goldilocks | Above trend | Low/stable | Neutral |
| Reflation | Accelerating | Rising | Tightening |
| Stagflation | Slowing | High | Dilemma |
| Deflation | Contracting | Falling | Easing |

Each regime has distinct implications for asset allocation, sector rotation, and risk management.

---

## Sector Impact Matrix

The skill maps macro factors to sector-level impacts:

| Macro Factor | Beneficiaries | Headwinds |
|-------------|---------------|-----------|
| Rising rates | Financials, value | Growth, REITs, utilities |
| Falling rates | Growth, REITs, bonds | Financials (NIM pressure) |
| High inflation | Commodities, real assets, pricing power | Consumer discretionary, fixed income |
| Strong dollar | Domestic-focused companies | Multinationals, exporters, EM |
| Weak dollar | Multinationals, commodities, EM | Importers |
| GDP acceleration | Cyclicals, small caps | Defensives (relative) |
| GDP deceleration | Defensives, quality, bonds | Cyclicals, high-leverage |

---

## Also available on npm

```bash
npm install @foundationalresearch/macroenvironment
```

The package contains the `SKILL.md` file with the complete methodology. No runtime dependencies -- this is a pure knowledge package.

---

## Usage

### Claude Code

Copy or symlink the skill into your project's Claude Code commands directory:

```bash
# Create the commands directory if it doesn't exist
mkdir -p .claude/commands

# Copy the skill file
cp node_modules/@foundationalresearch/macroenvironment/SKILL.md .claude/commands/macro-environment.md
```

Then invoke it in Claude Code with `/macro-environment`.

Alternatively, reference it in your `CLAUDE.md` project instructions:

```markdown
For macroeconomic analysis, follow the methodology in:
node_modules/@foundationalresearch/macroenvironment/SKILL.md
```

### Cursor

Copy the skill into your Cursor rules directory:

```bash
mkdir -p .cursor/rules
cp node_modules/@foundationalresearch/macroenvironment/SKILL.md .cursor/rules/macro-environment.md
```

Cursor will automatically include it as context when relevant queries are detected.

### OpenAI Codex

Include the skill content in your Codex agent instructions:

```bash
# Add to your codex configuration
cp node_modules/@foundationalresearch/macroenvironment/SKILL.md codex-instructions/macro-environment.md
```

Reference the file in your Codex agent setup so it is loaded as part of the system prompt.

### Windsurf

Add the skill to your Windsurf rules:

```bash
mkdir -p .windsurf/rules
cp node_modules/@foundationalresearch/macroenvironment/SKILL.md .windsurf/rules/macro-environment.md
```

### Any LLM Agent

The `SKILL.md` file is plain Markdown. You can include it in any LLM agent's system prompt, instructions file, or context window. Just read the file and prepend it to your prompt:

```javascript
import { readFileSync } from 'fs';

const skill = readFileSync(
  'node_modules/@foundationalresearch/macroenvironment/SKILL.md',
  'utf-8'
);

const systemPrompt = `${skill}\n\nUser query: ${userQuery}`;
```

---

## Output Format

When the agent uses this skill, it produces a structured analysis containing:

1. **Economic Regime Classification** -- Current regime with supporting evidence
2. **Key Indicators Dashboard** -- Table of indicators with directional arrows
3. **Monetary & Fiscal Policy Summary** -- Fed stance, rate expectations, fiscal trajectory
4. **Global Context Overview** -- International factors affecting domestic markets
5. **Sector Implications Table** -- Winners and losers under current conditions
6. **Market Cycle Assessment** -- Early, mid, late cycle, or recession positioning
7. **Key Risks and Scenarios** -- What could change the outlook
8. **Investment Implications** -- Actionable takeaways for portfolio positioning

---

## Example Queries

This skill activates for questions like:

- "What's the current macroeconomic outlook?"
- "How will rising interest rates affect tech stocks?"
- "Are we heading into a recession?"
- "What does the yield curve inversion mean for my portfolio?"
- "How does inflation affect the real estate sector?"
- "Where are we in the market cycle?"
- "What is the Fed likely to do at the next meeting?"
- "How do macro conditions affect small-cap vs large-cap performance?"

---

## Related Skills

Build a complete financial analysis toolkit with other `@foundationalresearch` skill packages:

| Package | Description |
|---------|-------------|
| [@foundationalresearch/fixedincome](https://www.npmjs.com/package/@foundationalresearch/fixedincome) | Bond analysis, yield curves, duration, credit spreads |
| [@foundationalresearch/technicalanalysis](https://www.npmjs.com/package/@foundationalresearch/technicalanalysis) | Chart patterns, technical indicators, trend analysis |
| [@foundationalresearch/fundamentalanalysis](https://www.npmjs.com/package/@foundationalresearch/fundamentalanalysis) | Financial statements, valuation models, ratio analysis |
| [@foundationalresearch/earningsanalysis](https://www.npmjs.com/package/@foundationalresearch/earningsanalysis) | Earnings calls, estimate revisions, surprise analysis |
| [@foundationalresearch/riskassessment](https://www.npmjs.com/package/@foundationalresearch/riskassessment) | Portfolio risk, VaR, stress testing, correlation analysis |
| [@foundationalresearch/sectoranalysis](https://www.npmjs.com/package/@foundationalresearch/sectoranalysis) | Industry dynamics, competitive landscape, sector rotation |

---

## How It Works

This package ships a single `SKILL.md` file -- a structured Markdown document with YAML frontmatter. The frontmatter declares the skill name and description. The body contains the complete methodology, decision frameworks, reference tables, and output format specification.

There is no code to execute. The skill is consumed by LLM agents as context/instructions. The agent reads the methodology and applies it when answering user questions about macroeconomic topics.

This approach is:
- **Model-agnostic** -- works with Claude, GPT, Gemini, Llama, or any capable LLM
- **Agent-agnostic** -- works with any tool that can read a Markdown file
- **Zero dependencies** -- no runtime code, no API keys, no configuration
- **Version-controlled** -- update the methodology by bumping the package version

---

## Contributing

Contributions are welcome. If you have improvements to the macroeconomic analysis methodology, additional indicator frameworks, or better sector mapping tables, please open an issue or pull request at [github.com/FoundationalResearch/macroenvironment](https://github.com/FoundationalResearch/macroenvironment).

---

## License

MIT -- see [LICENSE](./LICENSE) for details.
