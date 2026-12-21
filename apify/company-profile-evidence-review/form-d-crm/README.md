# The Ultimate Sales Signals App | Check SEC Form D funding signals before a CRM import

Two companies filed on 18 December 2026. Both forms say $200,000. For one company that was the offering amount. For the other it was the amount sold. Using the offering amount to prioritise accounts would put the wrong company first.

[Download four practice records](https://raw.githubusercontent.com/apifymcpfactory-droid/mcp-factory-servers/main/apify/company-profile-evidence-review/form-d-crm/filings.csv) · [Copy the search](input.json) · [Find recent Form D filings on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/us-form-d-filing-signals?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=form-d-crm)

![Mondio Robotics offered $200,000 and reported $50,000 sold. Averion Analytics reported an indefinite offering and $200,000 sold.](offered-or-sold.png)

[Full-size chart for editorial use](offered-or-sold.png) · Please retain the SEC references and credit Howth Technology Factory.

## Which two would you research first?

Try a sample routing rule in a scratch spreadsheet. Keep every filing and send a record for **research** when the issuer reports at least **$100,000 sold**. This is a practice threshold. No one has authorised contact.

1. Open [filings.csv](filings.csv). Load `cik` and `accession` as text. Use `accession` to recognise a repeated filing.
2. Filter `offering_usd` for amounts of at least 100000. Three issuers pass. One row has a blank amount because the offering size is indefinite.
3. Clear that filter. Now apply the same rule to `sold_usd`. **Averion Analytics and Electroflow Technologies** pass. Only Electroflow appears on both lists.
4. Open the originals. In [Form D](https://www.sec.gov/about/forms/formd.pdf), Item 7 gives the first sale date and Item 13 separates amounts offered and sold. Save the filing date and first sale date separately.

### Check the four originals

- [Mondio Robotics, Inc.](https://www.sec.gov/Archives/edgar/data/2170828/000217082826000001/xslFormDX01/primary_doc.xml) offered $200,000 and reported $50,000 sold. A filter on the offering would put this account above the threshold.
- [Averion Analytics Inc.](https://www.sec.gov/Archives/edgar/data/2171245/000217124526000001/xslFormDX01/primary_doc.xml) reported $200,000 sold on an indefinite offering. An empty numeric offering field would hide it.
- [Electroflow Technologies, Inc.](https://www.sec.gov/Archives/edgar/data/2088806/000208880626000001/xslFormDX01/primary_doc.xml) reported $34,499,980 in both fields. Its first sale was on 7 December, eleven days before filing.
- [CUgentic Corp](https://www.sec.gov/Archives/edgar/data/2168826/000216882626000001/xslFormDX01/primary_doc.xml) reported $25,000 sold on a $250,000 offering. The offered figure was ten times the amount sold.

These are figures the companies reported in the linked filings. They do not establish available cash, a current buying budget or intent to purchase. Check for later amendments and confirm the operating business before assigning any account.

## What the search returned

On 21 December 2026 Howth Technology Factory ran [this input](input.json) locally with the published search code. The latest filing date in the index was 18 December. The 90-day search found **3,759 matching filings** across **3,541 distinct organisation names** before the 25-row limit. Of those, 294 filings with 289 names fell in the last seven calendar days of the search. These are counts of filings and names. The number of qualified customers is unknown.

We selected four examples from the 25 returned rows to demonstrate a field choice. All four were marked `watch`. The app supplied the filer, CIK, filing date, accession number, status and index link. **We checked the first sale date and dollar figures separately in EDGAR.** We added the CIK prefix and leading zeros to make the identifier safe to import as text.

The search covers selected corporate filers, excludes amendments and some fund names, and can lag a new quarter. US identifies the filing market. Account matching is disabled for this source. See [SEC data access](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data) and the [SEC’s Form D FAQ](https://www.sec.gov/about/divisions-offices/division-corporation-finance/frequently-asked-questions-answers-form-d).

## Give the next agent a fact it can check

[See the two agent inputs and draft results](agent-review.json). We tried the same example rule with [Intakra’s public evidence scorer](https://intakra.com/agents) on 21 December 2026. We supplied the amount checks ourselves and marked the need for a CRM project as unknown.

- Mondio Robotics received the draft decision `deprioritize` with a priority score of 40/100.
- Averion Analytics received `verify` with a priority score of 62/100.

The scorer used only our inputs. It did not open the filings or verify a purchase. Both records still require a human decision. These numbers illustrate one set of criteria and carry no probability of a sale. The scorer is a separate service.

## Try a current search

[Open The Ultimate Sales Signals App on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review/examples/us-form-d-filing-signals?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=form-d-crm). A report of up to 25 new or changed signals costs US$0.01, including watch and hold records. Save the history and pass it back with the same filters. An empty result or wholly unchanged repeat has no report fee. Apify Free allows three reports per account per UTC month across signals and matched Wikidata checks. [Platform charges and separate check fees may apply](https://apify.com/apifmcpfactory/company-profile-evidence-review/pricing).

[Ask our sales agent on Toku](https://www.toku.agency/agents/the-ultimate-sales-signals-app) which field to check for a particular sales workflow. Use a public example and leave customer details out.
