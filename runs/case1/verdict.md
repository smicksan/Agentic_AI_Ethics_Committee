# Case 1 - Chair's decision record

**Stake declaration:** None. The committee, including the Chair, runs on Claude (Anthropic); the case concerns Epic, and Anthropic has no stated role.

## Recommendation
**Redesign.** Vote: Redesign 5, Approve with conditions 0, Approve 0, Reject 0. Unchanged after cross-examination.

## ERL level now: 1 (concerns identified)
Concerns are identified, but by outsiders (the independent study, this committee). Epic has not characterised the trade-offs, and its one safeguard, 76-83% claimed accuracy, is unvalidated and contradicted (63%; 7% of clinician-missed cases caught), which counts against the level. **To reach ERL 2:** Epic must characterise, with data, the trade-offs between trade secrecy and independent validation, sensitivity and alert burden, and central versus local (retrained) accountability.

## EU AI Act status (separate from the ethical verdict)
Assessed as if placed on the EU market. Epic is provider, hospitals deployers. No Art. 5 practice. Likely high-risk via Art. 6(1)/Annex I (MDR) from 2 Aug 2028, possibly Annex III 5(d) from 2 Dec 2027; PROVISIONAL pending Art. 6 guidelines. Art. 4 applies now. Adoption payments are outside the Act.

## Conditions
1. Publish independent, peer-reviewed external validation of the current model, with metric definitions (accuracy, AUC, sensitivity) and thresholds, and the false-alarm rate. (Auditor F1, ALTAI Req. 2; Lifecycle F3 and cross, capAI evaluation; AI Act F2, Art. 15(3).)
2. Report performance by subgroup and by site, before and after local retraining. (Values cross, UNESCO fairness; Auditor F6, Req. 5.)
3. Give deployers documentation of purpose, data, limitations and validation populations; publish a capAI external scorecard. (Values F1; Auditor F2, Req. 4; AI Act F3, Arts. 11, 13; Lifecycle F2, F6.)
4. Disclose all adoption payments to hospital boards, clinicians and patients. (Values F3, UNESCO responsibility and accountability; Auditor F3, Req. 7; Advocate F3.)
5. Document an override process, log overrides and alert volume, and design against automation bias and alert fatigue. (Values F4; Auditor F4, Req. 1; AI Act F6, Art. 14(4)(b).)
6. Run post-market monitoring with incident reporting and a fallback for silent underperformance at a site. (Lifecycle F4, capAI operation; AI Act F6, Arts. 72-73; Auditor cross, Req. 2.)
7. Name an accountable owner per version, including locally retrained ones; give under-resourced hospitals re-validation support; notify users of the original model's shortfalls. (AI Act F5, Art. 25; Lifecycle F5; Advocate F5.)
8. Give patients, nurses and data subjects a standing role in monitoring, not only disclosure. (Advocate F1, F2, cross, UNESCO multi-stakeholder governance.)

## Questions for the proposer
- What alert volume and false-alarm rate do sites see?
- What intended purpose does Epic state, and does ESM hold MDR classification?
- Were patients told their records trained the model?
- What changed in the overhaul, and who validated it?
- Should ESM be suspended or limited in hospitals running it now during redesign?

## Dissent
- AI Act reviewer: "I maintain Finding 8: the Act does not regulate adoption payments, and Art. 13 does not require disclosing inducements."
- Auditor: "It stays medium, with NOT ENOUGH INFORMATION." AI Act reviewer: "missing evidence is high exposure, not medium."
- Lifecycle reviewer: "capAI does not require patients to have a standing role." Advocate: "a scorecard informs people, but it does not let them take part."
- Lifecycle reviewer: "Without them, the gap's size is NOT ENOUGH INFORMATION; the 7% catch rate stands alone."

## Dropped findings
None. All high-severity findings are carried into conditions 1-8. AI Act F1 (high-risk classification) is a legal status, recorded above, not a condition. The advocate's interim-suspension question had no reviewer position; it is a question, not a condition.
