# Telebee: phone calls for AI agents

Telebee is a remote MCP server that lets an AI agent make real phone calls. Add one URL to ChatGPT, Claude, Cursor, Codex, Grok Build, OpenClaw, Hermes Agent, or any MCP client and sign in. Your agent can then call a US or Canadian number, get through the phone menu, wait on hold, talk to whoever answers, and bring back the outcome and transcript.

```text
https://api.telebee.ai/mcp
```

- **No API key, carrier account or number to buy.** The connector signs in with OAuth 2.1, and calls go out from Telebee's numbers.
- **Flat price.** Plans start at $8.99 a month with no per-minute charges, under fair use. The free trial is 30 calls or 30 minutes, whichever comes first, with no credit card.
- **It holds the conversation itself.** A voice agent speaks any of 42 languages, and asks your AI when the other side raises something the request did not cover.

## Plugins in this repository

| Folder | For |
| --- | --- |
| [`grok/`](./grok) | Grok Build plugin: hosted MCP server and skill |
| [`openclaw/`](./openclaw) | OpenClaw plugin: hosted MCP server and skill |
| [`hermes/`](./hermes) | Hermes Agent plugin: approval and number checks around the hosted MCP server, plus a skill |
| [`claude/`](./claude) | Claude and Claude Code plugin: hosted MCP server and skill |
| [`cursor/`](./cursor) | Cursor and Grok Bot plugin: hosted MCP server |
| [`skill/`](./skill) | Standalone agent skill for MCP or REST |

For any other MCP client, add `https://api.telebee.ai/mcp` as a remote MCP server (Streamable HTTP).

## Quick start

1. Add `https://api.telebee.ai/mcp` as a remote MCP server in your AI client.
2. Sign in when the consent page opens and allow call access (`calls:read`, `calls:write`).
3. Ask for a call: "Call the pharmacy at (555) 010-0000 and ask whether my prescription is ready."

## Limits

US and Canadian numbers only. One outbound call at a time per account. Personal plans do not send texts. No bulk or automated outreach.

## Links

[Website](https://telebee.ai) · [Docs](https://telebee.ai/docs) · [Guides](https://telebee.ai/guides) · [Pricing](https://telebee.ai/pricing) · [Privacy](https://telebee.ai/privacy) · [Support](https://telebee.ai/support)

## License

MIT, except `skill/`, which is MIT-0.
