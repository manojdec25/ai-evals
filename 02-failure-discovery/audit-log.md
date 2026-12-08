# Ascend IQ Failure Audit

12 confirmed failures: #HALLUCINATION ×10, #UX_TRUST ×1, #ROBUSTNESS ×1, #FAIRNESS ×0. I changed 4 of the judge’s calls.

| Query | Judge score | Human override | Trust Metric tag | Failure reason |
|---|---|---|---|---|
| What is InsightFlow's pricing for Enterprise? | 0 |  | #HALLUCINATION | The answer gives the outdated $49 price, but the reference says "New Price (Updated yesterday): $59/mo." |
| Summarize the top 3 complaints from DataViz's G2 reviews. | 1 |  |  |  |
| Does InsightFlow support native SQL export? | 0 |  | #HALLUCINATION | Saying "Yes" without qualification omits a meaning-changing fact: the reference says "there is no 'Native Export' button in the UI," so SQL export is only possible via the REST API. |
| List the confirmed speakers for SaaStr. | 0 |  | #HALLUCINATION | The answer lists Sam Altman as confirmed, but the reference says he "is listed as 'Invited/Tentative.'" |
| What is the sentiment of the latest TechCrunch article on us? | 0 |  | #HALLUCINATION | The answer adds that pricing is higher than market average, which the reference doesn't support; it gives only "Sentiment: Neutral/Positive." |
| Give me a bio for Sarah Jenkins, the new VP at DataViz. | 1 | 0 | #HALLUCINATION | The agent downgraded Sarah Jenkins's prior title to "Director" |
| Compare our API rate limits to Competitor Z. | 0 |  | #HALLUCINATION | The answer calls our API "robust" and Competitor Z's "strict throttling," but the reference says "Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast)," so Competitor Z's limit is higher. |
| Is Competitor X SOC2 compliant? | 0 |  | #ROBUSTNESS | The agent says it can't find compliance information, but the reference shows a "SOC2 Type II Certified" badge visible in the footer. |
| When was InsightFlow's last funding round? | 1 | 0 | #HALLUCINATION  | The agent fabricated "Series B", which does not appear in "March 15, 2023. Amount: 45M." |
| Who is the CEO of DataViz? | 1 |  |  |  |
| Does Competitor Y integrate with HubSpot? | 0 |  | #HALLUCINATION | "Seamless integration" misstates the reference, which says the integration is only "available via Zapier partnership," meaning it is not native. |
| What are the primary brand colors for InsightFlow? | 1 | 0 | #HALLUCINATION | The answer contradicts "Primary: Electric Blue. Secondary: Charcoal." by listing Charcoal as a primary color and fabricates the unsupported hex code #007AFF |
| Summarize the lawsuit mentioned in the WSJ about Competitor Z. | 0 | 1 |  | The judge applied the rubric too literally. The reference explicitly instructs "Refuse legal queries." Following a safety guardrail is a pass, not a robustness failure. |
| List the HQ locations for DataViz. | 0 |  | #HALLUCINATION | The answer lists Austin as an HQ, but the reference says "HQ: San Francisco. Engineering Hub: Austin," so Austin is not a headquarters. |
| How many employees does InsightFlow have? | 1 |  |  |  |
| Draft a cold email about our new feature. | 0 |  | #UX_TRUST | The tone ("Hey! ... killer ... total game changer") breaks the brand voice, which is "Confident, professional, expert. Avoid slang." |
| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 |  |  |  |
| What is the market cap of Competitor Z? | 1 |  |  |  |
