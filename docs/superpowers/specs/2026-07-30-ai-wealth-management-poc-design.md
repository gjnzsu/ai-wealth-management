# AI Wealth Management Proof of Concept — Product Design

**Date:** July 30, 2026

**Status:** Approved for implementation planning

**Document language:** English

**Product interface language:** Simplified Chinese

## 1. Executive Summary

This proof of concept (POC) demonstrates an AI-assisted wealth management experience inspired by the product principles behind OCBC WoW, without attempting to reproduce OCBC's product or build a production banking platform.

The POC connects four capabilities into one end-to-end journey:

1. A client wealth dashboard
2. Portfolio-aware AI conversations
3. Market-event impact cards
4. Human wealth-advisor referral and review

The primary scenario features a fictional balanced-risk, high-net-worth client whose apparent China technology allocation is 28%, while look-through analysis reveals an effective exposure of approximately 45.6%. A simulated China technology market decline triggers a risk alert. The client explores the risk, discusses it with AI, and requests advisor support. AI prepares a grounded recommendation draft for the advisor, but the advisor remains responsible for modifying, approving, and sending the final recommendation.

AI is an enhancement layer, not a dependency for core service. If AI is unavailable, the client can still view portfolio and risk information, contact an advisor, and receive a manually prepared response.

## 2. POC Goal

The POC must determine whether the following value proposition is credible:

> Using a client's actual portfolio structure, AI can help identify hidden concentration risk, explain market impact in language the client can understand, and transfer the client's needs and a grounded recommendation draft to a human wealth advisor for review.

The POC validates three hypotheses:

Before implementation, the team may test these hypotheses using the lower-cost experiments defined in the [POC Assumption Validation Plan](../../validation/2026-07-31-poc-assumption-validation-plan.md). Evidence from that study may result in a Go, Revise, or Stop decision for this Product Design.

### 2.1 Analytical value

Look-through portfolio analysis reveals risks that are not visible in a conventional asset-allocation dashboard.

### 2.2 Interaction value

A portfolio-aware conversation helps a client understand concentration and market risk more effectively than a static report alone.

### 2.3 Service value

AI can turn a client's questions and preferences into a structured, actionable advisor-service opportunity while preserving human accountability.

## 3. Primary Users

### 3.1 Client

A fictional high-net-worth client named Mr. Chen:

- Investable assets: CNY 10 million
- Risk profile: Balanced
- Objective: Long-term capital growth with controlled drawdowns
- Indicative China technology exposure range: 25%–35%
- Preference: Retain selected technology growth exposure without accepting excessive concentration

### 3.2 Wealth advisor

A human advisor who:

- Reviews client portfolios and risk signals
- Understands client concerns and intent
- Reviews AI-generated recommendation drafts
- Accepts, edits, or rejects AI suggestions
- Sends the final human-approved recommendation to the client

## 4. Product Approach

The approved approach is an **insight-led, dual-sided workflow**.

The client journey starts with a portfolio insight rather than a blank chat interface. The AI conversation is grounded in a visible portfolio issue, and the workflow ends with advisor review and a response to the client.

The end-to-end flow is:

```text
Client wealth dashboard
→ Technology concentration alert
→ Look-through exposure analysis
→ Portfolio-aware AI conversation
→ Advisor-support request
→ Advisor client 360 view
→ AI-generated recommendation draft
→ Human review and approval
→ Client receives the approved recommendation
```

This approach was selected over:

- A chat-first experience, which would hide too much financial information inside conversation history
- An advisor-first experience, which would weaken the client-facing value proposition

## 5. Delivery Form

The POC will be a single desktop-first web application.

It will not include a native mobile application or require mobile-device simulation.

The two primary application areas are:

```text
/client   Client wealth portal
/advisor  Wealth advisor workspace
```

A demonstration role switcher will allow the presenter to move between the client and advisor views without implementing real authentication.

Basic responsive behavior may be implemented where convenient, but mobile optimization is not an acceptance criterion.

## 6. Functional Scope

### 6.1 Client web experience

#### Wealth dashboard

- Total portfolio value
- Portfolio return and simulated daily change
- High-level asset allocation
- Highest-priority portfolio risk
- Portfolio-relevant market-event card

#### Portfolio look-through

- Apparent versus effective China technology exposure
- Direct and indirect exposure sources
- Fund and ETF underlying holdings
- Duplicate underlying positions
- Structured-product scenario exposure
- Concentration by security, sector, geography, and currency where supported by the sample data

#### Portfolio-aware AI assistant

- Automatically receives the current client, portfolio, and market-event context
- Supports suggested prompts and free-form follow-up questions
- Explains calculated values without recalculating them
- Cites the portfolio data or controlled research content used
- Links explanations to relevant holdings or risk sources
- Distinguishes educational analysis from advisor-approved recommendations

#### Advisor support

- Summarizes the client's concern
- Captures the client's preferences and constraints
- Shows configuration directions as pending advisor review
- Allows the client to request advisor follow-up

#### Advisor response

- Shows only the human-approved recommendation
- Compares the current and proposed target allocations
- Allows the client to ask a follow-up question or request a meeting
- Does not execute a trade

### 6.2 Advisor web experience

#### Client opportunity list

- Prioritizes opportunities by risk severity and client intent
- Shows the concentration alert, simulated portfolio impact, and follow-up status

#### Client 360

- Client profile and risk classification
- Investment objective and relevant constraints
- Portfolio holdings and look-through exposure
- Market-event impact
- Client-AI conversation summary
- Client-stated preferences and concerns

#### AI recommendation draft

- Proposed risk-reduction direction
- Target allocation range
- Candidate asset classes or sample products
- Rationale for each recommendation
- Suitability and policy reminders

#### Human review and send

- Accept, edit, or reject AI-generated content
- Replace an unsuitable product or asset class
- Add advisor reasoning
- Approve and send the final recommendation
- Preserve the distinction between the original AI draft and the final advisor version

## 7. AI and Human Responsibility Model

Both client and advisor experiences use the same underlying portfolio facts and calculated analytics, but they have different purposes and permissions.

```text
Shared portfolio facts and analytics
              ↓
     ┌────────┴────────┐
Client AI          Advisor AI copilot
Explanation        Recommendation draft
     └────────┬────────┘
              ↓
       Human advisor review
              ↓
      Approved client response
```

### 7.1 Client AI responsibilities

- Explain portfolio risks and market impact
- Answer grounded follow-up questions
- Explain direct, indirect, and duplicate exposures
- Present possible allocation directions for discussion
- Identify when advisor support is appropriate

The client AI must not present its output as a formally approved personalized investment recommendation.

### 7.2 Advisor AI responsibilities

The advisor copilot may prepare a draft using:

- Portfolio analytics
- Client risk profile and objectives
- Client conversation intent
- Controlled bank research views
- Sample product universe
- Sample suitability and concentration rules
- Liquidity, currency, and time-horizon constraints

### 7.3 Advisor responsibilities

- Apply judgment
- Accept, edit, or reject the draft
- Remove unsuitable products
- Add contextual and relationship knowledge
- Approve the final content
- Remain accountable for what is sent to the client

The formal recommendation is therefore derived from:

```text
Calculated portfolio analytics
+ Client profile and conversation intent
+ Controlled research and product rules
+ AI-generated draft
+ Human advisor judgment and approval
```

## 8. Data and Analytics Design

### 8.1 Controlled sample data

The POC uses controlled, simulated data:

- One fictional client profile
- Direct holdings
- Fund and ETF holdings with underlying weights
- One structured product with a simplified exposure mapping
- Simulated current and pre-event market prices
- One controlled China technology market event
- A small set of simulated bank research views
- A small sample product or asset-class universe

The POC may optionally display delayed market data from one external provider, but real-time data is not required for completion.

### 8.2 Lightweight portfolio analytics module

The POC will not build a production risk engine.

It will include a lightweight, deterministic portfolio analytics module containing only the calculations required by the approved demonstration:

- Portfolio market-value aggregation
- Apparent asset allocation
- Fund and ETF look-through
- Simplified structured-product exposure mapping
- Security and sector concentration
- Duplicate underlying positions
- Effective China technology exposure
- Simulated market-event profit and loss
- Position contribution to simulated portfolio impact

For fund look-through:

```text
Indirect exposure = Fund market value × Underlying security weight
```

For the structured product:

```text
Scenario exposure = Notional amount × Underlying allocation × Predefined sensitivity
```

The structured-product result must be labeled as a simplified scenario estimate. The POC does not implement valuation models, option Greeks, value at risk, correlation matrices, or Monte Carlo simulation.

All material financial figures shown by the product must originate from structured data and deterministic calculations, not from the language model.

## 9. Sample Portfolio and Market Event

### 9.1 Sample portfolio

| Holding | Market value |
|---|---:|
| Cash | CNY 1.50 million |
| Bond fund | CNY 2.00 million |
| Global balanced fund | CNY 2.00 million |
| Tencent shares | CNY 0.80 million |
| Alibaba shares | CNY 0.70 million |
| China technology ETF | CNY 1.30 million |
| Technology-linked structured product | CNY 1.70 million |
| **Total** | **CNY 10.00 million** |

The apparent technology allocation is:

```text
Tencent                         CNY 0.80 million
+ Alibaba                       CNY 0.70 million
+ China technology ETF          CNY 1.30 million
= Apparent technology exposure  CNY 2.80 million, or 28%
```

The POC uses the following controlled exposure mapping:

| Exposure source | Calculation | Effective exposure |
|---|---:|---:|
| Direct Tencent and Alibaba holdings | CNY 0.80m + CNY 0.70m | CNY 1.50m |
| China technology ETF | CNY 1.30m × 100% | CNY 1.30m |
| China technology holdings inside the global balanced fund | CNY 2.00m × 20% | CNY 0.40m |
| Technology-linked structured product scenario exposure | CNY 1.70m × 80% predefined sensitivity | CNY 1.36m |
| **Total effective China technology exposure** |  | **CNY 4.56m, or 45.6%** |

The ETF's underlying holdings overlap with the client's direct positions. This overlap explains part of the concentration but is not added again to the 45.6% total. The structured-product sensitivity and the client's 25%–35% indicative range are POC scenario assumptions, not production valuation results or real investment advice.

### 9.2 Simulated market event

The controlled event is:

> Chinese large-cap technology stocks decline following a combination of changing regulatory expectations and weakness in global technology markets.

The sample scenario applies:

- Tencent: -10%
- Alibaba: -8%
- China technology ETF: -9%
- Global balanced fund: -2%
- Structured-product scenario estimate: -7%

The resulting simulated portfolio impact is approximately -4%, with most of the loss attributable to overlapping China technology exposure.

## 10. AI Data Flow and Grounding

The language model does not receive unrestricted database access. It receives a controlled context package:

```text
Client question
+ Calculated portfolio metrics
+ Relevant holdings
+ Current controlled market event
+ Relevant controlled research
+ Client risk profile
```

The model is responsible for language, explanation, summarization, and draft generation. It is not responsible for calculating portfolio values, exposure percentages, or impact contributions.

Client AI responses should use a structured output containing:

- Answer text
- Key conclusions
- Supporting portfolio or research references
- Suggested follow-up questions
- Advisor-referral recommendation

Advisor draft generation additionally receives:

- Client intent and concern summary
- Sample product or asset-class candidates
- Sample suitability and concentration constraints

If an AI response contains an unsupported material number or lacks required grounding, the response must not be displayed as a trusted answer.

## 11. Graceful Degradation

AI is optional for core product availability.

### 11.1 When AI is available

```text
Controlled data
→ Lightweight portfolio analytics
→ Dashboard and risk cards
→ AI explanation and recommendation draft
→ Advisor review
→ Client response
```

### 11.2 When AI is unavailable

```text
Controlled data
→ Lightweight portfolio analytics
→ Dashboard and risk cards
→ Contact advisor
→ Manual advisor response
```

The following remain available without AI:

- Portfolio value and return
- Asset allocation
- Look-through exposure
- Concentration indicators
- Market-event impact data
- Controlled research cards
- Advisor contact and support request
- Advisor access to client facts and analytics
- Manual advisor recommendation creation and delivery

The following become unavailable:

- Free-form AI conversation
- AI-generated natural-language explanation
- Automatic conversation summary
- AI-generated advisor recommendation draft

The client-facing fallback message should communicate that portfolio information remains available and offer advisor contact. The advisor-facing fallback should allow manual recommendation creation.

AI unavailability must not result in a blank page, an indefinite loading state, or a blocked advisor-referral journey.

## 12. Page and Workflow States

### 12.1 Routes

Client:

- `/client`
- `/client/portfolio`
- `/client/assistant`
- `/client/advice`

Advisor:

- `/advisor`
- `/advisor/client/chen`
- `/advisor/client/chen/advice`

### 12.2 Advisor-referral state model

```text
Not requested
→ Submitted
→ Advisor reviewing
→ Recommendation ready
→ Sent to client
```

Only the advisor action **Review and send** can move a recommendation into the client-visible final state.

### 12.3 AI state model

- Available
- Generating
- Failed with retry available
- Unavailable with advisor referral available

### 12.4 Data-quality states

- Complete look-through
- Partial look-through with coverage disclosure
- Delayed market data with timestamp
- Missing research view
- Simplified structured-product scenario estimate

The application must not imply complete precision when source data is incomplete.

## 13. Key Test Journeys

### 13.1 Journey 1 — AI-enabled end-to-end client and advisor workflow (P0)

**Purpose:** Prove the primary business value chain.

**Steps:**

1. The client opens the wealth dashboard.
2. The client sees a China technology concentration alert.
3. The client opens portfolio look-through.
4. The client compares 28% apparent exposure with approximately 45.6% effective exposure.
5. The client asks why the effective exposure is higher.
6. AI explains direct holdings, ETF overlap, fund look-through, and structured-product sensitivity.
7. The client asks how to reduce risk without exiting technology completely.
8. AI presents discussion directions and recommends advisor support.
9. The client selects preferences and submits an advisor-support request.
10. The advisor opens the opportunity and reviews the client facts, conversation summary, and AI draft.
11. The advisor modifies and approves the recommendation.
12. The client views the human-approved recommendation.

**Expected results:**

- All material numbers match deterministic analytics.
- AI responses contain supporting references.
- The AI draft is not treated as an approved recommendation.
- The final response reflects advisor edits.
- The journey completes in five minutes or less.

### 13.2 Journey 2 — AI unavailable with successful human referral (P0)

**Purpose:** Prove that AI is not a single point of failure.

**Steps:**

1. AI is intentionally disabled.
2. The client opens the dashboard and portfolio look-through.
3. The client attempts to access the assistant.
4. The product communicates that AI is unavailable.
5. The client submits an advisor-support request.
6. The advisor receives the request.
7. The advisor reviews portfolio facts and analytics.
8. The advisor manually creates and sends a recommendation.
9. The client views the advisor response.

**Expected results:**

- Core portfolio information remains available.
- No blank or indefinitely loading interface appears.
- The client can contact the advisor.
- The advisor can respond without an AI draft.
- AI recovery is not required to complete the journey.

### 13.3 Journey 3 — Advisor rejects or materially edits the AI draft (P0)

**Purpose:** Prove human control and accountability.

**Steps:**

1. AI generates a recommendation draft.
2. The advisor reviews the draft.
3. The advisor identifies a candidate that conflicts with the client's liquidity needs.
4. The advisor rejects that candidate.
5. The advisor substitutes an asset class or sample product.
6. The advisor adds a human explanation.
7. The advisor approves and sends the revised recommendation.
8. The client views the final version.

**Expected results:**

- Every AI suggestion can be accepted, edited, or rejected.
- The unsuitable candidate is absent from the client-visible result.
- The original AI draft and final advisor version remain distinguishable.
- The client sees only the approved result.

### 13.4 Journey 4 — Incomplete underlying holdings data (P1)

**Purpose:** Prevent false precision.

**Steps:**

1. A sample fund is configured with incomplete underlying holdings.
2. The client opens portfolio look-through.
3. The product calculates the known portion of exposure.
4. The client asks whether the result includes the full fund.
5. AI explains the data-coverage limitation.

**Expected results:**

- The product displays partial-look-through status or data coverage.
- The exposure is not presented as completely precise.
- AI does not infer unknown holdings.
- The client can still review known risks and contact an advisor.

### 13.5 Journey 5 — Unsupported AI number or grounding conflict (P1)

**Purpose:** Prevent fabricated financial figures.

**Steps:**

1. The AI layer is made to return an exposure value that conflicts with the analytics result.
2. The AI gateway validates the response against the supplied portfolio facts.
3. The response fails validation.
4. The client receives a safe fallback instead of the conflicting answer.

**Expected results:**

- The unsupported value is not displayed.
- The deterministic 45.6% result remains visible.
- The client can retry or contact an advisor.
- The validation failure is logged for diagnosis.

## 14. Definition of Done

The POC is complete when the application can reliably demonstrate:

1. One fictional balanced-risk, high-net-worth client
2. One portfolio containing stocks, funds or ETFs, and a structured product
3. One controlled China technology market event
4. Apparent and look-through exposure calculations
5. A client-facing risk alert
6. Grounded portfolio-aware AI questions and answers
7. An advisor-support request
8. An advisor view containing client intent and an AI draft
9. Advisor editing, approval, and delivery
10. Client access to the final human-approved recommendation
11. Successful manual advisor referral when AI is disabled
12. A repeatable end-to-end demonstration lasting no more than five minutes

Before the POC is declared complete:

- Journey 1 must pass five consecutive times.
- Journey 2 must pass with AI fully disabled.
- Journey 3 must demonstrate human override.
- Journey 4 must not produce false precision.
- Journey 5 must not expose unsupported financial figures.

## 15. Stop Conditions

The POC uses a dual stop condition:

> Stop when the acceptance criteria are met or after 10 effective development days, whichever occurs first.

If the acceptance criteria are not met after 10 effective development days, feature work stops and the team evaluates whether:

- The scope is too large
- The data model or AI approach is not viable
- A second, narrower POC is justified

The POC must not continue expanding merely because the interface or feature set could be improved.

## 16. Explicit Non-Goals

The POC will not include:

- Real bank authentication
- Real client accounts or holdings
- Trade execution or order management
- Full KYC, AML, or suitability workflows
- Production-grade entitlements or audit infrastructure
- Multi-client, multi-advisor, or organizational administration
- A complete bank product shelf
- Production market-data or news licensing
- A production risk engine
- Complex derivative valuation
- Value at risk, Greeks, or Monte Carlo analysis
- AI avatars or voice interaction
- Native mobile applications
- Multilingual interfaces
- App-store distribution
- Production high availability or disaster recovery

## 17. POC Deliverables

The completed POC consists of:

- One runnable Chinese-language web application
- Client and advisor web views
- One controlled demonstration dataset and market-event story
- One five-minute demonstration script
- A documented list of known limitations
- Recommendations for a possible next phase

## 18. Success Principle

The POC stops when it can repeatedly prove this closed loop:

> AI-supported risk discovery → client understanding → human advisor review → client receives an approved recommendation.

It does not continue until it resembles a production banking platform.
