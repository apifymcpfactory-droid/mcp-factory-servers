# PDF Toolkit: Merge, Split, Compress & Convert PDFs. through MCP

Published by **HTF Agentic**.

Prepare PDF workflows for merging, splitting, compression, conversion, rotation and watermarking. Check the product's current input and processing limits before submitting files.

[Open the product on Apify](https://apify.com/apifmcpfactory/pdf-toolkit) · [HTF product guide](https://howthtechnologyfactory.pro/products/pdf-toolkit.html)

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/pdf-toolkit
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-pdf-toolkit": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/pdf-toolkit"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-pdf-toolkit": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/pdf-toolkit",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## Evaluate one document task

Use the [fictional two-page catalogue](https://howthtechnologyfactory.pro/products/pdf-toolkit.html?utm_source=github&utm_medium=referral&utm_campaign=pdf-toolkit-001&utm_content=github-pdf-native-examples-01#pdf-workflow-guides) to review the input and decide what the recipient needs from the output.

- [Extract page 2](https://apify.com/apifmcpfactory/pdf-toolkit/examples/extract-a-page-from-a-catalogue-pdf) when a reviewer needs one page. Inspect the returned PDF before sharing it.
- [Compare a compression candidate](https://apify.com/apifmcpfactory/pdf-toolkit/examples/check-a-catalogue-pdf-after-compression) when download size matters. Check the dimensions, finish swatches and guide link before replacing a live file.

The example pages expose the proposed inputs. Review [Apify pricing](https://apify.com/apifmcpfactory/pdf-toolkit/pricing) and get approval before running either preset. If you connect through [MCPize](https://mcpize.com/mcp/pdf-toolkit-mcp), review that edition's inputs and terms separately.

## Keep public PDF approval separate from catalogue export

If your product information or catalogue system already generates files, keep its master in the digital asset library. Use a separate lightweight review copy for the public download. Record its source revision, brand and language. Just before publishing, check whether a newer master has arrived. If so, review a fresh candidate and leave the existing download live.

[Try the public download handoff with two actual sample files](https://howthtechnologyfactory.pro/insights/pdf-compression-delivery.html?utm_source=github&utm_medium=referral&utm_campaign=pdf-toolkit-001&utm_content=github-pdf-publishing-handoff-01&htf_campaign=PDF-TOOLKIT-001&htf_product=pdf-toolkit&htf_post=github-pdf-publishing-handoff-01#pdf-catalogue-publishing-handoff). The example uses a fictional catalogue and a locally generated candidate. It starts no hosted run.

## Rehearse the replacement decision in n8n

[Download the offline workflow](./pdf-compression-rehearsal.n8n.json) and use n8n's [Import from File](https://docs.n8n.io/workflows/export-import/) option. Execute it manually and inspect the eight rows returned by **Mock output checks**.

- The smaller-file case proposes the compressed candidate.
- Equal, larger or invalid results leave the original in place.
- The workflow uses fictional sizes and URLs. It sends no requests, processes no files and uses no credentials.

Verified on self-hosted n8n 2.49.9. The import and manual execution passed all eight fictional cases.

Use the [catalogue acceptance checks](https://howthtechnologyfactory.pro/insights/pdf-compression-delivery.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-pdf-n8n-001&utm_content=github-pdf-n8n-catalogue-01&htf_campaign=HTF-20261206-PDF-N8N-001&htf_product=pdf-toolkit&htf_post=github-pdf-n8n-catalogue-01#catalogue-preflight) to review page size, legibility and links before replacing a real file. An Apify run is a separate, billable evaluation. [Review the live rate](https://apify.com/apifmcpfactory/pdf-toolkit/pricing) or [ask about recurring public PDF batches](https://howthtechnologyfactory.pro/contact.html?htf_enquiry=pdf-toolkit&htf_campaign=HTF-20261206-PDF-N8N-001&htf_product=pdf-toolkit&htf_post=github-pdf-n8n-batch-enquiry-01).

## First useful result

1. Open the Apify product page above and check its current inputs, limits and pricing.
2. Connect and let your client discover the selected Actor's live tool schema.
3. Supply inputs appropriate to the task described above. Ask the client to show the proposed inputs and explain any billable action before execution.
4. Inspect the returned result and the run in your Apify account. Follow the product documentation for its output format and interpretation.

A useful starting request is: “Inspect the schema for PDF Toolkit: Merge, Split, Compress & Convert PDFs., explain the required inputs, and help me prepare one bounded run. Show the inputs for my review before running it.”

The discovery check reported these input field names: `action`, `files`, `options`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting through this configuration does not include free Actor usage. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

For a recurring catalogue workflow, [estimate the event charges for your expected results and starts](https://howthtechnologyfactory.pro/products/pdf-toolkit.html?utm_source=github&utm_medium=referral&utm_campaign=pdf-toolkit-001&utm_content=github-pdf-batch-cost-01&htf_campaign=PDF-TOOLKIT-001&htf_product=pdf-toolkit&htf_post=github-pdf-batch-cost-01#pdf-batch-cost). The calculator uses the Apify tariff and keeps the entered figures in your browser. [Read the fictional catalogue preflight as JSON](https://howthtechnologyfactory.pro/insights/pdf-catalogue-preflight.json) for the sample fingerprint, acceptance checks and exact native example inputs. Ask for buyer approval before executing a paid run.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-11-30T13:07:01.322Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Product documentation and pricing](https://apify.com/apifmcpfactory/pdf-toolkit)
- [HTF guide](https://howthtechnologyfactory.pro/products/pdf-toolkit.html)
- [Product support](https://apify.com/apifmcpfactory/pdf-toolkit/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
