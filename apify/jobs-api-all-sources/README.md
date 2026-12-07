# Jobs API — All Sources through MCP

Published by **HTF Agentic**.

Collect structured job listings from supported careers platforms for hiring research, with the product's change-detection and report options.

[Open the product on Apify](https://apify.com/apifmcpfactory/jobs-api-all-sources) · [HTF product guide](https://howthtechnologyfactory.pro/products/jobs-api-all-sources.html)

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/jobs-api-all-sources
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-jobs-api-all-sources": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/jobs-api-all-sources"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-jobs-api-all-sources": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/jobs-api-all-sources",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## Evaluate a mixed-source feed

For one employer, start with the source documentation for [Greenhouse](https://docs.greenhouse.io/job-board.html#list-jobs), [Lever](https://github.com/lever/postings-api) or [Ashby](https://developers.ashbyhq.com/docs/public-job-posting-api). Compare how the source identifies a posting and distinguishes the listing link from the application link.

For a recurring report across supported platforms, open the [mixed-board walkthrough](https://howthtechnologyfactory.pro/products/jobs-api-all-sources.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261207-multi-ats-feed-001&utm_content=github-multi-ats-feed-evaluation-01&htf_campaign=HTF-20261207-MULTI-ATS-FEED-001&htf_post=github-multi-ats-feed-evaluation-01#evaluate-mixed-job-boards) and inspect the dated output first. Decide which fields your downstream report requires and test them on a small set of approved employer boards. Retain the source and employer board with the posting ID or link so a repeated pull can be compared consistently.

The [Apify example](https://apify.com/apifmcpfactory/jobs-api-all-sources/examples/sample-a-mixed-set-of-employer-job-boards) caps the returned records per input. A posting missing from a capped or failed pull still needs verification before you treat it as closed. Check [current pricing](https://apify.com/apifmcpfactory/jobs-api-all-sources/pricing) and your account allowance before running the example.

## First useful result

1. Open the Apify product page above and check its current inputs, limits and pricing.
2. Connect and let your client discover the selected Actor's live tool schema.
3. Supply inputs appropriate to the task described above. Ask the client to show the proposed inputs and explain any billable action before execution.
4. Inspect the returned result and the run in your Apify account. Follow the product documentation for its output format and interpretation.

A useful starting request is: “Inspect the schema for Jobs API — All Sources, explain the required inputs, and help me prepare one bounded run. Show the inputs for my review before running it.”

The discovery check reported these input field names: `companies`, `dataPreset`, `includeDescription`, `onlyNewSinceLastRun`, `titleIncludes`, `titleExcludes`, `locationIncludes`, `departmentIncludes`, `employmentTypes`, `remoteOnly`, `postedWithinDays`, `maxJobsPerCompany`, `sortBy`, `generateReport`, `reportFormat`, `reportCompanyName`, `reportLogoUrl`, `reportAccentColor`, `reportFooterText`, `exportFormat`, `webhookUrl`, `userAgent`, `requestsPerSecond`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting through this configuration does not include free Actor usage. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-11-30T13:07:07.547Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Product documentation and pricing](https://apify.com/apifmcpfactory/jobs-api-all-sources)
- [HTF guide](https://howthtechnologyfactory.pro/products/jobs-api-all-sources.html)
- [Product support](https://apify.com/apifmcpfactory/jobs-api-all-sources/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
