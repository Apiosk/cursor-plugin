---
name: apiosk-find
description: Find an API on Apiosk that does what this code needs, and wire it in with pay-per-call USDC instead of a signup.
---

# Find a paid API

Follow the `pay-for-apis` skill.

1. Work out the capability the workspace actually needs. If the user named it,
   use that; otherwise infer it from the code in context and say what you
   inferred.
2. `apiosk_discover` with that as the query.
3. Present the top matches with price per call and a one-line description. Read
   the schemas with `apiosk_get_api` before recommending one.
4. On the user's go-ahead, call it once with `apiosk_execute` to prove it works.
5. Offer to write the integration against the paid URL.

State the price before any call that spends money.
