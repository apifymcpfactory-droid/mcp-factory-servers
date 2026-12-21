# The Ultimate Sales Signals App | Office furniture leads for your CRM

**Would your CRM drop a Canadian opportunity?** Two notices say “Office Furniture”. The department and closing date match. The goods go to different cities, with different delivery dates and solicitation numbers. Keep both requests under one prospective account until you confirm the buyer.

[Try the four-row CSV](furniture.csv) · [Copy the search input](input.json) · [Find current leads on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=furniture-crm)

![The Canadian environment department requested delivery in Montréal by 1 March 2027 and in Gatineau by 4 March. The solicitation numbers differ.](two-bids.png)

[Download the comparison graphic for editorial use](two-bids.png) · 2100 × 1350 pixels at 300 dpi. Please credit Howth Technology Factory and retain the CanadaBuys source line.

## Test your import before it reaches sales

Use a spreadsheet or an isolated CRM test area with messaging switched off. Reimport the file and count the records again.

1. Match each notice on `source` and `reference`. You should still have **four** notices.
2. Try grouping on buyer, title and closing date. You get **three** groups, so keeping just one row per group would drop one of the two Canadian requests.
3. Keep all four company numbers blank. A solicitation number identifies an opportunity. It cannot verify the account.
4. Leave the buyer records for review. Check supplier eligibility and any briefing or amendment before opening an opportunity.

## What the original documents add

### Canada · two deliveries

The [CanadaBuys open file](https://open.canada.ca/data/en/dataset/6abd20d4-7a1c-4b38-baa2-9525d0bb2fd2/resource/5870de7c-86fe-4d05-8d73-cd412e12fdeb) listed both notices for **8 January 2027**. The first three numbered sections in each notice give the product categories, delivery and supplier requirements.

- **Montréal** · [cb-298-18300601](https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/cb-298-18300601), solicitation **5000097169**. Five product categories. Delivery by **1 March 2027**.
- **Gatineau** · [cb-723-51549803](https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/cb-723-51549803), solicitation **5000097861**. Two product categories. Delivery by **4 March 2027**.

Both identify the PSIB stream of supply arrangement E60PQ-140003/D. Check that the supplier qualifies before assigning either to sales. If a link requires sign-in, search the open file by reference while the notices are current.

### South Africa · a closing date can hide an earlier deadline

- **Mqanduli** · [SCMU4-26/27-0015](https://www.etenders.gov.za/home/Download/?blobName=ef55fe48-f1ab-47df-b408-940841dca56a.pdf&downloadedFileName=SCMU4-26.27-0015+BID+DOCUMENT.pdf.pdf#page=1). On 21 December there were 21 days to the stated 11 January 2027 close. The bid document lists a compulsory briefing on **27 November 2026**. Hold unless the supplier can show attendance or the buyer confirms a change.
- **Cross-Border Road Transport Agency** · [C-BRTA/HO/2026-2027/10](https://www.cbrta.co.za/uploads/files/C-BRTA-HO-2026-2027-10.pdf#page=1). The cover sheet lists a **non-compulsory** briefing on **13 January 2027** and a close on **10 February 2027**. Review the [buyer’s current page](https://www.cbrta.co.za/tenders/request-for-bid-terms-of-reference-for-the-appointment-of-a-panel-of-five-5-service-providers-to-supply-delivery-install-and-assemble-office-furniture-at-the-cross-border-road-transport-agency-c-brta-offices-for-a-period-of-sixty-60-months-on). It describes a five-provider panel that supplies and installs furniture as needed. Panel membership does not guarantee an order.

## Where the numbers came from

On 21 December 2026 Howth Technology Factory ran the published search code locally with a 90-day window, title matching and at least 18 days left. The search checked 11 source groups and returned 15 notices across four countries, with 14 distinct buyer names. We selected four to show two common sales mistakes. The counts describe this search only.

The CSV is a practice extract. We shortened two South African titles and normalised the spacing in one Canadian department name. The app supplied the notice references, buyer names, statuses and closing dates. We checked the solicitation numbers, delivery terms, supplier restrictions and briefing dates separately in the original records. Always check for changes. No row authorises a CRM write, message or bid.

Contains information licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada) from Public Services and Procurement Canada. South African records come from the [National Treasury eTenders portal](https://www.etenders.gov.za/Home/Opportunities?id=1) under its [publication policy](https://data.etenders.gov.za/Home/LearnMore). The review decisions are ours.

## Find a fresh example

[Try the same search on Apify](https://console.apify.com/actors/z6IyremaODHkKHM7H) with the JSON above and an authorised account. One report of up to 25 new or changed signals costs US$0.01, including held records. An empty result or a fully unchanged repeat with saved history carries no report fee. Platform charges and account limits may apply. [Check current pricing](https://apify.com/apifmcpfactory/company-profile-evidence-review/pricing).

[Ask our AI sales assistant on Toku](https://www.toku.agency/agents/the-ultimate-sales-signals-app) for a public example in your market. Send the product, country and one reason you would reject a lead. Keep client information private.
