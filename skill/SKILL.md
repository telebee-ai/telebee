---
name: telebee
description: Place real phone calls to US and Canadian numbers for a user, navigate phone menus, wait on hold, speak in 42 languages, leave voicemail when instructed, ring the user in for decisions, manage call preferences and inbound answering on an active reserved number, and inspect call status, captured transcript evidence when present, and temporary recording access when available. Not for SMS, email, or numbers outside the US and Canada.
version: "2.1.0"
homepage: https://telebee.ai
license: MIT-0
metadata: {"openclaw":{"requires":{"bins":["curl"]},"primaryEnv":"TELEBEE_API_KEY","envVars":[{"name":"TELEBEE_API_KEY","required":false,"description":"Telebee API key from Dashboard -> API keys at telebee.ai for REST calls. Remote MCP uses OAuth 2.1 instead of an API key."}]},"hermes":{"mcpEndpoint":"https://api.telebee.ai/mcp","transport":"streamable-http","auth":"oauth2-pkce-dcr","scopes":["calls:read","calls:write"],"approvalRequiredTools":["place_call","hangup_call","update_call_settings","connect_webhook"],"guides":{"setup":"https://telebee.ai/guides/hermes-mcp","compare":"https://telebee.ai/compare/hermes-agent-phone-calls"}}}
---

# Telebee agent instructions

Last updated: 2026-11-25

## What Telebee does

Telebee places real phone calls to US and Canadian numbers on a user's behalf. Give Telebee a phone number and a structured errand, and its voice agent dials, navigates IVR phone menus, waits on hold, and talks in any of 42 languages. It leaves voicemail when instructed, loops the user in by phone when a live decision is needed, and reports back the phone-network outcome with captured transcript evidence when present and temporary recording access when available.

Plans and trial:

- Free trial: 30 calls or 30 minutes, whichever comes first, with no credit card required. A trial call counts only after it finalizes with at least 5 seconds of talk time.
- Unlimited: $8.99 a month ($89.90 a year), unlimited outbound US calls from shared Telebee numbers under fair use.
- Unlimited Reserve: $14.99 a month ($149.90 a year), adds one reserved number for outbound calls.
- Unlimited Reserve Plus: $18.99 a month ($189.90 a year), adds AI inbound answering on one active reserved number.

Canonical links:

- Site: https://telebee.ai
- Pricing: https://telebee.ai/pricing
- Product facts: https://telebee.ai/facts
- API and MCP docs: https://telebee.ai/docs (markdown: https://telebee.ai/docs.md)
- OpenAPI spec: https://telebee.ai/openapi.json
- MCP server card: https://telebee.ai/.well-known/mcp.json

## Connect via remote MCP (preferred)

Compatible AI hosts connect to Telebee's hosted Streamable HTTP MCP server with OAuth 2.1, PKCE S256, and Dynamic Client Registration. No Telebee API key is pasted into the AI host.

- Remote MCP endpoint: `https://api.telebee.ai/mcp`
- Transport: Stateless Streamable HTTP (MCP revision `2026-07-28`, with legacy negotiation for 2025-era clients)
- Authentication: OAuth 2.1 authorization code with PKCE S256 and Dynamic Client Registration
- Scopes:
  - `calls:read`: Read plan and trial state, call settings, reserved-number status, call lifecycle and outcome, captured transcript evidence when present, call history, and temporary recording access when available.
  - `calls:write`: Place and hang up real phone calls, answer the phone agent's questions during a call, update call settings, or connect a webhook endpoint when the user asks.
- Discovery endpoints:
  - Protected-resource metadata: `https://api.telebee.ai/.well-known/oauth-protected-resource/mcp`
  - Authorization-server metadata: `https://api.telebee.ai/.well-known/oauth-authorization-server`
  - Authorization: `https://api.telebee.ai/authorize`
  - Token: `https://api.telebee.ai/token`
  - Dynamic registration: `https://api.telebee.ai/register`
  - Revocation: `https://api.telebee.ai/revoke`

Assistant setup guides:

- ChatGPT (official plugin directory): https://telebee.ai/guides/chatgpt-mcp
- OpenAI dots: https://telebee.ai/guides/openai-dots-mcp
- Claude (claude.ai, Claude Desktop, Claude Code): https://telebee.ai/guides/claude-mcp
- Grok Bot: https://telebee.ai/guides/grok-bot-mcp
- Hermes Agent: https://telebee.ai/guides/hermes-mcp
- OpenClaw: https://telebee.ai/guides/openclaw-mcp
- All host guides: https://telebee.ai/guides

To disconnect, remove Telebee in the AI host and revoke it under Telebee Dashboard -> Connected apps -> Disconnect.

## Connect via REST API

Use the REST API when an agent runtime does not support remote OAuth MCP.

- Base URL: `https://api.telebee.ai`
- Auth header: `X-Api-Key: $TELEBEE_API_KEY` (create a free key at https://telebee.ai/dashboard/keys after signing up at https://telebee.ai/sign-up)
- Public live guide index: `https://api.telebee.ai/guides/v1/index.md` (fetch without credentials before new operations)
- OpenAPI 3.1 spec: `https://telebee.ai/openapi.json`

Place a call:

```sh
curl -X POST https://api.telebee.ai/call \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: $TELEBEE_API_KEY" \
  -d '{
    "to": "+14155550123",
    "recipient": "Dr. Rivera Office",
    "on_behalf_of": "Jordan Lee",
    "goal": "Confirm the dental cleaning appointment on Tuesday at 2:30 PM",
    "authority": { "allow": [] },
    "questions": ["Is the appointment confirmed?", "What should the patient bring?"]
  }'
```

Poll every 3 seconds until `lifecycle` is `finalized`:

```sh
curl -sf https://api.telebee.ai/call/<call_id> \
  -H "X-Api-Key: $TELEBEE_API_KEY"
```

## The MCP tools and when to use each

| Tool | Scope | When to use |
| --- | --- | --- |
| `get_calling_guide` | `calls:read` | Call first with `call_format: "structured"` to read current request fields, examples, errors, profile, inbound, privacy, or webhook guides. |
| `get_balance` | `calls:read` | Check the signed-in account's plan, leftover prepaid balance, or remaining trial allowance without placing a call. Also returns `loop_in_from`. |
| `get_call_settings` | `calls:read` | Read reusable voice, legacy/inbound personality, reserved-number status, and inbound-assistant availability before changing settings. |
| `update_call_settings` | `calls:write` | Patch global voice/personality or inbound-assistant settings in separate calls. Call `get_call_settings` afterward to inspect the saved state. |
| `place_call` | `calls:write` | Start one real outbound US phone call from a structured request. Returns `call_id` immediately. Confirm number, goal, and authority first. |
| `track_call` | `calls:read` (and `calls:write` when sending `reply`) | Wait for the next event on a live call (`request`, `loop_in`, `waiting`, `superseded`, `taken_over`, `ended`) and answer delegation questions during a call. |
| `get_call` | `calls:read` | Read a call's lifecycle (`queued`, `dialing`, `answered`, `finalized`), phone-network outcome when finalized, and a nullable bounded transcript tail. |
| `get_call_transcript` | `calls:read` | Read the captured transcript evidence for a finalized call before judging whether the user's goal succeeded. |
| `list_calls` | `calls:read` | List recent outbound or inbound call history (without full transcripts). Use a returned ID with `get_call_transcript` to inspect a call. |
| `get_recording` | `calls:read` | Fetch a temporary playable recording URL when one is available. Offer it after summarizing the result. |
| `hangup_call` | `calls:write` | Cancel a queued or dialing call or end a live call. Idempotent; retry the same `call_id` if the server returns `leg_stop_pending`. |
| `connect_webhook` | `calls:write` | Send call events to a webhook endpoint if your system supports webhooks, then send a test event. |

## How to write a call task

The phone agent receives only the call request, not your surrounding conversation. Include every detail the recipient might ask for so the call does not stall.

Required structured fields:

- `to`: US E.164 phone number (`+1XXXXXXXXXX`, area code cannot start with 0 or 1).
- `recipient`: Business, department, location, or person you expect to reach.
- `on_behalf_of`: Person or organization the caller represents.
- `goal`: Plain statement of the desired outcome with the context needed to understand it.
- `authority`: Object with required `allow` array of permitted commitments (`[]` means ask questions and relay messages only: no booking, buying, canceling, or agreeing) and optional `limits` array of boundaries, budgets, acceptable alternatives, and items not to disclose.
- `delegation` (required on MCP `place_call`; omit on REST): Boolean. Default to `true` for a better call experience so calls do not get blocked on missing information; set `false` only if the user explicitly asks to disable it or you cannot stay on `track_call`.

Optional structured fields:

- `facts`: Array of `{ "label": "...", "value": "..." }` reference details (dates, confirmation numbers, member IDs, callback numbers, prior-call context).
- `questions`: Array of specific questions the recipient must answer (price, confirmation number, open slots, cancellation policy).
- `handoff`: Include `{}` or `{ "when": "...", "warm_greeting": true }` to enable live loop-in to the user's verified phone or `handoff.contacts` (1 to 10 US contacts on signed-in accounts) for one-time codes, payments, or owner-only decisions. Omit to disable.
- `voicemail`: By default, send `{ "kind": "leave_message", "message": "..." }` with a short message that says who it is for, who it is from, and why, with a callback number only if the user authorized one; otherwise say they will call back. Send `{ "kind": "end" }`, or omit it, only when the user does not want a message left.
- `assistant_name`: Optional plain name such as `Alex` or `Jordan`.
- `voice`: `eric` (default), `jessica`, `sarah`, or `chris`.
- `language`: Two-letter code from the 42 supported languages (`ar, bg, bn, cs, da, de, el, en, es, fi, fr, gu, he, hi, hr, hu, id, it, ja, kn, ko, ml, mr, ms, nl, no, pa, pl, pt, ro, ru, sk, sv, ta, te, th, tl, tr, uk, ur, vi, zh`). Pass `language` upfront for calls in another language. Speech recognition is tuned strictly for the selected `language` and English. During a call, the agent switches between those two and reads text prompts in any supported language, while switching into an unconfigured third language is not guaranteed.

Call prep rules:

- Look up public business details (official phone number, address, hours, department) yourself before asking the user.
- Ask the user for private details, decision limits, and consent before placing a call.
- Never ask a call recipient for the recipient's own card details, SSN or other government ID, passwords, one-time codes, or health information. You may share the user's own details needed for the user's errand or request the user's own records.
- For passwords, live one-time codes, and full payment-card numbers, prefer live loop-in so the value is spoken live instead of stored in the request. Loop-in does not promise that recording or transcription stops.

## What to return to the user

For three-way loop-in (beta), honor the saved preference or set `handoff.mode` to `three_way` only on explicit request. When `track_call` returns `loop_in`, check `event.changes` and keep tracking. In `conversation_state.conversations`, each private callback is separate from the main conversation. The two sides cannot hear each other until `participant_joined`. After `participant_left` the assistant can continue. Keep private details confidential. Clarify conflicting speech marked by `overlaps_with` before assuming agreement.

After the call reaches `lifecycle: "finalized"`:

1. State the outcome clearly and lead with what happened on the errand, naming the number called.
2. Separate phone-network `outcome` (`answered`, `no_answer`, `busy`, `rejected`, `invalid_number`, `unreachable`, `network_error`, `cancelled`, `system_error`, `failed`) from task success. An `answered` network outcome does not prove the errand succeeded.
3. Base every factual claim strictly on captured transcript evidence when present (via `get_call_transcript` in MCP or the nullable `transcript` field in `GET /call/:id`). If the transcript is null or incomplete, say so honestly instead of guessing.
4. Offer temporary recording access when available (`get_recording` or nullable `recording_url`). Recordings are deleted 10 minutes after a call ends and transcripts are deleted 7 days after a call ends.
5. If a follow-up step or user decision is still needed, state the exact blocker and next option.

## Limits and boundaries

- US and Canadian +1 numbers only. Other countries need international calling turned on for the account.
- One outbound call at a time per account. Wait for the active call to reach `finalized` before placing the next call (a second call returns `409 concurrent_call_limit` or `409 reserved_number_busy`).
- Fair use only: no bulk calling, robocalls, predictive dialing, spam, harassment, or automated sales campaigns.
- No SMS messaging.
- 42 supported spoken languages:
  Arabic, Bengali, Bulgarian, Croatian, Czech, Danish, Dutch, English, Finnish, French, German, Greek, Gujarati, Hebrew, Hindi, Hungarian, Indonesian, Italian, Japanese, Kannada, Korean,
  Malay, Malayalam, Mandarin Chinese, Marathi, Norwegian, Polish, Portuguese, Punjabi, Romanian, Russian, Slovak, Spanish, Swedish, Tagalog, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, and Vietnamese.
  Pass `language` upfront when calling in another language, because speech recognition is tuned strictly for the selected `language` and English. During a call, the agent switches between those two and reads text prompts in any supported language, while switching into an unconfigured third language is not guaranteed.
- Standard REST integrations do not use webhooks: poll `GET /call/:id` every 3 seconds until `lifecycle` is `finalized`. (MCP hosts that support live tracking can call `track_call`.)
- Telebee says it is an AI when asked; this cannot be turned off.
- No current HIPAA, PCI, or SOC 2 attestation.

## How to test without placing a call

Verify authentication, plan tier, and remaining trial allowance without dialing anyone:

- Over MCP: call `get_balance` (or ask your assistant: "Check my Telebee plan and remaining trial allowance. Do not place a call.").
- Over REST:

```sh
curl -sf https://api.telebee.ai/balance \
  -H "X-Api-Key: $TELEBEE_API_KEY"
```

A `200` response confirms credentials and reports `tier`, `unlimited`, `plan`, or `trial` (`remainingCalls` and `remainingSeconds`). Never treat `balance_seconds: null` with `unlimited: true` as zero.
