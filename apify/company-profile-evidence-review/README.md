# The Ultimate Sales Signals App | Find software bids through MCP

Selling software to public buyers? Give your team at least a week to respond. Start with the closing date, open the original notice and check which organisation is buying before you add a task to your CRM.

[Open the seven-day search on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/software-rfps-with-seven-days-to-bid?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=mcp-first-run) · [Product and pricing](https://apify.com/apifmcpfactory/company-profile-evidence-review) · [Choose another market](https://howthtechnologyfactory.pro/products/company-profile-evidence-review.html#ready-searches)

## Ask about one opportunity before you spend

A team that only submits online has a good reason to skip a software bid with 22 days left. The buyer requires physical delivery. [Check that example and a UK web brief](agent-brief/), or [ask our AI sales assistant on Toku](https://www.toku.agency/agents/the-ultimate-sales-signals-app) about one public search. Share a country, a service and one reason you would decline a job. Leave out client details and credentials.

## Check which bids belong together

Two Canadian office furniture notices share a buyer, a title and a closing date. They have separate delivery destinations and different solicitation numbers. [Test a CRM import with four real notices](furniture-crm/) before merging any opportunities.

## Check a funding signal before assigning an account

Two filings say $200,000. Only one reports that much sold. [Try the four-row SEC Form D exercise](form-d-crm/) and see which two companies meet the example sales research threshold.

## Try the filter for free

On 20 December 2026, Howth Technology Factory found 25 software notices with at least seven days left to bid. Four listed a registry number. Requiring 14 days left 16 notices, none with a registry number. Those 16 notices still need a separate identity check.

Change the time limit, check the source records and try three fictional accounts. This exercise runs in your browser without an Apify account.

[English](https://howthtechnologyfactory.pro/insights/software-bids-crm-check.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=mcp-practice-en) · [Español](https://howthtechnologyfactory.pro/insights/licitaciones-software-crm.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=mcp-practice-es) · [Português do Brasil](https://howthtechnologyfactory.pro/insights/licitacoes-software-crm.html?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=mcp-practice-pt-br)

## Let your agent check the price first

An agent can [prepare one search](../../skills/the-ultimate-sales-signals-app/SKILL.md) without a login. Ask it to show the filters, the current report price and one capped request. The preview makes no purchase, sends no account list and starts no Actor run. A live search uses the buyer’s own authorised Apify connection.

For example, ask “Which software bids leave us two weeks to respond? Show me the price and the exact search first.” To see that preview locally, run this from the repository root with Python 3.9 or later.

```sh
python3 skills/the-ultimate-sales-signals-app/scripts/preview.py software-bids --days-left 14
```

[Browse ten ready searches](../../skills/the-ultimate-sales-signals-app/scripts/searches.json) · [Check the official MCP record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.apifymcpfactory-droid%2Fcompany-profile-evidence-review/versions/latest) · [Watch the three examples](https://www.youtube.com/playlist?list=PLUptNjZq48Jc)

## Find current notices

Ask your MCP client to prepare a search before approving a run.

> Find public notices with software terms in the title. Look back 90 days and leave at least seven days to respond. Show me the filters and cost before you run anything. After approval, return up to 25 notices with the organisation, deadline and source link. Flag any uncertain buyer identity. Keep the results out of my CRM and email.

The [Apify example](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/software-rfps-with-seven-days-to-bid) uses these Actor inputs.

```json
{
  "mode": "signals",
  "days": 90,
  "focus": "requests",
  "products": [
    "software"
  ],
  "minLeadDays": 7,
  "relevance": "title",
  "limit": 25
}
```

Change `minLeadDays` to `14` if you need two weeks. Current results depend on the date and available records. A notice can cover hardware and software together. Check the exact lot, closing time, amendments and eligibility in the original document.

## Connect

Use this Streamable HTTP endpoint with your own Apify account.

```text
https://mcp.apify.com?tools=apifmcpfactory/company-profile-evidence-review
```

Use an MCP client that supports remote Streamable HTTP. Add the URL in the client's remote-server settings and sign in to your own Apify account through OAuth when prompted. Use the first configuration if your client accepts `mcpServers` and OAuth.

```json
{
  "mcpServers": {
    "htf-company-profile-evidence-review": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/company-profile-evidence-review"
    }
  }
}
```

If your client supports custom headers, an Apify API token can be used instead. Replace the placeholder locally and keep the token out of shared files, source control, screenshots and chat.

```json
{
  "mcpServers": {
    "htf-company-profile-evidence-review": {
      "url": "https://mcp.apify.com?tools=apifmcpfactory/company-profile-evidence-review",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Choose `apifmcpfactory--company-profile-evidence-review` from the tool list. The technical identifier stays the same for existing connections. Use the live schema to check the available filters before each run.

## Check the buyer before updating a CRM

[Check three UK buyers with missing company numbers](buyer-check/) · [Get the evidence and practice cases as JSON](buyer-check/cases.json). Each official record identifies the buyer in the UK procurement system. The examples show when to hold a CRM match.

[Which of four GPU results would you send to a server supplier?](gpu-bids/) Check the source documents for a server, a high-performance computer, desktops and an office furniture contract. [Reuse the search input](gpu-bids/input.json).

[Which fleet tender lists 100 packs of 20 litres?](fleet-bids/) Check seven notices, separate packaged supply from fuel cards, then reuse the search. [Exemplo em português](fleet-bids/brasil.md).

1. Open the source link and confirm who is buying. A named organisation can also be a supplier.
2. In the Apify run, open **Output**. Leave the account input blank if you want to compare accounts locally. Download `CRM-MATCH.html` and open the saved copy on your computer.
3. Review the country, registry number and exclusions. Keep uncertain matches on hold. Use `CRM.csv` for account review and `CAMPAIGN-REVIEW.csv` for marketing review. A published notice gives you a research lead. Check permission separately before contacting anyone.

Odoo CRM and Odoo Email Marketing passed save and read-back checks in an isolated Odoo 19 installation. Our adapters for HubSpot, Salesforce, Microsoft Dynamics 365 Sales, Zoho CRM, Pipedrive, Brevo, ActiveCampaign, Mailchimp and Klaviyo used simulated responses. Test permissions and mappings in your sandbox and turn off any workflow that sends a message on update.

[Watch the account check in Odoo](https://howthtechnologyfactory.pro/assets/company-profile-evidence-review/signals-v2/connect.mp4?v=14a) · [See the supported systems and limits](https://howthtechnologyfactory.pro/products/company-profile-evidence-review.html#connect)

## What a run costs

- A report with 1 to 25 new or changed signals costs **US$0.01**. Watch and hold records count. Apify platform charges may apply.
- Save the array in `HISTORY.json` and supply it as `previous` on your next search. An empty search or one with no changes against that history has no report fee.
- A separate Wikidata company check costs **US$0.002** per matched report.
- Apify Free accounts can receive three reports per UTC calendar month across both workflows. Paid plans have no monthly report cap from this Actor.

Apify processes the inputs you submit. Keep credentials and private account lists out of prompts and shared files.

## Connection checks and recovery

On 21 December 2026 we confirmed that Apify required authentication and that the signed-in MCP tool list included this Actor and the seven input fields above. That check only read the tool catalogue. The 25-notice example came from a separate Apify run on 20 December.

If the tool is missing, check the full endpoint, sign in again and refresh your client's tool list. If a run fails, read its status in Apify before retrying. Another run can incur a charge. Keep tokens out of support requests.

## Documentation and support

Published by **Howth Technology Factory** under the HTF Agentic studio mark.

- [Product documentation and pricing](https://apify.com/apifmcpfactory/company-profile-evidence-review)
- [HTF guide](https://howthtechnologyfactory.pro/products/company-profile-evidence-review.html)
- [Product support](https://apify.com/apifmcpfactory/company-profile-evidence-review/issues)
- [Apify MCP connection documentation](https://docs.apify.com/mcp)
- [Other HTF Agentic Actor connections](../README.md)

These files document the connection. Apify hosts the Actor and MCP service.
