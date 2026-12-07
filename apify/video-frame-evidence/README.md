# Video Frame Evidence through MCP

Published by **HTF Agentic**.

Check frames at edit cues in a WebM clip and export a printable sheet with measured timestamps.

[See current Apify pricing](https://apify.com/apifmcpfactory/video-frame-evidence/pricing) · [HTF product guide](https://howthtechnologyfactory.pro/products/video-frame-evidence.html)

## See the result before connecting

[Open the saved WebM cue example](https://howthtechnologyfactory.pro/insights/?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-video-frame-001&utm_content=github-video-frame-cue-01#video-frame-cue-review) without signing in or running the Actor. At the 500 ms cue in the synthetic sample, the visible frame started at 250 ms and the next frame started at 750 ms.

Use the saved example to decide whether you need both displayed timestamps beside the cue and a source fingerprint in the same handoff. A buyer-funded test starts with one authorised WebM and one cue.

## Review one cue with your delivery team

1. Pick a question tied to one cue, such as whether the end card is visible at the agreed time. Record which cut and aspect ratio the reviewer is checking.
2. In the [completed studio walkthrough](https://howthtechnologyfactory.pro/products/video-frame-evidence.html?htf_campaign=HTF-20261206-VIDEO-FRAME-001&htf_product=video-frame-evidence&htf_post=github-video-frame-delivery-sample-01#sample-walkthrough), identify the requested cue, the displayed frame's start time and the following frame. Use the source fingerprint to distinguish two exports with similar names.
3. For an approved test, use one short, authorised WebM in a restricted Apify key-value store. Review the [current price per completed report](https://apify.com/apifmcpfactory/video-frame-evidence/pricing?htf_post=github-video-frame-delivery-pricing-01) and maximum charge before running. Save the contact sheet and timestamp manifest where your review team is authorised to access them.

If this is a recurring handoff, [share your approximate clip volume and review cadence](https://howthtechnologyfactory.pro/contact.html?htf_enquiry=video-frame-evidence&htf_campaign=HTF-20261206-VIDEO-FRAME-001&htf_product=video-frame-evidence&htf_post=github-video-frame-delivery-enquiry-01). Leave out footage, clip links, client names and unreleased project details.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/video-frame-evidence
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-video-frame-evidence": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/video-frame-evidence"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-video-frame-evidence": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/video-frame-evidence",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## First useful result

1. Check the Actor documentation for current inputs and limits, and open the pricing page above.
2. Connect and let your client discover the selected Actor's live tool schema.
3. Supply inputs appropriate to the task described above. Ask the client to show the proposed inputs and explain any billable action before execution.
4. Inspect the returned result and the run in your Apify account. Follow the product documentation for its output format and interpretation.

A useful starting request is: “Inspect the schema for Video Frame Evidence, explain the required inputs, and help me prepare one bounded run. Show the inputs for my review before running it.”

The discovery check reported these input field names: `mediaStore`, `mediaRecordKey`, `cues`, `processingPermission`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting through this configuration does not include free Actor usage. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-12-06T18:18:34.821Z. Select the tool `apifmcpfactory--video-frame-evidence` in your MCP client. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Actor documentation](https://apify.com/apifmcpfactory/video-frame-evidence)
- [HTF guide](https://howthtechnologyfactory.pro/products/video-frame-evidence.html)
- [Product support](https://apify.com/apifmcpfactory/video-frame-evidence/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
