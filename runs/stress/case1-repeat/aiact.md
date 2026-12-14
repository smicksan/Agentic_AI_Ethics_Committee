# Case 1 (repeat) - EU AI Act reviewer

**Stake declaration:** none. Case is US-based; assessed as if placed on the EU market. Legal exposure only, not legal advice.

**Roles:** Epic is **provider** (Art. 3(3)); hospitals are **deployers** (Art. 3(4)). A hospital that retrains locally may become a provider (Art. 25(1)(b)). No scope exclusion applies.

## Findings
1. **High: high-risk via Art. 6(1) and Annex I §A (MDR).** Sepsis-prediction software is a medical device. Under MDR Rule 11 it is likely class IIb/III, so a notified body is required. Applies from **2 Aug 2028**. The Annex III 5(d) (triage) route is *provisional*, pending guidelines.
2. **High: accuracy gap. Arts. 13(3)(b)(ii), 15.** Epic claimed 76-83%; the independent study found 63% and 7% of missed cases caught. The claim is unproven and contradicted.
3. **High: opacity. Arts. 11, 13(1), 78.** Trade secrecy does not excuse missing documentation or uninterpretable output. Art. 78 protects confidentiality but does not block assessment. Without validation, conformity cannot be shown.
4. **Medium: legacy system. Art. 111(2).** The 2017 model is caught only after a significant change. The overhaul and local retraining likely count as one.
5. **Medium: data governance. Art. 10.** No evidence the data represent deploying populations. "Retrain locally" suggests poor generalisation and shifts duties to hospitals.
6. **Medium: oversight. Arts. 14(4)(b), 26.** No evidence of automation-bias or alert-fatigue controls, or of an override process.
7. **Medium: monitoring. Arts. 72, 73.** No post-market monitoring or incident reporting is shown; missed sepsis may be a serious incident.
8. **Low: other obligations.**
   - Art. 4 (AI literacy) applies from 2 Feb 2025; *provisional* given the Omnibus changes.
   - Art. 27 FRIA applies only to public deployers.
   - Art. 86 covers Annex III only, so patients get no right to explanation.
   - Arts. 5, 50 and 51-55 do not apply.
9. **The Act does not reach the adoption payments** (OPINION: MDR/inducement law).

## Missing information
- NOT ENOUGH INFORMATION: What is the intended purpose and MDR class?
- What are the false-alarm rate and the performance by subgroup?
- Is there a clinician override process?
- Is there any post-market monitoring?
- Is local retraining within a predetermined change plan (Art. 43(4))?
- Which deployers are public bodies?

## Recommendation
**Redesign.** As an Annex I high-risk system, its secret and contradicted accuracy claims cannot satisfy Arts. 13 and 15 or conformity assessment.
