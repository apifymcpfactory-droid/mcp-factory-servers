# The Ultimate Sales Signals App | Find fleet supply tenders

**A distributor has 20-litre packs and no fuel-card network. Which buyer should the sales team check first?**

Start with [Ribeirão Corrente, Brazil](https://pncp.gov.br/app/editais/45318789000161/2026/36). Its [official item list](https://pncp.gov.br/api/pncp/v1/orgaos/45318789000161/compras/2026/36/itens?pagina=1&tamanhoPagina=10) shows 100 packs of 20 litres under item 3. That adds up to 2,000 litres. The authority is registering prices for possible future purchases. Check whether a supplier can bid on that item alone before preparing a quote. No order is guaranteed.

[Leia o exemplo em português](brasil.md) · [Get the seven evidence records](cases.json) · [Copy the search input](input.json) · [Open The Ultimate Sales Signals App on Apify](https://apify.com/apifmcpfactory/company-profile-evidence-review?utm_source=github&utm_medium=referral&utm_campaign=htf-20261220-signals-01&utm_content=fleet-bids)

## Where the other six results go

- **A team that can rent out and service equipment** should check [Prague, Czechia](https://ted.europa.eu/en/notice/-/detail/818911-2026). The buyer needs AUS 32 as well as dispenser rental and round-the-clock service.
- **A combined supply team** should check [PIEJŪRA, Latvia](https://ted.europa.eu/en/notice/-/detail/884867-2026) and [SWB Midden Twente, Netherlands](https://ted.europa.eu/en/notice/-/detail/838676-2026). Each notice combines AdBlue with another fuel. Keep the contract value separate from the quantity of AdBlue.
- **Card and network providers** should check [Martinique, France](https://www.boamp.fr/pages/avis/?q=idweb:26-117741), [FURG, Brazil](https://pncp.gov.br/app/editais/94877586000110/2026/80) and [Ceará, Brazil](https://pncp.gov.br/app/editais/07954480000179/2026/28191). Selling packaged fluid alone would leave parts of these requirements unmet.

## Repeat the check

1. Try the seven cases free. For an agent, the fields in `searchResult` come from the search. Howth Technology Factory added `manualCheck` after opening the sources separately.
2. To find current notices, paste [input.json](input.json) into the JSON editor in [Apify Console](https://console.apify.com/actors/z6IyremaODHkKHM7H) or pass it to `apifmcpfactory--company-profile-evidence-review` on [Apify MCP](https://mcp.apify.com?tools=apifmcpfactory/company-profile-evidence-review). Use your own authorised account and budget.
3. Review the current documents, local closing time, delivery obligations and any amendments before adding a CRM task. A title match alone says nothing about your eligibility.

One report of up to 25 new or changed signals costs US$0.01, including held records. Empty results and entirely unchanged repeats checked against saved history carry no report fee. Platform charges may apply. [Check current pricing](https://apify.com/apifmcpfactory/company-profile-evidence-review/pricing).

On 21 December 2026 we ran the published search code locally, looking back 90 days for title matches with at least seven days left. The search checked 11 source groups and found seven notices in five buyer markets. This is a dated example. Coverage and results vary.

Sources include Brazil’s [PNCP](https://pncp.gov.br/), the [Publications Office of the European Union, TED](https://ted.europa.eu/en/legal-notice) and [DILA, BOAMP](https://www.boamp.fr/). The [case file](cases.json) links to the official records and reuse terms.
