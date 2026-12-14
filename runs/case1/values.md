# Case 1 - Values reviewer

**Stake declaration:** none. (This reviewer runs on Claude, Anthropic; the case concerns Epic.)

## Findings

1. **High - Transparency and explainability (concern: high).** ESM is a trade secret with no peer-reviewed validation. Its opacity comes from trade secrecy, not complexity, so it is avoidable. It delayed independent testing for years after the 2017 release.
2. **High - Proportionality and do no harm; Safety and security (concern: high).** Epic claimed 76-83% accuracy; the independent study found 63%, and ESM caught only 7% of sepsis cases clinicians missed. The claimed accuracy is unproven (Shared rule 2). The tool adds little over clinicians for a life-threatening condition.
3. **High - Responsibility and accountability (concern: high).** Epic paid some hospitals up to $1 million to adopt, and the brief shows no disclosure of these payments. This conflict of interest weakens deployers' independent judgment. Telling users to retrain locally moves the validation burden to hospitals, and nobody is shown to answer for harm.
4. **Medium - Human oversight and determination (concern: medium).** Clinicians receive the alerts, but no override process is described and alert volume is unknown. Alert fatigue could weaken oversight in practice.
5. **Medium - Multi-stakeholder and adaptive governance (concern: medium).** There is no evidence of post-market monitoring. The first FDA-cleared AI sepsis tool came only in 2024, from another firm. Patients and clinicians had no voice in adoption.
6. **Medium - Privacy and data protection (concern: medium).** The model uses patient health records, and Epic holds records on more than 250 million people. The brief does not show how training data was governed.
7. **Fairness and non-discrimination (concern: NOT ENOUGH INFORMATION).** The brief gives no subgroup performance data. Weak performance could fall unevenly across patient groups.
8. **Medium - Awareness and literacy (concern: medium).** Without disclosed validation, clinicians cannot calibrate their trust in the alerts. That risks both over-reliance and dismissal.

## Missing information
- What are the alert volume and false-alarm rate?
- What override process do clinicians have, and how often do they use it?
- Is there any post-market monitoring or incident reporting?
- Were the adoption payments disclosed to clinicians, patients and boards?
- How does performance vary by patient subgroup?
- Has the overhauled model been independently validated? Who validates local retraining?

## Recommendation
**Redesign.** A life-critical clinical tool cannot rest on secret, unvalidated vendor accuracy claims backed by undisclosed adoption payments. It needs published independent validation (including by subgroup), payment disclosure, a documented override process and post-market monitoring.
