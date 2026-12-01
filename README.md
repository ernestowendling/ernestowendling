# Enterprise Data Architecture, Internal Controls & Applied AI

Reference implementations translating master data governance, financial pre-close controls (ICS/SOX) and AI risk guardrails into deterministic validation engines, immutable audit lineage and four-eyes workflows.

## Featured Architecture

### [Enterprise MDM & Finance ICS Gatekeeper](https://github.com/ernestowendling/enterprise-mdm-ics-gatekeeper)
Modular Python, DuckDB and FastAPI control engine enforcing upstream quality gates before ERP / GDSN release across two domain rule packs:
- **Finance Pre-Close & ICS (`finance_preclose_ics`):** Sub-ledger-to-GL trial balance tie-outs, FX cut-off validation, Segregation of Duties (SoD) conflict detection and BCBS 239 attribute lineage.
- **Multi-Market Product MDM (`travel_retail_gdsn`):** GS1 Modulo-10 GTIN-14 validation, IATA UN1266 HAZMAT completeness, packaging hierarchy tolerances and market-assortment eligibility.
- **Governance & Optional AI Layer:** Immutable SHA-256 hash-chained audit ledger, strict Maker/Checker state machine, exportable SOX/ICS evidence packs and an optional Amazon Bedrock (Claude) remediation adapter.

## Selected Reference Implementations

### [Hospitality Power BI Revenue & Night Audit Analytics](https://github.com/ernestowendling/hospitality-powerbi-revenue-analytics)
Multi-property Swiss hotel analytics pipeline combining a DuckDB Star Schema, a deterministic Night Audit DQ gate (PMS/POS reconciliation), and a version-controlled Power BI DAX/TMDL measure library (`Occupancy`, `ADR`, `RevPAR`, `TRevPAR`, `Segment Mix`).

### [Governed Data Product Pipeline](https://github.com/ernestowendling/governed-data-product-pipeline)
End-to-end Python and SQL reference pipeline enforcing versioned data contracts, upstream quality gates, automated record quarantine, replay-safe loading and source-to-metric lineage (`Python 3.11–3.13`, `pytest`, `GitHub Actions`).

### [Enterprise Data Governance Operating Model](https://github.com/ernestowendling/enterprise-data-governance-operating-model)
Executable operating model linking data domains, stewardship ownership, business glossaries, validation rules and issue remediation registers via a Streamlit governance cockpit.

### [Enterprise AI Governance & Risk Framework](https://github.com/ernestowendling/enterprise-ai-governance-risk-framework)
Rule-driven AI system inventory implementing configurable risk tiering, pre-deployment lifecycle gates, runtime monitoring controls and human-in-the-loop sign-off evidence.

### [ESG Reporting Control & Retrieval Assistant](https://github.com/ernestowendling/esg-reporting-ai-assistant)
Audit-ready disclosure workflow combining deterministic source retrieval, strict citation thresholds and optional LLM drafting gated by mandatory human review.

## Architectural Principles
- **Deterministic Gates Over Probabilistic Overrides:** Hard accounting, regulatory and master-data rules execute deterministically; LLMs assist remediation without bypassing controls.
- **Cryptographic & Replay-Safe Lineage:** Every validation run produces inspectable, reproducible control evidence suitable for internal audit review.
- **Explicit Ownership & Segregation of Duties:** Maker/Checker separation enforced at state-machine level.

## Contact
[LinkedIn](https://www.linkedin.com/in/ernestowendling) · `tech@ernestowendling.ch`
