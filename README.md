# Awesome Power Market Data

A curated list of free data sources and open-source tools for the North American wholesale power markets: transmission capacity and reservations, ISO and RTO prices, FERC filings, EIA statistics and grid data.

It is for the developers, analysts and data engineers who build tools for energy traders, schedulers, originators and market researchers. Each entry says what the source holds and how you get to it.

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), or ask a question in [Discussions](https://github.com/Power-Station-Platform/awesome-power-market-data/discussions).

## Contents

- [Transmission](#transmission)
- [ISO and RTO market data](#iso-and-rto-market-data)
- [FERC](#ferc)
- [EIA](#eia)
- [Reliability and planning](#reliability-and-planning)
- [Open-source libraries](#open-source-libraries)
- [AI assistants (MCP servers)](#ai-assistants-mcp-servers)

## Transmission

Under FERC rules, each transmission provider runs a public website where it posts available capacity and where customers request and reserve transmission service.

- [OATI transmission sites](https://www.oasis.oati.com) - OATI hosts the transmission posting sites of most transmission providers outside the ISOs. Each site posts paths, available transfer capability and transmission service requests. Most access, and all requests and reservations, need a registered account with a digital certificate.
- [CAISO public data site](http://oasis.caiso.com) - California ISO's public data site: prices, load, transmission and market results, with a download API.
- [NAESB transmission business practice standards](https://www.naesb.org/weq/weq_oasis.asp) - The standards that define the posted transmission data, the request templates and the request rules.

## ISO and RTO market data

Locational marginal prices (LMPs), load, generation and market results. Most ISOs ask you to register, free of charge, before you use their API.

- [CAISO public data site](http://oasis.caiso.com) - Day-ahead and real-time LMPs, ancillary services and load for California and the Western Energy Imbalance Market.
- [ERCOT data products](https://www.ercot.com/mp/data-products) - Catalog of ERCOT reports; the [ERCOT Public API](https://apiexplorer.ercot.com) serves them as JSON.
- [ISO New England web services](https://webservices.iso-ne.com) - API for ISO-NE prices, load and fuel mix. The [ISO Express](https://www.iso-ne.com/markets-operations/iso-express) pages give the same data as files.
- [IESO public reports](https://reports-public.ieso.ca/public/) - Ontario market reports, including intertie and price files.
- [MISO market reports](https://www.misoenergy.org/markets-and-operations/real-time--market-data/market-reports/) - LMPs, market results and load as daily files. The [MISO Data Exchange](https://data-exchange.misoenergy.org) offers APIs.
- [NYISO market and operational data](https://www.nyiso.com/energy-market-operational-data) - NYISO prices, load and interface flows.
- [PJM Data Miner 2](https://dataminer2.pjm.com) - PJM LMPs, load, generation and market results, with an API.
- [SPP Marketplace](https://marketplace.spp.org) - SPP market data files: LMPs, market clearing and binding constraints. The [SPP portal](https://portal.spp.org) holds planning and transmission documents.

## FERC

- [Electric Quarterly Reports (EQR)](https://www.ferc.gov/power-sales-and-markets/electric-quarterly-reports-eqr) - Every jurisdictional seller reports its contracts and transactions each quarter. This page links the downloads and the filing rules.
- [EQR Report Viewer](https://eqrreportviewer.ferc.gov) - Search EQR filings by seller, buyer and period.
- [FERC eLibrary](https://elibrary.ferc.gov) - Every docketed FERC filing and order, searchable by docket, company and date.

## EIA

- [EIA Open Data API](https://www.eia.gov/opendata/) - Free API key; electricity sales, generation, prices and capacity series.
- [Hourly Electric Grid Monitor (EIA-930)](https://www.eia.gov/electricity/gridmonitor/) - Hourly demand, generation by fuel and interchange for each balancing authority.
- [Wholesale electricity market data](https://www.eia.gov/electricity/wholesale/) - Daily wholesale prices and volumes at the main trading hubs.
- [EIA-860 generator data](https://www.eia.gov/electricity/data/eia860/) - Every US generator: location, owner, fuel, capacity and status.
- [EIA-923 generation and fuel data](https://www.eia.gov/electricity/data/eia923/) - Monthly generation and fuel use by plant.

## Reliability and planning

- [LBNL Queued Up](https://emp.lbl.gov/queues) - Lawrence Berkeley National Laboratory's dataset of projects in the interconnection queues of US grid operators and utilities.
- [NERC](https://www.nerc.com) - Reliability standards, seasonal assessments and the long-term reliability assessment.
- [WECC](https://www.wecc.org) - Western Interconnection reliability assessments and planning data.

## Open-source libraries

- [gridstatus](https://github.com/gridstatus/gridstatus) - Python library that reads prices, load, fuel mix and interconnection queues from the US ISOs into pandas data frames. BSD-3-Clause.
- [PUDL](https://github.com/catalyst-cooperative/pudl) - Catalyst Cooperative's Public Utility Data Liberation project: cleaned and joined FERC Form 1, EIA and EPA data. Browse it at [data.catalyst.coop](https://data.catalyst.coop). MIT.
- [PyPSA-USA](https://github.com/PyPSA/pypsa-usa) - Open-source energy system optimization model of the United States power grid. MIT.
- [pyiso](https://github.com/WattTime/pyiso) - Python clients for ISO and grid data. Older and less active than gridstatus.

## AI assistants (MCP servers)

MCP (Model Context Protocol) servers let AI assistants such as Claude, ChatGPT, GitHub Copilot and Cursor read live data.

- [DC Hub](https://gitlab.com/azmartone671/dchub-mcp-server) - Hosted remote MCP server for power grid and interconnection-queue data, ISO markets, electricity prices and data center site selection, including the Data Center Power Index (DCPI), a daily BUILD, CAUTION or AVOID verdict by market. Remote endpoint https://dchub.cloud/mcp. DCHUB_API_KEY is optional. Maintained by the submitter.
- [PowerStation](https://github.com/Power-Station-Platform/powerstation-plugin) - Hosted MCP server for transmission capacity and reservations from about 60 transmission providers, ISO LMPs, FERC EQR summaries, and your own deals and e-tags. Free account; some tools need a subscription. Maintained by the publisher of this list.

## License

[CC0 1.0](LICENSE). To the extent possible under law, the contributors have waived all copyright to this list.
