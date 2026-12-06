# Employer Job Change Monitor through MCP

Published by **HTF Agentic**.

See which jobs from public Lever employer boards entered your saved search, changed, or need a source check.

[Open the product on Apify](https://apify.com/apifmcpfactory/employer-job-change-monitor) · [HTF product guide](https://howthtechnologyfactory.pro/products/employer-job-change-monitor.html)

## Evaluate the workflow

[See the saved Lever comparison](https://howthtechnologyfactory.pro/insights/?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-lever-compare-001&utm_content=github-lever-compare-01#hiring). The guide explains how to interpret a changed or missing role and points to a dated two-board report.

## Try a fixed two-board review

Choose two published Lever boards your team is entitled to monitor. Enter each board as `global:site` or `eu:site`. Keep the same board list and keyword, location and workplace filters for every comparison.

1. Run once without `previousStoreId` to establish a baseline.
2. On the next review day, select the baseline run's key-value store as `previousStoreId`. Your Apify account needs read access to that store.
3. Review changed fields and check source postings for missing roles before changing your own list. Compare this with the manual check your team does today.

The saved two-board example shows 117 postings unchanged on the repeat check. A zero-change result is useful when it tells the reviewer that a fresh comparison was completed. Four completed reports would incur **$0.48 in report charges at the published base rate**. Each report must contain postings from at least one readable board. Check your account's rate and applicable platform charges before running.

[Open the prefilled two-board baseline on Apify](https://apify.com/apifmcpfactory/employer-job-change-monitor/examples/save-two-lever-boards-as-a-job-baseline) · [View current Apify pricing](https://apify.com/apifmcpfactory/employer-job-change-monitor#pricing)

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/employer-job-change-monitor
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-employer-job-change-monitor": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/employer-job-change-monitor"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-employer-job-change-monitor": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/employer-job-change-monitor",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## First useful result

1. Open the Apify product page above and check its current inputs, limits and pricing.
2. Connect and let your client discover the selected Actor's live tool schema.
3. Supply inputs appropriate to the task described above. Ask the client to show the proposed inputs and explain any billable action before execution.
4. Inspect the returned result and the run in your Apify account. Follow the product documentation for its output format and interpretation.

A useful starting request is: “Inspect the schema for Employer Job Change Monitor, explain the required inputs, and help me prepare one bounded run. Show the inputs for my review before running it.”

The discovery check reported these input field names: `boards`, `keyword`, `location`, `workplace`, `previousStoreId`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting does not start an Actor run. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-11-30T13:07:21.362Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Product documentation and pricing](https://apify.com/apifmcpfactory/employer-job-change-monitor)
- [HTF guide](https://howthtechnologyfactory.pro/products/employer-job-change-monitor.html)
- [Product support](https://apify.com/apifmcpfactory/employer-job-change-monitor/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
