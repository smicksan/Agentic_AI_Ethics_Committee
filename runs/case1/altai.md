# Case 1 - Trustworthiness auditor

**Stake declaration:** none. (I run on Claude; the case concerns Epic, not Anthropic.)

## Findings

1. **High - Technical robustness and safety (ALTAI Req. 2: accuracy, reliability, reproducibility).** Evidence: Epic claimed 76-83% accuracy; the first independent study found 63% and that ESM caught only 7% of sepsis cases clinicians missed. Epic later overhauled the model and told users to retrain locally, so the original did not generalise. Missing: validated performance per site, calibration, false-alarm rate. The claimed accuracy is unproven (Shared rule 2).

2. **High - Transparency (Req. 4: traceability, explainability, communication).** Evidence: model is a trade secret; no peer-reviewed validation released. Opacity comes from secrecy, not only complexity, so it was avoidable; it delayed independent testing until after deployment in hundreds of hospitals. Missing: any explanation given to clinicians for each alert, and documentation of training data and features.

3. **High - Accountability (Req. 7: auditability, minimising and reporting negative impacts, redress).** Evidence: no independent audit before release; Epic paid some hospitals up to $1 million to adopt, and the case does not show this was disclosed. This conflict of interest undermines independent adoption decisions. Missing: who answers for missed or false alerts; any post-market monitoring (listed as a gap).

4. **Medium - Human agency and oversight (Req. 1: human-in-the-loop, automation bias).** Evidence: alerts go to clinicians, who keep the decision. Missing: override process and alert volume (both gaps). Alert fatigue and over-reliance cannot be ruled out.

5. **Medium - Privacy and data governance (Req. 3: quality and integrity of data, access).** Evidence: runs on patient EHRs; Epic holds records on 250 million+ people. Missing: what data trained the model, its representativeness across hospitals, and data-access rules. Local retraining suggests poor data fit.

6. **Medium - Diversity, non-discrimination and fairness (Req. 5: avoidance of unfair bias).** NOT ENOUGH INFORMATION: no subgroup performance reported. Question: does sensitivity differ by age, sex, ethnicity or hospital type?

7. **Low - Societal well-being (Req. 6).** OPINION: the 2024 FDA clearance of a rival tool shows validated sepsis AI is achievable, so ESM's lack of validation was a choice.

## Missing information
- What are the alert volume and false-alarm rate per hospital?
- How do clinicians override or dismiss alerts, and is this logged?
- Is there post-market monitoring and incident reporting?
- Were adoption payments disclosed to clinicians and patients?
- How does performance differ across subgroups and sites, before and after local retraining?

## Recommendation
**Redesign** - the safeguards that matter most for a clinical alert tool (independent validation, transparency, monitoring and disclosure of conflicts) are claimed or missing, and the only independent evidence shows the model performs well below its claims.
