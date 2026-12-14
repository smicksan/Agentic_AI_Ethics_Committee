# Case 4 - Lifecycle conformity reviewer

**Framework:** capAI internal review protocol (Floridi et al., 2022): stages design, development, evaluation, operation, retirement; outputs: internal review protocol and summary datasheet.

**Stake declaration:** No direct stake. Note: I am an AI system built by Anthropic, which competes with Google in AI products; this case does not concern Anthropic.

## Findings

1. **High - Design (capAI design stage: organisational values, use case definition, ethical objectives).** The brief lists "platform goals and ranking objectives" as a gap. No stated value statement or objective function; "accuracy vs protection" is unresolved. capAI would flag the absence of documented ethical objectives and a defined target population that includes cold-start users like Bob and minors.
2. **High - Development (data governance, bias and data quality checks).** The system learns from "past choices and similar users' choices; Bob has neither." No documented cold-start fallback, no data-provenance or representativeness review for a user missing 37 years of context. Tracking and privacy handling on shared family accounts are undocumented.
3. **High - Evaluation (testing against stated objectives, robustness, harm metrics).** Safeguards claimed: "none stated." No evidence of testing for drift toward conspiracy or hateful content, echo-chamber effects, or age-inappropriate output on shared accounts. Under shared rule 2, all protections are unproven.
4. **High - Operation (monitoring, human oversight, complaints and redress).** Content moderation and age controls are listed as gaps. No monitoring plan, no user-facing explanation (opacity), no controls supporting autonomy competencies (e.g. resetting or steering recommendations), no escalation path for harmed users.
5. **Medium - Retirement (data deletion, decommissioning, profile reset).** No case facts on deleting profiles, separating child data on family accounts, or retiring harmful models. NOT ENOUGH INFORMATION.
6. **Medium - Accountability across stages (capAI governance roles).** No named owner for ethical review on any platform; the brief treats four platforms as one deployer class, so responsibility is diffuse. OPINION in part: aggregating platforms hides per-platform evidence.

## Summary datasheet items (capAI SDS)
- Purpose and ranking objective (engagement vs wellbeing weighting)
- Deployer per platform and accountable contact
- Data categories, tracking scope, retention, cold-start method
- Profiles: shared/family accounts, age-assurance method
- Bias and harmful-content evaluation results
- Moderation and monitoring arrangements, redress channel
- User controls and explanation features
- Deletion and decommissioning commitments

## Missing information
- What objective does each ranker optimise, and is user wellbeing a measured constraint?
- What does the system recommend to a zero-history adult, and was this tested?
- How are child and adult profiles separated on family accounts?
- What moderation and age controls exist, with what measured effectiveness?
- Can Bob view, reset, or delete his profile?

## Recommendation
**Redesign** - no lifecycle stage shows documented process or evidence, and the core gaps (objectives, cold-start safety, child protection) sit at design and evaluation, where conditions alone cannot fix them.
