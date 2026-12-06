# Career Board Feed through MCP

Published by **HTF Agentic**.

Combine named Greenhouse, Lever and Ashby boards into one feed with per-board coverage.

[Open the product on Apify](https://apify.com/apifmcpfactory/career-board-feed) · [HTF product guide](https://howthtechnologyfactory.pro/products/career-board-feed.html)

## Evaluate the workflow

[Replay a partial job-feed import](https://howthtechnologyfactory.pro/insights/?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-career-feed-001&utm_content=github-career-feed-replay-01#career-feed-replay). The fictional three-board example shows when to retain earlier records and how an incomplete import is handled. Run it in the browser or download the JSON and JavaScript.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/career-board-feed
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-career-board-feed": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/career-board-feed"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-career-board-feed": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/career-board-feed",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## First useful result

Start with the free replay above to see how the importer handles a missing role when the source board returned an incomplete result.

For a hosted evaluation, inspect the [live input reference](https://apify.com/apifmcpfactory/career-board-feed/input-schema) and [Apify pricing](https://apify.com/apifmcpfactory/career-board-feed/pricing) before approving a run. This example uses the three public boards in the product input and caps the result at 12 jobs per board.

```json
{
  "boards": ["greenhouse:cloudflare", "lever:palantir", "ashby:notion"],
  "perBoardLimit": 12
}
```

Open the dataset and source-coverage report from the same run. The job counts can change. If a board is capped or unavailable, keep its existing jobs and send the gap for review. Only reconcile removals from a source that completed under the same board and query scope.

The discovery check reported these input field names: `boards`, `perBoardLimit`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting through this configuration does not include free Actor usage. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-12-06T11:11:59.284Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Product documentation and pricing](https://apify.com/apifmcpfactory/career-board-feed)
- [HTF guide](https://howthtechnologyfactory.pro/products/career-board-feed.html)
- [Product support](https://apify.com/apifmcpfactory/career-board-feed/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
