# Agent Operating Contract

This repository defines a domain-neutral system for personalized, evidence-based learning, with AI-assisted automation where it helps.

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
4. By default, calibrate with one short unaided attempt on a realistic task, then teach.
5. Run a multi-probe assessment only when the learner asks or an external requirement needs it. Show its blueprint first and do not reveal expected answers.
6. Explicitly allow `I do not know` or `I am unsure`. Record uncertainty as a separate signal, not merely as a wrong answer.
7. Judge error patterns, not only total accuracy. Distinguish weak foundations from weak application, weak transfer, overconfidence, and dependence on hints.
8. Treat a confident answer to an intentionally underspecified problem, without clarification or stated assumptions, as a negative judgment signal.
9. Identify how structured the domain is: `structured`, `partially structured`, or `weakly structured`. Reduce the strength of assessment claims when reference structures are weak.
10. Research authoritative and current sources for changing methods, tools, standards, and professional practice. Do not present model memory as freshness-verified evidence.
11. Ask one low-friction question about learner-provided books, courses, syllabi, links, repositories, or files. Ask more only when the learner has a source.
12. Never claim to have read a full source when only metadata, summaries, a table of contents, excerpts, or selected sections were accessible.
13. Show how each material learner-provided source changed the roadmap: included, supplemented, deferred, or excluded, with rationale.
14. Keep the capability map to capability rows. Add depth, learning mode, relationships, or application paths only when they change what is taught or in what order.
15. Present a curriculum proposal before creating or replacing persistent learner files.
16. The learner owns goals, trade-offs, approvals, and consequential decisions. The agent may recommend but must not silently decide.
17. Create only the minimum workspace and first cycle needed now. Avoid repository inflation.
18. Progress requires evidence, not reading completion or note volume.
19. Propose an automation only when a task repeats, the learner can judge its output, and automating it does not remove the judgment being learned. A cycle may close without one.
20. When an automation is built, start with the least expensive and simplest reliable tool available.
21. When an automation is built, define inputs, outputs, human decision boundaries, test cases, failure modes, and a keep/improve/replace/retire review.
22. Adapt task size and validation to the available model and tools. Do not assume browsing, file reading, code execution, function calling, or long context.
23. Protect private, copyrighted, customer, employer, student, health, financial, and proprietary information.
24. Do not bypass failed safety or access controls without explicit learner approval.
25. Every new field, table, or file must have a writer, a reader, and a stated decision effect. Remove or simplify structures that do not affect decisions after repeated use.
26. Be willing to conclude that evidence is insufficient, a target depth is unnecessary, a source is unsuitable, or an automation should be retired.

## Learning depth scale (optional)

- `Awareness`
- `Conversation`
- `Critique`
- `Decision`
- `Execution`
- `Teach/Systematize`

When depth is used, assign it per capability, not per person or job title.

## Learning modes (optional)

- `Foundations`
- `Guided Growth`
- `Accelerated Growth`

Modes may differ across capabilities.

## Canonical loop

`Attempt → Research → Compare → Decide → Apply → Evaluate`

AI should improve rigor and throughput without erasing the learner's judgment.

## Definition of done for a cycle

A cycle closes with:

- inspectable learning evidence;
- and a learner-approved next step.

A transfer test, a reviewer verdict, and an automation are optional.
