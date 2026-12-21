# Primary Research Study Design Reference

Use this guide to map consulting questions to the right Flashpoint MCP tool sequence.

## Tool Selection Matrix

| Consulting Question | Recommended Sequence | Deliverable |
|---------------------|----------------------|-------------|
| Validate market sizing assumptions | `demographics` -> `tool_survey` -> `panel(recruit)` | Segment incidence and sizing check |
| Test pricing tiers and willingness to pay | `tool_survey` -> `panel(create_and_run)` -> `panel(recruit)` | Accepted price range and tier choice |
| Uncover buyer objections and switching triggers | `tool_qual` -> `panel(recruit)` | Themed interview synthesis |
| Verify company or competitor customer claims | `tool_survey` -> `panel(recruit)` -> `presentation` | Primary channel-check brief and `.pptx` |

## Real-Respondent Spend Guardrail

1. Build the survey with `tool_survey`.
2. Request a quote with `panel(action="recruit", survey_id=..., provider="prolific")`.
3. Inspect the quoted respondent cost and sample size.
4. Proceed to `payment_confirmation` only after explicit user approval.

## Example Output Table

| Hypothesis | Method | Sample | Verdict | Evidence |
|------------|--------|--------|---------|----------|
| Mid-market buyers accept $99/mo tier | `tool_survey` + `panel(recruit)` | n=150 US SMB buyers | Supported | 64% selected $99 tier over $149 tier |
| Onboarding friction drives churn | `tool_qual` | n=20 recent switchers | Contradicted | 14/20 cited missing ERP export, not onboarding |
