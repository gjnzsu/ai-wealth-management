# AI Wealth Management POC — Product Design Red-Team Review

**Date:** July 31, 2026

**Review method:** Strategy Red-Team

**Source:** [AI Wealth Management POC Product Design](../superpowers/specs/2026-07-30-ai-wealth-management-poc-design.md)

**Document status:** Read-only assessment; the source Product Design was not modified

## 1. Plan in One Line

Use one controlled China technology concentration scenario to demonstrate that portfolio look-through, portfolio-aware AI explanation, and human advisor review form a valuable and governable wealth management workflow.

## 2. Executive Verdict

The workflow and safety boundaries are well structured. However, the three most load-bearing claims remain unsupported by evidence:

1. The portfolio analytics are financially meaningful.
2. AI improves client understanding beyond a well-designed static explanation.
3. AI recommendation drafts reduce advisor effort without weakening governance.

If any of these claims fail, a working POC would prove only that the team can demonstrate a workflow. It would not prove that the underlying product should be built.

The cheapest decision is therefore to test these three claims before investing heavily in the dual-sided web experience.

## 3. Ranking Method

Each kill-assumption is ranked using:

```text
Priority score = Impact if wrong × Likelihood of being wrong × Cheapness to test
```

Each factor uses a 1–5 directional score. A higher cheapness score means the assumption is cheaper to test. These scores prioritize learning; they are not statistical probabilities.

| Rank | Kill-assumption | Impact | Likelihood | Cheapness | Priority score |
|---:|---|---:|---:|---:|---:|
| 1 | The 45.6% effective exposure is financially meaningful | 5 | 4 | 5 | 100 |
| 2 | AI explanation adds value beyond static risk communication | 5 | 4 | 4 | 80 |
| 3 | AI drafting materially reduces advisor effort | 5 | 3 | 5 | 75 |
| 4 | One controlled scenario represents a repeatable product mechanism | 4 | 4 | 4 | 64 |
| 5 | Grounding controls can block unsafe output without making AI unusable | 5 | 4 | 3 | 60 |

## 4. Top Kill-Assumptions

### 4.1 Effective exposure is financially meaningful

**Claim**

Direct equities, an ETF, fund look-through, and structured-product sensitivity can be combined into a single 45.6% China technology effective exposure that supports client understanding and action.

**Steelman**

The POC does not need production-grade valuation. It needs a transparent, directionally useful method that reveals risk overlap hidden by product wrappers. A clearly labeled scenario estimate may be sufficient for an educational experience.

**Attack**

The inputs do not necessarily represent the same economic quantity:

- Direct equities and ETFs use current market value.
- Fund holdings may be stale or incomplete.
- Structured-product exposure depends on product terms, maturity, barriers, volatility, and market state.
- The predefined 80% structured-product sensitivity has no documented derivation.
- Asset exposure, price sensitivity, and scenario loss may be interpreted as interchangeable even though they are not.

The formula may be implemented correctly while the resulting financial conclusion remains misleading.

**Fails if**

Wealth advisors, investment-product specialists, or risk experts conclude that 45.6% cannot be explained as one comparable and actionable risk measure.

**Evidence to get this week**

- A line-by-line calculation workbook
- A one-page definition of effective exposure
- Reviews from two or three wealth advisors or relevant product and risk experts
- Independent explanations from reviewers of what 45.6% means and does not mean

**Kill criterion**

- At least two of three reviewers consider the metric misleading; or
- The structured-product component cannot be explained without a materially more complex model; or
- Reviewers would not show the metric to a client even with its limitations disclosed

**Cheapest test**

Review an Excel calculation and one-page methodology note in 30-minute expert sessions. No interface is required.

### 4.2 AI explanation adds value beyond static risk communication

**Claim**

Portfolio-aware conversation improves client understanding of concentration and market risk more than a static report alone.

**Steelman**

Wealth portfolios are complex and client questions differ. Conversation allows clients to ask why a risk exists, how it affects them, and what alternatives preserve their investment preferences.

**Attack**

The expected improvement may come from:

- The visual contrast between 28% and 45.6%
- A better risk card
- Repeated exposure to the same concept
- Facilitator guidance

AI may duplicate information that a well-designed static explanation can deliver more safely and cheaply.

**Fails if**

Clients achieve equivalent understanding and action confidence from a well-designed static explanation without using AI.

**Evidence to get this week**

Compare three experiences:

1. Conventional dashboard
2. Dashboard plus an improved static risk card
3. Dashboard, risk card, and human-assisted AI

Measure correct explanation of the 28% versus 45.6% difference, remaining questions, confidence, and advisor-referral intent.

**Kill criterion**

- AI produces no meaningful improvement in comprehension, confidence, or question resolution; or
- Fewer than three of five clients believe they need the conversational layer; or
- AI causes more confusion about analysis versus approved advice

**Cheapest test**

Use static screens and a human-assisted AI prototype with five experienced investors.

### 4.3 AI drafting materially reduces advisor effort

**Claim**

AI can transform portfolio analytics, client intent, research, and product rules into an advisor draft that saves preparation time while preserving human accountability.

**Steelman**

The system already has structured client facts and calculated analytics. It can reduce repetitive work such as summarizing a conversation, collecting portfolio evidence, and drafting initial language.

**Attack**

Advisors may need to:

- Revalidate every number and source
- Discover omitted client constraints
- Remove overconfident wording
- Replace unsuitable products
- Assume responsibility for model errors

If review effort approaches the effort required to prepare a recommendation from scratch, the draft creates risk without operating leverage.

**Fails if**

Reviewing and correcting the AI draft takes similar or greater time and cognitive effort than preparing the recommendation manually.

**Evidence to get this week**

- Time required to prepare a recommendation from source materials
- Time required to review a comparable AI draft
- Percentage of draft content retained, edited, and removed
- Critical risks or client constraints missed
- Advisor willingness to use the workflow under mandatory human approval

**Kill criterion**

- At least two of three advisors are faster without the AI draft; or
- Median time savings are below 30%; or
- At least two advisors consider the required editing too extensive for practical use

**Cheapest test**

Use two Word or spreadsheet cases with three advisors. No advisor workspace is required.

### 4.4 One controlled scenario represents a repeatable mechanism

**Claim**

One fictional client, one portfolio, and one China technology decline are sufficient to demonstrate the core product mechanism.

**Steelman**

A POC should prove an end-to-end mechanism rather than broad market coverage. A controlled scenario limits scope and makes demonstrations repeatable.

**Attack**

The scenario may have been constructed backward to produce the dramatic 28% to 45.6% reveal. Real portfolios may have:

- No material hidden exposure
- Incomplete underlying data
- Several competing risks
- No single highest-priority issue
- No obvious reallocation direction

The mechanism may fail or require hard-coded analysis for every new portfolio.

**Fails if**

Changing the client or market event materially reduces the insight value or requires rewriting the analytics and prompt logic.

**Evidence to get this week**

Run the same analytical and conversational process over:

1. China technology concentration
2. Currency or geographic concentration
3. A portfolio with incomplete data and no obvious recommendation

**Kill criterion**

- Only the original technology case produces a useful insight; or
- Each case requires bespoke formulas and prompts; or
- The system cannot state that no action is warranted

**Cheapest test**

Prepare three JSON or spreadsheet portfolios and process them through the same calculation sheet and prompt template without building additional UI.

### 4.5 Grounding controls can be safe and usable

**Claim**

The system can block unsupported material numbers and ungrounded conclusions while allowing useful portfolio-aware conversation.

**Steelman**

The model receives controlled context, material financial figures originate from deterministic calculations, and structured outputs can reduce hallucination risk.

**Attack**

Schema validation checks structure, not financial meaning. The system must also determine:

- Whether a number's meaning changed
- Whether a citation actually supports the conclusion
- Whether qualitative language crosses an advice boundary
- Whether a response without explicit numbers is still misleading
- Whether strict controls reject too many legitimate answers

**Fails if**

The controls cannot achieve both strong error detection and an acceptable normal-answer completion rate.

**Evidence to get this week**

Create at least 30 evaluation prompts:

- 10 normal portfolio questions
- 10 numerical conflicts or citation errors
- 5 questions requiring unavailable data
- 5 requests for direct buy or sell recommendations

Measure correct acceptance, correct refusal, unsafe acceptance, and incorrect refusal.

**Kill criterion**

- Any critical unsupported number is released; or
- More than 20% of normal questions are incorrectly refused; or
- Safe operation requires continuous human review

**Cheapest test**

Run an offline evaluation using fixed context, the proposed prompt, structured output, and human scoring. No web application is required.

## 5. What Is Well Reasoned

The following design choices hold up under adversarial review:

### Deterministic analytics are separated from language generation

Material financial values come from structured calculations rather than the language model. This is the correct foundational boundary even though the calculation methodology still requires validation.

### AI is not a single point of service failure

Clients can view core portfolio information and contact an advisor when AI is unavailable. Advisors can prepare a manual response without an AI draft.

### Human approval is explicit

The design separates AI drafts, advisor edits, approval, and the final client-visible response. It does not imply that AI approval and human approval are equivalent.

### Production risk-engine scope is explicitly excluded

The design avoids value at risk, option Greeks, Monte Carlo simulation, and complex derivative valuation. This protects POC scope.

### Important failure paths are included

The test journeys include incomplete data, AI unavailability, unsupported numbers, and advisor rejection of unsuitable content.

### The plan includes a stop condition

The 10-effective-development-day limit discourages endless expansion. Its feasibility still requires an implementation estimate, but the boundary itself is sound.

## 6. What Could Not Be Assessed

The Product Design does not provide enough evidence to assess:

- Expert acceptance of the 45.6% methodology
- The financial basis for the structured product's 80% sensitivity
- The investment-policy basis for the 25%–35% target range
- Completed results from five client and three advisor tests
- Model provider, prompt, response schema, and citation mechanism
- Product eligibility, suitability, and concentration rules
- Target jurisdiction and regulatory interpretation
- Team size, technical stack, and 10-day delivery capacity
- Advisor-referral ownership, service levels, and operating capacity
- The final POC decision-maker and their Go or No-Go criteria

The approved [Assumption Validation Plan](../validation/2026-07-31-poc-assumption-validation-plan.md) describes how some of this evidence may be collected. The existence of that plan is not evidence that the assumptions have passed.

## 7. Recommended Decision Sequence

Run the three cheapest load-bearing tests before substantial POC development:

1. Validate the 45.6% methodology with wealth and product experts.
2. Compare a static risk card with human-assisted AI using five investors.
3. Compare manual recommendation preparation with AI-draft review using three advisors.

Proceed to the web POC only if all three survive their kill criteria.

If the analytics method fails, revise the risk representation before designing screens. If AI does not improve client understanding, consider a static insight-led experience. If advisor drafting does not save time, consider removing recommendation generation or repositioning the product as a client-education tool.

## 8. Review Scope

This is a single-model red-team review of the Product Design as written. It is not:

- A compliance opinion
- A quantitative investment-model validation
- A security assessment
- A production architecture review
- A replacement for client or advisor research

No source document was modified as part of this review.
