# Cutlist Kerf Plan

Pack pieces onto stock lengths with one saw kerf between cuts and report retained offcuts.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/cutlist-kerf-plan) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/cutlist-kerf-plan/example) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/cutlist-kerf-plan/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/cutlist-kerf-plan/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Run locally

Use Node.js 22 or later. Run `npm ci` and `npm test`. The pure operation in `service.mjs` runs offline. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
