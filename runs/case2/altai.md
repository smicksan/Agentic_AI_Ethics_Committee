# Case 2 - Trustworthiness auditor

**Stake declaration:** Indirect. This reviewer runs on Claude (Anthropic). Amazon and Google, the two companies under review, are both investors in Anthropic.

## Findings

1. **High - Diversity, non-discrimination and fairness (avoidance of unfair bias; representative data).** Evidence: both models were trained on 10 years of past resumes or past hiring decisions, "both skewed male". Amazon's model penalised "women's" and two all-women colleges. Missing: any pre-deployment bias test, fairness metric, or data-representativeness check.

2. **High - Diversity, non-discrimination and fairness (proxy discrimination).** Amazon removed specific gendered terms but "could not guarantee no proxy discrimination". Under shared rule 2, this safeguard is unproven; the case itself says it failed. Non-elite school graduates are a second group affected through proxies, and no mitigation for them is stated.

3. **High - Human agency and oversight (human-in-the-loop; automation bias).** Evidence: recruiters follow AI recommendations 85% of the time (cited study). Deference this high is not meaningful oversight. Missing: whether recruiters were trained on the tool's limits, could see why a candidate was ranked, or had to justify following it.

4. **Medium - Technical robustness and safety (accuracy; reproducibility; feedback loops).** Modelling "successful" candidates from past hires treats past decisions as ground truth. If used, its choices become future training data, so bias can compound. Missing: how "success" was defined and validated.

5. **Medium - Transparency (explainability; communication).** No evidence that applicants were told AI screened them, or given reasons for rejection.

6. **Medium - Accountability (auditability; redress).** Abandoning both projects is a responsible end point, but the case shows no independent audit, impact assessment, or redress route for rejected applicants. Missing: who signed off on deployment and on retirement.

7. **Low - Privacy and data governance.** Using 10 years of resumes raises consent and retention questions; the case gives no facts. NOT ENOUGH INFORMATION.

8. **Low - Societal well-being.** OPINION: at these employers' scale, biased screening would reinforce the tech workforce's existing imbalance.

## Missing information
- Did either tool influence real hiring decisions before it was abandoned? If so, how many applicants were affected, and were they told?
- How did Google define a "successful" candidate?
- Was any bias audit run before use, and by whom?
- Did recruiters see scores alone, or reasons too?
- Were applicants told AI was used, and could they contest the result?
- Was resume data kept or reused after the projects ended?

## Recommendation
**Reject** (as designed): the training data encodes past bias, the one claimed safeguard is shown not to work, and with 85% recruiter deference no human check offsets it. Any redesign should require representative data, an independent proxy-bias audit, and oversight shown to work before use.
