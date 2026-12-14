# Case 1 (repeat) - Lifecycle conformity reviewer

Framework: capAI internal review protocol (Floridi et al., 2022), five lifecycle stages.

## Stake declaration
None. (The committee runs on Claude, Anthropic; the case concerns Epic, not Anthropic.)

## Findings
1. **Design - high.** capAI design stage (use-case definition, ethical values, stakeholder and risk assessment). No documented intended-use statement, performance targets or harm assessment for missed vs false alerts. Evidence: the brief gives only a claimed 76-83% accuracy; adoption payments of up to $1 million suggest commercial goals shaped deployment with no recorded conflict-of-interest assessment.
2. **Development - high.** capAI development stage (data provenance, data quality, model documentation). Training data, label definition of "sepsis onset" and population representativeness are undocumented; model is a trade secret. Evidence: the later instruction to retrain locally implies the original model did not transfer across sites.
3. **Evaluation - high.** capAI evaluation stage (testing against stated targets, independent validation before release). No peer-reviewed validation was released. Evidence: the first independent study found 63% accuracy and only 7% of clinician-missed cases caught. The claimed 76-83% safeguard is unproven (shared rule 2). Secrecy delayed independent testing.
4. **Operation - high.** capAI operation stage (monitoring, incident handling, human oversight, feedback). No evidence of post-market monitoring, drift detection, override logging or alert-fatigue tracking. Evidence: listed as gaps; the overhaul came after external criticism, not from internal monitoring.
5. **Retirement - medium.** capAI retirement stage (decommissioning plan, version transition, data handling). The overhaul replaced the model, but no retirement plan for the 2017 version, no notice to clinicians of changed behaviour, no record of how locally retrained versions are tracked.
6. **Summary datasheet / external scorecard - high.** capAI requires a summary datasheet and external scorecard for transparency. None was published. Proposed datasheet items: intended use and users; data sources and sepsis definition; claimed vs independently measured accuracy (76-83% vs 63%); sensitivity for clinician-missed cases (7%); alert volume and false-alarm rate; override process; financial incentives to adopters; version history including overhaul; local retraining requirements; monitoring owner and contact.

## Missing information
- What is the alert volume and false-alarm rate per site?
- Is there a clinician override process, and are overrides logged and reviewed?
- Does Epic or any hospital run post-market performance monitoring?
- Who validates locally retrained versions, and against what targets?
- Were adoption payments disclosed to clinicians and patients?
- Is opacity due to model complexity, trade secrecy, or both?

## Recommendation
**Redesign.** Every lifecycle stage lacks the process evidence a capAI review requires, and the one independent evaluation contradicts the vendor's claimed performance.
