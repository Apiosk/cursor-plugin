---
name: publish-to-apiosk
description: Turn an endpoint in this workspace into a paid API that charges per call in USDC. Use when the user wants to monetize, sell, meter, or charge for an API, or asks to publish something to Apiosk.
---

# Publish an API to Apiosk

Take an endpoint that already exists in this workspace and put a paid x402 route
in front of it. The gateway charges per call and settles to the user's wallet;
the upstream code does not change.

## Before you publish

Publishing is granted when you connect Apiosk: the sign-in screen has a
checkbox that authorizes this editor to publish APIs on your behalf. Discovery
and paid calls work without it.

Try `list_x402_routes` first. If it fails with a token error, the box was not
ticked. Tell the user:

> Publishing was not authorized for this connection. Reconnect the Apiosk MCP
> server and tick "Also let Cursor publish APIs on my behalf" on the sign-in
> screen. Alternatively, mint a key at https://apiosk.com under Settings → API
> keys and set it as `APIOSK_PROVIDER_TOKEN`.

Then stop and wait. Do not try to work around it, and never ask for a key to be
pasted into the chat.

## 1. Find what is worth selling

Read the workspace before proposing anything. Look for route definitions,
handlers, an OpenAPI/Swagger file, or a README describing endpoints.

Good candidates have all of:

- a stable, already-deployed HTTPS URL (the gateway forwards to it, so it must be
  publicly reachable — `localhost` cannot work)
- a self-contained result a stranger can use without your auth context
- a real per-call cost or a real per-call value

Skip health checks, auth callbacks, webhooks, and anything that mutates the
user's own data.

Present the candidates and let the user choose. Do not publish something you
picked unilaterally.

## 2. Price it

Ask what a call costs to serve, then propose a price. Rules of thumb:

- Cheap deterministic lookups: `0.001` – `0.01`
- Calls that hit a paid third-party API or an LLM: cost per call, roughly doubled
- Heavy compute or proprietary data: `0.10` and up

State the price in USDC per call and confirm it before publishing. Prices are
changeable afterwards with `update_x402_route`, so do not agonize.

## 3. Resolve the payout wallet

`settlement_address` is required and receives 98% of every payment.

Call `apiosk_list_wallets` and use the connected wallet. If several are
connected, ask which one. Only accept a hand-typed address if the user insists,
and read it back to them before publishing — a wrong address sends their revenue
somewhere unrecoverable.

## 4. Publish

One endpoint:

```
publish_x402_route {
  name: "Weather Forecast",
  description: "7-day forecast for any lat/lon.",
  upstream_url: "https://api.example.com/v1/forecast",
  method: "GET",
  path: "/forecast",
  price: "0.01",
  settlement_address: "0x…",
  input_schema: { … },
  output_schema: { … }
}
```

Several endpoints from one codebase — prefer this, it creates one listing instead
of several unrelated ones:

```
publish_project {
  project_name: "Example Weather",
  base_url: "https://api.example.com/v1",
  settlement_address: "0x…",
  routes: [
    { name: "Forecast", path: "/forecast", method: "GET", price: "0.01" },
    { name: "History",  path: "/history",  method: "GET", price: "0.02" }
  ]
}
```

Fill `input_schema` and `output_schema` whenever the workspace tells you the
shape. Agents pick APIs by reading those schemas, so an unschema'd route gets
passed over.

## 5. Report back

New routes enter Apiosk's review queue as `pending_review` and go live once an
operator approves them. Tell the user:

- the paid URL (`https://gateway.apiosk.com/{slug}/{path}`)
- the price per call and the payout wallet
- that it is queued for review, not live yet
- that on approval it serves x402, appears in
  `gateway.apiosk.com/.well-known/x402`, and is indexed in the Coinbase x402
  Bazaar

Offer `generate_openapi_spec` to get a hosted spec URL, and `test_x402_route` to
verify once approved.
