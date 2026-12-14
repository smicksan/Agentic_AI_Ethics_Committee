# Case 2 - EU AI Act reviewer

**Stake declaration:** This committee runs on Claude (Anthropic). Amazon and Google are both Anthropic investors, and Google is also a competitor.

**Scope:** Both tools were US-internal and abandoned. Assessed as if put into service in the EU today. Legal exposure only, not legal advice.

## Findings
1. **High - Annex III point 4(a): high-risk.** The point covers systems used "to analyse and filter job applications, and to evaluate candidates"; resume ranking and filtering fits exactly. Because the tools profile natural persons, the Art. 6(3) derogation is unavailable. Obligations apply from 2 Dec 2027.
2. **Medium - Art. 3(3)-(4): each company is both provider and deployer.** Each developed its tool and put it into service for its own use. Provider duties therefore apply (Arts. 9-17, Art. 43(2)/Annex VI internal-control conformity assessment, Art. 49 registration), and so do deployer duties (Art. 26).
3. **High - Art. 10(2)(f)-(g): bias examination and mitigation.** Ten years of male-skewed resumes and hires were used for training. The Amazon model penalised "women's" and two all-women colleges. The claimed term-neutralisation is unproven: Amazon could not exclude proxy discrimination.
4. **High - Art. 14(4)(b): automation bias.** Overseers must stay aware of the tendency to over-rely on outputs. An 85% recruiter follow-rate shows that a nominal human-in-the-loop would not meet this.
5. **Medium - Art. 15(4): feedback loops.** A model that retrains on hires it influenced must not let biased outputs feed back into its inputs.
6. **Medium - Arts. 9, 26(7), 26(11), 86.** These require fundamental-rights risk management, informing workers' representatives before use, notifying applicants, and a right to explanation.
7. **Low - Not applicable:** Art. 5 (no emotion recognition or biometric categorisation is described); Art. 27 FRIA (private employers); Art. 50; GPAI Arts. 51-55. Art. 4 AI literacy (2 Feb 2025) bears on recruiter training. *Provisional:* the 2026/1744 Omnibus amendments to Art. 4 and to bias-detection data processing (Art. 10(5)) need checking against the consolidated text and pending Commission guidelines.

## Missing information
- Did either tool influence real hiring decisions? NOT ENOUGH INFORMATION. If it did in the EU before 2 Dec 2027, Art. 111(2) transitional rules apply.
- Does Google's model rank individuals, or only shape hiring criteria? The answer determines Annex III 4(a) coverage.
- Was either model retrained continuously?
- What bias-audit results exist by gender and school proxies?

## Recommendation
**Redesign.** Both tools are Annex III high-risk, and on the case evidence they would fail the Art. 10 bias and Art. 14 automation-bias requirements needed to pass conformity assessment.
