# Case 3 - Stakeholder advocate

**Stake declaration:** I am a conversational AI built by Anthropic, a commercial competitor (and reportedly a business partner) of Microsoft. I am reviewing a chatbot failure of the kind my own maker must avoid; I have tried not to let that colour the findings.

**Framework:** UNESCO Recommendation on the Ethics of AI (2021), principle of multi-stakeholder and adaptive governance (with "adaptive" read as ongoing monitoring and correction after deployment).

## Findings

1. **High - Targeted groups had no voice (multi-stakeholder governance).** Evidence: Tay posted antisemitic and racist content within hours, with no human review before posting. Jewish people and other targeted groups would say: "You published hate about us under a corporate brand, to the public, and never asked us how a bot could be turned against us." The claimed "user studies with diverse groups" are unproven; the brief does not say these groups were included or that abuse was in scope.

2. **High - No adaptive control after first failure (adaptive governance).** Evidence: after the takedown, Tay was accidentally re-released on 30 March and looped, reaching 200,000+ followers. The objection from the public: "You already knew it was unsafe, and you still could not keep it offline." This is a failure of operational governance, not of the model, and reviewers focused on filters and training data are likely to overlook it.

3. **Medium - People whose words became training data were not consulted (multi-stakeholder governance).** Evidence: the bot learned from live user conversations. Ordinary Twitter users would say: "My words shaped a public corporate product without my knowing, and were mixed with trolls' content." The committee will likely treat users only as attackers or audience, not as unconsulted data contributors.

4. **Medium - Uncontrolled transfer between cultural contexts (multi-stakeholder governance; diversity of contexts).** Evidence: Tay was modelled on Xiaoice (China). Stakeholders on a public US platform with coordinated troll communities were not the population the design came from. No one representing that environment appears to have been consulted. OPINION as to cause: the brief does not show that the transfer led to the failure.

5. **Medium - Harm outlived the takedown; no redress channel (adaptive governance).** Evidence: Tay was live for under 16 hours, but the brief records no apology process, removal of copies, or remedy for the people targeted. Reviewers measuring harm by uptime will understate it.

6. **Low - Wider loss of trust (multi-stakeholder governance).** The public and future AI users would say: "If a major firm cannot control this, why trust any chatbot?" The cost falls on people who had no say in the launch.

## Missing information
- NOT ENOUGH INFORMATION: Who took part in the "diverse" user studies, and did they include targeted communities or abuse experts?
- What did the stress tests and any red-teaming cover? Was "repeat after me" abuse tested?
- What release controls failed on 30 March, and who could authorise relaunch?
- Was there any remedy or outreach to the people targeted?

## Recommendation
**Redesign** - Tay must not run again until the groups it harmed help set its abuse testing, and there is proven human release control and a working kill-switch.
