## Hi, I'm Mitchell Sweeney

I run finance and operations for a small retail and hospitality group in Estes Park, Colorado: the books, the year-end tax package, cash forecasting, inventory and purchasing, and the analysis behind the owners' bigger decisions. My background is finance (CU Boulder) and operations, plus flying (FAA Commercial Pilot).

Over the past year I've directed the AI-assisted build-out of the tools that run that finance function: a daily data pipeline, forecasting and reorder models, reporting, and a POS migration. The repos below are scrubbed, anonymized versions of that work. Names, dollar figures and file paths are illustrative; the logic, the architecture and the bugs are real.

### What I bring is the part that doesn't show up in a diff

I don't write every line. I specify what a tool has to get right to be useful, check the AI-assisted implementation against real data, and catch it when the two don't match. Nearly every repo below documents a real bug I found by testing output against a real dataset, not by reading the code and deciding it looked right. I'd rather show a reviewer the mistake and the fix than pretend the first version was perfect.

### Start here

- **[retail-data-warehouse](https://github.com/Papufnik/retail-data-warehouse)**: an orchestrated dimensional warehouse (dbt + Airflow + DuckDB/BigQuery) modeled on a real POS pipeline. Star schema, a Type-2 slowly changing dimension, 41 automated tests, CI on every build.
- **[expansion-cash-model](https://github.com/Papufnik/expansion-cash-model)**: should a small retailer build out its back room? A 60-month, three-scenario cash model (startup cash, construction loss, peak cash need, payback, NPV) where every output is a formula with built-in checks. Fictional company; structure mirrors a real client model.
- **[mna-valuation-engine](https://github.com/Papufnik/mna-valuation-engine)**: recast-SDE valuation read from a verified tax filing, plus a buyer-financing model, an earnings-quality workbook and a deal-room teaser, all tied to one scenario.
- **[financial-correlation-engine](https://github.com/Papufnik/financial-correlation-engine)**: scans monthly business data for real leading indicators, with false-discovery-rate correction and Granger causality checks, proven by recovering a planted signal.

### Finance operations & reporting

- **[digital-org-chart-reporting-pipeline](https://github.com/Papufnik/digital-org-chart-reporting-pipeline)**: a four-layer reporting system that turns ~20 single-domain scripts into one weekly owner memo, with a guardrail that checks every number an LLM writes against source data and discards the narrative if any number fails.
- **[wholesale-ap-cash-forecasting](https://github.com/Papufnik/wholesale-ap-cash-forecasting)**: turns a wholesale vendor's per-order payment terms into a weekly cash-need calendar, after fixing a due-date assumption that was wrong about 40% of the time.

### Retail operations

- **[retail-analytics-agents](https://github.com/Papufnik/retail-analytics-agents)**: margin-erosion, stockout and markdown agents on live inventory and sales data, including a production bug (tracking the highest wholesale price ever paid instead of the latest) and two more caught by adding tests.
- **[retail-invoice-scanner](https://github.com/Papufnik/retail-invoice-scanner)**: photo of a packing slip in, two upload-ready POS import files out. Used in production for wholesale receiving.
- **[pos-catalog-sync](https://github.com/Papufnik/pos-catalog-sync)**: merges physical count scans back into a ~70-column POS catalog for bulk upload during a QuickBooks-to-Toast migration.

*[ai-financial-reporting-pipeline](https://github.com/Papufnik/ai-financial-reporting-pipeline) is the earlier v1 of the reporting pipeline above, kept as a small runnable demo.*

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/mitchell-s-32627a15a/) · Estes Park, CO
