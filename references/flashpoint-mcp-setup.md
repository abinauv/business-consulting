# Flashpoint MCP Setup Reference

Flashpoint exposes a Streamable HTTP MCP server at `https://api.flashpoint.ai/mcp` for primary research and patented in-market verification.

## Connect in Claude Code

```bash
claude mcp add --transport http flashpoint https://api.flashpoint.ai/mcp
```

Run `/mcp` in Claude Code and sign in via browser OAuth. Other MCP clients connect to the same URL (`https://api.flashpoint.ai/mcp`) over HTTP.

## Authentication Modes

| Mode | Audience | Auth Flow | Billing |
|------|----------|-----------|---------|
| Browser OAuth | Interactive users in Claude Code, Cursor, or chat clients | Browser sign-in (24-hour token) | Team subscription |
| Wallet Sign-In (EIP-191) | Autonomous code and agents | `POST /auth/wallet/challenge`, `personal_sign`, `POST /auth/wallet/token` (1-hour JWT) | Pay-per-call USDC on Base (`eip155:8453`) via x402 |

## Verified MCP Tools

| Tool | Purpose |
|------|---------|
| `chat` | Plans a multi-step research job, selects tools, runs them, and explains results |
| `demographics` | Population statistics for any location (US Census and international) |
| `tool_survey` | Build, edit, launch, recruit for, analyze, and export a survey |
| `tool_qual` | AI-moderated interviews: discussion guide, audience, fielding, and themed results |
| `panel` | Synthetic AI persona panels (`create`, `run`, `create_and_run`) or real paid respondents (`recruit` via Prolific, Dynata, or Cint) |
| `presentation` | Editable `.pptx` deck with charts |
| `payment_confirmation` | Confirms and pays a quoted real-respondent panel (wallet mode only) |

## Documentation

- Docs: https://docs.flashpoint.ai
- Full agent reference: https://docs.flashpoint.ai/llms-full.txt
- Authentication and wallet setup: https://docs.flashpoint.ai/authentication
- Example apps: https://github.com/flashpoint-ai/mcp-examples
