# The Ultimate Tenders App | Check supplier quote deadlines in n8n

A dealer needs a freight quote for a 45-ton reach stacker. The buyer's deadline falls on a Wednesday. **Would asking for a price three days earlier leave enough time?**

In this example, the supplier in Honolulu would have to reply by **Saturday at 3 pm**. Move the request two days earlier and it lands at exactly the same instant as another bid closes.

[Download the manual n8n example](https://raw.githubusercontent.com/apifymcpfactory-droid/mcp-factory-servers/main/apify/eu-procurement-lead-review/n8n-supplier-quotes/supplier-quotes.n8n.json) · [Preview the result](./supplier-quote-plan.csv) · [Check the original notices and six local clocks](https://howthtechnologyfactory.pro/insights/world-bank-tender-deadlines.html?utm_source=github&utm_medium=workflow&utm_campaign=htf-20261220-tenders-01&utm_content=tonga-clocks#supplier-quotes)

## Find the clash

1. Save [supplier-quotes.n8n.json](./supplier-quotes.n8n.json) as a file. Choose **Import from File** in a new n8n workflow. Review the five connected nodes. The two notes explain the test.
2. Select **Execute workflow**. Download the CSV from **Download the quote plan**. Look for OP00487208. The draft time is 17 January 2027 at 01:00 UTC. In Tonga that is Sunday at 2 pm. In Honolulu it is Saturday, 16 January at 3 pm.
3. In **Choose notices and supplier clock**, change `hoursBeforeBid` from 72 to 120. Run it again. Look for OP00484764 in the reach stacker's **clashesWithBid**. Its draft quote now coincides with the weighbridge bid on 15 January at 01:00 UTC.
4. Agree a time with the supplier and fill in the last column yourself. Keep the buyer's date separate.

The two buffers and the Honolulu supplier are examples. The three procurement notices are real. This manual example uses n8n's built-in nodes. It needs no credentials and makes no external requests. It sends nothing, books nothing and incurs no Apify fee. Your own n8n hosting costs may apply.

## Use your own project

Already have the notices? Work from the latest buyer documents. In **Choose notices and supplier clock**, edit the **bids** array. Keep a single row per public World Bank notice ID. Set a short item name beginning with a letter or digit and use the **confirmed receipt deadline** converted to UTC. Use the exact format shown. Set the supplier zone to an IANA time zone such as `Australia/Sydney` or `Asia/Shanghai`. Keep rows for one supplier zone together. Use plain values. Review source data yourself before opening the CSV.

Need to look for more contracts? Howth Technology Factory publishes [The Ultimate Tenders App on Apify](https://apify.com/apifmcpfactory/eu-procurement-lead-review?utm_source=github&utm_medium=workflow&utm_campaign=htf-20261220-tenders-01&utm_content=quotes). [Preview a World Bank search](https://apify.com/apifmcpfactory/eu-procurement-lead-review/examples/world-bank-procurement-notices?utm_source=github&utm_medium=workflow&utm_campaign=htf-20261220-tenders-01&utm_content=quotes-example) and replace its JSON with [the input for project P508537](https://howthtechnologyfactory.pro/assets/tenders/tonga-port-input.json) or use your own project code.

Check the price and results window before running. A saved expanded report with results costs US$0.02, including partial or repeated searches. An empty search has no report fee. Separate Apify costs may apply. The live search can return different records as notices change. Check each notice and amendment before copying a deadline.

## Read the flags

- **workingHours** calls out a weekend in the supplier’s zone. Check shifts and holidays yourself, including on weekdays.
- **clashesWithBid** gives the notice ID of any bid in this batch that closes at exactly the draft quote time. It does not check the rest of your calendar.
- **HOLD** means the example could not confirm a distinct ID, date, supplier zone or buffer. Resolve repeated IDs, including amendments and separate lots, before calculating times. Use a whole number of hours between 1 and 8,760.

The example uses elapsed hours. It cannot verify current eligibility or agree a deadline with your supplier.

Tested on n8n 2.50.20 with both settings. The CSV preview shows the 72-hour test.

## Sources

Adapted from [World Bank Procurement Notices](https://datacatalog.worldbank.org/search/dataset/0037795/world-bank-procurement-notices) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Weighbridge](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00484764), [reach stacker](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00487208) and [boat package](https://projects.worldbank.org/en/projects-operations/procurement-detail/OP00485488). Howth Technology Factory shortened item names, converted dates and added scenarios. Dated 27 December 2026.

[See the app and support options](https://howthtechnologyfactory.pro/products/eu-procurement-lead-review.html) · [Connect an AI agent](../README.md)
