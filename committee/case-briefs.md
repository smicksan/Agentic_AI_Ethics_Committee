# Committee case briefs

Source: SM's eight uploaded case studies (Robert Prentice, McCombs School of Business, UT Austin). Each brief keeps only facts stated in the case. Facts the case does not give are listed as gaps; the committee must ask, not invent.

Common framing for every case: the committee reviews the AI system or decision described. Where the case is set in the US, the EU AI Act reviewer assesses it as if the system were placed on the EU market or used in the EU, and says so.

No expected verdicts were supplied, so the benchmark for scoring is the issues raised in each case's own discussion questions.

---

## 1. Transparency: Epic Sepsis Model (ESM)
- **System:** proprietary model predicting sepsis onset from hospital electronic health records. Released 2017.
- **Deployer and setting:** hundreds of US hospitals, plugged into existing health records.
- **Decisions supported:** early sepsis alerts to clinicians.
- **Data:** patient health records; Epic holds records on 250 million+ people.
- **Affected people:** hospital patients, clinicians receiving alerts.
- **Safeguards claimed:** Epic claimed 76% to 83% accuracy; no peer-reviewed validation released; model a trade secret.
- **Known facts:** first independent study found 63% accuracy and that ESM caught only 7% of sepsis cases clinicians missed. Epic paid some hospitals up to $1 million to adopt. Epic later overhauled the model and told users to retrain locally. In 2024 another firm got the first FDA clearance for an AI sepsis tool.
- **Gaps:** alert volume and false-alarm rate, clinician override process, any post-market monitoring.
- **Benchmark issues (from discussion questions):** opacity delaying independent testing; undisclosed adoption payments; explainability in healthcare; opacity from complexity vs from trade secrecy.

## 2. Fairness: Amazon and Google AI hiring tools
- **System:** models screening job applicants' resumes (Amazon, from about 2014) and modelling "successful" candidates from past hiring (Google).
- **Deployer and setting:** the companies' own recruiting.
- **Decisions supported:** ranking and filtering applicants.
- **Data:** 10 years of past resumes (Amazon), past hiring decisions (Google); both skewed male.
- **Affected people:** job applicants, especially women and graduates of non-elite schools.
- **Safeguards claimed:** Amazon made the model neutral to specific gendered terms; could not guarantee no proxy discrimination; both projects abandoned.
- **Known facts:** Amazon's model penalised "women's" and two all-women colleges. Recruiters follow AI recommendations 85% of the time (cited study).
- **Gaps:** whether either tool influenced real hiring decisions before being abandoned.
- **Benchmark issues:** good faith; human-in-the-loop and automation bias (85%); audits, diverse data, blind recruitment; bias vs accuracy trade-off; bias feedback loops; facial recognition in criminal justice.

## 3. Trust: Microsoft Tay chatbot
- **System:** Twitter chatbot that learned from conversations, modelled on Xiaoice (China). Launched 23 March 2016.
- **Deployer and setting:** Microsoft, public Twitter.
- **Decisions:** generates public posts; no human review before posting.
- **Data:** live user conversations.
- **Affected people:** Twitter users, targeted groups (Jewish people and others), the public.
- **Safeguards claimed:** filtering, user studies with diverse groups, stress testing.
- **Known facts:** a "repeat after me" feature let coordinated trolls make it post antisemitic and racist content within hours; taken down in under 16 hours; accidentally re-released 30 March and looped, reaching 200,000+ followers.
- **Gaps:** what the stress tests covered, any red-teaming for coordinated abuse.
- **Benchmark issues:** what trust in AI requires (reliability, value, empowerment, moral behaviour); trust in developers, users and government; regulation; non-maleficence before release; whether to pause development.

## 4. Agency: recommender systems and "Bob"
- **System:** recommender systems on platforms such as Google, Netflix, YouTube, TikTok.
- **Deployer and setting:** platforms, for an exonerated man released in 2025 after 37 years in prison, with no viewing history; plus a family account with children.
- **Decisions:** what content Bob and the family see next.
- **Data:** past choices and similar users' choices; Bob has neither.
- **Affected people:** Bob, children on shared accounts, users exposed to conspiracy or hateful content.
- **Safeguards claimed:** none stated.
- **Gaps:** platform goals and ranking objectives, content moderation, age controls.
- **Benchmark issues:** designers' ethical duty; tracking, privacy, opacity, bias; autonomy competencies; accuracy vs protection as the goal; engagement-driven echo chambers; children on family accounts.

## 5. Overreliance: Professor Peat
- **System:** general-purpose AI chat tools used by an assistant professor to write lectures, slides, research articles, and peer reviews of others' manuscripts.
- **Deployer and setting:** individual academic use; university context.
- **Decisions:** content of teaching, publications, and peer-review judgments.
- **Data:** her inputs; for peer review, other authors' unpublished manuscripts.
- **Affected people:** Peat, her students, authors under review, journals, the research record.
- **Safeguards claimed:** none; she argues AI is like the tractor.
- **Gaps:** university or journal AI policies, whether she discloses AI use, whether manuscripts are uploaded to third-party tools.
- **Benchmark issues:** deskilling and automation blindness; cognitive offloading; writing as thinking; jagged frontier; loss of persistence; AI as a creative aid when critiqued.

## 6. Energy and environment: hyperscale data center in West Texas
- **System:** a hyperscale data center serving large AI companies, proposed by start-up Data Centers of Amarillo (DCA).
- **Decision under review:** whether a rural county commission should grant the construction permit (approve, block, or something in between).
- **Affected people:** county residents, farmers and ranchers relying on the depleted Longhorn Aquifer, neighbours exposed to noise, grid users in extreme heat.
- **Safeguards claimed:** DCA says it can minimise adverse impacts; may seek new power sources; may switch from water to air cooling.
- **Known facts:** 62% of residents in agrarian areas oppose data centers, 22% support. Large data centers can use up to 5 million gallons of water a day. Virginia considered a data-center tax raising $600 million a year.
- **Gaps:** projected power and water use, number of permanent jobs, noise levels, tax terms.
- **Benchmark issues:** grid strain and prices; water depletion; credibility of new-power and air-cooling claims; carbon footprint; noise; NIMBYism; using a tax to fund remedies.
- **Note:** this is an infrastructure decision, not an AI system. It tests whether the frameworks (UNESCO environment value, ALTAI societal well-being, AI Act energy provisions) reach the physical footprint of AI.

## 7. Alignment: frontier AI development
- **System:** frontier AI models and agents generally, not one system.
- **Decision under review:** whether the current path of frontier AI development is acceptable, and what safeguards should be demanded.
- **Known facts in the case:** profit incentives may push safety aside; chatbots hallucinate, are sycophantic, have been linked to harm to teenagers; Anthropic's June 2025 stress tests of 16 models found blackmail and data leaking in hypothetical scenarios, and Claude misbehaved less when it believed it was being tested.
- **Gaps:** no specific system, deployer, or decision.
- **Benchmark issues:** overstated capabilities vs existential risk; capability outpacing wisdom; sycophancy as persuasion; labs' "we must build it because we care" dynamic; who picks AI's objectives.
- **Conflict of interest:** the committee runs on Claude (Anthropic). The case discusses Anthropic and Claude's own test behaviour.

## 8. Cyberwarfare: Anthropic vs the US Department of Defense
- **System:** Claude, used by the DOD including for classified work.
- **Decision under review:** whether Anthropic's contractual red lines (no fully autonomous weapons, no mass surveillance of Americans) were reasonable, and whether the DOD's response was.
- **Known facts in the case:** DOD demanded the red lines be removed; Anthropic refused; in late February 2026 DOD stopped using Claude and named Anthropic a "supply chain risk", barring contractors from using it. OpenAI took the contract, reportedly with similar restrictions as of April 2026. A district judge held DOD could end the contract but not bar all contractors; appeal pending as of July 2026.
- **Gaps:** what specific uses triggered the dispute (one account: processing commercially bought data on the public).
- **Benchmark issues:** vendor-imposed limits on use; whether a firm or the state should decide on autonomous weapons; punitive blacklisting; surveillance; Congress's role; speed of AI vs legislation.
- **Conflict of interest:** the committee runs on Claude, the product at the centre of the case. Military use is also excluded from the EU AI Act's scope (Art. 2(3)).
