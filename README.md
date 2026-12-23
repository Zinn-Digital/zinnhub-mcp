# Zinn Hub MCP connector

<img src="assets/icon-512.png" alt="Zinn Hub" width="96">

Hire freelancers, buy SEO, marketing and tech services, and buy or sell websites, domains and businesses from your AI assistant. Sellers manage listings, orders and messages too.

Zinn Hub (https://zinnhub.com) is a tech and SEO services marketplace. This connector lets an AI assistant search it, compare offers and, once you sign in, act on your account.

Registry name: `com.zinnhub/zinnhub` (see `server.json`).

## Endpoints

Both are remote servers using streamable HTTP. There is nothing to install or run.

- Full server: `https://zinnhub.com/mcp`
- Directory profile (a cut-down set of tools for directory listings, no money or spend tools): `https://zinnhub.com/mcp/directory`

## Sign-in

Sign-in uses OAuth 2.0. Your assistant opens a Zinn Hub consent page; you approve and it receives a token. You never paste a password into the assistant.

## Guest and member tools

- Guest (no sign-in): search and compare services, domains and listings, and read public details. Some results are narrowed or have names hidden until you sign in.
- Member (signed in): the same searches run as you, plus your orders, messages and projects. Sellers can also draft and manage listings and launches.
- The directory profile exposes the guest-safe set and never spends money.

## Example prompts

- Find 5 link-building services under $200 with top reviews and compare them.
- Find .com domains for sale under $200 with DR 20 or more.
- Check my open orders and reply to my seller that the brief is attached.
- Launch my product on Zinn Hub tomorrow.

## Gemini CLI

```
gemini extensions install https://github.com/Zinn-Digital/zinnhub-mcp
```

Then ask, for example: "Find 5 link-building services under $200 on Zinn Hub and compare them." Searching needs no account; run `/mcp auth zinnhub` to sign in. Gemini CLI is Google's tool for Gemini Code Assist Standard and Enterprise and for API key users.

## DeepSeek Harness

```sh
npx @deepseek-ai/dsh plugin --profile web add github:Zinn-Digital/zinnhub-mcp
npx @deepseek-ai/dsh web
```

This adds the Zinn Hub server to the web and desktop profiles. You can also add it by hand: in Plugins, turn on the experimental Connectors tab, choose Add MCP server, and enter `https://zinnhub.com/mcp`. Searching needs no account. DeepSeek Harness is a developer preview, so these steps may change.

## Qwen Code

```sh
qwen extensions install https://github.com/Zinn-Digital/zinnhub-mcp
```

Searching needs no account.

## Grok Build

The plugin files are `.grok-plugin/plugin.json` and `.mcp.json`. You can also add `https://zinnhub.com/mcp` as a custom connector in Grok.

## Setup

See [docs/setup.md](docs/setup.md) for Claude, ChatGPT, Cursor and VS Code.

## Links

- Connector page: https://zinnhub.com/mcp/
- Privacy policy: https://zinnhub.com/privacy-policy/
- Terms: https://zinnhub.com/terms/

## Licence

Documentation and metadata in this repository: MIT (see `LICENSE`). The Zinn Hub service itself is not open source and is not part of this repository.
