---
name: apiosk-routes
description: Show the APIs you have published on Apiosk, with prices, paid URLs, and review status.
---

# My Apiosk routes

1. Call `list_x402_routes`.
2. Render a table: name, paid URL, price per call, status, payout wallet.
3. Group by status so `pending_review` is visible at a glance.

Then offer the obvious next step for what you found:

- `pending_review` → nothing to do, it goes live on operator approval
- `active` → `test_x402_route` to verify it serves, `update_x402_route` to change
  price, description, upstream URL or settlement address
- `disabled` → `update_x402_route { status: "active" }` to re-enable

If the call fails on a missing provider token, tell the user to mint one at
https://apiosk.com under Settings → API keys and stop.
