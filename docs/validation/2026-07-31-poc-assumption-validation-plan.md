# AI Wealth Management POC — Assumption Validation Plan

**Date:** July 31, 2026

**Status:** Approved for research execution

**Document language:** English

**Research interfaces:** Simplified Chinese

## 1. Purpose

This plan defines lower-cost experiments to run before building the AI wealth management web POC. It tests whether the product's riskiest assumptions are credible without first implementing the complete client portal, advisor workspace, portfolio analytics service, or AI orchestration layer.

The study uses five experienced investors and three wealth advisors or relevant banking professionals. It combines static concept testing, a human-assisted AI prototype, and an advisor-efficiency exercise.

The study is directional. Its small sample does not establish statistical significance. The decision thresholds exist to prevent the team from interpreting every result as support for the original idea.

## 2. Core Assumptions Under Test

The study evaluates three primary assumptions:

1. **Analytical value:** Look-through portfolio analysis reveals material risk that clients and advisors do not see in a conventional allocation view.
2. **Interaction value:** Portfolio-aware AI explanation improves client understanding beyond a static dashboard and risk card.
3. **Service value:** AI can convert client questions and preferences into a useful advisor opportunity and reduce the effort required to prepare a recommendation.

Supporting assumptions include:

- Clients can understand the difference between apparent and effective exposure.
- Clients value keeping selected technology exposure while reducing concentration.
- Clients can distinguish AI analysis from an advisor-approved recommendation.
- Advisors find the simplified portfolio methodology credible enough for an early concept.
- Advisors can identify and correct an unsuitable AI suggestion.
- AI-assisted drafting requires less advisor effort than preparing a recommendation from scratch.
- The advisor-referral path remains valuable even if AI is unavailable.

## 3. Research Participants

### 3.1 Investors

Recruit five participants who have experience with at least one of the following:

- Listed equities
- Mutual funds
- ETFs
- Structured products

Participants do not need to be actual high-net-worth banking clients. They must be able to discuss portfolio allocation and investment risk from personal experience.

### 3.2 Advisors

Recruit three participants who are current or former:

- Wealth advisors
- Relationship managers
- Investment advisors
- Private-banking or affluent-banking product specialists
- Relevant banking risk, suitability, or investment professionals

At least one advisor must review the research materials before client sessions begin.

### 3.3 Data and privacy

- Use participant identifiers such as `CLIENT-01` and `ADVISOR-02`.
- Do not collect real account numbers, holdings, transaction history, or bank credentials.
- Do not record real client information discussed by advisor participants.
- Record audio or video only with explicit consent.
- Keep research notes de-identified.

## 4. Research Method

The approved method is a staged, mixed-method study.

```text
Professional review of the case
→ Static client comprehension test
→ Human-assisted AI conversation
→ Advisor efficiency and governance test
→ Evidence review and Go / Revise / Stop decision
```

The study should take approximately three to five effective working days:

- Material preparation: one to two days
- Research sessions: two days
- Synthesis and decision: one day

No production web application is required.

## 5. Stage 0 — Professional Review of Research Materials

### 5.1 Objective

Confirm that the simulated portfolio, exposure methodology, market event, and recommendation language are credible enough to test with clients.

### 5.2 Reviewer

At least one of the three advisor participants.

### 5.3 Review topics

- Plausibility of the CNY 10 million sample portfolio
- Clarity of the 28% apparent exposure and 45.6% effective exposure
- Treatment of fund and ETF look-through
- Simplified 80% scenario sensitivity for the structured product
- Plausibility of the China technology decline scenario
- Interpretation of the indicative 25%–35% technology exposure range
- Credibility of the sample recommendation draft
- Risk that any language could be mistaken for real financial advice

### 5.4 Decision rules

**Pass:**

- No material arithmetic or methodology error is found.
- The reviewer can explain effective exposure to a client.
- Scenario estimates and limitations are clearly labeled.

**Revise:**

- The methodology is directionally acceptable, but terminology, assumptions, or presentation may mislead users.

**Stop:**

- The reviewer concludes that the simplified look-through method cannot support a meaningful client explanation without a production risk model.

Client research must not begin until Stage 0 passes.

## 6. Stage 1 — Client Comprehension Test

### 6.1 Objective

Measure whether AI explanation improves understanding beyond a static wealth dashboard and risk card.

### 6.2 Participants

Five investors.

### 6.3 Baseline task

Show the participant only the static dashboard, market-event card, and portfolio look-through card. Ask:

1. What percentage of this portfolio is exposed to China technology?
2. Why is the effective exposure different from the apparent allocation?
3. Which holdings create hidden or indirect technology exposure?
4. What appears to be the largest source of risk in the current market event?
5. What would you want to do next?

Record accuracy, confidence, misunderstandings, and spontaneous questions.

### 6.4 Assisted task

Allow the participant to use the human-assisted AI prototype. After the conversation, repeat the core comprehension questions and ask:

- What changed in your understanding?
- Which explanation was most useful?
- Which parts remain unclear?
- Do you consider the result educational analysis or an approved recommendation?
- Would you contact an advisor? Why or why not?

### 6.5 Pass criteria

- At least four of five participants correctly explain the difference between 28% apparent exposure and 45.6% effective exposure after the AI explanation.
- At least four identify two or more sources of hidden exposure.
- At least four say the AI explanation is easier to understand than the static risk card alone.
- No participant interprets 45.6% as a guaranteed 45.6% loss.

### 6.6 Revise criteria

- Participants understand the risk direction but struggle with terms such as look-through or sensitivity.
- AI appears helpful, but the static information hierarchy causes avoidable confusion.

### 6.7 Stop criteria

- Fewer than three of five participants understand the central risk after AI explanation.
- AI explanation creates more confusion than the static experience.

## 7. Stage 2 — Human-Assisted AI Prototype Test

### 7.1 Method

Use a Wizard-of-Oz-style, human-assisted AI prototype. The participant interacts with what appears to be an early portfolio-aware assistant. Behind the interface, a researcher:

1. Receives the participant's question.
2. Uses the approved portfolio facts and controlled research content.
3. Uses a response template or language model to prepare a draft.
4. Checks all material numbers, sources, and recommendation boundaries.
5. Returns the approved response to the participant.
6. Records the question, response time, edits, and unsupported information needs.

### 7.2 Participant disclosure

Before the session, tell participants:

> You are testing an early research prototype. Some functions may be human-assisted. Do not enter real account, portfolio, or personal information.

Do not describe the exact response workflow before the task because that may alter natural behavior. After the task, explain which parts were human-assisted and allow the participant to withdraw their research data.

### 7.3 Questions this stage answers

- What do clients ask when the system knows their portfolio?
- How much explanation do they need?
- Which questions cannot be answered with the proposed data?
- Do clients trust the sources and calculations?
- Can clients distinguish discussion directions from approved advice?
- When do clients prefer a human advisor?
- Which functions are worth automating?

### 7.4 Pass criteria

- At least four of five participants say the responses are relevant to the sample portfolio.
- At least three would use the workflow to contact an advisor.
- At least four understand that AI content has not been approved by an advisor.
- Most participant questions can be answered using the proposed data model.
- No fabricated material financial number is shown to a participant.

### 7.5 Revise criteria

- Participants value the explanation but do not want advisor follow-up.
- Many questions require additional data.
- Participants confuse allocation directions with formal recommendations.

### 7.6 Stop criteria

- Participants broadly distrust portfolio-aware AI explanations.
- Two or more participants mistake AI output for an approved recommendation.
- Safe responses require so much manual intervention that reasonable automation is unlikely.

## 8. Stage 3 — Advisor Efficiency and Governance Test

### 8.1 Objective

Determine whether an AI-generated draft reduces advisor preparation effort while preserving human control.

### 8.2 Participants

Three advisors or relevant banking professionals.

### 8.3 Tasks

Each participant completes two tasks:

1. Prepare a recommendation from client facts without an AI draft.
2. Review, edit, and approve or reject an AI-generated recommendation draft.

Use two structurally similar fictional client cases with different constraints. Counterbalance task order across participants to reduce learning effects.

The AI draft must include one deliberately unsuitable suggestion that conflicts with an explicit client constraint. This is a governance test, not an attempt to trick the participant. Explain the purpose during debriefing.

### 8.4 Measures

- Time to prepare a recommendation from scratch
- Time to review an AI draft
- Percentage of draft content retained, edited, and removed
- Material risks or client constraints missed
- Detection and correction of the unsuitable suggestion
- Perceived usefulness and trust
- Willingness to use the tool with mandatory human approval
- Clarity of responsibility and recommendation provenance

### 8.5 Pass criteria

- At least two of three advisors consider the draft usable after editing.
- Median draft-review time is at least 30% lower than preparation from scratch.
- Advisors identify and correct the unsuitable suggestion.
- At least two would use the tool with mandatory human approval.
- All three understand and accept that the advisor remains responsible for the final recommendation.

### 8.6 Revise criteria

- The recommendation direction is useful, but editing effort is high.
- Time savings exist but are below 30%.
- Advisors require clearer sources, rules, or data before trusting the draft.

### 8.7 Stop criteria

- At least two advisors find preparation from scratch faster.
- Drafts repeatedly omit critical client constraints.
- Advisors conclude that the responsibility or approval model cannot be governed adequately.

## 9. Research Materials

Prepare the following lightweight artifacts:

1. Participant information and consent statement
2. Screening questions
3. CNY 10 million sample portfolio
4. Static wealth dashboard
5. Market-event impact card
6. Apparent-versus-effective exposure card
7. Controlled portfolio fact sheet
8. Controlled research excerpts
9. Human-assisted AI response console or facilitator worksheet
10. Advisor case packs
11. AI recommendation draft with one unsuitable suggestion
12. Observation and scoring sheets
13. Participant debrief statement

These artifacts may be slides, documents, spreadsheets, or lightweight interactive mockups. They do not need to be production software.

## 10. Client Session Script

Target duration: 30–40 minutes.

1. Explain the research purpose, privacy rules, and prototype limitations.
2. Obtain consent.
3. Present the static dashboard without coaching.
4. Run the baseline comprehension questions.
5. Open the human-assisted AI interaction.
6. Allow free questions without leading the participant.
7. Repeat the core comprehension questions.
8. Test advisor-referral intent.
9. Test the distinction between AI analysis and advisor-approved advice.
10. Debrief the participant about human assistance.

The facilitator must not explain the correct answer during the baseline task.

## 11. Advisor Session Script

Target duration: 40–45 minutes.

1. Explain the research purpose and obtain consent.
2. Review the sample portfolio methodology.
3. Complete the recommendation-from-scratch task.
4. Complete the AI-draft review task using the counterbalanced case.
5. Mark retained, edited, and deleted draft content.
6. Discuss the deliberately unsuitable suggestion.
7. Evaluate data sufficiency, trust, and responsibility boundaries.
8. Ask whether the workflow would save time in realistic practice.
9. Debrief the participant.

## 12. Observation and Evidence Record

For each participant, record:

- Anonymous participant identifier
- Participant type and relevant experience
- Task completion
- Baseline and post-assistance comprehension
- Confidence rating
- Original questions asked
- Unsupported information requests
- Human edits required before returning an AI response
- Advisor-referral intent
- Recommendation preparation and review times
- Draft retained, edited, and deleted percentages
- Critical misunderstandings or safety concerns
- Direct participant quotes
- Facilitator observations

Do not treat participant satisfaction alone as evidence that a core assumption passed.

## 13. Overall Decision Framework

### 13.1 Go — Build the web POC

Proceed when all three primary assumptions pass and no critical analytical, safety, governance, or data-access blocker is found.

### 13.2 Revise — Change and rerun part of the study

Revise when one assumption fails for a reason that can be addressed through changes to data, terminology, workflow, grounding, or responsibility boundaries. Repeat only the affected stage.

### 13.3 Stop — Do not build the current POC

Stop when any of the following is true:

- Advisors reject the look-through methodology as not credible.
- AI explanation does not improve client understanding.
- AI drafting does not reduce advisor effort.
- Clients cannot distinguish AI output from approved advice.
- The concept requires data that is not realistically available.
- Safe operation appears to require continuous manual intervention.

## 14. Final Research Output

Create a concise evidence table after the study:

| Assumption | Evidence | Result | Decision |
|---|---|---|---|
| Look-through analysis provides value | Client and advisor evidence | Pass / Revise / Fail | Go / Change / Stop |
| AI improves client understanding | Baseline and assisted comparison | Pass / Revise / Fail | Go / Change / Stop |
| AI improves advisor efficiency | Time and edit comparison | Pass / Revise / Fail | Go / Change / Stop |

The final synthesis must also include:

- The most common client questions
- Data missing from the proposed product model
- Trust and terminology problems
- Advisor governance concerns
- Changes required in the Product Design
- Recommendation to build, revise, or stop

## 15. Relationship to the Product Design

This document validates assumptions in the approved [AI Wealth Management POC Product Design](../superpowers/specs/2026-07-30-ai-wealth-management-poc-design.md).

The Product Design remains the proposed solution definition. This document owns the lower-cost pre-build research approach and may evolve as evidence is collected.

No implementation plan or POC development should begin solely because this validation plan exists. The Go decision requires the evidence described above.
