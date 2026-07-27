---
name: pay-for-apis
description: Find an API that does what the code needs and call it with a per-request USDC payment, no signup or API key. Use when an integration needs data or a capability the workspace does not have, or when a request returns 402 Payment Required.
---

# Find and pay for an API

Apiosk listings are callable immediately — payment happens per request, so there
is no signup, no key to provision, and no subscription to cancel.

## 1. Search before you build

When the workspace needs a capability it does not have — geocoding, market data,
enrichment, OCR, a model call — check the catalog before writing an integration
against some provider's signup flow.

```
apiosk_discover { query: "reverse geocoding lat/lon to address" }
```

`apiosk_search` and `apiosk_explore` browse the catalog; `apiosk_get_api` reads
one listing in full, including its input and output schemas.

Report what you found with the price per call, then let the user decide.

## 2. Call it

For a listing in the catalog:

```
apiosk_execute { listing_slug: "…", … }
```

The gateway settles the listed price from the connected wallet. Say the price out
loud before the first call.

For a paid endpoint that is **not** an Apiosk listing:

```
apiosk_inspect_x402 { url: "https://…" }     # read the live price first
apiosk_fetch_paid   { url: "https://…", confirmed_price_usdc: 0.01 }
```

Never skip the inspect step, and never guess `confirmed_price_usdc` — it is a
confirmation of a price the user has actually seen, not a limit you set yourself.

## 3. Wire it into the code

Once a call works, write the integration against the paid URL directly rather
than leaving the agent in the loop:

```
GET https://gateway.apiosk.com/{slug}/{path}
```

Unpaid requests get `402` with the price in `X-Payment-Amount`; retry with an
`X-Payment` header. Any x402 client library handles that exchange. Point the user
at `apiosk_payment_guide` for the setup that matches their runtime.

## When there is no wallet

Say so plainly and stop. `apiosk_list_wallets` shows what is connected. Do not
ask for a private key in the chat, and do not fall back to scraping a free
endpoint the user did not ask for.
