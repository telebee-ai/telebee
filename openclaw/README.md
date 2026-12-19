# Telebee for OpenClaw

Connects OpenClaw to [Telebee](https://telebee.ai), a hosted voice-calling service that lets your AI agent place real phone calls to US and Canadian numbers without a Twilio, Bland, or Vapi account.

Telebee navigates phone menus, waits on hold, speaks 42 languages, asks your agent mid-call when a question comes up, loops you into the call when a decision is yours, leaves voicemail when instructed, and returns the outcome and captured transcript evidence.

The plugin declares one remote OAuth MCP server (`telebee` at `https://api.telebee.ai/mcp`) and one bundled `telebee` skill. It executes no background code and stores no transcripts or recordings on disk.

If you previously configured a manual MCP server named `telebee` (`openclaw mcp set telebee ...`), your manual entry takes precedence. Remove it with `openclaw mcp unset telebee` to use the plugin's OAuth sign-in.

## Install

Needs OpenClaw 2026.11.12 or later.

```bash
git clone https://github.com/telebee-ai/telebee.git
openclaw plugins install ./telebee/openclaw --force --accept-capabilities
```

`--force` confirms a source outside ClawHub, and `--accept-capabilities` accepts what the plugin declares: one remote MCP server and one skill. Restart the Gateway afterwards.

## Sign in

Open **Settings -> Plugins -> Telebee** in the OpenClaw dashboard and select **Sign in**. Sign in to Telebee and approve `calls:read` and `calls:write` over OAuth 2.1 with PKCE. The plugin page shows **Connected** when ready.

Test safely without placing a call:

> Check my Telebee plan and remaining trial calls without placing a call.

## Available MCP tools

| Tool | Purpose |
| --- | --- |
| `get_calling_guide` | Read current structured call fields and examples |
| `get_balance` | Check plan and remaining free trial allowance |
| `place_call` | Start a real phone call to a US or Canadian number |
| `track_call` | Follow live call events and answer mid-call agent delegation questions |
| `reply_on_call` | Answer a live webhook delegation question |
| `get_call` | Read call lifecycle, phone-network outcome, and recent transcript tail |
| `get_call_transcript` | Read captured turn-by-turn transcript evidence |
| `list_calls` | List recent outbound and inbound calls |
| `get_recording` | Get a temporary recording URL when available |
| `hangup_call` | End a queued or live call |
| `get_call_settings` / `update_call_settings` | Read or update voice, greeting, and Reserve Plus inbound settings |
| `connect_webhook` | Connect an agent webhook URL for call events |

## Pricing, limits, and third-party disclosure

- **Free trial:** 30 calls or 30 minutes, whichever comes first, no credit card required.
- **Paid plans:** $8.99/mo Unlimited (outbound calls from shared numbers), $14.99/mo Unlimited Reserve (private reserved US caller ID), $18.99/mo Unlimited Reserve Plus (adds AI inbound answering on that reserved number).
- **Limits:** US and Canadian phone numbers only (no other countries). 42 spoken languages. One outbound call at a time per account. Fair use applies; no bulk or automated outreach. No SMS.
- **Privacy and retention:** Authorizing this plugin sends destination numbers, call instructions, and call settings over HTTPS to `https://api.telebee.ai/mcp`. The plugin writes no transcripts, recordings, or phone logs to local disk. On Telebee's servers, recordings are deleted 10 minutes after a call ends and transcripts are deleted after 7 days. Telebee makes no HIPAA, PCI, or SOC 2 compliance claims and states it is an AI when asked on a call.

## Sign out and revoke

Use **Sign out** on the Telebee plugin page in OpenClaw, or disconnect in Telebee Dashboard -> Settings -> Connected AI assistants -> Disconnect to revoke the OAuth token family immediately.

## Links

- Setup guide: https://telebee.ai/guides/openclaw-mcp
- Pricing: https://telebee.ai/pricing
- Product facts: https://telebee.ai/facts
- Privacy policy: https://telebee.ai/privacy
- Terms of service: https://telebee.ai/terms
- Support: https://telebee.ai/support
