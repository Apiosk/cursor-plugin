# Apiosk Cursor plugin

The Cursor Marketplace plugin for [Apiosk](https://apiosk.com) — publish an API
as a paid x402 route that settles per call in USDC, and discover and pay for
other APIs from the editor.

| Plugin | Description |
|---|---|
| [`apiosk`](./plugins/apiosk) | Publish, price, and manage paid API routes; find and call paid APIs |

## Layout

```
.cursor-plugin/marketplace.json   marketplace manifest
plugins/apiosk/                   the plugin
scripts/validate-template.mjs     structural validator
```

## Validate

```bash
node scripts/validate-template.mjs
```

MIT licensed.
