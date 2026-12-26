# The Ultimate Sales Signals App | Review sales signals in n8n before a CRM import

When the same buyer appears twice, a second lead may be the wrong result. The buyer might have moved a deadline or published a different request. This manual workflow reads one completed Apify dataset and puts each row in one of three queues. It sends no messages and writes nothing to your CRM.

[Download the n8n workflow](https://raw.githubusercontent.com/apifymcpfactory-droid/mcp-factory-servers/main/apify/company-profile-evidence-review/n8n-crm-review/review.n8n.json) · [Try the prefilled software search](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/software-rfps-with-seven-days-to-bid?utm_source=github&utm_medium=workflow&utm_campaign=htf-20261226-signals-72&utm_content=n8n-review)

## First run

1. Open the prefilled search in your own Apify account. It looks for software notices with at least seven days left to respond. Check the [price and limits](https://apify.com/apifmcpfactory/company-profile-evidence-review/pricing) before running. A report costs $0.01 for up to 25 new or changed signals. Free accounts are limited to three reports per UTC month across both workflows.
2. Check the source coverage and result count in the completed run. Start with between 1 and 25 records. If the run is empty, check the filters and coverage before continuing.
3. Import `review.n8n.json` into n8n. In **Read Apify dataset**, replace `REPLACE_WITH_DATASET_ID` with that run's `defaultDatasetId`. Keep the destination on `https://api.apify.com`.
4. In n8n's credential manager, choose Header Auth. Use the header name `Authorization` and the value `Bearer YOUR_APIFY_TOKEN` with your own token in place of the placeholder. Keep credentials and dataset IDs private.
5. Execute manually. The counts in the three final nodes should add up to the dataset size. If they differ, stop and investigate before importing anything.

## Make one decision

- **Hold or check format** keeps suppressed records, stop signals and unexpected values out of the other queues. An absent row never clears a hold.
- **Resolve account manually** is where unmatched or conflicting identities go. When the search has no account list, seeing every usable row here is expected. Check who is buying before creating any CRM entry.
- **Verify existing account** gives a reviewer the proposed match to check against the dated source. A match does not establish consent or buyer intent.

For a second search, keep the first run's `HISTORY.json` and supply it under **Signals already seen**. Use the new run's dataset ID in n8n. A changed deadline can then become a task for the person who owns the existing opportunity. The workflow never closes an opportunity automatically.

## What we verified

Howth Technology Factory imported the workflow on n8n 2.49.9. We ran a copy against a local HTTP response with 21 rows produced by the search engine. One row went on hold, 19 needed manual resolution and one needed an existing account check. The routing preserved every field and all 21 rows. The test did not use a hosted Apify credential or a customer's CRM.

[See the separate two-export test with Python](https://dev.to/howthtechnologyfactory/two-exports-50-rows-34-notices-which-ones-belong-in-the-crm-jce) · [Other markets and setup help](https://howthtechnologyfactory.pro/products/company-profile-evidence-review.html)

