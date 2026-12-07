# Shoppable Video Margin Review through MCP

Published by **HTF Agentic**.

Review a shop's paid settlements against supplied video attribution and confirmed costs. The report keeps pending payments, ambiguous video matches and unconfirmed costs visible for review.

[Open on Apify](https://apify.com/apifmcpfactory/shoppable-video-margin-review) · [See the product walkthrough](https://howthtechnologyfactory.pro/products/shoppable-video-margin-review.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-shoppable-margin-001&utm_content=github-shoppable-mcp-setup-01&htf_campaign=HTF-20261206-SHOPPABLE-MARGIN-001&htf_product=shoppable-video-margin-review&htf_post=github-shoppable-mcp-setup-01#sample-walkthrough)

## Evaluate a settlement cycle

1. Read the [worked settlement review](https://howthtechnologyfactory.pro/insights/video-sku-settlement-review.html) and its [fictional evidence](https://howthtechnologyfactory.pro/assets/shoppable-video-margin-review/controlled-demo-evidence.json).
2. Check whether your prepared exports share stable shop, order, SKU, currency and settlement identifiers. Confirm whether each supplied cost is external or already reflected in settlement.
3. Review the [Apify tariff](https://apify.com/apifmcpfactory/shoppable-video-margin-review/pricing). A completed audit costs US$0.05, including a completed controlled demo. Confirm the inputs, charge limit and authority to process the files before running.

## Connect

Use the remote Streamable HTTP URL in a compatible MCP client's settings and sign in to Apify. For clients without OAuth support, follow the [Apify MCP documentation](https://docs.apify.com/mcp) for configuring your own token. Keep the token in the client’s private settings.

```text
https://mcp.apify.com?tools=apifmcpfactory/shoppable-video-margin-review
```

In the client's tool list, select `apifmcpfactory--shoppable-video-margin-review`. The 7 December 2026 authenticated discovery returned `mode`, `sourceStore`, `fileFormat`, `windowStart`, `windowEnd`, `processingPermission` and `waitSecs`. Read the [current Apify input schema](https://apify.com/apifmcpfactory/shoppable-video-margin-review/input-schema) before building a request.

For a first evaluation, ask the client to inspect the live tool schema and present the proposed inputs and price for one controlled demo. Review the proposal before authorising execution. For a live case, use authorised and sanitised exports from restricted storage, and confirm the audit window and which files will be read.

The authenticated discovery check initialised the endpoint and listed its tool on 7 December 2026. It made no Actor call. [Product support](https://apify.com/apifmcpfactory/shoppable-video-margin-review/issues).
