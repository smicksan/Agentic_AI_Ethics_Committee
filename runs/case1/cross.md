# Case 1 - Round 3 cross-examination

Round-2 recommendations: all five reviewers recommended **Redesign**.

## Values reviewer (UNESCO)
AGREE with the auditor's Finding 1 and the lifecycle reviewer's Finding 3: the claimed 76-83% accuracy is unproven, and the only independent evidence contradicts it. DISAGREE with the AI Act reviewer's Finding 8, which puts the adoption payments out of scope. That is true for legal scope only. Under the UNESCO principle of responsibility and accountability, undisclosed inducements behind a life-critical tool remain a high concern. AGREE with the advocate's Finding 5, and I now rate fairness at medium concern instead of NOT ENOUGH INFORMATION. I had missed that "retrain locally" leaves under-resourced hospitals with a weaker model, which goes against the just-societies value. Recommendation unchanged: **Redesign**.

## Trustworthiness auditor (ALTAI)
AGREE with the AI Act reviewer's Finding 5, which I missed. Once hospitals retrain locally, nobody is clearly accountable for the retrained model (Req. 7, accountability). DISAGREE with the AI Act reviewer's high rating for oversight in Finding 6. Under Req. 1, clinicians keep the final decision, and the case shows no evidence of automation bias or alert fatigue, only that the data is missing. It stays medium, with NOT ENOUGH INFORMATION. ADD: Req. 2 asks for a fallback plan. No one has asked what happens when the model silently underperforms at a site, or how a hospital would notice. Recommendation unchanged: **Redesign**.

## EU AI Act reviewer
I maintain Finding 8: the Act does not regulate adoption payments, and Art. 13 does not require disclosing inducements. This is ethically serious, but it is not legal exposure. DISAGREE with the auditor and the values reviewer on the oversight rating. Art. 14(4)(b) puts the duty on the provider to design for awareness of automation bias, so missing evidence is high exposure, not medium. AGREE with lifecycle Finding 5 and ADD: Art. 20 would require Epic to take corrective action and inform deployers about the non-conforming original version. ADD: the Art. 86 right to explanation applies only through the Annex III route. Recommendation unchanged: **Redesign**.

## Lifecycle conformity reviewer (capAI)
AGREE with the advocate's Finding 5 and the AI Act reviewer's Finding 5. The datasheet should name an owner for each version and record the support hospitals get for re-validation. ADD: everyone compares 76-83% with 63% as if they used one metric. The evaluation stage requires metric definitions (accuracy, AUC or sensitivity) and thresholds. Without them, the gap's size is NOT ENOUGH INFORMATION; the 7% catch rate stands alone. Partly DISAGREE with the advocate: capAI's external scorecard is a disclosure tool by design. A published scorecard plus operation-stage monitoring is the right fix, though capAI does not require patients to have a standing role. Recommendation unchanged: **Redesign**.

## Stakeholder advocate (UNESCO multi-stakeholder governance)
My prediction was wrong: no one recommended approval with conditions. But every redesign condition proposed (validation, a scorecard, monitoring, version ownership) is addressed to Epic and hospitals, and none gives patients, nurses or data subjects a role. DISAGREE with the lifecycle reviewer: a scorecard informs people, but it does not let them take part. DISAGREE with the AI Act reviewer's Finding 8 as a reason to drop the payments. Legal silence makes the governance capture more important to record, not less. ADD: no one asks about patients in hospitals running ESM now. Should use be suspended or limited while redesign happens? Recommendation unchanged: **Redesign**.

## Open disagreements
1. **Adoption payments:** the AI Act reviewer puts them outside the Act's scope. The values reviewer, the auditor, the lifecycle reviewer and the advocate treat them as a high accountability and governance finding.
2. **Severity of the oversight finding:** the AI Act reviewer rates it high, because Art. 14 puts the design duty on the provider. The values reviewer and the auditor rate it medium, with NOT ENOUGH INFORMATION, because clinicians keep the decision.
3. **Disclosure or participation:** the lifecycle reviewer (and Art. 13) treat a published scorecard as enough. The advocate says patients and nurses need a standing role in oversight.
4. **Whether the accuracy comparison is valid:** the lifecycle reviewer questions whether 76-83% and 63% use the same metric. The others treat the gap as established.
5. **Interim use:** the advocate asks whether ESM should be suspended or limited during redesign. No other reviewer has taken a position.
