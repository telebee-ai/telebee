# Telebee for Cursor and Grok Bot

This plugin connects Cursor and Grok Bot to Telebee's hosted MCP server at `https://api.telebee.ai/mcp`.

## What it does

- Places real calls to US and Canadian phone numbers, works phone menus, and waits on hold.
- Talks to whoever answers and reports the outcome, with the transcript and a temporary recording link when available.
- Rings the user's verified phone and connects them into the call when only they can continue (one-time codes, payments, identity checks).
- Lists call history, ends active calls, and shows plan or trial usage.
- Serves Telebee's calling guide, which the agent reads before it places a call.

## Sign-in and permissions

The first use opens Telebee's OAuth 2.1 sign-in. Users sign in to their Telebee account and approve two scopes:

- `calls:read`: call status, transcripts, recordings, history, plan, and guides.
- `calls:write`: placing, steering, and ending calls, and saving call settings.

No API key, secret, environment variable, hook, or executable ships with this plugin. New accounts get 30 calls or 30 minutes free, whichever comes first, with no card.

## Network access

- `https://api.telebee.ai/mcp`: Streamable HTTP MCP endpoint.
- `https://api.telebee.ai/.well-known/*` and the `authorize`, `token`, `register`, and `revoke` endpoints on the same origin: OAuth discovery, dynamic client registration, and tokens.

## Support

- Docs: https://telebee.ai/for-agents
- Privacy: https://telebee.ai/privacy
- Support: https://telebee.ai/support
