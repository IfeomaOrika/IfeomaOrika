# Hello, I'm Ifeoma 👋

I build data tools for maritime operations, trade intelligence and regulatory compliance. My projects cover vessel tracking, sanctions-related vessel activity, port performance and regulatory research. I also build revenue operations systems for B2B SaaS businesses.

## Maritime, Trade & Compliance

### [Flag Changes After Sanctions](https://github.com/IfeomaOrika/flag-changes-after-sanctions)
Examines the AIS identity histories of 663 vessels on the UK Sanctions List using Global Fishing Watch data. Identifies vessels whose reported flags changed after designation and measures the time between designation and the reported change.

The analysis compares two dataset releases, finding 391 candidate changes in v4.0 and 408 in v5.0.

The project explores a legal and operational question: UNCLOS Article 91 requires a genuine link between a vessel and its flag state, but how can changes in flag identity be identified and examined using available data?

### [West African Port Intelligence](https://github.com/IfeomaOrika/west-african-port-intelligence)
Compares West African ports using data on container throughput, efficiency, congestion, costs, infrastructure and landlocked-country trade corridors. Built with DuckDB and dbt, it feeds a dashboard and written report, with automated updates through GitHub Actions.

[View the live project](https://ifeomaorika.github.io/west-african-port-intelligence/)

### [Vessel Operations Desk](https://github.com/IfeomaOrika/vessel-operations-desk)
A vessel monitoring application built with Python, Streamlit and SQLite. Tracks AIS activity across Nigeria, Rotterdam, the Singapore Strait and the English Channel.

Features include vessel search by name, MMSI and IMO, movement history, navigation-status events and an exception centre for identifying data gaps.

### [Nigerian Sector Intelligence](https://github.com/IfeomaOrika/nigerian-sector-intelligence)
A collection of two research tools:

- **Nigeria Energy Map 2026:** Maps operators, export terminals, refineries and deepwater fields, including changes following the 2024–2025 divestments.
- **Regulatory Intelligence Engine:** Converts Central Bank of Nigeria circulars into structured records showing affected parties, regulatory changes, effective dates and required actions.

[View the live projects](https://ifeomaorika.github.io/nigerian-sector-intelligence/).

## Revenue Systems for B2B SaaS

A collection of projects built around a fictional SaaS product, Plait, demonstrating how product activity, external company signals and sales processes can be connected.

- **[What Sales Sees](https://github.com/IfeomaOrika/what-sales-sees):** Processes product usage data from PostHog, enriches company records with Python, and scores and routes accounts in HubSpot.
  
- **[Plait External Intent](https://github.com/IfeomaOrika/plait-external-intent):** Scores potential accounts using public signals such as job postings, technology usage and GitHub activity.
  
- **[Plait Revenue Warehouse](https://github.com/IfeomaOrika/plait-revenue-warehouse):** Uses PostgreSQL and dbt to combine account and product data, calculate scores and write results back to HubSpot.
  
- **[Plait Deal Execution](https://github.com/IfeomaOrika/plait-deal-execution):** Demonstrates a deal approval process with three discount tiers, n8n automation and PDF quote generation.

*The product usage data is simulated. These projects demonstrate workflows, data structures and system design rather than actual sales or conversion results.*

## Tools & Technologies

`Python` `SQL` `dbt` `DuckDB` `PostgreSQL` `Streamlit` `GitHub Actions` `AIS Data` `PostHog`
