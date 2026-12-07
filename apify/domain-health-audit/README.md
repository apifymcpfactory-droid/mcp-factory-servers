# Domain Health Audit: DNS, WHOIS, SSL, SPF, DKIM & DMARC through MCP

Published by **HTF Agentic**.

Review domains for DNS, registration, certificate, HTTP and email-authentication issues, then inspect the reported findings and suggested fixes.

[Check portfolio pricing on Apify](https://apify.com/apifmcpfactory/domain-health-audit/pricing) · [HTF product guide](https://howthtechnologyfactory.pro/products/domain-health-audit.html)

## Evaluate a portfolio handoff

Start with the [fictional 12-site migration handoff](https://howthtechnologyfactory.pro/insights/website-migration-batch-signoff.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-domain-msp-001&utm_content=github-domain-batch-signoff-01&htf_campaign=HTF-20261206-DOMAIN-MSP-001&htf_product=domain-health-audit&htf_post=github-domain-batch-signoff-01#count-sites). It shows how to report nine sites ready, one unexpected mail-policy value and two lookups to recheck. The example and worksheet can be read before connecting Apify.

Use the [portfolio event-charge calculator](https://howthtechnologyfactory.pro/products/domain-health-audit.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-domain-msp-001&utm_content=github-domain-portfolio-calc-01&htf_campaign=HTF-20261206-DOMAIN-MSP-001&htf_post=github-domain-portfolio-calc-01#portfolio-budget) to price your expected audits, reports, optional deep DKIM scans and billable start events. For example, four weekly batches of 250 domains with one report and one billable start per batch model USD 8.20020 on Starter before plan fees, credits and taxes. Confirm the current tariff and your own allowance before starting a run.

For a live evaluation, use public domains that you are authorised to check. Compare the observed website destination, certificate and published mail records with the agreed migration plan. Keep unresolved observations open for review. The handoff verifies those observations against the plan. Mail delivery requires its own test.

Before a live batch, [check the tier and billable events](https://howthtechnologyfactory.pro/products/domain-health-audit.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261206-domain-msp-001&utm_content=github-domain-handoff-pricing-01&htf_campaign=HTF-20261206-DOMAIN-MSP-001&htf_product=domain-health-audit&htf_post=github-domain-handoff-pricing-01#apify-pricing). If you run migrations for multiple clients, [ask about a repeatable sign-off report](https://howthtechnologyfactory.pro/contact.html?htf_enquiry=domain-health-audit&htf_product=domain-health-audit&htf_campaign=HTF-20261206-DOMAIN-MSP-001&htf_post=github-domain-handoff-enquiry-01). Share an approximate domain count, frequency and the checks you still need to evidence.

Use the Apify workflow for bulk runs. If you evaluate the [separate MCPize edition](https://mcpize.com/mcp/domain-health-audit-mcp), check its own limits and billing.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/domain-health-audit
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-domain-health-audit": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/domain-health-audit"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-domain-health-audit": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/domain-health-audit",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## First useful result

1. Read the [Apify input schema](https://apify.com/apifmcpfactory/domain-health-audit/input-schema) and check the current prices before preparing a run.
2. Connect and let your client discover the selected Actor's live tool schema.
3. Supply inputs appropriate to the task described above. Ask the client to show the proposed inputs and explain any billable action before execution.
4. Inspect the returned result and the run in your Apify account. Follow the product documentation for its output format and interpretation.

A useful starting request is: “Inspect the schema for Domain Health Audit: DNS, WHOIS, SSL, SPF, DKIM & DMARC, explain the required inputs, and help me prepare one bounded run. Show the inputs for my review before running it.”

The discovery check reported these input field names: `domains`, `auditPreset`, `checkDns`, `checkMx`, `checkSpf`, `checkDmarc`, `checkDkim`, `checkWhois`, `checkSsl`, `checkHttp`, `checkMtaSts`, `checkTlsRpt`, `checkDnssec`, `checkDane`, `checkFcrdns`, `checkBimi`, `checkSubdomains`, `dkimSelectors`, `deepDkimScan`, `generateReport`, `reportFormat`, `reportCompanyName`, `reportLogoUrl`, `reportAccentColor`, `reportFooterText`, `onlyReportChanges`, `alertThreshold`, `webhookUrl`, `acknowledgedFindings`, `timeoutPerDomainSecs`, `maxConcurrency`, `cacheTtlSecs`, `useAuthoritativeResolvers`, `enableCtEnrichment`, `waitSecs`. Query the live schema for types, required values and current limits.

## Costs and data

Connecting through this configuration does not include free Actor usage. Actor charges and relevant platform usage are billed to the Apify account you authorize, according to its current pricing and account terms. Review those charges before running a tool; do not assume a directory's free listing means the product is free.

Requests and inputs go to Apify and are processed by the selected Actor. This is a hosted connection, not local-only processing. Use inputs you are entitled to process and review the product's stated data-handling limits.

## Verification and recovery

Authenticated MCP initialization and tool discovery passed on 2026-11-30T13:07:07.501Z. The Actor tool was present in the returned tool catalogue. This distribution check did not invoke the Actor, validate paid execution, or certify output accuracy. It is not a test of every MCP client.

If connection fails, confirm the exact URL, reconnect OAuth or check your local token, then refresh tool discovery. If execution fails, inspect the Apify run's error and product limits before retrying; a new run may incur another charge. Never send your token to support.

## Documentation and support

- [Apify product documentation](https://apify.com/apifmcpfactory/domain-health-audit)
- [HTF guide](https://howthtechnologyfactory.pro/products/domain-health-audit.html)
- [Product support](https://apify.com/apifmcpfactory/domain-health-audit/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
