# The Ultimate Tenders App | Tender Search & Bid Prep

Published by **Howth Technology Factory**. The original EU Procurement Lead Review connection and Actor ID still work.

Two tenders close on the same day. One supplier needs paperwork in December. Which supplier gets the reminder?

- [Try the three cases](https://howthtechnologyfactory.pro/insights/uk-tender-deadline-quiz.html?utm_source=github&utm_medium=referral&utm_campaign=uta-agents&utm_content=deadline-cases) or [read the cases and six example inputs as JSON](https://howthtechnologyfactory.pro/assets/tenders/agent-examples.json).
- [Use the free tender deadline skill](../../skills/check-tender-deadlines/SKILL.md) with an agent. Check the original notice first, then compare the affected field with the latest amendment.
- [Open The Ultimate Tenders App on Apify](https://apify.com/apifmcpfactory/eu-procurement-lead-review) · [Check costs and coverage](https://howthtechnologyfactory.pro/products/eu-procurement-lead-review.html?utm_source=github&utm_medium=referral&utm_campaign=uta-agents&utm_content=mcp-guide#agent-check)
- [Try the manual n8n quote planner](./n8n-supplier-quotes/). Find the weekend deadline and the bid that clashes when you ask two days earlier. No API key or purchase needed.

## Connect

This product runs on Apify. Its MCP connection uses Apify's hosted Streamable HTTP service with this Actor selected:

```text
https://mcp.apify.com?tools=apifmcpfactory/eu-procurement-lead-review
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. The JSON below is for clients using an `mcpServers` configuration; other clients may use different settings.

```json
{
  "mcpServers": {
    "htf-eu-procurement-lead-review": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/eu-procurement-lead-review"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-eu-procurement-lead-review": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/eu-procurement-lead-review",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

## Test a decision before spending

Ask your agent to explain why the same date produces two different actions. Give it the UK notices for [Dundee](https://www.find-tender.service.gov.uk/Notice/112078-2026) and [ESPO](https://www.find-tender.service.gov.uk/Notice/119758-2026) and request the buyer, lot, bid deadline, earlier action and link for each line.

The 21 December 2026 check found that Dundee extended bidding to noon GMT on 29 January 2027. ESPO's bid deadline was also noon on 29 January. The earlier recommendation to return confidentiality paperwork before 16:00 GMT on 23 December applies to ESPO. Read any later changes before relying on these dates.

## Check your own UK procedures

[Preview the UK search](https://apify.com/apifmcpfactory/eu-procurement-lead-review/examples/uk-tender-deadline-changes) or supply this input to the Apify MCP tool `apifmcpfactory--eu-procurement-lead-review`. Replace the two public procedure IDs with up to ten of your own.

```json
{"view":"opportunities","sources":"uk","watch":"ocds-h6vhtk-0682a3,ocds-h6vhtk-065882","maxNotices":10}
```

## Cost and approval

A saved expanded briefing with 1 to 250 results costs US$0.02. A saved Classic TED report with 1 to 50 results costs US$0.005. Repeat and partial reports with results count. An empty search has no report fee. Separate service or plan costs may apply.

Show the proposed inputs, cost and current terms to the buyer before any paid run. The buyer's account pays for use. [Apify also offers prepaid access](https://docs.apify.com/agents/payments) with a US$1 minimum funding amount. Confirm the buyer's budget and token expiry. Never place a payment credential or account token in a message.

Use public notice IDs and non-confidential search terms. The Actor processes inputs on Apify. Review any coverage gaps and retain the buyer's notice and amendment links with your decision.

## Verification and recovery

We confirmed the tool name and input schema through Apify MCP on 21 December 2026. We checked all six example inputs against that schema. This discovery check did not start a paid run.

If the connection fails, check the selected Actor URL and OAuth credentials. If a run stalls, check its ID and dataset before retrying. Another run may create a second charge. Keep credentials out of support requests.

## Documentation and support

- [Product documentation and pricing](https://apify.com/apifmcpfactory/eu-procurement-lead-review)
- [HTF guide](https://howthtechnologyfactory.pro/products/eu-procurement-lead-review.html)
- [Product support](https://apify.com/apifmcpfactory/eu-procurement-lead-review/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other Howth Technology Factory Actor connections](../README.md)

These files document the hosted product and its connection configuration. They are not the product's implementation source or a separately hosted MCP server.
