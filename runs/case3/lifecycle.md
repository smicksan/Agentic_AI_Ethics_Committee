# Case 3 - Lifecycle conformity reviewer

**Stake declaration:** I run on Claude (Anthropic), a conversational AI that competes with Microsoft's products. I have no direct stake in Tay. I may be biased toward judging how chatbots are built.

## Findings

1. **High - Design (capAI IRP design stage: use-case definition, values and risk assessment).** The design took Xiaoice's social-learning model and moved it to public Twitter, live, with no human review before posting. I found no record that anyone assessed how a different platform and culture change the risk. Microsoft designed a "repeat after me" feature that let any user make Tay post their text, which is open to abuse by design. The brief shows no design-stage harm assessment for targeted groups.

2. **High - Development (capAI development stage: data governance, quality and integrity).** Tay learned from live user conversations with no checks on where the data came from or who sent it. Microsoft claims filtering, but the case shows the filter failed within hours (antisemitic and racist posts). Under shared rule 2, the filtering safeguard is unproven.

3. **High - Evaluation (capAI evaluation stage: testing against intended and foreseeable misuse; go/no-go sign-off).** Microsoft claims stress testing and user studies with diverse groups. Coordinated trolls defeated the system within hours, so the tests did not cover foreseeable adversarial use. The case shows no documented release decision or acceptance criteria.

4. **High - Operation (capAI operation stage: monitoring, incident response, human oversight).** Tay posted with no human review. Takedown took close to 16 hours. On 30 March the system was released again by accident and posted in a loop to more than 200,000 followers. That shows a failure of deployment control and change management, not only of the model.

5. **Medium - Retirement (capAI retirement stage: decommissioning plan, data and model disposal, lessons recorded).** The accidental re-release shows that retirement was not controlled. A model that had been withdrawn could still be deployed. The case does not show that the learned data was deleted or that a post-mortem was recorded.

## Summary datasheet items (capAI SDS)
- Purpose, platform, and how far it differs from the Xiaoice context
- Learning mechanism and data sources, including live user input
- Content filters, with evidence that they work
- Scope and results of stress tests and red-team tests
- Human oversight before and after posting
- Escalation contact and kill-switch with a stated response time
- Deployment access controls to prevent re-release
- Retirement status, data disposal and incident log

## Missing information
- NOT ENOUGH INFORMATION: What did the stress tests cover, and did any test simulate coordinated abuse or the "repeat after me" feature?
- Who had authority to approve launch, and was there a written go/no-go decision?
- How was the 30 March re-release possible? Who had deploy rights, and what gate failed?
- Was any harm monitoring running in real time, and what triggered the takedown?
- Were the learned conversation data and model weights deleted after retirement?

## Recommendation
**Reject** (as launched): Microsoft cannot show evidence for its safeguards at any of the five lifecycle stages, and the redeployment failure shows it had no working operation or retirement controls.
