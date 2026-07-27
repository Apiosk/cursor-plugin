---
name: apiosk-publish
description: Publish an endpoint from this workspace as a paid API that charges per call in USDC.
---

# Publish to Apiosk

Follow the `publish-to-apiosk` skill.

1. Confirm publishing access with `list_x402_routes`. If the provider token is
   missing, tell the user where to mint one and stop.
2. Scan the workspace for endpoints worth selling. Present the candidates with a
   one-line reason each; let the user pick.
3. Propose a price per call and confirm it.
4. Resolve the payout wallet with `apiosk_list_wallets` and read it back.
5. Publish with `publish_x402_route`, or `publish_project` for several routes.
6. Report the paid URL, the price, the payout wallet, and that the route is
   queued for review.

Publish nothing until the user has confirmed the endpoint, the price, and the
payout wallet.
