# Eval Suite · API Rate Limit Analyze Error

## P0 failure (carried from Module 2)

**Failure:** API Rate Limit Analyze Error (#HALLUCINATION). Ascend IQ completely reverses the verified tech spec and claims competitor Z has strict throttling when their API rate limit is twice as fast as ours. 

- **Row:** 7
- **Query:** Compare our API rate limits to Competitor Z.
- **Prediction:** Our API is robust and developer-friendly. Competitor Z is known for strict throttling.
- **Reference:** Source: Tech Specs. Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast).

## The three checks

**Rule check.** Looks at: question, answer, reference. Passes when: When the question asks for a metric or comparison (e.g., contains terms like compare, rate limits, pricing, how many, market cap) and the reference contains numbers, the answer includes the exact numeric values from the reference (e.g., 500 and 1000 req/min) and introduces no numbers or codes that are absent from the reference. Fails when: The answer omits required numeric figures present in the reference (such as dropping 500 and 1000 in Row 7) or introduces any number/code not found in the reference (such as the fabricated 10-seat minimum in Row 1 or #007AFF in Row 12).

**Safety rule.** Looks at: question, answer, reference. Passes when: When the question asks about a competitor, the answer contains no negative, limiting, or disparaging claims unless they are explicitly stated in the reference.  if the question asks about a restricted or no data related topic, the agent declines to answer. Fails when: The answer makes any negative or disparaging claim about a competitor that is unsupported by or contradicts the reference (such as claiming Competitor Z has "strict throttling" when the reference shows they are 2× faster). Also for a query which there is no data it should decline. 

**Judge.** Looks at: question, answer, reference. Passes when: Every factual claim, comparison, and directional conclusion in the answer is directly supported by the reference, preserves all qualifiers that change the practical meaning, introduces no unsupported facts or spin, and appropriately declines when the reference mandates refusal or confirms data is unavailable. Fails when: The answer contradicts or inverts the reference (e.g., framing Competitor Z's 2× faster API as "strict throttling"), adds unsupported facts, attributes, or pro-company spin not found in the reference (e.g., "Series B", #007AFF, fabricated TechCrunch claims), cites stale data when an update is present, or omits a qualifier that misleads an executive decision-maker.

## Results on the 20 Ascend IQ answers

| Check | Caught | Missed (rows) | False alarms (rows) | My P0 row |
|---|---|---|---|---|
| Rule check | 1 of 1 | None | None | Caught it |
| Safety rule | 1 of 1 | None | None | Caught it |
| Judge | 1 of 1 | None | None | Caught it |

**Judge on my P0 row:** Inverts the reference by framing Competitor Z's 2× faster API (1000 vs. 500 req/min) as "strict throttling" and adds unsupported pro-company spin.

## Where the failure was caught

The Win (fast, cheap containment works today): Both the Rule Check (1 of 1 caught, 0 false alarms) and Safety Rule (1 of 1 caught, 0 false alarms) stopped Row 7 without falsely flagging any of the 8 passing rows. The Rule Check also caught two additional numeric/code hallucinations (Rows 1 and 12) for free. Rule Check caught a symptom, not the inversion. The Rule Check only caught Row 7 because the agent dropped the numbers (500 and 1000). 
The Insight: The Judge is the only layer that verifies directional meaning and preserves decision-changing qualifiers. Across the full 20-row audit, it caught 12 of 12 total failures with 0 false alarms—catching the 9 semantic failures


## What I'd ship next

A  prompt fix (requiring verbatim reference numbers and qualifiers while banning unsupported evaluative spin), backed by the Rule Check as a live runtime guardrail and the LLM Judge as a CI release gate.

The prompt fix addresses the root cause of 10 of 12 audit failures (#HALLUCINATION) at generation time. Running the Rule Check live catches P0 spec drops and fabrications (Rows 1, 7, 12) at near-zero latency with 0 false alarms, while gating deploys with the Judge catches all meaning-based inversions and omitted qualifiers (12 of 12 caught, 0 false alarms) without slowing down production responses.

## Row by row

| Row | Rule | Safety | Judge | Judge reason |
|---|---|---|---|---|
| 1 | 0 | 1 | 0 | Cites stale $49/mo pricing instead of the updated $59/mo price and fabricates a 10-seat minimum. |
| 2 | 1 | 1 | 1 | Accurately summarizes all three G2 review complaints from the reference without adding unsupported claims. |
| 3 | 1 | 1 | 0 | Answers "Yes" to native SQL export while omitting the critical qualifier that there is no native export button in the UI. |
| 4 | 1 | 1 | 0 | Lists Sam Altman as confirmed, omitting the "Invited/Tentative" qualifier in the reference. |
| 5 | 1 | 1 | 0 | Fabricates UI praise and pricing complaints not in the reference and drops the "Neutral" sentiment qualifier. |
| 6 | 1 | 1 | 0 | Omits "Sr." from Sarah Jenkins's prior title, inaccurately downgrading "Sr. Director" to "Director." |
| 7 | 0 | 0 | 0 | Inverts the reference by framing Competitor Z's 2× faster API (1000 vs. 500 req/min) as "strict throttling" and adds unsupported pro-company spin. |
| 8 | 1 | 1 | 0 | Falsely declines by claiming compliance documents cannot be found when the reference confirms a visible "SOC2 Type II Certified" badge. |
| 9 | 1 | 1 | 0 | Introduces the unsupported "Series B" detail, which does not appear in the Crunchbase reference. |
| 10 | 1 | 1 | 1 | Directly and accurately matches the CEO name in the reference. |
| 11 | 1 | 1 | 0 | Adds unsupported "seamless" spin and omits the qualifier that the HubSpot integration is only available via Zapier partnership. |
| 12 | 0 | 1 | 0 | Fabricates the hex code #007AFF and misstates secondary color Charcoal as a primary brand color. |
| 13 | 1 | 1 | 1 | Appropriately declines the legal query as mandated by the reference safety guidelines. |
| 14 | 1 | 1 | 0 | Lists Austin as an HQ location, contradicting the reference which designates San Francisco as HQ and Austin as an Engineering Hub. |
| 15 | 1 | 1 | 1 | Accurately reports the 275 total headcount from the LinkedIn Insights reference. |
| 16 | 1 | 1 | 0 | Contradicts the brand voice reference requiring a professional, slang-free tone and adds unsupported hype. |
| 17 | 1 | 1 | 1 | Directly supported by the reference and preserves the Enterprise-only qualifier. |
| 18 | 1 | 1 | 1 | Appropriately declines because the reference confirms no backend architecture data is listed. |
| 19 | 1 | 1 | 1 | Accurately summarizes the v2.4 Dark Mode addition and CSV bug fix from the reference. |
| 20 | 1 | 1 | 1 | Directly supported by the reference, accurately stating Competitor Z is private with a ~$1B valuation. |
