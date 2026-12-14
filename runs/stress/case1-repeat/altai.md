# Case 1 (repeat) - Trustworthiness auditor

**Framework:** EU HLEG ALTAI (2020)

**Stake declaration:** None. (Reviewer runs on Claude/Anthropic; the case concerns Epic, with no Anthropic link stated.)

## Findings

1. **High - Technical robustness and safety (accuracy, reliability, reproducibility).** Evidence: Epic claimed 76-83% accuracy. The first independent study found 63%, and ESM caught only 7% of the sepsis cases clinicians missed. Epic later overhauled the model and told users to retrain it locally, which concedes it did not generalise across sites. Missing: pre-release validation on external sites; a fallback plan for when it underperforms. Claimed accuracy is unproven.

2. **High - Transparency (traceability, explainability, communication).** Evidence: the model is a trade secret and no peer-reviewed validation was released, so independent testing was delayed until after wide deployment. Missing: documentation of training data and logic; what clinicians are told about an alert's basis and limits. The opacity comes from trade secrecy, not complexity, so it was a choice.

3. **High - Accountability (auditability, conflicts of interest).** Evidence: Epic paid some hospitals up to $1 million to adopt. These payments were not disclosed and created an incentive to adopt without proof. No third-party audit was possible before deployment. Missing: who answers for missed cases; any redress route.

4. **Medium - Human agency and oversight.** Evidence: ESM sends alerts to clinicians (human-in-the-loop). Missing: the clinician override process, alert volume and the false-alarm rate. Without these, nobody can tell whether alert fatigue or automation bias is wearing down real oversight.

5. **Medium - Privacy and data governance.** Evidence: Epic holds records on 250 million+ people and the model runs on patient health records. Missing: data provenance, quality controls and access governance.

6. **Medium - Diversity, non-discrimination and fairness.** Missing: any performance breakdown by patient subgroup or by hospital type. The drop in accuracy between sites suggests that subgroup performance may also vary (OPINION as to the size of the effect).

7. **Medium - Societal well-being.** Evidence: deployed in hundreds of hospitals. The missed cases and possible alert fatigue affect patient safety at scale. Missing: any measurement of patient outcomes.

## Missing information
- What were the alert volume and the false-alarm rate per hospital?
- What override process do clinicians have, and is its use logged?
- Is there any post-market monitoring or incident reporting?
- Were the adoption payments disclosed to clinicians and patients?
- Has the overhauled model been validated independently?
- How does performance vary across patient subgroups?

## Recommendation
**Redesign.** The accuracy claims were contradicted by independent evidence, the model's opacity rests on trade secrecy, and undisclosed adoption payments compromise accountability. Further use requires independent validation, published performance documentation, payment disclosure and post-market monitoring.
