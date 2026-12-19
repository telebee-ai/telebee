# Telebee for Grok Build

This plugin connects Grok Build to Telebee's OAuth-protected hosted MCP server.

## Capabilities

- Place outbound calls to US and Canadian phone numbers with complete call instructions.
- Navigate phone menus and hold queues.
- Bridge the user into a live call when a person is reached.
- Poll call status and retrieve outcomes, transcripts, and temporary recording URLs.
- List inbound and outbound call history, end active calls, and inspect plan or trial usage.
- Read Telebee's hosted calling guide before placing a call.

## Authentication and permissions

The first connection opens Telebee's OAuth 2.1 authorization flow. Users sign in to their Telebee account and approve:

- `calls:read` for call status, transcripts, recordings, history, balance, and calling guides.
- `calls:write` for placing and ending calls.

No API key, local secret, environment variable, hook, or executable is bundled with this plugin.

## Network access

- `https://api.telebee.ai/mcp` — Streamable HTTP MCP endpoint.
- `https://api.telebee.ai/.well-known/*` and `https://api.telebee.ai/{authorize,token,register,revoke}` — OAuth discovery, authorization, dynamic client registration, token, and revocation endpoints.

OAuth discovery, authorization, token exchange, and revocation are published through the stable `api.telebee.ai` origin.

## Safety and scope

Phone calls have real-world effects. Grok should confirm consequential instructions and decision boundaries before calling. The connector supports US and Canadian phone numbers only.

## Links

- [Telebee](https://telebee.ai)
- [Documentation](https://telebee.ai/docs)
- [Privacy policy](https://telebee.ai/privacy)
- [Terms of service](https://telebee.ai/terms)

## License

MIT. See [LICENSE](LICENSE).
