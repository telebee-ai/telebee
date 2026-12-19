# Telebee plugin for Claude

Connects Claude and Claude Code to [Telebee](https://telebee.ai), a hosted voice-calling service that lets your agent place real phone calls to US and Canadian numbers over OAuth 2.1 MCP (`https://api.telebee.ai/mcp`) without a Twilio, Bland, or Vapi account.

## Quick install (Claude Code)

```bash
claude mcp add --transport http telebee https://api.telebee.ai/mcp
```

## Pricing and limits

- Free trial: 30 calls or 30 minutes, whichever comes first, no credit card required.
- Paid plans: $8.99/mo Unlimited, $14.99/mo Unlimited Reserve (private reserved US caller ID), $18.99/mo Unlimited Reserve Plus (adds AI inbound answering on that reserved number).
- US and Canadian numbers only, 42 spoken languages, one outbound call at a time per account, fair use applies, no SMS.
- Setup guide: https://telebee.ai/guides/claude-mcp
