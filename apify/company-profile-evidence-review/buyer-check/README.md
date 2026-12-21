# The Ultimate Sales Signals App | Match a public buyer to a CRM account

**Would you discard a tender if the company number was blank?** Try three UK notices. Every company-number field was blank in our sample, yet all three buyers had a public procurement identifier in the government record.

[Get the three cases as JSON](cases.json) · [Change the deadline filter](https://howthtechnologyfactory.pro/insights/software-bids-crm-check.html#practice) · [Open the search on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/software-rfps-with-seven-days-to-bid)

## Test a CSV import in three rows

[Download the public buyer CSV](uk-buyers.csv) and open it in a test import. The three buyers are real. We added the procurement identifiers from the original records after the search. This is a practice file, separate from the app export.

A safe import keeps all three rows, leaves all three company numbers blank and preserves each procurement ID with its `GB-PPON` scheme. Flag a missing company number if your system needs one. A procurement ID belongs in its own field. If your CRM has no such field, hold the row for review. Keep this test outside live customer lists.

## Start with the deadline

On 20 December 2026 we ran a software search using a 90-day lookback and a minimum of seven days to respond. The studio run returned 25 notices in 10.8 seconds. That is one observed run, and response times vary. We then asked a different question. Which of those 25 would leave a supplier at least two weeks?

Sixteen did. All 16 had a blank company-number field. On 21 December we manually followed the source links for **all three UK notices** in those 16. The following identifiers come from that extra check. The sample covered different markets and gives no match rate for a new search.

## Check the buyer behind each notice

### 1. Dudley Metropolitan Borough Council

[Notice 115343-2026](https://www.find-tender.service.gov.uk/Notice/115343-2026) covers garden waste permits, printing, postage and software. A software match alone tells you very little about whether a supplier can deliver the whole contract.

[Government record](https://www.find-tender.service.gov.uk/api/1.0/ocdsRecordPackages/ocds-h6vhtk-07cbad) · `GB-PPON-PWYJ-3537-GLBW` · 16 days left in the sample.

**Practice case** — Your one CRM candidate matches the name and country but has no buyer ID. Keep the opportunity for review. Check an official record for that account before connecting it to the notice.

### 2. Guy's and St Thomas' NHS Foundation Trust

[Notice 112806-2026](https://www.find-tender.service.gov.uk/Notice/112806-2026) concerns track and trace software for sterile services.

[Government record](https://www.find-tender.service.gov.uk/api/1.0/ocdsRecordPackages/ocds-h6vhtk-07c633) · `GB-PPON-PDZC-6438-DGPX` · 17 days left in the sample.

**Practice case** — The same string appears in a different type of identifier field. Hold the match. The identifier scheme is part of the evidence. Never put a procurement number in a Companies House field.

### 3. Milton Keynes City Council

[Notice 110730-2026](https://www.find-tender.service.gov.uk/Notice/110730-2026) concerns education software.

[Government record](https://www.find-tender.service.gov.uk/api/1.0/ocdsRecordPackages/ocds-h6vhtk-0694ca) · `GB-PPON-PLDZ-6131-PWZH` · 19 days left in the sample.

**Practice case** — One account has the same legal name, country, identifier scheme and number. Its owner has opted out of outreach. The exclusion still applies. Send nothing.

## How to verify a record

1. Open a government record linked above. Look for `records[0].compiledRelease.buyer`.
2. Find the entry in `parties` with that buyer ID and the role `buyer`. Read `identifier.scheme` and `identifier.id` together. The [Cabinet Office guide](https://www.gov.uk/government/publications/procurement-act-2023-short-guides/contracting-authorities-an-overview-of-the-central-digital-platform-the-enhanced-find-a-tender-service-html) explains the public procurement organisation number.
3. Compare the legal name, country and identifier with one existing account using that same scheme. Check the original notice and all amendments. A conflicting, ambiguous or incomplete match needs review.
4. Keep account identity, permission to write and permission to contact separate. These three CRM situations are fictional. The notices and procurement identifiers are public.

## Get fresh opportunities

[Start with the seven-day software search](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/software-rfps-with-seven-days-to-bid) or [preview the filters and price for free](../../../skills/the-ultimate-sales-signals-app/). Use your own approved Apify budget for live data. The report fee is US$0.01 for up to 25 new or changed signals, including holds. No report fee applies to an empty result or an unchanged repeat compared with supplied history. [Check current pricing and platform charges](https://apify.com/apifmcpfactory/company-profile-evidence-review/pricing).

Source · UK Cabinet Office, Find a Tender. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Howth Technology Factory selected the records, calculated preparation time and wrote the practice cases.
