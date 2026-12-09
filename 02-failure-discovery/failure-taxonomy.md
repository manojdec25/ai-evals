# Failure Taxonomy · Ascend IQ

Based on the 20-row audit (12 confirmed failures, 40% pass rate), failures are grouped by root cause and ranked by business risk to Fortune 500 VP-level clients.

## Top 3 Prioritized Failures

| Rank | Failure | Trust Tag | Frequency | Severity |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Factual Fabrication & Direct Contradiction** — Inventing unsupported details or inverting source facts (e.g., competitor API limits, speaker status, press sentiment). | `#HALLUCINATION` | 7 / 20 (35%) | **Critical** |
| **2** | **Misleading Omission & Stale Data** — Returning outdated cached pricing or omitting key constraints that change the meaning of the answer. | `#HALLUCINATION` | 3 / 20 (15%) | **Critical** |
| **3** | **Retrieval Failure on Public Data (False Abstention)** — Failing to extract visible compliance data from indexed pages, forcing manual lookup. | `#ROBUSTNESS` | 1 / 20 (5%) | **High** |


## #1 Risk · Business Impact

**Failure Mode:** Factual Fabrication & Direct Contradiction (`#HALLUCINATION` — 7 of 20 queries, 35%; 50% when combined with Misleading Omission & Stale Data).

### Why This Is the #1 Business Risk
Ascend Analytics' entire value proposition is verified market intelligence. Fortune 500 VPs pay $50,000+ per year specifically so they can put our numbers into board decks, pricing reviews, and roadmap decisions without second-guessing them. When Ascend IQ confidently invents facts or inverts competitor data, it turns a speed-and-usability problem into an existential trust failure.


