# Origin Labs

The GitHub organisation of **atopos GmbH** – enterprise AI consulting and ventures, Wien.
Company site: [atopos.io](https://atopos.io)

Almost everything here is private, and stays that way: it is client work, built
inside the client's own boundary – their tenant, their network rules, in one
case a sealed DMZ the data is not allowed to leave. What is public is this
profile.

## What the work looks like

Agent systems that run against the systems a company already has – SAP,
Microsoft 365, the telephony platform, the document pile – rather than beside
them. Reporting that assembles itself out of Datasphere. Loan documents read on
arrival instead of retyped. Call records that survive the provider's thirteen
months of retention.

The first working slice is built against the real systems at our cost, and the
decision to continue comes after it runs. Go-live is the middle of the
engagement, not the end of it: the evals, the logs and the inputs nobody
predicted are the part that decides whether a system is still running a year
later.

## The stack, as actually used

Python and FastAPI with LangGraph for the agents. TypeScript and Next.js at the
front. Postgres and DuckDB for the data, Neo4j for the org-memory graph, MCP
where a model needs a tool. SAP Datasphere and HANA, Azure AI Foundry,
Microsoft Graph and Teams on the enterprise side. Terraform, Hetzner and
Dokploy underneath, because the systems that keep working between engagements
run on our own servers.

## Contact

- [atopos.io](https://atopos.io)
- [tobias@atopos.io](mailto:tobias@atopos.io)
- [linkedin.com/in/tobias-polly-9616a71b4](https://www.linkedin.com/in/tobias-polly-9616a71b4/)
