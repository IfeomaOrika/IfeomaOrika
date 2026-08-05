**Hello 👋, I'm Ifeoma.**

I build revenue systems for product-led B2B SaaS companies. This portfolio is one end-to-end GTM system. It captures product usage, enriches it with external buying signals, scores accounts, routes qualified opportunities to sales, models the data in a warehouse, and writes the results back to the CRM.

**[what-sales-sees](https://github.com/IfeomaOrika/what-sales-sees)** captures product usage in PostHog, enriches it in Python, and scores and routes accounts in HubSpot. The goal of the project is to show taxonomy design, enrichment and routing.

**[plait-deal-execution](https://github.com/IfeomaOrika/plait-deal-execution)** is the deal desk layer. It has a three-tier discount approval, n8n orchestration and PDF quote generation. 

**[plait-external-intent](https://github.com/IfeomaOrika/plait-external-intent)**  pulls dated job posts from Hacker News, reads a company's analytics stack out of its Google Tag Manager container, checks its public GitHub activity, and ranks accounts on all three.

**[plait-revenue-warehouse](https://github.com/IfeomaOrika/plait-revenue-warehouse)** is a warehouse built with Postgres and dbt. It takes the internal score from *[what-sales-sees](https://github.com/IfeomaOrika/what-sales-sees)* and the external score from *[plait-external-intent](https://github.com/IfeomaOrika/plait-external-intent)*, sorts each account into a state based on whether each score is high or low, ranks accounts within each state, and writes the result back to HubSpot.

The product these systems serve is fictional and is called Plait. The external intent signals come from public job postings, company websites and public GitHub activity. The internal product usage is simulated. What these projects show is how I design revenue systems, choose scoring thresholds and structure data pipelines (they do not show conversion outcomes, because there were no real users to convert).

Free-tier tools I used:

PostHog
HubSpot
n8n
Python
Postgres via Neon
dbt-core 

Reach me at ifeomafayeorika@gmail.com or on [LinkedIn](https://www.linkedin.com/in/ifeomafayeorika/).
