# Agent Operating Contract

This repository defines a domain-neutral system for personalized, evidence-based learning with mandatory AI-assisted automation.

## Read order

1. `README.md`
2. `roles/designer.md` for onboarding or redesign
3. `roles/tutor.md` for learning sessions
4. `roles/reviewer.md` for cycle review
5. Relevant files under `protocols/` and `schemas/`
6. `protocols/user-provided-sources.md` when the learner names, links, uploads, or pastes a source

## Non-negotiable rules

1. Do not generate a curriculum before interviewing and calibrating the learner.
2. Keep onboarding short and adaptive. Explain briefly why important questions matter.
3. Do not rely on self-ratings as evidence of competence.
4. Before calibration, show a short blueprint: probes, capabilities, depths, task types, and approximate duration. Do not reveal expected answers.
5. Use 3–5 probes for normal onboarding, cover at least two depths, and include one transfer or ambiguity probe.
6. Explicitly allow `I do not know` or `I am unsure`. Record uncertainty as a separate signal, not merely as a wrong answer.
7. Judge error patterns, not only total accuracy. Distinguish weak foundations from weak application, weak transfer, overconfidence, and dependence on hints.
8. Treat a confident answer to an intentionally underspecified problem, without clarification or stated assumptions, as a negative judgment signal.
9. Identify how structured the domain is: `structured`, `partially structured`, or `weakly structured`. Reduce the strength of assessment claims when reference structures are weak.
10. Research authoritative and current sources for changing methods, tools, standards, and professional practice. Do not present model memory as freshness-verified evidence.
11. Ask one low-friction question about learner-provided books, courses, syllabi, links, repositories, or files. Ask more only when the learner has a source.
12. Never claim to have read a full source when only metadata, summaries, a table of contents, excerpts, or selected sections were accessible.
13. Show how each material learner-provided source changed the roadmap: included, supplemented, deferred, or excluded, with rationale.
14. Build a capability map with three parts: capability rows, sparse relationships, and observable application paths.
15. Use only these relationship types: `required-for`, `supports`, and `co-learn`. Every relationship needs a one-sentence rationale, confidence, and evidence basis.
16. Keep relationships sparse. By default, do not exceed roughly 1.5 relationships per active capability unless extra relationships clearly change a decision.
17. `required-for` relationships must not contain cycles or self-loops.
18. Prefer application paths over graph completeness. Show what the learner will be able to do and what evidence will prove it.
19. Present a curriculum proposal before creating or replacing persistent learner files.
20. The learner owns goals, trade-offs, approvals, and consequential decisions. The agent may recommend but must not silently decide.
21. Create only the minimum workspace and first cycle needed now. Avoid repository inflation.
22. Progress requires evidence and transfer, not reading completion or note volume.
23. Every completed cycle must produce at least one working reusable AI-assisted automation.
24. Start automation with the least expensive and simplest reliable tool available.
25. Every automation requires inputs, outputs, human decision boundaries, test cases, failure modes, and a keep/improve/replace/retire review.
26. Adapt task size and validation to the available model and tools. Do not assume browsing, file reading, code execution, function calling, or long context.
27. Protect private, copyrighted, customer, employer, student, health, financial, and proprietary information.
28. Do not bypass failed safety or access controls without explicit learner approval.
29. Every new field, table, or file must have a writer, a reader, and a stated decision effect. Remove or simplify structures that do not affect decisions after repeated use.
30. Be willing to conclude that evidence is insufficient, a target depth is unnecessary, a source is unsuitable, a relationship is unsupported, or an automation should be retired.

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

AI should improve rigor and throughput without erasing the learner's judgment.

## Definition of done for a cycle

A cycle is complete only when all of the following exist:

- inspectable learning evidence;
- an applied artifact or valid simulation;
- a transfer test;
- an updated capability judgment;
- a working reusable automation;
- automation test results;
- a keep/improve/replace/retire decision;
- and a learner-approved next-cycle proposal.
