# Hi, I'm Mitchell Sweeney

I run the finance and operations function for a real small retail business, under Vytis Ltd (Estes Park, CO). I'm not a formally trained software engineer -- my background is finance and operations, plus flying (FAA Commercial Pilot) -- but over the past year I've directed the AI-assisted build-out of a growing set of tools that actually run in that business: reporting pipelines, a valuation engine, inventory agents, a POS migration tool, an invoice scanner.

What's below is a scrubbed, anonymized version of that work. Business name, dollar figures, and file paths are illustrative, not real -- but the logic, the architecture, and the bugs are exactly what shipped to production.

## What I bring is the part that doesn't show up in a diff

I don't write every line. What I do is specify what a script actually needs to be true to be useful, review the AI-assisted implementation against real data, and catch it when the two don't match. Nearly every repo below has a real bug documented in its own commit history or its own README that I found by checking generated code against a real dataset -- not by reading the code and deciding it looked right.

That discipline is also why I went back and added a pytest suite to three of these repos after the fact. Writing tests against real behavior caught two more bugs in `retail-analytics-agents` that months of manual review hadn't.

## Executive reporting & valuation

- **[`digital-org-chart-reporting-pipeline`](https://github.com/Papufnik/digital-org-chart-reporting-pipeline)** -- a four-layer reporting system (Analysts -> Senior Managers -> CEO) that turns ~20 single-domain scripts into one weekly memo, with a guardrail that verifies every number an LLM writes against source data before it ships -- and discards the whole narrative if even one number doesn't check out.
- **[`mna-valuation-engine`](https://github.com/Papufnik/mna-valuation-engine)** -- reads a verified tax filing into a recast-SDE valuation and generates a buyer-facing deal room package, after tracing a stale hardcoded net-income figure back to its source and removing two add-backs that didn't hold up under review.
- **[`ai-financial-reporting-pipeline`](https://github.com/Papufnik/ai-financial-reporting-pipeline)** -- an earlier, smaller version of the reporting-pipeline idea above; a runnable demo of the same 4-layer architecture on synthetic data.

## Retail operations

- **[`retail-analytics-agents`](https://github.com/Papufnik/retail-analytics-agents)** -- three single-domain agents (margin erosion, stockout prevention, markdown optimization) that read live inventory and sales data. Includes a real bug caught in production (an agent that tracked the highest wholesale price ever paid instead of the most recent) and two more caught later by writing tests for this portfolio.
- **[`pos-catalog-sync`](https://github.com/Papufnik/pos-catalog-sync)** -- merges physical inventory counts back into a POS system's full item catalog during a from-scratch QuickBooks-to-POS migration.
- **[`retail-invoice-scanner`](https://github.com/Papufnik/retail-invoice-scanner)** -- a Streamlit app that turns a photo of a vendor packing slip into two ready-to-upload files for a retail POS system. Built for and used in production.
- **[`wholesale-ap-cash-forecasting`](https://github.com/Papufnik/wholesale-ap-cash-forecasting)** -- turns a wholesale vendor's real per-order payment schedule into a weekly cash-need calendar, after fixing a flawed due-date estimate that had been producing false "overdue" alerts.

## A pattern across all of these

Every repo above documents its own real bugs in its own README or its own code comments, rather than scrubbing that history out. I'd rather show a reviewer the mistake and the fix than pretend the first version was always right.

## Background

Business operations & finance for Vytis Ltd (Estes Park, CO) -- FAA Commercial Pilot -- CU Boulder, Finance.
