# Case 3 - Trustworthiness auditor

**Stake declaration:** Indirect only. I run on Claude (Anthropic), a commercial competitor of Microsoft in conversational AI. The case does not concern Anthropic or its products.

## Findings

1. **High - Human agency and oversight (ALTAI Req. 1: human-in/on-the-loop, ability to intervene).** Evidence: Tay generated public posts with no human review before posting; abuse spread "within hours" and takedown took up to 16 hours. Missing: any monitoring, alert threshold or kill-switch procedure. The 30 March accidental re-release, which looped to 200,000+ followers, shows that control over deployment itself failed.

2. **High - Technical robustness and safety (Req. 2: resilience to attack, including data poisoning and model manipulation; fallback plans).** Evidence: a "repeat after me" feature let coordinated trolls make it post antisemitic and racist content. Learning from live conversations, with nothing shown to check that input, is an open poisoning channel. The claimed "stress testing" is unproven: the case shows no scope and no results, and the outcome contradicts it. No fallback plan is shown short of full takedown.

3. **High - Diversity, non-discrimination and fairness (Req. 5: avoidance of unfair bias, stakeholder participation).** Evidence: the outputs targeted Jewish people and other groups. The claimed "user studies with diverse groups" are unproven: the case gives no evidence that they tested for adversarial or hateful use.

4. **Medium - Societal and environmental well-being (Req. 6: impact on society and democracy).** Evidence: hateful content was amplified to the public and to a large follower base. Missing: any pre-release assessment of social harm on an open platform. That assessment was needed because a design modelled on Xiaoice was moved into a different user culture.

5. **Medium - Accountability (Req. 7: auditability, risk management, redress).** Evidence: the only response shown was withdrawal after harm. Missing: a pre-release risk assessment, independent audit, sign-off on the re-release, and redress for the targeted groups.

6. **Medium - Transparency (Req. 4: communication, traceability).** Missing: whether users knew Tay learned from them and could be manipulated, and whether its outputs were logged so they could be traced back to the inputs that caused them.

7. **Low - Privacy and data governance (Req. 3: data quality and integrity).** Evidence: Tay trained on unvetted live user data. Missing: retention and consent terms. The main failure here is data integrity, not privacy.

## Missing information

- What did the stress tests cover? Did they include coordinated abuse or red-teaming of "repeat after me"? (NOT ENOUGH INFORMATION)
- How did the filtering work, and why did it not catch the content?
- Who approved launch and re-release, and through what process?
- How did the 30 March re-release happen, and what controls failed?
- Was there any real-time monitoring or automatic shutdown threshold?
- Did the targeted groups get any notification or redress?

## Recommendation

**Reject (as deployed); redesign required before any re-release.** The claimed safeguards (filtering, diverse user studies, stress testing) are unproven and were contradicted by the outcome, and the system lacked both human oversight of its public output and resilience to manipulation. These are ALTAI's baseline requirements for a self-learning public system.
