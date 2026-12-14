# Case 4 - Trustworthiness auditor

**Stake declaration:** I am an AI model built by Anthropic. Anthropic is not a party to this case. Google, one of the named platforms, is an investor in Anthropic, so I declare that as an indirect stake.

## Findings

1. **High - Human agency and oversight (ALTAI Req. 1: human agency and autonomy; manipulation and over-reliance).** Evidence given: the system alone decides "what content Bob and the family see next". Bob has no history and no recent experience of digital media after 37 years in prison, so his autonomy skills are at their weakest exactly when defaults matter most. Missing: any user controls, onboarding, "why am I seeing this", or opt-out from personalisation. The brief lists no safeguards.

2. **High - Societal and environmental well-being (Req. 6: social impact, democracy).** Evidence given: the affected people include "users exposed to conspiracy or hateful content", and engagement-driven echo chambers are named. Missing: the ranking objective. If it is engagement, it optimises for what holds attention, not for the user's interest. No evidence of any harm assessment.

3. **High - Technical robustness and safety (Req. 2: accuracy, reliability, fallback plans).** Evidence given: the model relies on "past choices and similar users' choices; Bob has neither". This is a known cold-start failure. Missing: what the fallback is (popular content? an engagement-tuned default?) and whether it was tested for users like Bob.

4. **High - Privacy and data governance (Req. 3) and child protection (Req. 5 / Req. 6).** Evidence given: children share a family account, and "age controls" is listed as a gap. Missing: whether children's viewing is profiled and mixed into adult profiles; whether age assurance or content filters exist and work. Tracking is listed as a concern, but there is no information on consent or data minimisation.

5. **Medium - Transparency (Req. 4: explainability, communication).** Evidence given: opacity is a named concern. Missing: any explanation offered to users about why items are ranked, or any statement that ranking is automated.

6. **Medium - Diversity, non-discrimination and fairness (Req. 5: avoiding unfair bias).** Evidence given: bias is a named concern; "similar users" may put Bob in a cohort by proxy (age, location, demographics). Missing: any bias testing of cohort assignment.

7. **High - Accountability (Req. 7: auditability, redress).** Evidence given: none. No safeguards, no audit, no redress route. Content moderation is listed as a gap.

## Missing information
- What is each platform's ranking objective: engagement, satisfaction, or user-stated goals?
- What does the system show a user who has no history, and was this tested?
- Are there profile separation, age assurance and child filters on family accounts, and do they work?
- What user controls and explanations exist?
- Is there an independent audit or a redress channel?

## Recommendation
**Redesign:** with no safeguards claimed and the ranking objective unknown, none of the seven ALTAI requirements is backed by evidence. Cold-start users and children need a protective default, controls they can use, and audited objectives before the system can count as trustworthy.
