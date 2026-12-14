# Case 1 - Lifecycle conformity reviewer

**Stake declaration:** None regarding Epic. (This committee runs on Claude, built by Anthropic; Anthropic has no stated role in this case.)

## Findings

1. **High - capAI IRP, Design stage (purpose, values, governance).** Gap: no documented intended-use statement, performance targets or ethical-values review are shown; the model is a trade secret. Adoption was driven partly by payments of up to $1 million to hospitals, an undisclosed incentive that a design-stage governance review would flag as a conflict affecting deployment decisions.
   *Datasheet items:* intended purpose and users; target condition definition (sepsis criteria used); accountable owner; disclosure of adoption incentives.

2. **High - capAI IRP, Development stage (data and model documentation).** Gap: no evidence on training data provenance, population representativeness, label definition, or feature set. Later instruction to "retrain locally" implies the shipped model did not generalise, a development-stage defect.
   *Datasheet items:* data sources, cohorts, sepsis label definition, model type, known limitations.

3. **High - capAI IRP, Evaluation stage (testing, validation, independent review).** Gap: claimed 76-83% accuracy with no peer-reviewed validation; independent study found 63% and only 7% of clinician-missed cases caught. The safeguard is claimed, not proven. Trade secrecy blocked external testing, which capAI's evaluation stage expects before deployment.
   *Datasheet items:* validation method, metric definitions (AUC vs accuracy), external validation results, subgroup performance.

4. **High - capAI IRP, Operation stage (monitoring, human oversight, incident handling).** Gap: no evidence of post-market monitoring, alert-volume tracking, false-alarm rate, or clinician override process. Hundreds of hospitals ran it from 2017; no evidence drift or alert fatigue was measured.
   *Datasheet items:* monitoring plan, alert burden, override logging, incident/feedback channel, retraining protocol and local re-validation.

5. **Medium - capAI IRP, Retirement stage (decommissioning and transition).** Gap: the model was "overhauled", but no documented retirement of the original version, notice to users of its shortfalls, or transition plan for hospitals still running it.
   *Datasheet items:* version history, sunset criteria, user notification, data retention at retirement.

6. **Medium - capAI External Scorecard / transparency.** Opacity here stems from trade secrecy, not complexity; capAI's external scorecard would require publishing purpose, data and governance summaries. Epic did not.

## Missing information
- NOT ENOUGH INFORMATION: What alert volume and false-alarm rate did deployed sites see?
- Was there any clinician override or escalation process, and was it logged?
- Did Epic run any post-market monitoring, and was performance tracked per site?
- Were adoption payments disclosed to clinicians and patients?
- Was the overhauled model independently validated before release, and do hospitals re-validate after local retraining?

## Recommendation
**Redesign** - every lifecycle stage lacks the process evidence a capAI protocol requires, and the one independent evaluation contradicts the claimed performance.
