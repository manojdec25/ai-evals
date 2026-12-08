# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For VP-level strategists and product leaders at Fortune 500 companies, Ascend IQ promises to bring the B2B market intelligence so that insights you are looking for are readily available with simple prompts. The insights were built using the AI agents that provide them faster compared to traditional methods but also very reliable and in consumable formats. 

**Top 3 trust metrics:**
- **Latency**, Response speed (P95 / P99). Slow kills engagement.
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **UX Trust**, Whether the experience feels consistent and trustworthy. It breaks when the tone undermines the user's confidence.

**Why these three:** 

[**Latency**]: Latency solves the main problem for customer to find insights quickly

[**Hallucination Rate**]: The main reason to avoid hallucination are 
insights need to be based on facts and not fabricated 

[**UX Trust**]: User today struggle to get to the insights. The best way to avoid the struggle is to have the consistency, clarity and trustworthy insights. 

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ UX Trust
We prioritize Hallucination Rate over UX Trust because a answer that is 100% factual is safer than a polished, confident answer that is based on fabricated data

### Trade-off 2 · Hallucination Rate ↔ Latency
We prioritize Hallucination Rate over Latency because wrong or unrelated information will negatively impact the customer trust than taking a little longer to provide the insights.

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
