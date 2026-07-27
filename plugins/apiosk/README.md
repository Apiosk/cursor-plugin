# Apiosk

Sell your API by the call, and buy other people's the same way — from the editor.

Apiosk puts a paid route in front of an endpoint you already run. The route
answers unpaid requests with `402 Payment Required` and forwards paid ones
upstream, unchanged. Payment is per request in USDC on Base, settled straight to
your wallet. No subscriptions, no key provisioning, no platform account for the
caller.

## Install

Installing the plugin registers the hosted Apiosk MCP server
(`https://mcp.apiosk.com/mcp`). Cursor prompts you to sign in; the Apiosk consent
screen lets you connect a wallet, and you land back in the editor.

## Commands

| Command | What it does |
|---|---|
| `/apiosk-publish` | Finds endpoints in the workspace worth selling, prices them, publishes |
| `/apiosk-routes` | Your published routes with prices, paid URLs, and review status |
| `/apiosk-find` | Finds an API that does what your code needs, pay-per-call |

## Publishing

Tick **"Also let Cursor publish APIs on my behalf"** on the Apiosk sign-in
screen and publishing works in the same session — listings pay out to the
account you signed in with, and the grant is revocable at
[apiosk.com](https://apiosk.com) under **Settings → API keys**. Discovery and
paid calls need no grant at all.

New routes enter a review queue and go live on operator approval. Once approved
a route serves x402, appears in `gateway.apiosk.com/.well-known/x402`, and is
indexed in the Coinbase x402 Bazaar.

The settlement wallet receives 98% of each payment; Apiosk keeps a 2% platform
fee.

## What the agent gets

Discovery and payment: `apiosk_discover`, `apiosk_search`, `apiosk_explore`,
`apiosk_get_api`, `apiosk_execute`, `apiosk_inspect_x402`, `apiosk_fetch_paid`,
`apiosk_payment_guide`, `apiosk_list_wallets`.

Publishing: `publish_x402_route`, `publish_project`, `list_x402_routes`,
`update_x402_route`, `unpublish_x402_route`, `test_x402_route`,
`generate_openapi_spec`.

## Links

- [apiosk.com](https://apiosk.com)
- MCP server: [`@apiosk/mcp`](https://www.npmjs.com/package/@apiosk/mcp) ·
  [`apiosk-mcp`](https://pypi.org/project/apiosk-mcp/)

MIT licensed.
