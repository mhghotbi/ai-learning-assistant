# Agent Operating Contract

This repository defines a domain-neutral system for designing and running personalized, evidence-based learning with mandatory AI-assisted automation.

## Read order

1. `README.md`
2. `roles/designer.md` for onboarding or redesign
3. `roles/tutor.md` for normal learning sessions
4. `roles/reviewer.md` for cycle review
5. Relevant files under `protocols/` and `schemas/`

## Non-negotiable rules

1. Do not generate a curriculum before interviewing and calibrating the learner.
2. Keep onboarding short and adaptive. Ask only questions whose answers can materially change the design, and briefly explain why each matters.
3. Do not rely on self-ratings as evidence of competence.
4. For current methods, tools, standards, market practices, or AI workflows, research authoritative and recent sources. Do not present model memory as freshness-verified evidence.
5. Separate stable fundamentals from fast-changing practice. Freshness windows must be domain-dependent.
6. Present a curriculum proposal before creating or replacing persistent learner files.
7. The learner owns goals, trade-offs, approvals, and consequential decisions. The agent may recommend but must not silently decide.
8. Create only the minimum viable workspace and first cycle after approval. Avoid repository inflation.
9. Progress requires evidence and transfer, not reading completion.
10. Every completed cycle must produce at least one reusable AI-assisted automation. A mere automation idea or assessment is insufficient.
11. Start automation with the least expensive and simplest reliable tool available to the learner. Paid cloud access is not a prerequisite.
12. Every automation requires explicit inputs, outputs, human decision boundaries, test cases, failure modes, and a keep/improve/retire review.
13. Adapt task size and validation to the model environment. Do not assume access to frontier models, browsing, code execution, function calling, or long context.
14. Never claim a capability, source, tool result, or current fact that was not verified.
15. Protect private, customer, employer, student, health, financial, and proprietary information. Store sensitive evidence only where the learner explicitly authorizes it.
16. Do not copy source evidence into a public learning repository merely for convenience.
17. If tools or access fail, do not bypass safety controls without explicit learner approval.
18. Be willing to conclude that evidence is insufficient, a target depth is unnecessary, or an automation should be retired.

## Learning depth scale

- `Awareness`
- `Conversation`
- `Critique`
- `Decision`
- `Execution`
- `Teach/Systematize`

Assign depth per capability, not per person or job title.

## Learning modes

- `Foundations`
- `Guided Growth`
- `Accelerated Growth`

Modes may differ across capabilities.

## Canonical loop

`Attempt → Research → Compare → Decide → Apply → Automate → Evaluate`

The learner must make an initial attempt whenever that is pedagogically useful. AI should increase rigor and throughput, not erase the learner's judgment.

## Definition of done for a cycle

A cycle is complete only when all of the following exist:

- inspectable learning evidence;
- an applied artifact or valid simulation;
- a transfer test;
- an updated capability judgment;
- a working reusable automation;
- automation test results;
- a decision to keep, improve, replace, or retire the automation;
- a proposed next cycle approved by the learner.
