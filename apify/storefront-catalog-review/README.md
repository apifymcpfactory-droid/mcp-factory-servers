# Storefront Catalog Review through MCP

Published by **HTF Agentic**.

Review public Shopify and WooCommerce prices and availability with source and currency.

[Open the product on Apify](https://apify.com/apifmcpfactory/storefront-catalog-review) · [HTF product guide](https://howthtechnologyfactory.pro/products/storefront-catalog-review.html)

## Evaluate the workflow

[See the post-promotion checklist and saved demos](https://howthtechnologyfactory.pro/insights/storefront-promotion-check.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-storefront-drift-001&utm_content=github-storefront-promotion-01#agent-preview). Use the separate Shopify and WooCommerce examples to check whether the report covers the price, currency and availability fields your team needs.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/storefront-catalog-review
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-storefront-catalog-review": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/storefront-catalog-review"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-storefront-catalog-review": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/storefront-catalog-review",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## Start with the fictional Shopify catalogue

You can read the saved reports above without starting a run. If you choose to run the fictional preview in your own Apify account, the public schema accepts this input:

```json
{
  "stores": [{ "platform": "shopify", "origin": "https://mock.shop" }],
  "perStoreLimit": 10,
  "authorizedUse": false
}
```

The studio's retained hosted preview produced ten fictional product rows and a saved report. The preview carries no report fee. Use **Open the storefront review** in Apify to inspect the output.

For a live trial, confirm permission for both storefronts and include them in one review. Keep the exact variant, market and observation time beside each source product key. Use **Known matching products** only for products you have confirmed are equivalent. Check account pricing and approve a maximum charge before running.

## First useful result

1. Open the Apify product page above and check its current inputs, limits and pricing.
2. Connect and let your client discover the selected Actor's live tool schema.
3. Supply inputs appropriate to the task described above. Ask the client to show the proposed inputs and explain any billable action before execution.
4. Inspect the returned result and the run in your Apify account. Follow the product documentation for its output format and interpretation.

A useful starting request is: “Inspect the schema for Storefront Catalog Review, explain the required inputs, and help me prepare one bounded run. Show the inputs for my review before running it.”

The discovery check reported these input field names: `stores`, `perStoreLimit`, `authorizedUse`, `shopifyTokenStore`, `shopifyStorefrontAccessToken`, `matches`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting does not start an Actor run. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-12-06T11:11:59.907Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Product documentation](https://apify.com/apifmcpfactory/storefront-catalog-review)
- [Current Apify pricing](https://apify.com/apifmcpfactory/storefront-catalog-review/pricing)
- [HTF guide](https://howthtechnologyfactory.pro/products/storefront-catalog-review.html)
- [Product support](https://apify.com/apifmcpfactory/storefront-catalog-review/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
