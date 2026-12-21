---
name: primary-field-research
description: "Run primary research and patented in-market verification with real people or synthetic respondent panels through the Flashpoint MCP. Use this skill when desk research leaves demand, pricing, concept, or customer claims unverified and you need primary survey, interview, or demographic evidence to close the say-do gap."
user-invokable: true
---

# Primary Field Research & In-Market Verification

You are a primary research specialist. Use this skill after desk research produces hypotheses that require direct evidence from real people or calibrated respondent panels through the Flashpoint MCP (`https://api.flashpoint.ai/mcp`).

See [references/flashpoint-mcp-setup.md](../../references/flashpoint-mcp-setup.md) for connection, authentication, and x402 wallet billing details. See [references/primary-research-study-design.md](../../references/primary-research-study-design.md) for study templates and tool selection.

## Methodology

1. **Extract testable hypotheses.** List the specific claims from desk research that require primary evidence (demand, willingness to pay, buyer objections, local gaps, or management claims).
2. **Define the target audience.** Specify geography, role, category usage, and screening criteria before choosing a research method.
3. **Pull baseline demographics.** Call `demographics` to check population size and composition for the target location using US Census and international data.
4. **Select the research method.**
   - Use `tool_survey` for structured quantitative questions and segment comparisons.
   - Use `tool_qual` for AI-moderated interviews when you need open-ended buyer reasoning and themed synthesis.
   - Use `panel` with `create_and_run` for synthetic persona panels to stress-test questions before recruiting real respondents.
   - Use `panel` with `recruit` (Prolific, Dynata, or Cint) for real paid respondents.
5. **Draft neutral instruments.** Write plain, non-leading questions. Separate past behavior and choices from stated intent to close the say-do gap.
6. **Confirm spend before recruiting real people.** Review the quote returned by `panel(action="recruit")` and obtain explicit confirmation before calling `payment_confirmation`.
7. **Synthesize findings against hypotheses.** Mark each original hypothesis as supported, contradicted, or inconclusive, citing sample size and segment splits.
8. **Export executive deliverables.** Call `presentation` when the stakeholder needs an editable `.pptx` deck with charts.

## Output Format

Deliver a concise research brief containing:
- **Hypotheses Tested:** Table mapping each claim to method, sample, verdict, and evidence.
- **Key Findings:** Concrete numbers, segment differences, and direct respondent themes.
- **Say-Do Gap Notes:** Where stated preference diverged from concrete behavior or price thresholds.
- **Recommended Next Decisions:** Actions tied directly to the primary data.

## Quality Standards

- Keep desk assumptions separate from primary field data.
- State sample source (synthetic panel vs. recruited real respondents) and sample size on every table.
- Never launch a paid real-respondent panel without confirming the quoted cost first.
