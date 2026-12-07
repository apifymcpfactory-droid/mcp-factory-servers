# Google Sheets Keyed Reconciliation through MCP

Published by **HTF Agentic**.

Preview Google Sheets changes by SKU, verify approved writes, and export the review.

[Open the product on Apify](https://apify.com/apifmcpfactory/sheet-keyed-reconciliation) · [HTF product guide](https://howthtechnologyfactory.pro/products/sheet-keyed-reconciliation.html)

## Evaluate the workflow

[Inspect the four-cell supplier preview](https://howthtechnologyfactory.pro/insights/supplier-sheet-approval.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-sheet-recon-001&utm_content=github-sheet-approval-01#sheet-preview-example). The page shows the current and proposed values by SKU and links to the downloadable fictional CSV.

### Where the workbook approval fits

If a supplier sends stock or prices to a shared sheet, use the [Shopify handoff](https://howthtechnologyfactory.pro/insights/supplier-sheet-approval.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-sheet-recon-001&utm_content=github-sheets-shopify-handoff-01&htf_campaign=HTF-20261206-SHEET-RECON-001&htf_product=sheet-keyed-reconciliation&htf_post=github-sheets-shopify-handoff-01#before-shopify-import) or [WooCommerce handoff](https://howthtechnologyfactory.pro/insights/supplier-sheet-approval.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-sheet-recon-001&utm_content=github-sheets-woocommerce-handoff-01&htf_campaign=HTF-20261206-SHEET-RECON-001&htf_product=sheet-keyed-reconciliation&htf_post=github-sheets-woocommerce-handoff-01#before-woocommerce-sync) to see where to review the proposed cells by SKU. Record approval against the preview, verify the approved cells after a workbook write and use the store connector's own dry run before changing the store. A new edit to the target cells calls for a fresh preview.

For repeat supplier files, [estimate the monthly preview and apply charges](https://howthtechnologyfactory.pro/products/sheet-keyed-reconciliation.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-sheet-recon-001&utm_content=github-sheets-approval-pricing-01&htf_campaign=HTF-20261206-SHEET-RECON-001&htf_product=sheet-keyed-reconciliation&htf_post=github-sheets-approval-pricing-01#monthly-run-estimate) or [ask about the approval workflow](https://howthtechnologyfactory.pro/contact.html?htf_enquiry=sheet-keyed-reconciliation&htf_campaign=HTF-20261206-SHEET-RECON-001&htf_product=sheet-keyed-reconciliation&htf_post=github-sheets-approval-enquiry-01). An enquiry can start with the approximate number of rows, how often files arrive and who approves them. Leave workbook links and supplier data out of the first message.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/sheet-keyed-reconciliation
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-sheet-keyed-reconciliation": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/sheet-keyed-reconciliation"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-sheet-keyed-reconciliation": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/sheet-keyed-reconciliation",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## First useful result

1. Open the [live input reference](https://apify.com/apifmcpfactory/sheet-keyed-reconciliation/input-schema) and [Apify pricing](https://apify.com/apifmcpfactory/sheet-keyed-reconciliation/pricing). Check the rate for your account before authorising a run.
2. Connect and let your client discover the Actor's live tool schema. Prepare the fictional preview with `{"mode":"sample"}`. The sample needs no Google credentials and makes no workbook changes.
3. After a successful run, open `CHANGES.csv` in the same run's key-value store. For an API client, read `defaultKeyValueStoreId` from the [run metadata](https://docs.apify.com/api/v2/actor-run-get) and use it to [retrieve the saved record](https://docs.apify.com/api/v2/key-value-store-record-get).
4. Expect four proposed cell changes across one updated SKU and one new SKU. The sample leaves the default dataset empty. Use the saved CSV to verify the result before deciding whether to test with a workbook you control.

The discovery check reported these input field names: `mode`, `publishedCsvUrl`, `exportDataset`, `spreadsheetId`, `sheetId`, `keyColumn`, `rows`, `columns`, `records`, `datasetId`, `approval`, `googleAccessToken`, `googleServiceAccount`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting through this configuration does not include free Actor usage. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-12-06T11:12:01.933Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Product documentation and pricing](https://apify.com/apifmcpfactory/sheet-keyed-reconciliation)
- [HTF guide](https://howthtechnologyfactory.pro/products/sheet-keyed-reconciliation.html)
- [Product support](https://apify.com/apifmcpfactory/sheet-keyed-reconciliation/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
