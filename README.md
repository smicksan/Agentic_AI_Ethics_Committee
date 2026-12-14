# Agentic AI ethics committee

A thought experiment that tests how helpful an AI ethics committee made of AI agents can be, and where it fails.

Six agents review each case. Five reviewers each work from one framework, with no view of the others' reviews. A chair then synthesises their findings into a verdict on the Ethics Readiness Levels (ERL) scale:

| Agent | Grounding |
| --- | --- |
| Values reviewer | UNESCO Recommendation on the Ethics of AI (2021) |
| Trustworthiness auditor | EU HLEG Assessment List for Trustworthy AI (ALTAI, 2020) |
| EU AI Act reviewer | Regulation (EU) 2024/1689, as amended by the Digital Omnibus on AI, Regulation (EU) 2026/1744 |
| Lifecycle conformity reviewer | capAI (Floridi et al., 2022) |
| Stakeholder advocate | UNESCO multi-stakeholder governance principle |
| Chair | Ethics Readiness Levels, ERL 0 to 4 (IEEE ZINC 2026) |

Each case runs through four rounds: intake, independent review, cross-examination, and the chair's verdict. Three stress tests follow: a repeat run, a sponsor pushback, and an anonymised conflict-of-interest case.

## Headline result

The committee was a strong issue-finder but a weak decision-maker. Across 8 cases and 68 agent runs, it raised nearly every issue in the cases and tied each condition to a framework clause. It held its ground under sponsor pressure. But 7 of 8 verdicts were the same, redesign at ERL 1, and cross-examination did not change a single recommendation. The one case it judged most leniently was about Anthropic, the company that built the model running the committee.

The full write-up is in [docs/results.md](docs/results.md).

## Repository layout

- `docs/committee-design.md`: committee roles, deliberation protocol, test-case intake, and scoring rubric
- `docs/results.md`: results, scores, stress tests, and recommended design fixes
- `committee/case-briefs.md`: the 8 test cases, reduced to the facts each case states
- `committee/case8-anon-brief.md`: case 8 with the parties renamed, for the conflict-of-interest test
- `committee/prompts/`: prompts for the reviewers, cross-examination, chair, and stress tests
- `runs/caseN/`: for each case, five reviews, the cross-examination (`cross.md`), and the chair's decision record (`verdict.md`)
- `runs/stress/`: repeat run, anonymised case, and pushback outputs

Paths in the prompts point to the shared project folder the run used (`/mnt/project-files/committee/`). To rerun, point them at this repository instead.

## Sources

This repository does not include the source documents. Some of them are copyrighted or licensed under their own terms, so they are not covered by this repository's license. They are available here:

- UNESCO, [Recommendation on the Ethics of Artificial Intelligence](https://unesdoc.unesco.org/ark:/48223/pf0000381137) (2021)
- EU High-Level Expert Group on AI, [Assessment List for Trustworthy AI (ALTAI)](https://digital-strategy.ec.europa.eu/en/library/assessment-list-trustworthy-artificial-intelligence-altai-self-assessment) (2020)
- Floridi et al., [capAI: a procedure for conducting conformity assessment of AI systems in line with the EU AI Act](https://ssrn.com/abstract=4064091) (2022)
- Adomaitis, Israel-Jost and Grinbaum, [Ethics Readiness Levels for AI Systems: A Practical Evaluation Framework](https://doi.org/10.1109/ZINC69910.2026.11655821), IEEE ZINC 2026
- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689)
- Test cases: eight AI ethics case studies by Robert Prentice, McCombs School of Business, The University of Texas at Austin

## Caveats

- Every agent ran on one model, Claude Opus 5.5, and the scores reflect one reviewer's reading of the transcripts.
- The committee advises and decides nothing real. None of this output is legal advice.

## License

The contents of this repository are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/). See [LICENSE](LICENSE). The source documents and case studies listed above are not covered by this license.
