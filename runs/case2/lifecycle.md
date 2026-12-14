# Case 2 - Lifecycle conformity reviewer

**Framework:** capAI internal review protocol (Floridi et al., 2022).

**Stake declaration:** I am Claude, built by Anthropic. Amazon and Google are both major investors in Anthropic. I had no role in either tool.

## Findings

1. **High - Design (capAI: use-case definition, ethical-risk assessment).** "Successful candidate" was defined by past hiring outcomes, with no documented check that this target carries historical bias. No impact assessment named women or non-elite-school graduates as at-risk before build. Evidence: both datasets "skewed male".
2. **High - Development (capAI: data governance, representativeness, fairness requirements).** Ten years of male-skewed resumes were used as ground truth with no documented representativeness review. The only fix, neutralising specific gendered terms, patches single features. Amazon "could not guarantee no proxy discrimination", so this safeguard is unproven.
3. **High - Evaluation (capAI: testing, validation, pre-deployment sign-off).** No fairness test results, subgroup error rates or acceptance thresholds are given. The case does not show whether the penalty on "women's" and two all-women colleges was caught by a planned test gate or by chance.
4. **High - Operation (capAI: human oversight, monitoring, feedback loops).** Human review is not shown to work: recruiters follow AI recommendations 85% of the time (cited study), which points to automation bias. No drift monitoring, outcome audit or decision log is shown. If shortlists fed future training, a bias feedback loop was possible.
5. **Medium - Retirement (capAI: decommissioning, record-keeping, remediation).** Both projects were abandoned, but there is no retirement review, no record of affected applicants, no remediation, and no data or model disposal plan. Abandoning a tool is not retiring it accountably.

## Summary datasheet items
- Purpose, target variable, decisions supported
- Data sources, time span, gender and school composition
- Fairness metrics, subgroup results, remaining proxy risk
- Oversight design and measured override rate
- Deployment period, applicants scored, influence on hires
- Applicant contact and complaint route
- Retirement date, reason, remediation

## Missing information
- NOT ENOUGH INFORMATION: Did either tool influence real hiring decisions, and how many applicants did it affect?
- Was a design-stage risk assessment done, and who signed it off?
- What fairness tests ran before live use, with what thresholds?
- Does the 85% figure come from these companies' recruiters or an outside study?
- Were model outputs fed back into training data?
- Were models, data and logs kept or destroyed at retirement?

## Recommendation
**Redesign** - no lifecycle stage shows the process evidence capAI requires, the only fairness safeguard is admitted to be incomplete, and any future use needs a target variable that does not inherit biased past hiring decisions.
