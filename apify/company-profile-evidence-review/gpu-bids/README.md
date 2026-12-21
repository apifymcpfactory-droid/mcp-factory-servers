# The Ultimate Sales Signals App | Find GPU equipment bids

**Which of four GPU results would you send to a server supplier?** We would send two for review. One other buyer wanted desktops. The fourth was buying office furniture. None of the four records established a need to rent GPU hours.

[Inspect the four cases free](cases.json) · [Copy the exact search input](input.json) · [Open The Ultimate Sales Signals App on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=gpu-bids)

## Four matches, three different decisions

### 1. Poland · Check a server order

[Uniwersytet w Białymstoku](https://ted.europa.eu/en/notice/-/detail/877292-2026) requested an AI server with eight GPU accelerators. Count the opportunity once. [Original TED record](https://ted.europa.eu/en/notice/877292-2026/xml) · 2027-01-13 response date in the sample.

### 2. Germany · Check installation capacity

[Otto-von-Guericke-Universität Magdeburg, Abt. Beschaffung, Zahlstelle (K13)](https://ted.europa.eu/en/notice/-/detail/885526-2026) requested a high-performance GPU computer with installation. Check the installation obligations as well as equipment specifications. [Original TED record](https://ted.europa.eu/en/notice/885526-2026/xml) · 2027-01-29 response date in the sample.

### 3. Brazil · Pass to the desktop team

[TRIBUNAL DE CONTAS DO ESTADO DA BAHIA](https://pncp.gov.br/app/editais/14674303000102/2027/1) requested desktops and external storage. A GPU in a desktop does not establish a need for rented computing time. [Original PNCP record](https://pncp.gov.br/api/consulta/v1/orgaos/14674303000102/compras/2027/1) · 2027-01-07 response date in the sample.

### 4. Slovenia · Exclude from the compute list

[MINISTRSTVO ZA NOTRANJE ZADEVE IN JAVNO UPRAVO](https://ted.europa.eu/en/notice/-/detail/851756-2026) requested office furniture. The title contains GPU. The procurement classification is 39130000, office furniture. [Original TED record](https://ted.europa.eu/en/notice/851756-2026/xml) · 2027-01-15 response date in the sample.

## What the search returned

On 21 December 2026 Howth Technology Factory ran the search code locally with a 90-day publication window, ten title phrases and at least seven days left to respond. Eleven source groups completed. Four results matched “GPU” in a title. The search marked all four for review. We then read each original record to classify the purchase by hand. The routing decisions in the JSON are our interpretation.

A dated result can change. Check the latest notice, amendments, local closing time, contract scope and eligibility before quoting. Keep CRM records separate until the buyer is confirmed.

## Get a current shortlist

A hardware supplier can reuse [this input](input.json) in the JSON input editor in [Apify Console](https://console.apify.com/actors/z6IyremaODHkKHM7H) or through [Apify MCP](https://mcp.apify.com?tools=apifmcpfactory/company-profile-evidence-review) with an authorised account. The tool is `apifmcpfactory--company-profile-evidence-review`. Only run it within an approved budget. [Check current fees](https://apify.com/apifmcpfactory/company-profile-evidence-review/pricing). One report of up to 25 new or changed signals costs US$0.01, including held records. An empty result or a fully unchanged repeat with saved history carries no report fee. Platform charges may apply.

For a GPU rental desk, this sample is a free test of what to exclude. A rental opportunity needs separate evidence that the buyer wants capacity or hours.

Sources include the [Publications Office of the European Union, TED](https://ted.europa.eu/en/legal-notice) and Brazil’s [Portal Nacional de Contratações Públicas](https://pncp.gov.br/). The cases link to each source and its reuse terms. Descriptions and routing guidance are by Howth Technology Factory.
